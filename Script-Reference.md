# Script Reference

Paths relative to the project root.

## Root

| File | Role |
| --- | --- |
| `Vagrantfile` | Profiles, env knobs, VM definitions, provisioners |
| `README.md` | Operator-facing overview (overlaps this wiki) |
| `.gitignore` | `.swarm/`, `.vagrant/`, keys, VMware artifacts, `.env` |
| `.gitattributes` | LF for guest scripts; CRLF for `.ps1` |

## Guest provisioners (`scripts/`)

| File | When |
| --- | --- |
| `install-docker.sh` | Every node |
| `init-swarm.sh` | Swarm, first node only |
| `join-swarm.sh` | Swarm, remaining nodes |

## Guest on-demand (`scripts/remote/`)

| File | Caller |
| --- | --- |
| `cluster-status.sh` | `cluster-status` tools |
| `docker-versions.sh` | `docker-versions` tools |
| `smoke-single.sh` | `smoke-test` when profile is single |
| `smoke-swarm.sh` | `smoke-test` when profile is swarm |

All remote scripts use `set -eu` (not `pipefail`). Provisioners and host bash tools use `set -euo pipefail`.

## Host (`scripts/tools/`)

| File | Role |
| --- | --- |
| `preflight.sh` / `preflight.ps1` | Host checks |
| `cluster-status.sh` / `.ps1` | SSH status script |
| `docker-versions.sh` / `.ps1` | SSH madison listing |
| `smoke-test.sh` / `.ps1` | Detect profile + SSH smoke script |
| `lib/common.sh` / `lib/common.ps1` | Shared helpers (not entry points) |

## Naming leftovers

Host helpers still use `lab_` / `Lab` prefixes (`lab_run_remote`, `Assert-LabProfile`, `$LabRepoRoot`) even though the env var is `DOCKER_PROFILE`. That is source as of this wiki, not a second profile name.
