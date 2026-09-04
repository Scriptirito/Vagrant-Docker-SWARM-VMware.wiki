# Getting Started

Work from the project root (the directory that contains `Vagrantfile`).

## Install host pieces

See [[Prerequisites]]. Minimum:

1. VMware Workstation or Fusion
2. Vagrant
3. HashiCorp Vagrant VMware Utility (Windows service `vagrant-vmware-utility`)
4. Plugin: `vagrant plugin install vagrant-vmware-desktop`

On Windows, if local scripts are blocked:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
```

Then:

```powershell
.\scripts\tools\preflight.ps1
```

On macOS/Linux:

```bash
./scripts/tools/preflight.sh
```

## Bring up the default Swarm lab

```bash
vagrant up --provider=vmware_desktop
```

That is the same as `DOCKER_PROFILE=swarm`. The `Vagrantfile` defaults `DOCKER_PROFILE` to `swarm` when the variable is unset.

Default nodes:

| Node | IP | Role (default `MANAGER_COUNT=1`) |
| --- | --- | --- |
| `swarm-01` | `192.168.56.10` | manager (inits Swarm) |
| `swarm-02` | `192.168.56.11` | worker |
| `swarm-03` | `192.168.56.12` | worker |

`config.vm.boot_timeout` is **900** seconds.

## Bring up the single Docker CE host

```bash
DOCKER_PROFILE=single vagrant up --provider=vmware_desktop
```

PowerShell:

```powershell
$env:DOCKER_PROFILE = 'single'
vagrant up --provider=vmware_desktop
```

Default node: `docker-01` at `192.168.56.20`. Swarm is not initialized.

## SSH

Swarm manager:

```bash
vagrant ssh swarm-01
docker node ls
```

Single host (profile must match the machines Vagrant knows about):

```bash
DOCKER_PROFILE=single vagrant ssh docker-01
docker version
```

The `vagrant` user is added to group `docker` by `scripts/install-docker.sh` when that account exists.

## Status and smoke test

```bash
./scripts/tools/cluster-status.sh
./scripts/tools/smoke-test.sh
```

PowerShell:

```powershell
.\scripts\tools\cluster-status.ps1
.\scripts\tools\smoke-test.ps1
```

`cluster-status` and `docker-versions` default `DOCKER_PROFILE` to **swarm**. `smoke-test` infers the running profile if unset; if both profiles are running it requires `DOCKER_PROFILE` explicitly. Details: [[Host Tools]], [[Smoke Tests]].

## Reprovision without destroying disks

```bash
vagrant provision
```

Provisioners are idempotent enough to re-run: Docker install, Swarm init (refresh tokens if already active), join (no-op if already in a swarm).

## Destroy

All machines defined for the **current** profile:

```bash
vagrant destroy -f
```

Single profile only:

```bash
DOCKER_PROFILE=single vagrant destroy -f
```

Use the **same** `DOCKER_PROFILE` for `up`, `ssh`, `halt`, and `destroy`. The `Vagrantfile` defines different machine names per profile (`swarm-NN` vs `docker-NN`).

Clear a PowerShell override:

```powershell
Remove-Item Env:DOCKER_PROFILE
```
