# Moving all GitHub Actions jobs to ARM64 runners: exceptions and risks

Static review of `Intelliflo/github-actions` (`master`), checked against test runs on the sbx ARM runners. Current as of 30 Dec 2026, [run 52826996719](https://github.com/Intelliflo/Microservice.Test/actions/runs/52826996719) (section 9).

## Verdict

Do not replace all runners in one change. Some jobs cannot run on ARM today, and two areas can produce wrong artifacts while the pipeline stays green. Move jobs in phases and keep an x64 pool.

**Not ready to go live:** there are no ARM runners in `shs`. Section 11 lists everything still missing.

## 1. Silent failures (highest risk)

| # | Risk | Evidence | Effect | Fix |
|---|---|---|---|---|
| S1 | Application images are built without `--platform` | `actions/application/build-docker-image/code.ps1` | An ARM runner builds and pushes **arm64 images** that are then deployed to amd64 clusters. Existing-image reuse and retagging can carry them to later environments. | Pass `--platform linux/amd64` with cross-compiling Dockerfiles, or keep builds on x64. |
| S2 | Python Lambda dependencies are installed for the build host | `actions/lambda/create-copy-zip-to-s3/code.ps1:63` | aarch64 native wheels get packaged into x86_64 Lambdas and fail at invocation. | `pip install --platform manylinux2014_x86_64 --platform manylinux_2_28_x86_64 --only-binary=:all:` (tested), or keep on x64. |

S1: the ARM image has no QEMU, so a `RUN` step in an amd64 stage fails. Dockerfiles must cross-compile (`FROM --platform=$BUILDPLATFORM`); this was tested and gives an amd64 image. QEMU is not a way round it: `dotnet run` hung under emulation. Consumer Dockerfiles that hardcode `--runtime linux-x64` on an arm64 base produce an image that does not start.

S2 assumes the Lambdas are x86_64. Check each function's `architectures` setting.

## 2. Hard blockers

| # | Blocker | Affected | Status |
|---|---|---|---|
| B1 | Private ECR mirrors: `latest` is amd64 only | API tests, OWASP, EF migrations | arm64 images are in separate tags (section 10). Pipeline defaults do not use them yet. |
| B2 | SQL Server has no arm64 image (`actions/pull-request/get-sql-image/code.ps1:34`) | `_internal-run-api-tests.yml`, `_shared-analysis-owasp.yml` | Blocked. These jobs stay on x64. Azure SQL Edge is not a replacement: it is retired. |
| B3 | super-linter `v9.0.0` is amd64 only | Code validation and linting workflows | Blocked. |
| B4 | The published `apiclientgen` image is amd64 only | OpenAPI client generation | Fix ready, not merged (below). |
| B5 | The AWS emulator image on `master` downloads the x86_64 RPM | Tests that use the emulator | Fix ready, not merged. The arm64 image is already in ECR. |
| B6 | Windows jobs | `_internal-srv-build-stage.yml` (`build-database`, msbuild), `is_windows` repos, default `windows-2022` | Stay on Windows x64. |

B4: the existing Dockerfile builds natively on arm64. `github-actions_create-apiclientgen-base-image.yml` now builds amd64 and arm64 on native runners and publishes one multi-arch image on merge. The arm64 job always uses the `sbx` pool, including for merges that publish from `shs`.

`github-actions_update-ci-containers.yml` mirrors with `docker pull`/`tag`/`push`, which keeps one architecture. Use `docker buildx imagetools create` to keep it arm64-capable. Postgres is not in that workflow, so find how it is mirrored.

## 3. Needs changes

| # | Item | Detail |
|---|---|---|
| C1 | **Runner labels** | ARM pools have the default labels (`self-hosted`, `linux`, `arm64`) plus `arm64-<size>`, the instance type and the environment. They must **not** have `small`, `medium` or `large`, or GitHub gives them x64 jobs. Jobs must ask for `arm64` or `arm64-<size>`; `arm64` alone starts the small pool but any free ARM runner can take it. See `arm-runner-label-selection.md`. |
| C2 | Label sources | Hardcoded `runs-on` in workflows, defaults in `read-workflow-settings/code.ps1`, the settings schema, and overrides in consuming repos (not reviewed). |
| C3 | `actions/setup-python` (5 active uses) | There are no builds for Amazon Linux 2023, so the ARM image moved to **Ubuntu 24.04 Minimal**. `setup-python` downloads any version listed for `24.04` arm64 in the [versions manifest](https://raw.githubusercontent.com/actions/python-versions/main/versions-manifest.json) into `/opt/hostedtoolcache` (see below). Minimal images carry fewer tools than the x64 runners, so a job may need to install extra ones. |
| C4 | `linux-x64` runtime identifiers | `_shared-ef-migrations.yml:35`, `actions/lambda/create-zip-files/code.ps1:16`. Publishing cross-compiles, but running the output on an ARM runner (EF bundle) fails. |
| C5 | E2E Playwright base image | `actions/test/e2e-tests/base-image/Dockerfile` downloads amd64 PowerShell, sops and consul-template. arm64 downloads and an arm64 upstream Playwright image exist. |
| C6 | Self-built CI images | Base-image workflows build only for the host architecture. Publish multi-arch before any consumer moves, or an ARM build will replace the amd64 tag. |
| C7 | Docker behaviour | The ARM image now uses **rootless Docker**, like the x64 Ubuntu image, so files written to bind mounts belong to the runner user. As on x64, `--network host` means the rootless network namespace, so such containers cannot reach services listening on the runner's own `localhost`, and `sudo docker` does not reach the daemon the jobs use. |
| C8 | Consumer repos | Native NuGet/npm packages, Dockerfiles, Testcontainers images and downloaded tools may be x64 only (not reviewed). |

ARM runners default to Python 3.15 and .NET SDK 11; the `shs` x64 runners have Python 3.13 and SDK 10. Pin versions before moving jobs.

### Tool cache (`/opt/hostedtoolcache`)

- The prebuilt Python releases are compiled for this path. The ARM image creates the directory, gives it to the runner user (`install-1-packages-noble.yaml`) and sets `AGENT_TOOLSDIRECTORY` to it (`install-2-runner-noble.yaml`). The x64 Ubuntu image does not set the variable, so its cache stays in the runner's default, `_work/_tool`.
- The image leaves it **empty**. The first job on each new runner downloads the version it asks for, so it needs access to GitHub and adds that time to the job. `setup-node` uses the same cache.
- ARM runners are not ephemeral, so the cache lasts until the instance is replaced. Anything installed into a cached interpreter, such as the `pip install --upgrade pip` the Python workflows run, is seen by later jobs, including jobs from other repositories. Use a virtual environment or `pip install -t` for dependencies.
- To avoid the download, add the pinned version (3.12.3) to the image. This has not been tried.

## 4. Capacity

- ARM runners exist only in **sbx**. There is no `shs` pool, and most jobs select `shs` outside `sbx/*` branches.
- There are three sizes (section 7). Builds, tests, mutation testing and service containers will not fit reliably in the small pool (2 GB); use medium or large.
- ARM runners are reused between jobs (not ephemeral), so anything a job leaves behind (files, containers, images) affects later jobs, and label changes only apply to new runners.
- `runs-on` entries in workflows (before section 8): 154 `small`, 9 `medium`, 1 `large`, 23 taken from settings.

## 5. Not a risk now

- Infer#: disabled (`skip_infer: true` in `_shared-analysis-infer.yml`).
- CodeQL: retired; the workflow only prints a notice.
- consul and vault service containers come directly from public ECR (multi-arch upstream).
- `mono:6.12.0.122` (NuGet pack in Docker) has arm64.
- The JavaScript third-party actions are architecture independent.

## 6. Suggested phases

| Phase | Scope | Prerequisite |
|---|---|---|
| 0 | ARM pools, sizes and labels (done in sbx) | `shs` pool |
| 1 | PR metadata, comments, tags, semver, approvals, Slack jobs | Phase 0; trial run |
| 2 | .NET/Node unit tests and package builds without containers | C8 |
| 3 | Tests using redis, mongo, postgres and similar | B1, C3, C7 |
| 4 | Application images and Lambda packages | S1, S2; deployment targets confirmed |
| After merge | AWS emulator tests, client generation | B4, B5 merged and published |
| Stay x64 | SQL Server, super-linter, Windows | B2, B3, B6 |

Phase 1 is "likely safe", not proven: run each workflow once on ARM before switching the default.

## 7. Applied: ARM pools (sbx)

Defined in the sbx `github-runners` unit in `intelliflo-cloud-platform` and deployed.

| Label | Instance types | Max | Seen in the test run |
|---|---|---|---|
| `arm64-small` | `t4g.small` (2 vCPU, 2 GB, burstable) | 30 | `t4g.small` |
| `arm64-medium` | `m7g.large`, `m6g.large` (2 vCPU, 8 GB) | 20 | `m6g.large` |
| `arm64-large` | `m7g.4xlarge`, `m6g.4xlarge` (16 vCPU, 64 GB) | 3 | `m6g.4xlarge` |

An instance type label does not guarantee the type. No workflow jobs were moved to the medium or large pools, apart from the `apiclientgen` arm64 build.

## 8. Applied: first batch of jobs

On branch `sbx/arm64-safe-jobs` of `github-actions`, 102 jobs now use `[self-hosted, linux, arm64-small, sbx|shs]`. They run no containers or builds. `arm64-small` and `arm64-medium` are listed in `.github/linters/actionlint.yml`.

**Do not merge until the `shs` ARM pool exists** with labels `arm64-small` and `shs`. Without it, every converted job that selects `shs` stays queued.

Some jobs remain on x64 (section 11), so a pipeline uses both pools.

### Re-evaluation

These are static checks: the branch has no recorded workflow run in `github-actions`. Section 9 has the tests run from `Microservice.Test`.

- All 102 jobs in the first batch are still safe to run on ARM. Outside core PowerShell and the repo's own code they call `aws`, `git`, `chmod`, `mkdir` and `Invoke-PackageChecks`.
- `Invoke-PackageChecks` (3 jobs) comes from `intelliflo-devexp`, installed at run time. With the `prerelease` check it runs `dotnet restore` and `dotnet list`, not `nuget.exe`.
- Those 3 jobs have no `setup-dotnet`, so they use the newest SDK on the runner: 11 on ARM, latest LTS on x64. A `global.json` in the calling repo overrides this.
- ARM runners get the same IAM policies as x64, and `arm64-small` matches `small` on memory and maximum count.
- `linux-arm64.yaml.tpl` does not set `runner_log_files`, unlike the x64 template. Check that the ARM system log reaches CloudWatch.

Moved afterwards, taking the total to 114 jobs (same checks pass, not run on ARM): `calculate-semver` in the service and init build stages, `promote-resources`, `post-merge-tasks`, `run-ui-tests`, `check-sql-big-tables`, `send-package-comments`, `check-change-type-modified` and `check-file-changes`. `validate-terraform` stays on x64 (section 11, table B). A third batch of 29 followed a test run (section 9), taking the total to 143. `run-ps-unit-tests` followed on `arm64-medium`, making 144.

## 9. Test results

`verify-instances.yml` in `Microservice.Test`, [run 52802199998](https://github.com/Intelliflo/Microservice.Test/actions/runs/52802199998). All 12 jobs passed, with every ARM job on Ubuntu 24.04.5 (AMI `ami-04c9f8442d9575099`).

Passed:

- x64 jobs (`small`) ran on x64 runners, and each ARM pool label got an ARM runner. The `arm64` job without a size was taken by a medium runner, as C1 describes.
- The arm64 redis, memcached, mongo, postgres, wiremock, seq and AWS emulator images start from private ECR.
- A .NET app builds and runs inside an arm64 image, and on the ARM runner itself.
- The S1 and S2 fixes, `linux-x64` publishing (C4) and arm64 downloads (C5).
- `actions/setup-python` installed Python 3.12.3 from the versions manifest (C3).
- Rootless Docker: bind-mounted files belong to the runner user and published ports are reachable (C7).

Not tested: `--network host` and `docker build` with network access on ARM, C2, C8, ARM in `shs`, and `apiclientgen` on a runner.

A missing tool, a failed command, or a `RISK` / `NOT CHECKED` result fails the workflow. `KNOWN` only warns. It marks accepted limitations: S1 default platform and no amd64 emulation, S2 default `pip`, B2, B3, the private `apiclientgen` image, the x86_64 RPM, running `linux-x64` output, images with no arm64 build, and cases the workflow cannot test.

A later run with the `gha_*` jobs, [52813707561](https://github.com/Intelliflo/Microservice.Test/actions/runs/52813707561), ran real `github-actions` steps on ARM with x64 as a control:

| Test | ARM result |
|---|---|
| setup-workflow, dependency checks, lambda zip | Passed. 29 more jobs moved to ARM on the strength of these |
| Unit tests in Docker | **Failed:** `docker login` to ECR. Ubuntu noble ships `amazon-ecr-credential-helper` 0.7.1, which ignores `AWS_ECR_IGNORE_CREDS_STORAGE` |
| `github-actions` Pester tests | **Failed:** the image installed Pester 6, which drops `Assert-MockCalled` |
| Terraform | Failed on ARM and x64: the test read the wrong version file |

Both image faults are fixed in the noble component of `terraform-shared-services`; the image still needs rebuilding. The Pester tests no longer depend on it (below).

[Run 52818650940](https://github.com/Intelliflo/Microservice.Test/actions/runs/52818650940) added tests for jobs already moved to ARM, taken from `@sbx/arm64-safe-jobs`:

| Test | ARM result |
|---|---|
| Read-only actions run for real: `get-ecr-account`, `retrieve-packages-names`, `detect-programming-languages`, `check-package-exists` | Passed, outputs checked |
| Every command called by the 61 actions that ARM jobs use exists on the runner | Passed. This does not run the actions that write (tags, packages, S3, messages) |
| Reusable workflows `_shared-analysis-code-ql` and `_shared-analysis-amazon-ecr`, called whole | Passed. Both only print a retirement notice |
| setup-workflow, dependency checks, lambda zip, Terraform | Passed |
| Unit tests in Docker, `github-actions` Pester tests | **Failed** as above: the runners still use the old image |

The `github-actions` unit test workflow and the test now install Pester 5 for the runner user if the newest installed version is not 5. With that, [run 52826996719](https://github.com/Intelliflo/Microservice.Test/actions/runs/52826996719), still on the old ARM image (`ami-04c9f8442d9575099`), gave:

| Test | `arm64-medium` | `medium` (x64) |
|---|---|---|
| Pester, `GITHUB_REF_NAME` set to `master` | 1042 passed, 0 failed | 1042 passed, 0 failed |
| `zyborg/pester-tests-report`, on an `sbx/*` ref | 1041 passed, 1 failed | 1041 passed, 1 failed |
| Unit tests in Docker | **Failed:** ECR login | Passed |

All other jobs passed. The one report action failure is the `read-workflow-settings` label test (section 11). The action exits 1 on any failed test, even with `tests_fail_step: false`, and took about 10 minutes to finish after that failure on both architectures.

## 10. arm64 images in ECR

In `597747411843`. Each has the tags `latest-arm64` and `<version>-arm64`. The `latest` tags are amd64.

| Repository | arm64 version | amd64 `latest` |
|---|---|---|
| `library/redis` | 8.12.2 | 7.4.2 |
| `library/memcached` | 1.6.47 | 1.6.34 |
| `library/mongo` | 9.0.9 | 7.0.16 |
| `library/postgres` | 18.7 (a `19.0-arm64` tag also exists) | 18.6 |
| `docker-hub/wiremock/wiremock` | 3.13.3 | 3.12.0 |
| `docker-hub/datalust/seq` | 2026.2 | 2024.3 |
| `library/aws-emulator` | 1.0.1511, 566 MB (`start-aws-emulator/image/Dockerfile`) | 1.0.385, 529 MB |

- The arm64 images are the newest releases, so several are a major version ahead of amd64. Test with that in mind, or push the matching versions.
- No arm64 image: SQL Server, super-linter, microservice-identity, and `apiclientgen` until B4 is merged.
- `library/mongo` holds 5 images, its lifecycle limit: the next push expires the oldest one.

## 11. Still missing

As of 30 Dec 2026.

### Before merging, in order

- [ ] Rebuild the ARM image from the fixed `terraform-shared-services` component and replace running ARM runners. Without it, `docker login` to ECR fails on ARM. Job logs must then show an AMI other than `ami-04c9f8442d9575099`.
- [ ] Re-run `verify-instances.yml`: the `gha_unit_tests` job has not passed on ARM yet.
- [ ] Trial run in `sbx`: point an `sbx/*` branch of a test repo at `@sbx/arm64-safe-jobs`. The actions have run or been checked on ARM, but the workflows that write have not been run whole.
- [ ] Set up ARM in `shs`: the ARM pools in its `github-runners` config, plus the upgraded runner module and ARM image if not there yet.
- [ ] Open and merge the PRs (none found for the current branches): `terraform-shared-services`, then `intelliflo-cloud-platform`, then `github-actions` last.

### Worth fixing

- [ ] Set `runner_log_files` in `linux-arm64.yaml.tpl`, so the ARM system log reaches CloudWatch.
- [ ] Decide on the .NET default: ARM uses SDK 11, x64 the latest LTS.
- [ ] A `read-workflow-settings` unit test in `github-actions` expects the `shs` label, so it fails on any `sbx/*` branch.

### Not tested on ARM

- [ ] `--network host`, and `docker build` with network access.
- [ ] The `apiclientgen` image on a runner.
- [ ] C2 (label sources) and C8 (consumer repos).

### Left to migrate in `github-actions`

144 jobs ask for ARM and 47 do not. 17 more only call a reusable workflow, so they have no label of their own.

#### A. Still to prove (6)

| Jobs | Workflows | Why it has not moved |
|---|---|---|
| `read-workflow-settings` | `_shared-analysis-owasp` | Also logs in to ECR, which is broken until the ARM image is rebuilt |
| `pr_commented` | `_shared-srv-pipeline-bot` | Also deploys and cherry-picks; not tested |
| `analyze-coverage-changes` (2) | `analyze-test-coverage-changes`, `gather-test-coverage-for-all-services` (`shs` only, heavy processing) | No test |
| `turbinia-validation` | `feature-flags_on-review` | The validator builds on ARM, but no feature file has been validated |
| `validate-settings` | `_internal-srv-build-stage` | No test |

#### B. Check something first (5)

| Jobs | Workflows | Check |
|---|---|---|
| `validate-terraform` (2) | `_internal-validate-code`, `_internal-validate-code-partial-test` | `gha_terraform` passes on ARM. Other repositories may use providers with no `linux_arm64` build |
| `create-and-publish-packages` | `_shared-data-on-merge` | NuGet packing in Docker. It publishes, so there is no safe test |
| `infer` (`large`) | `_shared-analysis-infer` | Infer# is disabled today; check it before enabling on ARM |
| `publish-docker-image` | `github-actions_create-apiclientgen-base-image` | `gha_pester` only dry-runs the manifest command, not the publish (B4) |

#### C. Jobs that take their label from settings: tests and packages (11)

| Jobs | Workflows |
|---|---|
| `run-unit-tests` (3), `run-unit-tests-partial` | `_internal-package-validate-code`, `_internal-run-unit-tests`, `_internal-validate-code`, `_internal-validate-code-partial-test` |
| `run-benchmark` | `_internal-package-validate-code` |
| `run-mutation-tests` (2), `merge-mutation-results` (2) | `_internal-run-mutation-tests`, `_shared-mutation-tests` |
| `create-and-publish-package` (2) | `_internal-package-build-stage`, `_internal-pkg-on-merge` |

The default is `medium` on x64 (`actions/github/read-workflow-settings/code.ps1`, `github_runner_labels`), and each repository can override it in `workflow-settings.json`. Jobs in group D use the same setting, so **do not just change the default**. Add a separate ARM label setting for these jobs, or hardcode `arm64-medium` on them, after checking consumer repositories for x64-only packages and images (C8).

#### D. Stay on x64 for now (25)

| Jobs | Workflows | Blocker |
|---|---|---|
| `validate-consul-template` (2) | `_internal-validate-code`, `_internal-validate-code-partial-test` | `intelliflo-devexp` `ConsulTemplate.ps1` downloads the `linux_amd64` `consul-template` |
| `validate-migrations` | `_shared-ef-migrations` | Runs the amd64 application image's EF bundle on the runner, and there is no emulation |
| `create-zip-and-copy-to-s3`, `create-zip-and-upload` | `shared-lambda-build-stage-python`, `aws-webhooks-events_build-stage` | `pip` would package aarch64 wheels (S2) until the action passes `--platform` |
| `super-linter` (6) | `_internal-package-validate-code`, `_internal-validate-code`, `_internal-validate-code-partial-test`, `github-actions_validate-styling`, `data-fix-scripts_validate-code`, `shared-lambda-validate-code` | amd64-only image (B3) |
| `run-api-tests` (2) | `_internal-run-api-tests`, `_shared-analysis-owasp` | SQL Server (B2) |
| `build-docker-image`, `build-application`, `build-database`, `run-integration-tests`, `retag-image` | `_internal-init-build-stage`, `_internal-srv-build-stage`, `_shared-init-on-merge` | Images are deployed to amd64 (S1) |
| `generate-openapi-client`, `prepare-generate-openapi-client` | `_internal-srv-build-stage` | amd64-only `apiclientgen` (B4) and msbuild (B6) |
| `copy-to-s3` | `shared-data-on-review` | Runs Docker; not checked for amd64 output |
| `build-docker-image` (4) | `github-actions_create-apiclientgen-base-image` (already builds both architectures), `github-actions_create-playwright-base-image`, `github-actions_update-ci-containers`, `infrastructure_update-pipeline-images` | Image builds and copies keep one architecture (C5, C6) |

Jobs with `is_windows` set stay on Windows x64 whichever group they are in (B6).
