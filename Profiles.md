# Profiles

`DOCKER_PROFILE` is `swarm` or `single` (lowercased). Anything else aborts in the `Vagrantfile` and in host tool validators.

## Swarm (`swarm`)

| Constraint | Rule |
| --- | --- |
| `NODE_COUNT` | Default **3**. Must be **≥ 3**. |
| `MANAGER_COUNT` | Default **1**. Must be in `1..NODE_COUNT`. |
| `BASE_IP_START` | Default **10**. |
| Names | `swarm-01`, `swarm-02`, … |
| Swarm init | Only **index 1** (`swarm-01`) |
| Swarm join | All other indices |

Default topology (1 manager, 2 workers) is the simplest learning layout: one node owns Raft/management; workers show scheduling and membership.

For three managers (HA practice): `MANAGER_COUNT=3`. Nodes `swarm-01` inits; `swarm-02` and `swarm-03` join as **managers** (`NODE_ROLE=manager` because `index <= MANAGER_COUNT`). See [[Swarm HA]].

## Single (`single`)

| Constraint | Rule |
| --- | --- |
| `NODE_COUNT` | Default **1**. Must be **exactly 1**. |
| `MANAGER_COUNT` | Parsed but unused for provisioners (no Swarm scripts). |
| `BASE_IP_START` | Default **20**. |
| Name | `docker-01` |

`install-docker.sh` still runs. Swarm provisioners are skipped. Smoke test requires Swarm **inactive**.

## Why names differ

Vagrant machine definitions depend on `DOCKER_PROFILE` at `Vagrantfile` load time. Swarm and single labs can coexist as different VM names, but **one process** only defines one set. Tools that call `vagrant status swarm-01` temporarily set `DOCKER_PROFILE=swarm` so the Vagrantfile defines `swarm-*` machines; the same for `docker-01` / `single`.

`smoke-test` uses `lab_default_target_name` / `Get-LabDefaultTargetName` (**not** `TARGET_NAME`) so it can probe **both** profiles. `TARGET_NAME` would be wrong for one of the two probes. See [[Host Tools]].
