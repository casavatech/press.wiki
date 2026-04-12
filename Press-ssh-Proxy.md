# Infrastructure Security: The SSH Proxy

Exposing raw OS-level SSH directly to the internet—or handing out root keys to application developers—is a catastrophic security vulnerability waiting to happen. 

That is exactly why an **SSH Proxy** exists in a multi-tenant orchestration architecture like Press. 

In a cloud environment, you might have twenty different customer instances (Benches) running on a single physical server (`f1.casava.tech`). If a developer needs terminal access to run a `bench update` or troubleshoot their specific customer site, how do you let them in without giving them the keys to the entire server?

Here is the purpose of an SSH Proxy, grouped by architectural principles:

---

## 1. Reverse Proxy for Terminal Access (Routing)
Just as NGINX routes HTTP web traffic (`http://`) to the correct internal server based on the domain name, an **SSH Proxy** routes SSH terminal traffic (`tcp/22`) to the correct internal Bench based on the user's key or username. 

When a developer types `ssh bench-1234@ssh.casava.tech`, the SSH Proxy catches the connection, authenticates it, and tunnels the session directly into the specific, isolated environment (e.g., a Docker container) that `bench-1234` lives in. 

## 2. Zero-Trust Isolation (Security)
By using an SSH Proxy, you enforce absolute Layer 0 security boundaries. The developer gets an interactive terminal window, but they are dropped into a "chrooted" jail or heavily isolated container. 

They **can**:
* See their specific Frappe files, custom apps, and environment variables.
* Run standard `bench` CLI commands.

They **cannot**:
* See the files of the 19 other tenants on that same server.
* Execute root-level OS commands (`apt-get install`, `systemctl`).
* Read the master `nginx.conf` or `supervisor.conf` files that run the cluster.

## 3. Auditing & Access Control
When you funnel all terminal access through a central SSH Proxy, you maintain a single point of audibility. 

The Press control plane can instantly revoke a developer's SSH key universally across the entire cluster without having to log into 50 different servers to manually delete their `authorized_keys` file. If someone drops a production database from the CLI, the SSH Proxy logs exactly which key initiated the connection.

> "The SSH proxy gives developers the command-line tools they need to do their jobs, while completely sandboxing them from the underlying AWS infrastructure."
> — **The Architect**
