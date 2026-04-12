# Resource Management: 100 Sites vs. 8GB RAM / 2 vCPU

Running 100 sites on a single **f1** server with **8GB RAM and 2 vCPUs** seems impossible at first glance, but in the Frappe/Press universe, it is a standard "high-density" configuration. 

The secret lies in **Resource Statistical Multiplexing**.

---

## 1. Idle Sites Consume "Near-Zero" Resources
If you have 100 sites but only 3 customers are actually logged in, the other 97 sites are effectively "asleep."
* **No Processes Per Site:** There is no dedicated "Customer 42" process running. 
* **Database Footprint:** 100 MariaDB databases on your **m1** server take up some disk space and a bit of RAM for the schema buffer, but on your **f1** (Application Server), they consume **zero** CPU until a request arrives.
* **Shared Engine:** All 100 sites share the exact same 5 Gunicorn workers and 3 Redis workers.

## 2. The Shared Worker Model
In your `systemctl status supervisor` output, we saw **5 Gunicorn workers**. 
* These 5 workers are the only things that can "compute" Python logic.
* Whether you have 1 site or 1,000 sites, you still only have 5 workers.
* If Customer A makes a request, Worker #1 handles it. If Customer B makes a request a millisecond later, Worker #2 handles it.
* Once Worker #1 finishes Customer A's request, it is immediately available for Customer C. 

**The Limitation:** Your 8GB RAM is mostly consumed by the OS, the Docker overhead, and the 5 Gunicorn workers (approx 200MB - 500MB each). This leaves plenty of headroom for Redis and other utilities.

## 3. Dealing with RAM: Gunicorn Worker Recycling
Python (and Frappe) can exhibit "memory bloat" over time. If a worker processes 1,000 complex reports, it might grow from 200MB to 1GB.
* **The Solution:** Press configures Gunicorn with `--max-requests 5000`. 
* After a worker handles 5,000 requests, Gunicorn kills it and starts a fresh, "thin" worker. This keeps your 8GB RAM usage stable even with 100 tenants.

## 4. The "Breaking Point": Concurrent Hits
The bottleneck isn't the **number of sites**, it's the **number of concurrent active users**.
* If all 100 customers hit the "Login" button at the exact same second, your 5 Gunicorn workers will get overwhelmed. 
* Requests will stay in the NGINX queue waiting for a free worker. Users will see a 2-3 second delay.
* Once the initial "storm" passes, the 5 workers will clear the queue and the server will return to normal.

## 5. Summary of the 8GB/2vCPU Capacity
For a standard boutique SaaS (where customers are sporadically active), this server can easily handle:
* **Sites:** 100 - 150
* **Concurrent Requests:** 5 - 10 per second
* **Active Background Jobs:** 2 - 3 (Short/Long workers)

> "Infrastructure is about averages. We don't build a 100-lane highway for 100 cars; we build a 5-lane highway and manage the traffic lights. 8GB is plenty of asphalt for 100 sites if the traffic is managed by Press."
> — **The Architect**
