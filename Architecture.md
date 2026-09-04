# Architecture

## Components

```text
Host
  Vagrant + vagrant-vmware-desktop + VMware Utility
  scripts/tools/*.sh | *.ps1     (optional; cwd = repo root)
       |
       |  vagrant ssh -c "bash /vagrant/scripts/remote/<script>"
       v
Guest Ubuntu (synced folder /vagrant = project root)
  scripts/install-docker.sh      Vagrant provisioner
  scripts/init-swarm.sh          Vagrant provisioner (swarm, index 1)
  scripts/join-swarm.sh          Vagrant provisioner (swarm, index > 1)
  scripts/remote/*.sh            on-demand, same guest tree
  /vagrant/.swarm/               join tokens (host .swarm/)
```

## Script layers

| Path | Runs where | Invoked by |
| --- | --- | --- |
| `scripts/install-docker.sh` | Guest, privileged | Vagrant `install-docker` |
| `scripts/init-swarm.sh` | Guest, privileged | Vagrant `init-swarm` |
| `scripts/join-swarm.sh` | Guest, privileged | Vagrant `join-swarm` |
| `scripts/remote/` | Guest, via `vagrant ssh` | Host tools |
| `scripts/tools/` | Host | You |
| `scripts/tools/lib/common.sh` | Host (sourced) | Bash tools |
| `scripts/tools/lib/common.ps1` | Host (dot-sourced) | PowerShell tools |

Libraries compute repo root from their own path (`scripts/tools/lib` → three levels up), then tools `cd` there so `vagrant` sees `Vagrantfile`.

## Vagrantfile machine loop

For `index` from 1 to `NODE_COUNT`:

1. Name: `{node_prefix}-{index}` zero-padded to two digits. Prefix is `docker` if `DOCKER_PROFILE=single`, else `swarm`.
2. IP: `{BASE_IP_PREFIX}.{BASE_IP_START + index - 1}`
3. Role: `manager` if `index <= MANAGER_COUNT`, else `worker` (used only for Swarm join).
4. Private network + VMware provider settings.
5. Always: `install-docker` with Docker-related env.
6. If swarm and `index == 1`: `init-swarm` (not “first manager by role” — it is **always node 1**).
7. If swarm and `index != 1`: `join-swarm` with `NODE_ROLE`, `MANAGER_IP` (first node’s IP), `NODE_IP`, wait seconds.

**Implication:** extra managers (`MANAGER_COUNT=3`) still **join** via tokens; they do not run `docker swarm init`. Only `swarm-01` inits.

## VMware provider settings

| Setting | Source | Default |
| --- | --- | --- |
| `vmware.gui` | `VMWARE_GUI` | false |
| `vmware.linked_clone` | `VMWARE_LINKED_CLONE` | false |
| `vmx displayName` | node name | |
| `ethernet0.pcislotnumber` | hardcoded | `160` |
| `ethernet1.pcislotnumber` | hardcoded | `224` |
| `memsize` | `VM_MEMORY` | 2048 |
| `numvcpus` | `VM_CPUS` | 2 |

PCI slot numbers avoid VMware slot collisions on the two NICs (NAT/default + private network).

Linked clones need `vmrun` snapshot support. Some Workstation installs are driven as **player**, where snapshot commands fail; keep linked clones off unless you know snapshots work.

## Box

- Default `BOX_NAME`: `bento/ubuntu-26.04`
- `BOX_VERSION` optional; empty/unset means Vagrant picks the newest box version
- `config.vm.box_version` is set only when `BOX_VERSION` is non-empty

## Env parsing helpers

`env_int` / `env_bool` abort with a clear message. Booleans accept `1/true/yes/y/on` and `0/false/no/n/off` (case-insensitive).
