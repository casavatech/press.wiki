# Running the Log Server Ansible Playbook

The [log.yml](file:///workspace/development/frappe-bench/apps/press/press/playbooks/log.yml) playbook is responsible for setting up Elasticsearch, Kibana, Nginx, and the Press Agent on a dedicated Log Server. You can run this playbook either programmatically via Python or manually via the command line.

## Prerequisites

The playbook is located at:
[/workspace/development/frappe-bench/apps/press/press/playbooks/log.yml](file:///workspace/development/frappe-bench/apps/press/press/playbooks/log.yml)

It requires several variables to be passed. Most of these are typically fetched from the `Log Server` document in Press.

## 1. Programmatic Execution (Python)

If you are within a Frappe environment (e.g., `bench console` or a whitelisted method), you can use the built-in [Ansible](file:///workspace/development/frappe-bench/apps/press/press/runner.py#165-290) runner class.

```python
import frappe
from press.runner import Ansible

# Fetch your Log Server document
log_server = frappe.get_doc("Log Server", "your-log-server-name")

# Prepare passwords and certificates
agent_password = log_server.get_password("agent_password")
kibana_password = log_server.get_password("kibana_password")
monitoring_password = log_server.get_password("monitoring_password")

# Get TLS Certificate
certificate_name = frappe.db.get_value(
    "TLS Certificate", {"wildcard": True, "domain": log_server.domain}, "name"
)
certificate = frappe.get_doc("TLS Certificate", certificate_name)

# Initialize the Ansible runner
ansible = Ansible(
    playbook="log.yml",
    server=log_server,
    user="root", # or use log_server._ssh_user()
    port=22,     # or use log_server._ssh_port()
    variables={
        "server": log_server.name,
        "workers": 1,
        "domain": log_server.domain,
        "log_server": log_server.name,
        "agent_password": agent_password,
        "agent_repository_url": "https://github.com/frappe/agent",
        "kibana_password": kibana_password,
        "monitoring_password": monitoring_password,
        "private_ip": log_server.private_ip,
        "certificate_private_key": certificate.private_key,
        "certificate_full_chain": certificate.full_chain,
        "certificate_intermediate_chain": certificate.intermediate_chain,
    },
)

# Run the playbook
play = ansible.run()

if play.status == "Success":
    print("Log Server setup completed successfully!")
else:
    print(f"Log Server setup failed. Check Ansible Play: {play.name}")
```

## 2. Manual Execution (CLI)

To run it directly from the terminal, you can use `ansible-playbook`. Note that you will need to provide all variables as extra vars.

```bash
# Navigate to the press application directory
cd /workspace/development/frappe-bench/apps/press/press/playbooks

# Run the playbook
ansible-playbook -i <LOG_SERVER_IP>, log.yml \
  -u root \
  -e "server=logserver.example.com" \
  -e "domain=example.com" \
  -e "log_server=logserver.example.com" \
  -e "agent_password=your_agent_password" \
  -e "kibana_password=your_kibana_password" \
  -e "monitoring_password=your_monitoring_password" \
  -e "private_ip=10.0.0.5" \
  -e "agent_repository_url=https://github.com/frappe/agent" \
  -e "workers=1" \
  --extra-vars "@/path/to/certs.json"
```

> [!TIP]
> Since certificate content contains newlines, it is often easier to pass them via a JSON file using `--extra-vars "@file.json"`.

### Example `certs.json`:
```json
{
  "certificate_private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----",
  "certificate_full_chain": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
}
```

## Important Note on Roles
The [log.yml](file:///workspace/development/frappe-bench/apps/press/press/playbooks/log.yml) playbook depends on various roles located in `/workspace/development/frappe-bench/apps/press/press/playbooks/roles/`. Ensure your Ansible configuration includes this path.
