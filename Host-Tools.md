# Host Tools

Location: `scripts/tools/`. Pair `.sh` (macOS/Linux) with `.ps1` (Windows). Libraries: `lib/common.sh`, `lib/common.ps1`.

## Shared helpers

| Bash | PowerShell | Role |
| --- | --- | --- |
| `LAB_REPO_ROOT` | `$LabRepoRoot` | Project root |
| `lab_validate_profile` | `Assert-LabProfile` | `swarm` / `single` |
| `lab_default_target_name` | `Get-LabDefaultTargetName` | `MANAGER_NAME` or `swarm-01`; `SINGLE_NAME` or `docker-01` |
| `lab_target_name` | `Get-LabTargetName` | `TARGET_NAME` or default |
| `lab_require_positive_int` | `Assert-LabPositiveInt` | |
| `lab_run_remote` | `Invoke-LabRemoteScript` | `vagrant ssh TARGET -c "… bash /vagrant/scripts/remote/SCRIPT"` |

Remote env: extra `VAR=value` tokens are **prefixed** on the SSH command so they apply to the guest bash invocation.

## `preflight`

See [[Prerequisites]]. Does not need a running VM.

## `cluster-status`

Defaults `DOCKER_PROFILE` to `swarm`, exports it, validates, then runs `scripts/remote/cluster-status.sh` on `lab_target_name`.

The **guest** script does not trust the profile: it prints `docker info` Server/Swarm state; if Swarm is `active`, `docker node ls` and `docker service ls`; else `docker container ls`. Uses `sudo docker`.

Inspect a worker:

```bash
TARGET_NAME=swarm-02 ./scripts/tools/cluster-status.sh
```

## `docker-versions`

Same targeting as cluster-status. Guest lists madison versions for the five Docker apt packages.

## `smoke-test`

See [[Smoke Tests]].

Uses **default** target names only (`lab_default_target_name`), never `TARGET_NAME`.

To decide if a machine is running, it calls `vagrant status MACHINE --machine-readable` with `DOCKER_PROFILE` set to that profile (PowerShell saves/restores the previous env value). It looks for a machine-readable field `state,running`.
