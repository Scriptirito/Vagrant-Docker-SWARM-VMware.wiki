# Provisioning

Vagrant provisioner names: `install-docker`, `init-swarm`, `join-swarm`. All are privileged shell, paths under `scripts/`.

## `install-docker`

Always runs on every node. Env from Vagrant: `DOCKER_VERSION`, `DOCKER_CHANNEL`, `DOCKER_APT_HOLD`, and optional companion version vars if non-empty.

See [[Docker Versions]].

## `init-swarm` (swarm profile, node index 1 only)

Required: `NODE_IP`.

Defaults:

- `SWARM_STATE_DIR=/vagrant/.swarm`
- `SWARM_DATA_PATH_PORT=4789`
- `SWARM_DEFAULT_ADDR_POOL=10.20.0.0/16`
- `SWARM_DEFAULT_ADDR_POOL_MASK_LENGTH=24`

If `docker info` Swarm state is already `active`, the script **does not** re-init. It refreshes join tokens and `docker node ls`, then exits 0.

Otherwise `docker swarm init` with advertise/listen/data-path on `NODE_IP` (see [[Networking]]).

Tokens:

- `{SWARM_STATE_DIR}/join-token-worker`
- `{SWARM_STATE_DIR}/join-token-manager`

Directory `0755`, token files `0600` (best-effort; see [[Security]]).

## `join-swarm` (swarm profile, every node except index 1)

Required: `MANAGER_IP`, `NODE_IP`. `NODE_ROLE` default `worker`; must be `worker` or `manager`.

If Swarm state is `active`, exit 0 (already joined).

Wait up to `SWARM_JOIN_WAIT_SECONDS` (default 180), polling every 3 seconds, for a non-empty `{SWARM_STATE_DIR}/join-token-{NODE_ROLE}`. Timeout message asks whether `swarm-01` is provisioned.

Then `docker swarm join` to `{MANAGER_IP}:2377`. Managers also set `--listen-addr NODE_IP:2377`.

Bring the manager up first if joiners stall:

```bash
vagrant up swarm-01 --provider=vmware_desktop
```

## Reprovision

`vagrant provision` re-runs these scripts. Init refreshes tokens; join is a no-op if already in the swarm; Docker install is a normal apt install path.
