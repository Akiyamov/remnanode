**English** | [Русский](README.ru.md)

remnanode role
==============

Sets up remnawave-node with angie, tailscale, consul agent, node_exporter and cadvisor.

Requirements
------------

- Docker on the target host
- `community.docker` collection on the controller
- Fact gathering enabled (`ansible_default_ipv4.address` is used to bind the consul agent)
- An inventory with a `consul` group — see [Inventory layout](#inventory-layout)

Role Variables
--------------

### Per-host — set in the inventory

These differ from node to node, so they belong on the host (or on the `proxy_nodes` group).
See `inventory.example.yml`.

| Variable | Required | Description |
|---|---|---|
| `ansible_host` | yes | Address Ansible connects to. Also read from `hostvars` of the `consul` group to build the consul `retry_join` list. |
| `tailscale_key` | yes | Tailscale auth key for the node (`TS_AUTHKEY`). |
| `vless_domain` | for proxy nodes | Domain served by angie (`server_name`, ACME certificate). Not used when `whitelist_server: true`. |
| `whitelist_server` | no (default `false`) | Whitelist node: generates a self-signed root CA and server certificate under `/opt/xray/certs` and mounts `/opt/xray` into the node container. Skips the angie config. |
| `whitelist_cert_domain` | no (default `lk.x5.ru`) | CN and SAN of the generated server certificate. Only meaningful with `whitelist_server: true`. |
| `grpc_node` | no (default `false`) | Serve the node over gRPC (`angie_grpc.conf.j2`, listens on `443`) instead of the default VLESS config (listens on `127.0.0.1:4123` with `proxy_protocol`). |

`inventory_hostname` — the key under `hosts:` in the inventory — is used directly as the
node's identity: it is applied as the system hostname and used as `TS_HOSTNAME`, the
tailscale container hostname, and the consul / node_exporter container hostnames. The name
you give a host in the inventory is the name it gets in the tailnet.

### Play-level — the same for every node

These are secrets shared across the fleet. Pass them from the playbook (ideally via
`ansible-vault`) or with `-e`, not per host.

| Variable | Required | Description |
|---|---|---|
| `TS_DOMAIN` | yes | Tailscale/headscale control server (`--login-server=https://{{ TS_DOMAIN }}`). |
| `SSL_CERT` | yes | TLS certificate issued by the panel; written to `.env` as `SECRET_KEY`. Get it from the panel (fetching it via API is not implemented yet). |
| `CONSUL_TOKEN` | yes | Consul ACL token used as the agent's default token. |
| `CONSUL_ENCRYPT` | yes | Consul gossip encryption key. |

None of these have defaults or fallbacks — a missing one fails the run with an undefined
variable error while rendering the corresponding template.

### Versions — override in `defaults/main.yml` or anywhere above it

| Variable | Default |
|---|---|
| `remnanode_version` | `3.3.0` |
| `node_exporter_version` | `1.10.2` |
| `cadvisor_version` | `0.60.5` |

### Computed at run time

Nothing to set — listed so the ordering inside the role is clear.

- `ip_node.stdout` — the node's tailnet IPv4, read with `docker exec tailscale tailscale ip --4`
  after the tailscale container is up (retried 12 times, 5s apart). It becomes the listen
  address of node_exporter, the published address of cadvisor, and the address registered in
  consul. This is why the tailscale compose file is deployed and its handler flushed before
  the main compose file is rendered.
- `ansible_default_ipv4.address` — consul agent `-bind` address.

Inventory layout
----------------

The role expects two groups. `proxy_nodes` are the hosts the role runs against;
`consul` is only read from — its `ansible_host` values become the `retry_join` list in
the agent config, so the group must exist in the same inventory even though the role is
not applied to it.

```yaml
consul:
  hosts:
    consul-1:
      ansible_host: 10.0.0.1
    consul-2:
      ansible_host: 10.0.0.2

proxy_nodes:
  hosts:
    finland:
      ansible_host: 203.0.113.10
      tailscale_key: tskey-auth-xxxxxxxxxxxx
      vless_domain: finland.example.com

    # gRPC node
    poland:
      ansible_host: 203.0.113.11
      tailscale_key: tskey-auth-xxxxxxxxxxxx
      vless_domain: poland.example.com
      grpc_node: true

    # whitelist node — no vless_domain, no angie config
    bridge:
      ansible_host: 203.0.113.12
      tailscale_key: tskey-auth-xxxxxxxxxxxx
      whitelist_server: true
      whitelist_cert_domain: lk.example.com
```

Boolean flags must be real YAML booleans (`true` / `false`), not quoted strings — the
role tests them with `is true` / `is false`. Passing `-e grpc_node=true` on the command
line makes it the *string* `"true"` and the flag silently has no effect.

Example Playbook
----------------

```yaml
- name: Install remnanode
  hosts: proxy_nodes
  become: true
  roles:
    - remnanode
  vars:
    TS_DOMAIN: "tailscale.example.com"
    SSL_CERT: "----="
    CONSUL_ENCRYPT: "----="
    CONSUL_TOKEN: "----"
```

```
ansible-playbook -i inventory.yml site.yml
```

What the role does
------------------

1. Sets the system hostname from `inventory_hostname`.
2. Adds a dpkg lock timeout and merges `registry-mirrors` into `/etc/docker/daemon.json`,
   then restarts Docker before any image is pulled.
3. On whitelist nodes, generates the root CA and server certificate under `/opt/xray/certs`.
4. Renders the angie config (plain or gRPC) — skipped on whitelist nodes.
5. Brings up the tailscale container and waits for its tailnet address.
6. Deploys conntrack sysctl tuning and `iptables` rules (port 3000 restricted to the
   Tailscale CGNAT range, outbound bogon ranges rejected), installs `iptables-persistent`.
7. Renders the consul agent config, `.env` and the main compose file, and brings up
   remnawave-node, consul, angie, node_exporter and cadvisor.
