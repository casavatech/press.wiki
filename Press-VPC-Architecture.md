# Press VPC Architecture: Layer 3 & 4 Hardening

If you leave servers running in a default VPC with Public IPs, your infrastructure will be compromised by automated botnets within 48 hours. 

In a production Press environment, security is enforced at the network routing layer (AWS VPC Subnets) and the firewall layer (Security Groups). Your goal is to **minimize the attack surface** so that the internet can only physically "see" Edge services. Everything else is completely submerged in a private, non-routable subnet.

Here is the recommended AWS VPC configuration for an 8-node Press cluster:

---

## Phase 1: Subnet Segmentation

### 🌐 The Public Subnet (DMZ / Internet Facing)
These servers require Public IP (`Elastic IP`) addresses because they are designed to interact directly with the open internet.

* **Proxy Server (n1):** Needs a public IP to receive HTTP/HTTPS web traffic on ports 80 and 443. 
* **NAT Server (t1):** Needs a public IP. It sits on the edge so your internal private servers can browse the internet (e.g., to run updates) without being exposed themselves.
* **Bastion Server (b1):** Needs a public IP so your DevOps team can SSH in. *(Rule: Lock this down to the static IPs of your corporate VPN).*
* **Press Server (1):** When hosting the SSH Proxy, it needs a public IP so developers can SSH (`Port 22`) into the control plane to be routed to their Benches.

### 🚷 The Private Subnet (Air-Gapped)
These servers must **NOT** have Public IPs. If an attacker tries to ping them from the outside, the routing table literally does not exist.

* **Application Server (f1):** It serves HTTP to instances, but it should only receive traffic forwarded from the Proxy (n1).
* **Database Server (m1):** Completely dark to the outside world.
* **Monitor Server (a1):** Only needs to pull telemetry from internal nodes.
* **Log Server (l1):** Only receives log streams from internal nodes.

---

## Phase 2: Security Group Configuration (Zero-Trust)

Even within the internal network, default behavior should be `DENY ALL`. You only open specific ports between specific instances.

### Edge Components
* **Proxy (n1):**
  * `Ingress`: Port 80, 443 (Source: `0.0.0.0/0` - The World)
  * `Egress`: All HTTP traffic to the App Server (f1) security group on Port 8000.
* **Bastion (b1):**
  * `Ingress`: Port 22 (Source: `YOUR_OFFICE_IP_CIDR` only. Never `0.0.0.0/0`)
  * `Egress`: Port 22 strictly to the Private Subnet servers.
* **Press / SSH Proxy (1):**
  * `Ingress`: Port 80, 443 (Dashboard), Port 22 (Developer SSH tunneling).
  * `Egress`: Port 22 into Application server (f1), Port 3306 into Database (m1) for migrations.

### Backend Components
* **Application Server (f1):**
  * `Ingress`: Port 8000/HTTP (Source: **Proxy n1 ONLY**).
  * `Ingress`: Port 22 (Source: **Press Server 1 & Bastion b1 ONLY**).
  * `Egress`: Port 3306 directly to Database (m1). Default route (`0.0.0.0/0`) points to the NAT Gateway (t1).
* **Database Server (m1):**
  * `Ingress`: Port 3306 (Source: **Application Server f1 & Press Server 1 ONLY**).
  * `Egress`: None. Block outbound internet access so compromised DBs cannot exfiltrate data.
* **Monitor/Log Servers (a1, l1):**
  * `Ingress`: Port 9090 (Prometheus), 9200 (Elastic), etc. (Source: **Private Subnet ONLY**).

> "Lock down the routing, segment the subnets. If they can't route to it, they can't hack it."
> — **The Architect**
