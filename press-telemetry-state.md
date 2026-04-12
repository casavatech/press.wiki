# Process Telemetry & State Management

## 1. Bench Telemetry Analysis

When you execute `supervisorctl status`, you are looking at the absolute heartbeat of a Frappe environment. It proves that Supervisor is actively babysitting the entire cluster of background processes required to keep the server alive. 

### The Caching & Message Brokers (`frappe-bench-redis`)
* **`frappe-bench-redis-cache`:** The high-speed memory cache. Instead of slamming the database for every click, Frappe stores frequently accessed data here in RAM. 
* **`frappe-bench-redis-queue`:** The central message broker. When a user executes a heavy event, Frappe drops a "Task" into this queue and immediately returns a success message to the UI. The background workers pick it up from here.

### The Web Server (`frappe-bench-web`)
* **`frappe-bench-frappe-web`:** This is **Gunicorn**, the Python WSGI server. It is actively listening for incoming HTTP requests forwarded by your NGINX proxy, processing the logic, and returning the HTML/JSON data back to the browser. 

### The Asynchronous Engine (`frappe-bench-workers`)
* **`frappe-bench-frappe-schedule`:** The centralized cron dispatcher. It wakes up every minute, checks the database for any scheduled events, and drops those tasks into the Redis Queue for execution.
* **`frappe-bench-frappe-short-worker-0`:** The sprinter. This Python worker constantly polls the Redis Queue looking for lightweight tasks (like sending a single email) that need to be executed immediately with a strict timeout.
* **`frappe-bench-frappe-long-worker-0`:** The heavy lifter. It handles massive background tasks (like General Ledger generation) that would otherwise freeze the system. Operating on a separate queue ensures the short-worker remains free to send rapid emails without getting blocked. 

---

## 2. Separation of State: Redis

Why do we burn extra RAM to run two separate Redis instances instead of combining them? Because combining them violates the structural integrity of the application due to differing **Eviction Policies**.

### The Eviction Policy Conflict
Redis operates entirely in RAM. When RAM gets full, Redis has to decide what to do based on its Eviction Policy. 
* **The Cache (`redis-cache`):** This data is ephemeral. It runs with an eviction policy called `allkeys-lru` (Least Recently Used). If the RAM fills up, Redis quietly deletes the oldest cache data to make room for new data.
* **The Queue (`redis-queue`):** This data represents actual business logic (e.g., specific tasks). It runs with a strict `noeviction` policy. If the RAM fills up, we absolutely **cannot** let Redis silently delete the oldest task. That would result in silent data loss.

If merged, you would either have to let your queue delete critical background jobs, or force your cache to crash the server when full. 

### The Single-Threaded Bottleneck
Redis is phenomenally fast, but single-threaded. By splitting them, a massive spike in background jobs (Queue) cannot physically execute a thread lock that impacts the latency of user interface caching (Cache).

---

## 3. The Chain of Command (Layer 0 to Layer 7)

When you run `systemctl status supervisor`, you are looking at the same processes but from **Layer 0 (the Linux OS)**. 

### The Hierarchy
1. **`systemd`:** When the physical server boots up, Linux starts `systemd`. It is the absolute master of the OS. 
2. **`supervisord`:** Systemd keeps the Supervisor daemon alive.
3. **The CGroup (Process Tree):** Supervisor then spawns and babysits the Frappe processes.

Looking closely at the process tree reveals the architecture:
* **Distinct Redis Servers:** You will literally see two separate `/usr/bin/redis-server` executables running on ports `13000` (cache) and `11000` (queue).
* **Gunicorn Master/Worker Architecture:** The main Gunicorn web server receives start arguments like `-b 127.0.0.1:8000` and `-w 5`. The `-w 5` flag tells Gunicorn to spin up **5 separate Web Workers**. Directly beneath that parent process, you will see exactly 5 child Web Workers spawned. If 5 different users click "Save Invoice" at the exact same millisecond, Gunicorn hands one request to each worker, processing the logic concurrently.

> "Linux keeps Supervisor alive. Supervisor keeps Gunicorn alive. Gunicorn keeps the Python workers alive to serve your users simultaneously without blocking. Welcome to enterprise infrastructure."
> — **The Architect**
