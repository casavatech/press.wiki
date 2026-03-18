# Bastion Server Architecture Guide

A Bastion server (also known as a jump host) is a secure and hardened gateway used to provide access from external networks (like the Press control plane) to internal, private networks (like database or application clusters). 

In Frappe Press, the Bastion host plays a fundamental role in maintaining a strong security posture by keeping internal application nodes completely off the public internet, ensuring all SSH configuration traffic passes through a unified, auditable proxy.

---

## 1. Components of the Bastion Implementation

The Bastion Server architecture in Press is composed of several key components working together:

### A. The `Bastion Server` DocType
The `Bastion Server` Doctype acts as the single source of truth for connection parameters for the jump host.
* **Path**: [press/press/doctype/bastion_server/bastion_server.json](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/bastion_server/bastion_server.json)
* **Key Fields**: [hostname](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#3523-3533), [ip](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2802-2809), [ssh_user](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2137-2141), [ssh_port](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2142-2146), [frappe_public_key](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2147-2163), and `root_public_key`.

### B. The Server-to-Bastion Link
Every target server in Press (defined by [Server](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2376-3482), `Database Server`, or `Proxy Server` DocTypes) includes a `bastion_server` link field. This tells Press that the server is inaccessible directly and must be managed via the linked Bastion.
* **Path**: [press/press/doctype/server/server.py](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py)
```python
	@property
	def bastion_host(self):
		if self.bastion_server:
			return frappe.get_cached_value(
				"Bastion Server", self.bastion_server, ["ssh_user", "ssh_port", "ip"], as_dict=True
			)
		return frappe._dict()
```
*Note: In [server.py](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py), the [bastion_host](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2330-2337) property dynamically looks up the cached IP, user, and port of the associated Bastion Server DocType for the runner.*

### C. The Ansible Runner Integration
When Press needs to run playbooks (e.g., `install_nfs.yml`, `update_app.yml`), it invokes its internal [Ansible](file:///workspace/development/frappe-bench/apps/press/press/runner.py#165-290) class runner ([press/runner.py](file:///workspace/development/frappe-bench/apps/press/press/runner.py)). The runner explicitly checks if the target server has a [bastion_host](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2330-2337) configured.

If present, the runner constructs an SSH `ProxyCommand`. This is standard SSH tunneling functionality that transparently proxies the connection from the Press worker directly to the private node.
* **Path**: [press/runner.py](file:///workspace/development/frappe-bench/apps/press/press/runner.py)
```python
	def _get_ssh_proxy_commad(self, server):
		proxy_command = None
		if hasattr(self.server, "bastion_host") and self.server.bastion_host:
			proxy_command = f'-o ProxyCommand="ssh -W %h:%p \
					{server.bastion_host.ssh_user}@{server.bastion_host.ip} \
						-p {server.bastion_host.ssh_port}"'

		return proxy_command
```

### D. The Backend SSH Proxy Deployment (Optional)
While you can supply your own manual Bastion, Press can also actively deploy and manage Bastion capabilities via a Dockerized SSH proxy leveraging an SSH Certificate Authority.
* **Path**: [press/press/doctype/proxy_server/proxy_server.py](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/proxy_server/proxy_server.py)
```python
	def _setup_ssh_proxy(self):
        # ... fetch settings and cert authority details
		try:
			ansible = Ansible(
				playbook="ssh_proxy.yml",
				server=self,
				user=self.ssh_user or "root",
				port=self.ssh_port or 22,
# ...
```
* This executes the [ssh_proxy](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/proxy_server/proxy_server.py#162-168) Ansible role which creates a mapping for port `2222:22` on the proxy server for secure, containerized jump access.

---

## 2. Example: How Press Deploys a Site via Bastion

Let's walk through what happens when Press installs a bench on a private application server:

1. **Resolution**: You click "New Site" in the Press dashboard for an Application Server (`app-01`).
2. **Bastion Check**: The [Ansible](file:///workspace/development/frappe-bench/apps/press/press/runner.py#165-290) runner in Press evaluates `app-01`.
3. **Property Lookup**: The runner calls the [bastion_host](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2330-2337) property on `app-01`. It finds a link to `bastion-alpha`. It fetches the IP (`203.0.113.50`), port (`22`), and user ([frappe](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2147-2163)) for `bastion-alpha`.
4. **Command Construction**: The runner builds the Ansible execution context, injecting the `ProxyCommand`: 
   `ssh -W %h:%p frappe@203.0.113.50 -p 22`
5. **Execution**: The Press control plane initiates an SSH connection to `203.0.113.50`. Once connected, the Bastion *proxies* the traffic directly to the private IP of `app-01`. 
6. **Result**: Ansible executes its bench setup scripts on `app-01` over the secure tunnel as if it were connected directly.

---

## 3. Key Findings

* **Minimal Attack Surface**: Only the `Bastion Server` needs a public IP address or exposure to the Press control plane. The entire cluster (databases, caches, app nodes) can be in isolated Virtual Private Clouds (VPCs).
* **Native SSH Integration**: By leveraging standard SSH `ProxyCommand` arguments built right into the Python-based Runner, Frappe ensures no custom networking software or VPNs are strictly required to configure private infrastructure.
