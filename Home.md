# Vagrant Docker Swarm on VMware

This wiki documents the **vagrant-docker-swarm-vmware** lab: Ubuntu guests brought up with Vagrant and the **VMware Desktop** provider (`vmware_desktop`), with Docker CE installed from Docker’s official apt repository.

Two **profiles** share one `Vagrantfile` and the same Docker versioning rules:

| Profile | `DOCKER_PROFILE` | Default machines | Purpose |
| --- | --- | --- | --- |
| Swarm (default) | `swarm` | `swarm-01` … `swarm-03` | Three-node Docker Swarm cluster |
| Single | `single` | `docker-01` | One Docker CE host, Swarm inactive |

Nothing under `scripts/tools/` is required to build the lab. Those scripts are host-side helpers for preflight, status, package listing, and smoke tests.

## Quick start

```bash
vagrant plugin install vagrant-vmware-desktop
./scripts/tools/preflight.sh
vagrant up --provider=vmware_desktop
```

Windows (PowerShell):

```powershell
vagrant plugin install vagrant-vmware-desktop
.\scripts\tools\preflight.ps1
vagrant up --provider=vmware_desktop
```

Always pass `--provider=vmware_desktop`. Set `DOCKER_PROFILE=single` (or `$env:DOCKER_PROFILE = 'single'`) for the single-host lab.

## Wiki map

- [[Getting Started]] — first `vagrant up`, SSH, destroy, profile switching
- [[Prerequisites]] — host software, plugin, utility, Windows vs Unix tools
- [[Architecture]] — layout, provisioners vs remote scripts, VMware knobs
- [[Profiles]] — machine names, IPs, roles, `NODE_COUNT` / `MANAGER_COUNT`
- [[Networking]] — private network, Swarm ports, overlay pool
- [[Configuration]] — every environment variable the lab reads
- [[Docker Versions]] — `latest` vs pins, apt resolution, holds
- [[Provisioning]] — `install-docker`, `init-swarm`, `join-swarm`
- [[Host Tools]] — preflight, cluster-status, docker-versions, libraries
- [[Smoke Tests]] — detection, single vs swarm checks, cleanup
- [[Swarm HA]] — manager count, quorum, join tokens
- [[Script Reference]] — file-by-file map of `scripts/`
- [[Security]] — `.swarm/` tokens, gitignore, shared-folder permissions
- [[Troubleshooting]] — known failures from the Vagrantfile and tools
- [[Wiki Setup]] — how this directory maps to a GitHub or Gitea wiki

## Source of truth

Behavior described here is taken from the project tree (`Vagrantfile`, `scripts/`, `README.md`, `.gitignore`, `.gitattributes`). If code and wiki disagree, trust the code.
