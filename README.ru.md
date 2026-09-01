[English](README.md) | **Русский**

Роль remnanode
==============

Разворачивает remnawave-node вместе с angie, tailscale, агентом consul, node_exporter и cadvisor.

Требования
----------

- Docker на целевом хосте
- Коллекция `community.docker` на управляющей машине
- Включённый сбор фактов (`ansible_default_ipv4.address` используется для bind-адреса агента consul)
- Инвентарь с группой `consul` — см. [Структура инвентаря](#структура-инвентаря)

Переменные роли
---------------

### Переменные хоста — задаются в инвентаре

Различаются от ноды к ноде, поэтому задаются на хосте (или на группе `proxy_nodes`).
См. `inventory.example.yml`.

| Переменная | Обязательна | Описание |
|---|---|---|
| `ansible_host` | да | Адрес, к которому подключается Ansible. Также читается из `hostvars` хостов группы `consul` для формирования списка `retry_join`. |
| `tailscale_key` | да | Ключ авторизации tailscale для ноды (`TS_AUTHKEY`). |
| `vless_domain` | для прокси-нод | Домен, который обслуживает angie (`server_name`, сертификат ACME). Не используется при `whitelist_server: true`. |
| `whitelist_server` | нет (по умолчанию `false`) | Whitelist-нода: генерирует самоподписанный корневой CA и серверный сертификат в `/opt/xray/certs` и монтирует `/opt/xray` в контейнер ноды. Конфиг angie при этом не создаётся. |
| `whitelist_cert_domain` | нет (по умолчанию `lk.x5.ru`) | CN и SAN генерируемого серверного сертификата. Имеет смысл только при `whitelist_server: true`. |
| `grpc_node` | нет (по умолчанию `false`) | Отдавать ноду через gRPC (`angie_grpc.conf.j2`, слушает `443`) вместо обычного VLESS-конфига (слушает `127.0.0.1:4123` с `proxy_protocol`). |

`inventory_hostname` — ключ под `hosts:` в инвентаре — используется напрямую как
идентификатор ноды: он применяется как системный hostname и подставляется в `TS_HOSTNAME`,
hostname контейнера tailscale, а также hostname контейнеров consul и node_exporter.
Имя, которое вы дали хосту в инвентаре, становится именем ноды в тайлнете.

### Переменные уровня плейбука — одинаковые для всех нод

Это секреты, общие для всего флота. Передавайте их из плейбука (желательно через
`ansible-vault`) или ключом `-e`, а не на каждом хосте.

| Переменная | Обязательна | Описание |
|---|---|---|
| `TS_DOMAIN` | да | Управляющий сервер tailscale/headscale (`--login-server=https://{{ TS_DOMAIN }}`). |
| `SSL_CERT` | да | TLS-сертификат, выданный панелью; пишется в `.env` как `SECRET_KEY`. Берётся из самой панели (получение через API пока не реализовано). |
| `CONSUL_TOKEN` | да | Токен ACL consul, используется как default-токен агента. |
| `CONSUL_ENCRYPT` | да | Ключ шифрования gossip-протокола consul. |

Ни у одной из них нет значения по умолчанию или запасного варианта — отсутствие любой
роняет прогон с ошибкой undefined variable на рендере соответствующего шаблона.

### Версии — переопределяются в `defaults/main.yml` или на любом уровне выше

| Переменная | По умолчанию |
|---|---|
| `remnanode_version` | `3.3.0` |
| `node_exporter_version` | `1.10.2` |
| `cadvisor_version` | `0.60.5` |

### Вычисляются во время выполнения

Задавать не нужно — перечислены, чтобы был понятен порядок задач внутри роли.

- `ip_node.stdout` — IPv4-адрес ноды в тайлнете, читается командой
  `docker exec tailscale tailscale ip --4` после подъёма контейнера tailscale
  (12 повторов с интервалом 5 секунд). Становится listen-адресом node_exporter,
  публикуемым адресом cadvisor и адресом, регистрируемым в consul. Именно поэтому
  compose-файл tailscale разворачивается и его хендлер сбрасывается до рендера
  основного compose-файла.
- `ansible_default_ipv4.address` — bind-адрес агента consul.

Структура инвентаря
-------------------

Роль ожидает две группы. `proxy_nodes` — хосты, к которым применяется роль;
группа `consul` только читается — значения её `ansible_host` формируют список
`retry_join` в конфиге агента, поэтому группа должна присутствовать в том же
инвентаре, даже несмотря на то, что роль к ней не применяется.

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

    # gRPC-нода
    poland:
      ansible_host: 203.0.113.11
      tailscale_key: tskey-auth-xxxxxxxxxxxx
      vless_domain: poland.example.com
      grpc_node: true

    # whitelist-нода — без vless_domain и без конфига angie
    bridge:
      ansible_host: 203.0.113.12
      tailscale_key: tskey-auth-xxxxxxxxxxxx
      whitelist_server: true
      whitelist_cert_domain: lk.example.com
```

Булевы флаги должны быть настоящими YAML-булями (`true` / `false`), а не строками в
кавычках — роль проверяет их через `is true` / `is false`. Передача `-e grpc_node=true`
из командной строки даёт *строку* `"true"`, и флаг молча не срабатывает.

Пример плейбука
---------------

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

Что делает роль
---------------

1. Задаёт системный hostname из `inventory_hostname`.
2. Добавляет таймаут ожидания блокировки dpkg и вмерживает `registry-mirrors` в
   `/etc/docker/daemon.json`, после чего перезапускает Docker — до того, как будет
   скачан хоть один образ.
3. На whitelist-нодах генерирует корневой CA и серверный сертификат в `/opt/xray/certs`.
4. Рендерит конфиг angie (обычный или gRPC) — пропускается на whitelist-нодах.
5. Поднимает контейнер tailscale и дожидается его адреса в тайлнете.
6. Разворачивает тюнинг sysctl для conntrack и правила `iptables` (порт 3000 ограничен
   диапазоном Tailscale CGNAT, исходящие соединения в bogon-диапазоны отклоняются),
   ставит `iptables-persistent`.
7. Рендерит конфиг агента consul, `.env` и основной compose-файл, после чего поднимает
   remnawave-node, consul, angie, node_exporter и cadvisor.
