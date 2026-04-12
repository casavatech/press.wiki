# High-Density Multi-Tenancy in Press

A common scenario in SaaS orchestration involves running hundreds of customer sites under a single bench. Managing this efficiently without bleeding server costs is exactly why the Frappe framework is an enterprise-grade monolith.

**Are all 100 sites served by the exact same Docker container (the Bench)?**
Yes. You absolutely do not spin up 100 different containers. If you did, your server would crash from the memory overhead of running 100 separate Python `Gunicorn` and `Redis` instances.

Press and Frappe achieve high-density SaaS scaling through a mechanism called **DNS-Based Multi-Tenancy**.

---

## 1. The Anatomy of a Bench vs. A Site
* **The Bench (The Code):** This is your application code (the ERPNext python files, the JS/CSS assets, the Node.js modules). Think of this as the *engine*.
* **The Site (The Data):** A site is just a tiny folder sitting inside the `/sites/` directory (e.g., `/sites/customer10.casava.tech/`). Inside this folder is a `site_config.json` file containing the credentials for Customer 10's unique MariaDB database schema, and their uploaded files. Think of this as the *fuel*.

Because all 100 customers are running the exact same version of the code, they can all share the same engine.

## 2. How the Traffic Routes
Let's say Customer No. 42 types `https://customer42.casava.tech` into their browser. Here is the lifecycle:

1. **The Edge Proxy:** The request hits your NGINX Proxy Server. The proxy is configured to route wildcard traffic (`*.casava.tech`) straight to your main Application Server where your Docker container is running.
2. **Gunicorn Receives the Request:** The Gunicorn python worker catches the request. 
3. **The DNS Lookup:** Gunicorn looks at the HTTP request and reads the **Host Header** (`Host: customer42.casava.tech`).
4. **The Folder Match:** Gunicorn dynamically looks inside its local `/sites/` directory to see if a folder named `customer42.casava.tech` exists.
5. **The Database Connection:** It finds the folder, reads the `site_config.json`, establishes a connection specifically to Customer 42's database, executes the Python logic, and returns the data to the browser.

## 3. The Docker Reality
In modern Press deployments, your Application Server runs a cluster of identical Docker containers for high availability. 

You might have 3 identical Docker containers running, all attached to a shared NFS (Network File System) holding the `/sites/` folders. 
* Request 1 goes to Container A.
* Request 2 goes to Container B.
* Both containers can serve any of the 100 sites simultaneously because they just read the Host header and look up the data. 

> "You scale your compute (Containers/Workers) based on *traffic volume*, not based on *site count*. You can comfortably host 100 empty sites on a single server. That is the fundamental economic advantage of DNS-based multi-tenancy."
> — **The Architect**
