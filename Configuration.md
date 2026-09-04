# Configuration

All Vagrant knobs are **environment variables** read when the `Vagrantfile` loads. Host tools add extra variables (second table).

## Vagrantfile

| Variable | Default | Notes |
| --- | --- | --- |
| `DOCKER_PROFILE` | `swarm` | `swarm` or `single`. |
| `NODE_COUNT` | `3` swarm / `1` single | Swarm ≥ 3; single must be 1. |
| `MANAGER_COUNT` | `1` | First N swarm nodes join as managers. Ignored by single provisioners. |
| `BASE_IP_PREFIX` | `192.168.56` | First three octets. |
| `BASE_IP_START` | `10` swarm / `20` single | Last octet of node 1. |
| `BOX_NAME` | `bento/ubuntu-26.04` | Must support VMware provider. |
| `BOX_VERSION` | unset | Optional pin. |
| `DOCKER_VERSION` | `latest` | See [[Docker Versions]]. |
| `DOCKER_CHANNEL` | `stable` | Apt suite component (`stable` unless testing prereleases). |
| `CONTAINERD_VERSION` | unset in Vagrant; guest defaults `latest` | Required **set** when `DOCKER_VERSION` is not `latest`. |
| `DOCKER_BUILDX_VERSION` | same | Same pin rule. |
| `DOCKER_COMPOSE_VERSION` | same | Same pin rule. |
| `DOCKER_APT_HOLD` | `false` | `true` → `apt-mark hold` on Docker packages. |
| `VM_CPUS` | `2` | |
| `VM_MEMORY` | `2048` | MB. |
| `VMWARE_GUI` | `false` | |
| `VMWARE_LINKED_CLONE` | `false` | Needs snapshot-capable `vmrun`. |
| `SWARM_DEFAULT_ADDR_POOL` | `10.20.0.0/16` | Overlay pool. |
| `SWARM_DEFAULT_ADDR_POOL_MASK_LENGTH` | `24` | Overlay subnet size. |
| `SWARM_DATA_PATH_PORT` | `4789` | VXLAN port. |
| `SWARM_JOIN_WAIT_SECONDS` | `180` | Joiners poll for token files. |

Boolean parsing: `1`, `true`, `yes`, `y`, `on` vs `0`, `false`, `no`, `n`, `off`.

Pin example:

```bash
BOX_VERSION=202502.21.0 \
DOCKER_VERSION=5:29.4.1-1~ubuntu.24.04~noble \
CONTAINERD_VERSION=latest \
DOCKER_BUILDX_VERSION=latest \
DOCKER_COMPOSE_VERSION=latest \
DOCKER_PROFILE=single \
vagrant up --provider=vmware_desktop
```

## Host tools only

| Variable | Default | Used by |
| --- | --- | --- |
| `MANAGER_NAME` | `swarm-01` | Default swarm target |
| `SINGLE_NAME` | `docker-01` | Default single target |
| `TARGET_NAME` | (none) | Overrides target for `cluster-status` and `docker-versions` only |
| `EXPECTED_SWARM_NODES` | `NODE_COUNT` or `3` | Swarm smoke test |
| `SINGLE_SMOKE_IMAGE` | `hello-world:latest` | Single smoke test |
| `SWARM_SMOKE_IMAGE` | `nginx:alpine` | Swarm smoke service |
| `SMOKE_SERVICE_NAME` | `swarm-smoke` | Temporary service |
| `SMOKE_TIMEOUT_SECONDS` | `180` | Wait for replica Running |
| `VMWARE_LINKED_CLONE` | | Preflight warning if `true` |

`TARGET_NAME` is **not** used by `smoke-test` (must probe both profiles with per-profile defaults).
