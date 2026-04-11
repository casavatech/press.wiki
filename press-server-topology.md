# Press Infrastructure Topology: The Architect's Breakdown

That is a solid, comprehensive list. What you are looking at is the anatomy of a distributed, multi-tenant SaaS orchestration engine. Beneath the Frappe framework, Press relies on a heavily segmented architecture to ensure scalability and adhere to the NSPF (No Single Point of Failure) mandate. 

## Layer 1: The Control Plane
This is the brain of the operation. These servers orchestrate the lifecycle of everything else.
* **1. Press Server:** The primary orchestration control plane. It runs the Press logic (built on Frappe itself) and manages the central database of all Sites, Benches, User Deployments, and API instructions to the underlying AWS/virtualized infrastructure.
* **13. Self Hosted Server:** A generic compute node provisioned and attached to Press, but physically/logically housed outside the main Press cloud infrastructure. Usually used by enterprises who want Press to orchestrate their UI/Benches, but want the physical EC2/compute instances running in their own private AWS VPC.

## Layer 2: The Data Plane (State & Persistence)
Stateless applications are easy; stateful applications are hard. This layer manages the persistent truth.
* **3. Database Server:** Dedicated, highly-optimized MariaDB/Aurora nodes. They handle the "chatty" InnoDB query profiling required by the Frappe framework. In a proper architecture, these are Multi-AZ instances, never single nodes.
* **5. NFS Server (Network File System):** Frappe relies heavily on file uploads (`/sites/site_name/public/files/`). Because your Benches might scale horizontally across multiple instances, they all need to mount an NFS Server (like AWS EFS) so that an invoice PDF uploaded on Worker A can be downloaded later from Worker B.
* **4. Registry Server:** The private Docker Container Registry. When your Build Server finishes compiling a new deployment image (Frappe + your custom apps), it pushes the image here. The proxy and bench nodes pull from this registry during deployment.

## Layer 3: Edge & Networking (Routing & Access)
This is where external traffic hits the architecture before hitting the application.
* **2. Proxy Server:** The Layer 7 entry point (usually Nginx/Traefik). It terminates SSL, looks at the incoming Host header containing the domain (`tenant1.casava.tech`), and routes the HTTP request to the correct internal Bench node holding that specific Site.
* **6. NAT Server (Network Address Translation):** Sits in the public subnet. All of your internal Benches and Database Servers reside in private subnets with no public IPs for security. When a private Bench needs to reach out to the internet (e.g., to send an email via SendGrid, or hit a webhook webhook), traffic routes out through the NAT Server.
* **11. Bastion Server (Jump Host):** The heavily locked-down "front door" for SSH access. DevOps engineers SSH into the Bastion, and from there, jump into the private servers for terminal troubleshooting. Direct SSH to a Database Server is structurally prohibited.

## Layer 4: The Observability Stack (Telemetry)
If you can't see it, you can't fix it. These servers absorb the chaos and make it readable.
* **7. Log Server:** Aggregates unstructured standard output (stdout), Nginx access logs, and Frappe error logs (typically an ELK stack: Elasticsearch, Logstash, Kibana). Crucial for diagnosing Layer 7 application errors across a cluster.
* **8. Monitor Server:** Tracks cluster health using time-series metrics metrics (Prometheus/Grafana). Monitors the "Golden Signals": CPU saturation, RAM usage, Gunicorn worker utilization, and Redis queue lengths.
* **9. Trace Server:** Deep application performance monitoring (APM or OpenTelemetry). Traces exactly how many milliseconds Frappe took to parse a specific Python function or database query, helping pinpoint performance bottlenecks in a specific API call.
* **12. Analytics Server:** Typically separated from operational monitoring, this handles business-intelligence telemetry (e.g., how many new sites were created this week, compute cost aggregation).

## Layer 5: Utility Layer
* **10. Code Server:** This runs the web-based IDE (VS Code server). It allows developers to spin up a browser-based coding environment that is pre-connected into an ephemeral Frappe Bench, allowing them to test code changes securely without destroying local development environments.

---

> "You don't put all these services on a single massive machine. A single machine failure takes down everything. By segmenting the Proxy from the Log Server, and the Database from the Press orchestration plane, a spike in application traffic might slow down the Proxy, but it won't crash your Log Server, allowing you to actually diagnose the issue. That is resilient design."
> — **The Architect**
