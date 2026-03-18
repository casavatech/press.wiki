# Bastion Server Architecture Guide

A Bastion server (also known as a jump host) is a secure and hardened gateway used to provide access from external networks (like the Press control plane) to internal, private networks (like database or application clusters). 

In Frappe Press, the Bastion host plays a fundamental role in maintaining a strong security posture by keeping internal application nodes completely off the public internet, ensuring all SSH configuration traffic passes through a unified, auditable proxy.

---

## 1. Components of the Bastion Implementation

The Bastion Server architecture in Press is composed of several key components working together:

### A. The `Bastion Server` DocType
The `Bastion Server` Doctype acts as the single source of truth for connection parameters for the jump host.
* **Path**: [press/press/doctype/bastion_server/bastion_server.json](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/bastion_server/bastion_server.json)
* **Key Fields**: [hostname](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#3523-3533), [ip](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#1137-1149), [ssh_user](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2137-2141), [ssh_port](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2142-2146), [frappe_public_key](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#2147-2163), and `root_public_key`.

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

### D. The Backend SSH Proxy Deployment (Optional Advanced Setup)
While you can supply your own manual Bastion, Press can actively deploy and manage Bastion capabilities via a Dockerized SSH proxy leveraging an SSH Certificate Authority. This is typically deployed onto a **Proxy Server** node.

1. **The SSH Certificate Authority ([ssh_certificate_authority.py](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/ssh_certificate_authority/ssh_certificate_authority.py))**:
   Press creates an `SSH Certificate Authority` DocType that generates a secure RSA-4096 CA key pair ([ca](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#3423-3434) and `ca.pub`).
2. **Building the Docker Image**:
   Press provisions a specialized Ubuntu-based Docker image ([press/docker/ssh_proxy/Dockerfile](file:///workspace/development/frappe-bench/apps/press/press/docker/ssh_proxy/Dockerfile)). During the build:
   - The `ca.pub` key is baked into the image.
   - A highly restricted [sshd_config](file:///workspace/development/frappe-bench/apps/press/press/docker/ssh_proxy/sshd_config) is applied. It disables passwords, root login, agent forwarding, X11 forwarding, and port forwarding, while enforcing `TrustedUserCAKeys /etc/ssh/ca.pub`.
3. **Deployment ([ssh_proxy.yml](file:///workspace/development/frappe-bench/apps/press/press/playbooks/ssh_proxy.yml))**:
   The `Proxy Server` DocType runs the [setup_ssh_proxy()](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/proxy_server/proxy_server.py#162-168) method. This executes an Ansible playbook that spins up the container, mapping host port `2222` to the container's port `22`.
   Instead of distributing static, permanent public keys to authorized users, Press uses the CA's private key to sign **short-lived, ephemeral certificates**. When a user connects to the Bastion, `sshd` verifies their certificate against the trusted `ca.pub`. This completely eliminates static key sprawl.

### E. How to Configure and Deploy the Backend SSH Proxy

If you want Press to deploy this containerized SSH proxy for you, follow these steps:

1. **Configure Docker Registry Settings**
   Go to **Press Settings** > **Registry & Automation**. Ensure your Docker registry details are configured (`docker_registry_url`, `docker_registry_namespace`, `docker_registry_username`, `docker_registry_password`). Press will need to push the proxy image here.
2. **Create the Certificate Authority**
   Go to the **SSH Certificate Authority** list and create a new record. Press will generate the [ca](file:///workspace/development/frappe-bench/apps/press/press/press/doctype/server/server.py#3423-3434) and `ca.pub` files for you.
3. **Build the Image**
   On the new SSH Certificate Authority document, click the **Build Image** button via the Actions/Menu. Press will build the specialized Ubuntu Docker image and push it to your registry.
4. **Link and Deploy to a Proxy Server**
   Go to an existing **Proxy Server** document.
   - Set the **SSH Certificate Authority** link field to the CA you just created.
   - Click **Actions > Setup SSH Proxy**.
   - Press will run the [ssh_proxy.yml](file:///workspace/development/frappe-bench/apps/press/press/playbooks/ssh_proxy.yml) playbook, which pulls the image and starts the container on port `2222`. Your Proxy server now functions as a Bastion host!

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

---

## 4. Public IP Requirements and Subnet Architecture

When designing a production Frappe Press cluster, it is crucial to understand which components require public internet exposure (Public IPs) and which can remain entirely private.

### The Standard Architecture (Private Networking)

In a robust setup using a Bastion:

1. **Public Subnet (Must Have Public IPs)**:
   * **Proxy Server**: Its primary job is to run Nginx, acting as the Reverse Proxy for all websites. Because it must receive global web traffic (`HTTP/HTTPS` on ports 80/443) from end-users, it must have a Public IP and Public DNS records.
   * **Bastion Server**: Its job is to handle administrative SSH configuration traffic from the Press Control Plane. Because the Press Control Plane connects over the internet (port 22 or 2222), the Bastion Server must also have a Public IP. Access should be restricted via firewall solely to the Press Control Plane IP. *Note: If a Proxy Server doubles as the Bastion host via the backend deployment option (1.D), these form a single public-facing component.*

2. **Private Subnet (No Public IPs Required)**:
   * **Application Servers**: Serve Frappe worker and web processes.
   * **Database Servers**: Run MariaDB/Redis.
   * **NFS Servers**: Handle shared network storage.
   * *All of these backend servers are completely invisible to the internet.* 

**How Traffic Flows**:
* **Web Traffic**: End user -> Public Proxy Server (Nginx) -> Private Application Server (Gunicorn).
* **Setup/Admin Traffic**: Press Control Plane -> Public Bastion Server -> Private Application/Database Server (via SSH Tunnel).
