remnanode role
=========

Setups remnawave-node and angie

Requirements
------------

- docker

Role Variables
--------------

- `tailscale_key` - set auth key from tailscale for node. set in inventory if you wish  
- `vless_domain` - set domain which will be used. set in inventory if you wish  
- `grpc_node` - use grpc in node or not, true sets node to grpc  
- `consul_encrypt` - set consul encrypt variable  
- `consul_token` - set consul token for node_exporter service  
- `TS_DOMAIN` - set tailscale domain
- `SSL_CERT` - set tls cert from panel(should get it from panel itself with apikey #soon)

Example Playbook
----------------

```
- name: Install remnanode
  hosts: all
  become: true
  roles: 
    - remnanode
  vars:
    TS_DOMAIN: "tailscale.com"
    SSL_CERT: "----="
    CONSUL_ENCRYPT: "----="
    CONSUL_TOKEN: "----"
```
