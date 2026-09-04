# Networking

## Private network

Each VM gets `node.vm.network "private_network", ip: node_ip`.

Address formula:

```text
node_ip = BASE_IP_PREFIX . (BASE_IP_START + index - 1)
```

Defaults:

| Profile | Prefix | Start | Example |
| --- | --- | --- | --- |
| swarm | `192.168.56` | `10` | `192.168.56.10`–`.12` for three nodes |
| single | `192.168.56` | `20` | `192.168.56.20` |

`MANAGER_IP` for joiners is the **first** node: `{BASE_IP_PREFIX}.{BASE_IP_START}` (same as `swarm-01` / first docker node).

If the host, VPN, or another hypervisor already uses `192.168.56.0/24`, set `BASE_IP_PREFIX`.

## Swarm control and data path

`scripts/init-swarm.sh` runs:

```text
docker swarm init
  --advertise-addr NODE_IP
  --listen-addr NODE_IP:2377
  --data-path-addr NODE_IP
  --data-path-port SWARM_DATA_PATH_PORT   (default 4789)
  --default-addr-pool SWARM_DEFAULT_ADDR_POOL           (default 10.20.0.0/16)
  --default-addr-pool-mask-length SWARM_DEFAULT_ADDR_POOL_MASK_LENGTH  (default 24)
```

Joiners (`scripts/join-swarm.sh`):

```text
docker swarm join
  --token ...
  --advertise-addr NODE_IP
  --data-path-addr NODE_IP
  [--listen-addr NODE_IP:2377]   # managers only
  MANAGER_IP:2377
```

Ports that must work **between Swarm nodes** (Docker’s usual set):

| Port | Use |
| --- | --- |
| `2377/tcp` | Cluster management and joins |
| `7946/tcp` and `7946/udp` | Gossip / discovery |
| `4789/udp` (or `SWARM_DATA_PATH_PORT`) | Overlay VXLAN |

If nodes join but overlay services fail, check VMware host-only networking, host firewall, VPN, and guest firewall for these ports.

Overlay addresses (`10.20.0.0/16` by default) are **inside** Swarm, not the VMware private LAN. Avoid overlapping that pool with other Docker networks you care about on the guests.
