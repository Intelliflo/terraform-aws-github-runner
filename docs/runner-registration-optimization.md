# ARM64 runner cloud-init and registration optimization

## Scope

This investigation covers the cold-start time of the `linux-arm64-small` GitHub Actions runner pool from EC2 launch through GitHub runner registration.

Evidence: [Microservice.Test run 52496505643](https://github.com/Intelliflo/Microservice.Test/actions/runs/52496505643).

The measurements below were taken on the Amazon Linux 2023 ARM image. The ARM image has since moved to Ubuntu 24.04, which has not been timed.

## Measured timeline

Run created: `2026-12-29 10:00:37 UTC`

| Timestamp (UTC) | Event | Delta |
|---|---|---:|
| 12:03:34 | ARM job entered the queued state | - |
| 12:04:08.984 | ARM scale-up Lambda received the scale request | 34 s after queued |
| 12:04:12.395 | EC2 instance `i-029b2210abd7197c0` was created | 3.4 s after scale request |
| 12:04:57 | Cloud-init entered the final stage | 44.6 s after EC2 launch |
| 12:05:02 | Cloud-init modules-final stage was still running | 49.6 s after EC2 launch |
| 12:05:09 | Instance became reachable through SSM | 56.6 s after EC2 launch |
| 12:05:44 | User data was still installing/upgrading packages and had not started a runner listener | 91.6 s after EC2 launch |
| 12:06:35 | GitHub runner setup began | 143 s after EC2 launch |
| 12:07:05 | ARM job completed successfully | 31 s after runner setup |

The scale-up request reached EC2 in 3.4 seconds. The largest measured delay was EC2 launch to GitHub runner setup: approximately 143 seconds.

The runner used:

- AMI: `ami-060b72903208c8993`
- OS: Amazon Linux 2023.12.20261219
- Architecture: `aarch64`
- Instance: `t4g.small`
- Runner: `2.339.1`

## What happened during user data

The observed `/var/log/cloud-init-output.log` showed the stock Linux runner bootstrap sequence:

1. `dnf upgrade-minimal`
2. Docker install/start
3. Amazon CloudWatch Agent, `jq`, and Git install
4. Curl package replacement
5. GitHub Actions runner directory creation
6. Runner binary download from the configured S3 distribution bucket
7. Runner extraction and dependency setup
8. AWS metadata and SSM configuration lookup
9. Runner configuration and listener startup

The custom ARM AMI already contained several of these packages at launch. User data logged that Docker, the CloudWatch Agent, `jq`, Git, and curl were already installed. Despite that, user data still ran package-manager metadata checks and package installation calls.

The user data also replaced `curl-minimal` with `curl`, which is unnecessary when the minimal package already provides curl. The custom AMI had `/opt/actions-runner` on disk, but user data still downloaded and unpacked the runner distribution from S3.

## Findings

### 1. Repeated DNF work is avoidable

`dnf upgrade-minimal` and repeated `dnf install` calls run on every cold start. The ARM run showed package-manager work continuing for most of the first minute. This is redundant for a fully rebuilt Image Builder AMI.

Risk of removing it:

- Security and package drift can occur if AMI use is prolonged.
- Package changes should be made during AMI build, not at instance launch.
- Keep a bounded package verification or health check if AMI provenance must be enforced.

### 2. The runner binary is downloaded instead of used from the AMI

The default Linux `install-runner.sh` downloads the runner archive from S3 even though the ARM Image Builder component and runner directory were designed to install it.

The launch-time download does not explain the whole delay, but it is a direct and avoidable cold-start step.

### 3. Cloud-init and runner registration are sequential

Package installation, Docker startup, runner download, S3 access, AWS metadata lookup, SSM parameter lookup, runner configuration, and listener startup all occur in one user-data process.

Package work blocks the runner listener. Removing sequential no-op work should reduce the cloud-init-to-listener gap.

### 4. JIT versus persistent runner mode is significant

`start-runner.sh` supports persistent and ephemeral/JIT startup. Persistent runners run `config.sh` and install a service. JIT runners can skip persistent service configuration and start with JIT configuration.

The exact runner mode must be confirmed in the sbx configuration before making a mode change. JIT/ephemeral is faster and isolated but terminates runners differently than the current pool.

### 5. Warm capacity removes the cold-start problem

Keeping one ARM runner idle during the expected build window prevents EC2 launch and cloud-init from affecting normal jobs. It does not improve cloud-init itself, but it is the most reliable speed improvement.

## Implementation status

Changed in `terraform-shared-services` (release `1.1.84`) and the `sbx` unit in `intelliflo-cloud-platform`. Not yet applied or measured.

| Recommendation | Status |
|---|---|
| Ready-to-register AMI boot | Done. `linux-arm64.yaml.tpl` uses `templates/user-data-ubuntu-arm64.sh`: no package upgrades or installs, no runner download. |
| Binaries syncer | Disabled for ARM64, which removes the `linux_arm64` syncer Lambda and S3 bucket. |
| Warm capacity | Wired up but off in `sbx` (`idle_count = 0`). Raising it keeps that many runners warm on weekdays 08:00-23:55 Europe/London. |
| Startup timestamps | Partial. User data logs UTC time and uptime at start, before registration, and at the end. |
| JIT/ephemeral runners | Not changed. The pool stays persistent. |
| Instance size | Not changed. Needs measurements first. |

The baked runner is now the one that runs, so rebuild the AMI regularly and then apply the runners unit: the module writes the AMI ID to SSM at apply time. An outdated runner updates itself before taking jobs, and OS patches no longer arrive at boot.

A `terragrunt plan` for `sbx` also shows changes to the x64, Windows and webhook resources. These appear without this change too.

## Upstream guidance check

Checked against upstream `main` (`6a2e3462`). `v8.1.2` is the latest release, and the commits after it add no startup features.

### Where we match

- **Pre-built AMI and no binaries syncer:** what [Prebuilt Images](https://github-aws-runners.github.io/terraform-aws-github-runner/configuration/#prebuilt-images) recommends for faster startup. Upstream also sets `enable_userdata = false` and bakes `start-runner.sh` into the AMI. We render it through user data instead, so it stays in step with the module version without an AMI rebuild.
- **Pool plus idle runners:** supported. Upstream introduced the pool mainly for ephemeral runners.
- **Quotas:** the `sbx` On-Demand Standard quota is 1848 vCPUs, well above the configured maximums. The batch size and SSM throughput advice targets 50 or more concurrent jobs.

### Gaps, in suggested order

| Upstream guidance | Our setup | Suggested change |
|---|---|---|
| [Keep GitHub App secrets in SSM](https://github-aws-runners.github.io/terraform-aws-github-runner/configuration/#note-regarding-github-app-secrets-provisioning-in-ssm) (`key_base64_ssm` and similar) | Private key and client secret are committed in the Terragrunt files | Rotate them, create SSM parameters outside Terraform, and pass the `*_ssm` attributes. Needs a module change |
| [Idle confirmation window](https://github-aws-runners.github.io/terraform-aws-github-runner/configuration/): GitHub's busy flag can be stale, so scale-down can kill a running job | Not set, and scale-down runs every minute | Set `scale_down_idle_confirmation_seconds: 120` in the runner templates |
| [AMI by SSM parameter](https://github-aws-runners.github.io/terraform-aws-github-runner/configuration/#ami-configuration) (`ami.id_ssm_parameter_arn`) | Name filter, so a new AMI needs an apply | Have Image Builder publish the AMI ID to SSM |
| [AMI housekeeper](https://github-aws-runners.github.io/terraform-aws-github-runner/modules/public/ami-housekeeper/) | Old AMIs are kept | Enable it, starting with `dryRun = true` |
| [Ephemeral runners](https://github-aws-runners.github.io/terraform-aws-github-runner/security/), strongly suggested | Persistent | Trial on the ARM pool, with `enable_job_queued_check: true`. Each job gets a clean machine but loses build cache |

## Recommended actions

### Priority 1: Build runners as ready-to-register AMIs

1. Preinstall all required packages in the AL2023 ARM Image Builder.
2. Preinstall the correct runner binary under `/opt/actions-runner`.
3. Preinstall Docker and start/configure it by systemd.
4. Preinstall Amazon CloudWatch Agent and SSM Agent.
5. Avoid DNF package installation and `dnf upgrade-minimal` in launch user data.
6. Replace the runner binary download with a prebuilt-AMI version check.

The strongest implementation is a custom Linux user-data template that:

- reads instance metadata and SSM parameters;
- retrieves the runner token/configuration;
- configures or starts the runner;
- does not run package installation or download the runner archive.

This should reuse the existing `start-runner.sh` logic and replace only the package-install portion.

### Priority 2: Add idle ARM capacity

Configure the sbx ARM pool with one idle runner during normal build hours.

`idle_config` alone is not enough: it only stops scale-down from removing idle runners. `pool_config` (with `pool_runner_owner`) is what creates them.

```yaml
pool_runner_owner: Intelliflo
pool_config:
  - size: 1
    schedule_expression: cron(0/5 8-23 ? * MON-FRI *)
    schedule_expression_timezone: Europe/London
idle_config:
  - cron: "* * 8-23 * * 1-5"
    timeZone: "Europe/London"
    idleCount: 1
```

Keep the existing `maximum_count` and scale-down schedule.

### Priority 3: Evaluate JIT/ephemeral runners

For this pool, determine whether the runner is persistent or ephemeral and whether JIT configuration is enabled.

Ephemeral/JIT runners should:

- skip `config.sh`;
- start directly with JIT configuration;
- terminate after the job;
- reduce stale runner and service-state risk.

Validate this against existing runner accounting and scale-down behavior before enabling it for production.

### Priority 4: Instrument startup timestamps

Record these points to `/var/log/user-data.log`:

- EC2 launch start;
- cloud-init start;
- package phase start/end;
- runner archive start/end;
- SSM parameter start/end;
- runner config start/end;
- listener process start;
- GitHub runner setup start.

Suggested commands:

```bash
date -u +'%Y-%m-%dT%H:%M:%SZ'
cloud-init status --long
systemctl is-active amazon-ssm-agent
ps aux | grep '[R]unner.Listener'
tail -n 100 /var/log/cloud-init-output.log
tail -n 100 /var/log/user-data.log
```

This removes guesswork from the remaining 143-second gap.

### Priority 5: Benchmark instance size

`t4g.small` worked, but no CPU or burst-credit evidence was collected during user data.

Measure one cold run on:

- `t4g.small`;
- `t4g.medium`;
- `c7g.medium` or `c7g.large`.

Change instance size only if cloud-init CPU utilization is visible as the bottleneck. Avoid increasing cost without a measured benefit.

## Setup-dotnet wait

The workflow setup step took approximately 14 seconds:

- Runtime 10.0.16 download and install: approximately 1-2 seconds.
- SDK 8.0.428 download and install: approximately 10-11 seconds.

This is separate from runner registration. Preinstalling the SDK in the AMI may reduce the step, but `actions/setup-dotnet` may still run version resolution and validation.

Before treating setup-dotnet as a cold-start problem, test an AMI with SDK 8.0 and a second run using the current setup action.

## Expected improvement

| Change | Likely cold-start impact |
|---|---:|
| Ready-to-register custom AMI | 40-90 seconds |
| Remove no-op DNF work | 5-20 seconds |
| Skip runner archive download | 5-15 seconds |
| JIT/ephemeral startup | 5-15 seconds |
| One warm ARM runner | Near-zero queue/provisioning delay |

Results are estimates until instrumented cold-run comparisons are recorded.

## Validation criteria

Accept the optimization only if a sample of five cold runs satisfies:

1. EC2 launch to GitHub runner setup: under 90 seconds at p50.
2. EC2 launch to GitHub runner setup: under 120 seconds at p95.
3. Package-manager work is absent or completes in under 5 seconds.
4. Runner archive download is absent for prebuilt AMIs.
5. `setup-dotnet` and application build times are reported separately.
6. Architecture, instance type, package availability, and `Arm64` process output remain successful.
