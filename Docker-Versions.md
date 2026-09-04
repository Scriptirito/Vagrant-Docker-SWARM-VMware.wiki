# Docker Versions

Provisioning always installs **Docker CE** from `https://download.docker.com/linux/ubuntu` using a DEB822 file `/etc/apt/sources.list.d/docker.sources`.

Packages:

- `docker-ce`
- `docker-ce-cli` (same resolved version as Engine when pinning Engine)
- `containerd.io`
- `docker-buildx-plugin`
- `docker-compose-plugin`

Ubuntu suite comes from `UBUNTU_CODENAME` or `VERSION_CODENAME` in `/etc/os-release`. Channel is `DOCKER_CHANNEL` (default `stable`).

Conflicting distro packages are removed if present: `docker.io`, `docker-doc`, `docker-compose`, `docker-compose-v2`, `podman-docker`, `containerd`, `runc`.

## `latest`

`DOCKER_VERSION=latest` (default) installs unpinned `docker-ce` and `docker-ce-cli`. Companions use `package_arg`: empty or `latest` means unpinned package name. After Vagrant env injection, companions default to `latest` in the guest if unset — **except** the pin rule below.

## Pinning Engine

If `DOCKER_VERSION` is **not** `latest`, `install-docker.sh` **requires** these to be set (to `latest` or an exact/shorthand version) **before** applying companion defaults:

- `CONTAINERD_VERSION`
- `DOCKER_BUILDX_VERSION`
- `DOCKER_COMPOSE_VERSION`

Missing names are listed in one error. This prevents a pinned Engine with silently floating companions.

`docker-ce` and `docker-ce-cli` are installed as `package=resolved_version` using the same resolved Engine version.

## Version resolution

`resolve_package_version`:

1. Exact match against `apt-cache madison` versions (`grep -Fx`).
2. Else first madison line containing `:WANTED-`, `:WANTED~`, or `:WANTED.` (release shorthand such as `29.4.1`).
3. Else print available versions and fail.

List candidate versions from a running guest:

```bash
./scripts/tools/docker-versions.sh
DOCKER_PROFILE=single ./scripts/tools/docker-versions.sh
```

Remote script: `scripts/remote/docker-versions.sh` (madison for all five packages).

## Holds

`DOCKER_APT_HOLD=true` runs `apt-mark hold` on the five packages so later `apt upgrade` does not move a pin.

## Service and user

`systemctl enable --now docker`. If user `vagrant` exists, `usermod -aG docker vagrant`.
