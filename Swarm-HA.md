# Swarm HA

Default: `MANAGER_COUNT=1`, `NODE_COUNT=3` → one manager, two workers.

## Three managers

```bash
MANAGER_COUNT=3 vagrant up --provider=vmware_desktop
```

- `swarm-01` still **inits** Swarm (index == 1).
- `swarm-02` and `swarm-03` **join as managers** (`NODE_ROLE=manager`).
- Quorum is a majority of managers. Three managers can lose **one** manager and keep quorum.
- Docker recommends an **odd** manager count.

## Avoid two managers for learning quorum

`MANAGER_COUNT=2` is allowed by the Vagrantfile (`1..NODE_COUNT`) but is a poor HA demo: majority of 2 is 2, so losing either manager loses quorum. Worse than 1 manager for simplicity and worse than 3 for HA practice.

## Join tokens

Managers and workers use different token files:

- `/vagrant/.swarm/join-token-manager`
- `/vagrant/.swarm/join-token-worker`

Joiners wait until the matching file is non-empty. Re-provisioning `swarm-01` refreshes tokens if Swarm is already active.

Tokens are gitignored (`.swarm/`). Treat them as cluster secrets even in a local lab. See [[Security]].
