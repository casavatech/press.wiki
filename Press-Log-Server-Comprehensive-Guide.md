# Press Log Server: Comprehensive Implementation & Operations Guide

This document consolidates all information regarding the Press Log Server, workload analytics, configuration, execution, and debugging.

---

## 1. Analytics & The [daily_usage](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#838-863) API

### How it Works
The endpoint `https://cloud.finnet.app/api/method/press.api.analytics.daily_usage` triggers [daily_usage(name, timezone)](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#838-863) in [press/api/analytics.py](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py).

*   **Timeframe**: Defaults to a 7-day span with 24-hour (1-day) intervals.
*   **Data Source**: Uses the [get_usage](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#1197-1260) function to query the **Log Server**.
*   **Metrics**: Aggregates `json.duration` (CPU/Time) and `json.request.counter` (Request count) from the `filebeat-*` index in Elasticsearch.

---

## 2. Log Server Architecture

*   **Filebeat**: Installed on application servers. It streams JSON logs (containing `json.site`, `json.transaction_type`, etc.) to the Log Server.
*   **Elasticsearch**: Stores and indexes logs. Press queries this directly via a REST API.
*   **Kibana**: Provides a dashboard for visual log analysis.

---

## 3. Configuration Steps

### A. Define the Log Server
1. Go to **Log Server** DocType in Frappe.
2. Create a new record with the **Hostname**, **IP**, and **Private IP**.
3. **Passwords**: You can leave the Kibana and Monitoring passwords blank; the system will generate them automatically upon saving.

### B. Link to Press Settings
1. Go to **Press Settings** > **Infrastructure** tab > **Monitoring** section.
2. Select the newly created Log Server in the **Log Server** field.

---

## 4. Password Management

*   **Generation**: [agent_password](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#1523-1526), [kibana_password](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/log_server/log_server.py#99-102), and [monitoring_password](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#1341-1343) are auto-generated if left blank during record creation.
*   **Storage**: Stored as `Password` fields in the `Log Server` DocType.
*   **Viewing**: Use the **Show Kibana Password** button on the Log Server document UI.

---

## 5. Running Ansible ([log.yml](file:///workspace/development/frappe-bench/apps/press/press/playbooks/log.yml))

The [log.yml](file:///workspace/development/frappe-bench/apps/press/press/playbooks/log.yml) playbook sets up the entire stack.

### Via Python (Recommended for Consistency)
Use the [Ansible](file:///workspace/development/frappe-bench/apps/press/press/runner.py#165-290) runner in a script or the console to ensure credentials and certs match the database.

```python
import frappe
from press.runner import Ansible

log_server = frappe.get_doc("Log Server", "your-server-name")
ansible = Ansible(
    playbook="log.yml",
    server=log_server,
    variables={
        "server": log_server.name,
        "kibana_password": log_server.get_password("kibana_password"),
        # ... other variables as detailed in ansible_execution.md
    }
)
ansible.run()
```

### Via CLI
```bash
ansible-playbook -i <IP>, log.yml -e "kibana_password=..." # etc
```

---

## 6. Debugging Techniques

### Development (Antigravity Console)
*   Run scripts using: `bench --site [site] run-python-script manual_log_run.py`.
*   Use `print()` to see output directly in the console.
*   Use `frappe.errprint(value)` for visibility in multi-threaded contexts.

### Production
*   **Logging**: Use `frappe.logger("name").info("message")`. View at `~/frappe-bench/logs/name.log`.
*   **Error Log UI**: Use `frappe.log_error(message, title)` to see entries in the Frappe **Error Log** list.
*   **Tailing Logs**:
    *   `tail -f ~/frappe-bench/logs/worker.log` (Background jobs/Ansible).
    *   `tail -f ~/frappe-bench/logs/frappe.log` (General events).
*   **Live Console**: Use `bench --site [site] console` for interactive data inspection.

---

### Important Notes
*   **Idempotency**: Running [log.yml](file:///workspace/development/frappe-bench/apps/press/press/playbooks/log.yml) multiple times is safe. Ansible will only change what is necessary.
*   **UI Sync**: If you run Ansible manually from the CLI, the Log Server status in Press might still show "Pending". Triggering a run from the UI (even if it does nothing) will update the database status to "Active".
