remnanode role
=========

Setups remnawave-node and angie

Requirements
------------

- docker

Role Variables
--------------

- `tailscale_key` - set auth key from tailscale for node
- `vless_domain` - set domain which will be used 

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
    SSL_CERT: "eyJub2RlQ2VydFBlbSI6Ii0tLS0tQkVHSU4gQ0VSVElGSUNBVEUtLS0tLVxuTUlJQmxEQ0NBVHFnQXdJQkFnSUhBWFJoSTNoa2RUQUtCZ2dxaGtqT1BRRVktLS0tLVxuIn0="
```
