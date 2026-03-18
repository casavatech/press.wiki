# How Press Ships Logs to the Log Server

## Overview

Log shipping is done via **Filebeat** (Elastic Stack 7.x agent) running on each app/database server. Press automates its installation and configuration through Ansible playbooks. Data flows like this:

```
App Server (Frappe logs)
    └── Filebeat (agent)
          ├── inputs.d/monitor.yml  →  reads /home/frappe/benches/*/logs/monitor.json.log
          ├── inputs.d/containers.yml  →  Docker container logs (disabled by default)
          ├── modules.d/nginx.yml   →  reads /var/log/nginx/access.log & error.log
          ├── modules.d/mysql.yml   →  reads /var/lib/mysql/mysql-slow.*, mysql-error.*
          └── output → HTTPS POST → https://l1.finnet.app:443/elasticsearch
                                          (Elasticsearch via Nginx reverse proxy)
```

---

## Step-by-Step Pipeline

### 1. `Log Server` DocType — [log_server.py](file:///home/press/frappe-bench/apps/press/press/press/doctype/log_server/log_server.py)

[log_server.py](file:///home/press/frappe-bench/apps/press/press/press/doctype/log_server/log_server.py)

- Press stores the log server hostname in the **`Log Server`** DocType.
- Its [kibana_password](file:///home/press/frappe-bench/apps/press/press/press/doctype/log_server/log_server.py#99-102) field is auto-generated on validation and used as the HTTP Basic Auth password for Elasticsearch.
- [_setup_server()](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#2798-2856) runs the `log.yml` playbook to set up Elasticsearch + Nginx on `l1.finnet.app` itself.
- `Press Settings.log_server` is a link to this doc — all other code reads it from there.

---

### 2. Server DocType — [_install_filebeat()](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#822-845) in [server.py](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py)

[server.py L819–844](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#L819-L844)

```python
def _install_filebeat(self):
    log_server = frappe.db.get_single_value("Press Settings", "log_server")
    kibana_password = frappe.get_doc("Log Server", log_server).get_password("kibana_password")
    ansible = Ansible(
        playbook="filebeat.yml",
        server=self,
        variables={
            "server_type": self.doctype,   # "Server" / "Database Server"
            "server": self.name,           # e.g. "f1.finnet.app"
            "log_server": log_server,      # "l1.finnet.app"
            "kibana_password": kibana_password,
        },
    )
    ansible.run()
```

This is also called automatically during:
- **Server setup** ([_setup_unified_server](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#722-786), [_setup_server](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#2798-2856)) — via [install_filebeat()](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#818-821) at the end of setup
- **Cloud-init** (`virtual_machine.get_cloud_init()`) — Filebeat config is baked into `cloud-init.yml` for new VMs

---

### 3. Ansible Playbook — [filebeat.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/filebeat.yml)

[filebeat.yml (playbook)](file:///home/press/frappe-bench/apps/press/press/playbooks/filebeat.yml)

Simply delegates to the [filebeat](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat) Ansible role on all hosts.

---

### 4. Filebeat Role — [tasks/main.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/tasks/main.yml)

[tasks/main.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/tasks/main.yml)

Key steps the role performs on the **app/database server**:

| Step | What it does |
|---|---|
| Adds Elastic 7.x APT repo | Forces filebeat 7.x (removes 8.x repo) |
| Installs [filebeat](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat) | latest from the 7.x channel |
| Writes `/etc/filebeat/filebeat.yml` | From Jinja template — configures ES output |
| Enables modules | [nginx](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#2132-2136), [mysql](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#1452-1455), [system](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#2111-2119), `proxysql` |
| Writes `inputs.d/*.yml` | [all](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#793-798), `containers`, [monitor](file:///home/press/frappe-bench/apps/press/press/press/doctype/virtual_machine/virtual_machine.py#1925-1942) input configs |
| Restarts filebeat systemd unit | Makes all changes live |

---

### 5. Filebeat Main Config — [templates/filebeat.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/filebeat.yml)

[filebeat.yml (template)](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/filebeat.yml)

```yaml
name: "{{ server }}"          # e.g. "f1.finnet.app" — appears as agent.name in ES docs

output.elasticsearch:
  hosts: ["https://{{ log_server }}:443"]   # → https://l1.finnet.app:443
  username: "frappe"
  password: "{{ kibana_password }}"
  path: "/elasticsearch"
  ssl.enabled: true
  ssl.verification_mode: strict
  ssl.supported_protocols: [TLSv1.3]

filebeat.config:
  inputs:
    path: ${path.config}/inputs.d/*.yml    # dynamically reloaded every 10s
    reload.enabled: true
```

---

### 6. Frappe Log Input — [inputs.d/monitor.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/inputs.d/monitor.yml)  ⬅️ This is the critical one

[inputs.d/monitor.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/inputs.d/monitor.yml)

```yaml
- type: log
  enabled: true
  pipeline: monitor          # ← tells ES to use the "monitor" ingest pipeline
  paths:
    - /home/frappe/benches/*/logs/monitor.json.log
```

> **This is the source of `json.transaction_type`, `json.site`, `json.duration` etc.**
> Frappe writes structured JSON logs to `monitor.json.log`. The [monitor](file:///home/press/frappe-bench/apps/press/press/press/doctype/virtual_machine/virtual_machine.py#1925-1942) ingest pipeline on Elasticsearch parses the JSON and maps it into the document fields that [get_usage()](file:///home/press/frappe-bench/apps/press/press/api/analytics.py#1205-1276) queries.

---

### 7. Other Inputs / Modules

| File | What it ships |
|---|---|
| [inputs.d/all.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/inputs.d/all.yml) | `/var/log/*.log` (generic syslog etc.) |
| [inputs.d/containers.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/inputs.d/containers.yml) | Docker container logs (**disabled** by default) |
| [modules.d/nginx.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/modules.d/nginx.yml) | Nginx access + error logs → `event.dataset: nginx.access` |
| [modules.d/mysql.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/modules.d/mysql.yml) | MariaDB slow query + error logs |

---

## Why [get_usage()](file:///home/press/frappe-bench/apps/press/press/api/analytics.py#1205-1276) Returns No Data on `l1.finnet.app`

From our debug run:

| Finding | Implication |
|---|---|
| Only index: `filebeat-7.17.29-2026.03.13-000001` (created today) | ES/Filebeat setup is brand new |
| All 22,378 docs have `agent.name: l1.finnet.app` | Filebeat is only running **on the log server itself** shipping its own nginx logs |
| Zero docs with `json.transaction_type` | The **app server's** Filebeat is NOT shipping to this ES |
| [get_usage()](file:///home/press/frappe-bench/apps/press/press/api/analytics.py#1205-1276) query → 0 buckets | Correct behavior given missing data |

### Root Cause

Filebeat on the **application server** (the server hosting Frappe sites) has either:

1. **Not been installed/configured** at all for this log server, OR
2. **Was configured for a different log server** and the [kibana_password](file:///home/press/frappe-bench/apps/press/press/press/doctype/log_server/log_server.py#99-102) or [log_server](file:///home/press/frappe-bench/apps/press/press/press/doctype/log_server) URL is wrong, OR
3. **The `monitor.json.log` path doesn't exist yet** (no sites have generated logs)

---

## How to Fix / Verify

### Check 1: Is Filebeat running on the app server?
```bash
# SSH into the application server (not l1.finnet.app)
ssh root@<app-server-ip>
systemctl status filebeat
```

### Check 2: What log server is Filebeat pointing to?
```bash
grep -A5 "output.elasticsearch" /etc/filebeat/filebeat.yml
```
Expected: `hosts: ["https://l1.finnet.app:443"]`

### Check 3: Does the monitor log file exist?
```bash
ls /home/frappe/benches/*/logs/monitor.json.log
tail -20 /home/frappe/benches/*/logs/monitor.json.log
```

### Check 4: Is the [monitor](file:///home/press/frappe-bench/apps/press/press/press/doctype/virtual_machine/virtual_machine.py#1925-1942) ingest pipeline registered on Elasticsearch?
```bash
curl -su frappe:8d539fe0824ccb5ddb09391524255aea6f73ed4cf82f158bd24fd73d \
  https://l1.finnet.app/elasticsearch/_ingest/pipeline/monitor
```
If it returns `{"error":"...","status":404}` → the pipeline is missing, which would cause Filebeat to fail silently on those events.

### Fix: Re-run Filebeat install on the app server
In Press Admin UI → find the **Server** doctype for the app server → click **Install Filebeat**.

This re-runs [_install_filebeat()](file:///home/press/frappe-bench/apps/press/press/press/doctype/server/server.py#822-845) which:
1. Fetches the latest [kibana_password](file:///home/press/frappe-bench/apps/press/press/press/doctype/log_server/log_server.py#99-102) from Press Settings
2. Runs the [filebeat.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/filebeat.yml) Ansible playbook on the app server
3. Writes correct `/etc/filebeat/filebeat.yml` + [inputs.d/monitor.yml](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat/templates/inputs.d/monitor.yml)
4. Restarts the [filebeat](file:///home/press/frappe-bench/apps/press/press/playbooks/roles/filebeat) service
