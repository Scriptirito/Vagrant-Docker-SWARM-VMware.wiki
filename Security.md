# Security

## Swarm tokens

`scripts/init-swarm.sh` writes join tokens under `SWARM_STATE_DIR` (default `/vagrant/.swarm`), which is the host directory `.swarm/` via the Vagrant synced folder.

`.gitignore` includes `.swarm/` so tokens are not committed. Swarm join tokens grant cluster join; treat them as secrets.

The script sets token files to mode `0600`. Comment in source: on a **Windows NTFS** synced folder, Unix permission bits may be ignored, so any process on the host that can read `.swarm/` may read tokens. Acceptable for a local lab; for stricter setups, keep token storage **off** the shared folder (`SWARM_STATE_DIR` is overridable in the guest script, but the Vagrantfile does not currently pass a custom dir).

Do not copy `.swarm/` into tickets, screenshots of `cat join-token-*`, or public gists.

## Other gitignore

- `.vagrant/` lab state and provider IDs
- `*.key`, `*.pem`, `id_rsa*`, `private_key`, etc.
- `.env` / `.env.*` (with optional `!.env.example`)
- VMware disk/memory artifacts if they appear outside `.vagrant/`

## Guest Docker

Remote tools use `sudo docker`. Provisioning adds `vagrant` to group `docker` so interactive `vagrant ssh` can use Docker without sudo after a new login/session.

## No production claims

This tree is a **learning lab**: default overlay pool, shared-folder tokens, no TLS for the Docker socket, no firewall automation. Do not treat it as a hardened Swarm.
