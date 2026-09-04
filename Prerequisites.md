# Prerequisites

## Host software

| Component | Role |
| --- | --- |
| VMware Workstation Pro or Fusion | Hypervisor. Calendar versioning from **25H2**; Workstation/Fusion have been free for commercial/educational/personal use since 2024 (see README research notes). |
| HashiCorp Vagrant | Orchestrates boxes, networks, and provisioners. README research baseline listed **2.4.9**. |
| Vagrant VMware Utility | Host daemon the provider talks to. README research baseline listed **1.0.24**. Windows service name: `vagrant-vmware-utility`. |
| `vagrant-vmware-desktop` plugin | Required. The `Vagrantfile` **aborts** if `Vagrant.has_plugin?("vagrant-vmware-desktop")` is false. |

Provider name in this project is **`vmware_desktop`**. `vmware_workstation` is only an older compatibility alias and is not used.

## Preflight

`scripts/tools/preflight.sh` and `preflight.ps1` are equivalent in intent, not interchangeable on the wrong OS.

They treat as **errors** (exit 1):

- `vagrant` missing
- `vagrant-vmware-desktop` missing from `vagrant plugin list` (line must start with `vagrant-vmware-desktop `)

They **warn** only:

- Vagrant VMware Utility not active
- `vmrun` / `vmware` not on `PATH`
- `VMWARE_LINKED_CLONE=true` (snapshot support may be missing)

**Linux/macOS:** utility check uses `systemctl is-active vagrant-vmware-utility`. On Windows, `preflight.sh` **skips** that check because `systemctl` is absent. Use `preflight.ps1`, which uses `Get-Service vagrant-vmware-utility`.

## Bash tools on Windows

Do **not** run `scripts/tools/*.sh` under Git Bash on Windows for remote commands.

Host wrappers call:

```text
vagrant ssh <target> -c "bash /vagrant/scripts/remote/..."
```

MSYS2 rewrites `/`-prefixed arguments passed to a native `.exe`, so the remote command can collapse to `bash`. `MSYS_NO_PATHCONV=1` and `MSYS2_ARG_CONV_EXCL=*` do not prevent it. Use `.ps1` on Windows.

## Line endings

`.gitattributes` forces:

- `*.sh` and `Vagrantfile` → **LF** (guest scripts run from `/vagrant`; CRLF breaks `set -eu` and leaves `\r` on variables)
- `*.ps1` → **CRLF** (Windows editors)

## Research baseline (from README, checked 2026-04-28)

- Vagrant VMware provider docs: [installation](https://developer.hashicorp.com/vagrant/docs/providers/vmware/installation), [utility](https://developer.hashicorp.com/vagrant/docs/providers/vmware/vagrant-vmware-utility), [usage](https://developer.hashicorp.com/vagrant/docs/providers/vmware/usage)
- Docker Engine on Ubuntu: [install](https://docs.docker.com/engine/install/ubuntu/)
- Swarm: [tutorial](https://docs.docker.com/engine/swarm/swarm-tutorial/), [join nodes](https://docs.docker.com/engine/swarm/join-nodes/), [admin guide](https://docs.docker.com/engine/swarm/admin_guide/)
