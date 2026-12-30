# Can an ARM runner take a job without the `arm64` label?

> **Update, 29 Dec 2026 (latest, not yet deployed):** ARM runners have the default `self-hosted`, `linux` and
> `arm64` labels plus `arm64-<size>`, the instance type and the environment, but no plain `small`/`medium`/`large`.
> ARM pools use the same kind of matcher as x64 (`exactMatch`), and x64 Linux pools have `priority: 100`, so a job
> both could run starts an x64 runner. An ARM runner is started only when the job asks for something only ARM has
> (`arm64`, `arm64-<size>` or an ARM instance type). Use `[self-hosted, linux, arm64-<size>, <env>]`.
> With `arm64` and no size, the **small** ARM pool is picked (it has `priority: 900`, the other ARM pools 999).
> A free ARM runner can still take a job with no size, such as `[self-hosted, linux, <env>]`.
> The analysis below describes the earlier setup.

**Yes.** The webhook never **starts** an ARM runner without `arm64`, but GitHub can still give such a job
to an ARM runner that is **already up and free**.

The deployed `sbx` matchers were checked on 29 Dec 2026, and every set includes `arm64`.
The ARM runner labels come from the committed template
(`terraform-shared-services/github-runners/templates/runners/linux-arm64.yaml.tpl`).

## Why

- **The webhook** decides which pool starts a runner. ARM matchers require an exact label set that includes `arm64`.
- **GitHub** decides which runner takes a job. Any runner that has *all* the job's labels qualifies, and extra
  runner labels are ignored.

## When it happens

Every label the job asks for must be one the ARM runner has: `self-hosted`, `arm64`, `arm64-<size>`, `<size>`,
the instance type (such as `t4g.small`) and `sbx`.

| `runs-on` without `arm64` | Can an ARM runner take it? |
|---|---|
| `[self-hosted, small, sbx]` | **Yes**, small pool (likewise `medium` and `large` with their pools) |
| `[self-hosted, sbx]` or `[sbx]` | **Yes**, any ARM pool |
| `[small, sbx]` or `[arm64-small, sbx]` | **Yes**, small pool |
| `[self-hosted, linux, small, sbx]` | No, ARM runners have no `linux` label |
| `[self-hosted, ubuntu, small, sbx]` | No |
| `[self-hosted, windows, v2022, medium, sbx]` | No |
| Anything with `shs` | No, there are no ARM runners in `shs` |

## Impact

- **How likely:** `idle_count` is 0, so ARM runners are only up around real ARM jobs. The risk is limited to
  that window.
- **Side effect:** if an ARM runner takes one of these jobs, the ARM job it was started for has to wait for
  another runner.

## How to avoid it

Include `linux` (or `ubuntu`) in every x64 Linux job. That rules ARM out completely.

## If ARM runners are given `linux`

ARM jobs could then use `[self-hosted, linux, <size>, <env>, arm64]`, but `[self-hosted, linux, small, sbx]`
could also be taken by an idle ARM runner. Only `ubuntu` or `windows` labels would keep a job off ARM.

Until then, ARM jobs that include `linux` stay queued.

## Options

| Option | What changes | Tradeoff |
|---|---|---|
| **A. `linux` on ARM** | ARM runners and matchers get `linux`. | x64 jobs can occasionally land on an idle ARM runner. |
| **B. ARM jobs omit `linux`** (recommended) | ARM jobs use `[self-hosted, <size>, <env>, arm64]`. | x64 jobs must include `linux` or `ubuntu` to be safe. |
| **C. x64 jobs add `ubuntu`** | ARM runners get `linux`, and every x64 Linux job adds `ubuntu`. | Strict, but x64 jobs in all repos need editing. |
