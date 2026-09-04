# Smoke Tests

Host entry: `scripts/tools/smoke-test.sh` / `smoke-test.ps1`. Guest work: `scripts/remote/smoke-single.sh` or `smoke-swarm.sh`.

## Profile detection

If `DOCKER_PROFILE` is set, it is validated and used.

If unset:

1. Check whether the swarm default machine is `running` (`vagrant status` with `DOCKER_PROFILE=swarm`).
2. Same for single (`docker-01` by default) with `DOCKER_PROFILE=single`.
3. Exactly one running → that profile.
4. Both running → error: set `DOCKER_PROFILE` explicitly.
5. Neither → error: start a lab first.

Then the host exports `DOCKER_PROFILE` and logs `Using DOCKER_PROFILE=…`.

Positive integers: `EXPECTED_SWARM_NODES` (defaults to `NODE_COUNT` or `3`) and `SMOKE_TIMEOUT_SECONDS` (default `180`).

## Single (`smoke-single.sh`)

Env: `SINGLE_SMOKE_IMAGE` (default `hello-world:latest`).

1. `sudo docker version`
2. Swarm local state must be **`inactive`**
3. `sudo docker run --rm "$image"`

## Swarm (`smoke-swarm.sh`)

Env: `EXPECTED_SWARM_NODES`, `SWARM_SMOKE_IMAGE` (default `nginx:alpine`), `SMOKE_SERVICE_NAME` (default `swarm-smoke`), `SMOKE_TIMEOUT_SECONDS`.

`trap` on `EXIT INT TERM` removes the smoke service (`docker service rm`). Cleanup also runs immediately before `service create` so a leftover name does not block.

1. `sudo docker version`
2. Swarm state must be **`active`**
3. Node count from `docker node ls` must equal `EXPECTED_SWARM_NODES`
4. Count of `Ready` **and** `Active` must equal `EXPECTED_SWARM_NODES`
5. `docker service create --name … --replicas 1 --detach=true "$image"`
6. Poll `docker service ps --filter desired-state=running` until a `CurrentState` starting with `Running`, or timeout (then dump `--no-trunc` ps)
7. Print `node ls` and `service ps` on success; trap still removes the service

If you change `NODE_COUNT`, set `EXPECTED_SWARM_NODES` (or `NODE_COUNT` on the host) so the test does not expect 3 nodes.

Target is always the **manager default** (`swarm-01` / `MANAGER_NAME`), not `TARGET_NAME`.
