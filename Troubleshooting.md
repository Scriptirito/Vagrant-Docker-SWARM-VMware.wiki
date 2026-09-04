# Troubleshooting

## Linked clones / snapshots

Error like `vmrun ... snapshot ... Error: The operation is not supported`: leave `VMWARE_LINKED_CLONE` unset or `false`. The provider is using a VMware mode (often **player**) that cannot create the snapshot linked clones need.

Preflight warns if `VMWARE_LINKED_CLONE=true`.

## Profile mismatch

`vagrant ssh`, `halt`, and `destroy` only see machines defined for the **current** `DOCKER_PROFILE`. Always pass the same profile used at `vagrant up`.

## Plugin missing

If Vagrant exits before finishing the Vagrantfile, `vagrant plugin list` should include `vagrant-vmware-desktop`. The file aborts with install instructions if the plugin is absent.

## Utility not running

Provider cannot talk to VMware: start **Vagrant VMware Utility**. Windows: service `vagrant-vmware-utility`. Linux: `systemctl` unit of the same name.

## Join timeout

Joiners wait on `/vagrant/.swarm/join-token-{role}`. Timeout: “Is swarm-01 provisioned?” Bring up the manager first:

```bash
vagrant up swarm-01 --provider=vmware_desktop
```

Also confirm the synced folder is working so the host `.swarm/` appears as `/vagrant/.swarm` on workers.

## Subnet clash

Change `BASE_IP_PREFIX` if `192.168.56.0/24` is already in use.

## Overlay works for join but not services

Check VXLAN/`SWARM_DATA_PATH_PORT` (default 4789/udp), plus 2377 and 7946, on the VMware private network and host/guest firewalls. See [[Networking]].

## Docker pin failed

Run `docker-versions` against a node that already has the Docker apt repo (after first successful install, or after partial provision). Use an **exact** madison version string, or a shorthand the resolver accepts (`:version-`, `:version~`, `:version.`).

When Engine is pinned, companions must be set explicitly (`latest` is allowed). See [[Docker Versions]].

## Git Bash on Windows

Host `.sh` tools that SSH with `/vagrant/...` break under MSYS path conversion. Use `.ps1`. See [[Prerequisites]].

## Smoke test: both profiles running

Set `DOCKER_PROFILE` to `swarm` or `single`. Detection cannot guess.

## Smoke test: Swarm node count

Default expected nodes is 3 (`NODE_COUNT` if set). A larger/smaller cluster fails until `EXPECTED_SWARM_NODES` matches. Single-profile smoke fails if Swarm is not `inactive`.

## CRLF in guest scripts

If `set -eu` or variables misbehave inside `/vagrant/scripts`, check `.gitattributes`: `*.sh` must be LF in the working tree.
