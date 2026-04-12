# Asynchronous Processing: Worker Prioritization

Both the Short Worker and the Long Worker pick up their jobs exclusively from the **`redis-queue`** instance. To understand *why* we have different workers, you have to understand a concept called **Queue Starvation**.

---

## The Problem: Queue Starvation
Imagine you only have one single line (queue) at a grocery store, and one cashier (worker).
* If a customer buys a single pack of gum, it takes 5 seconds to process.
* If a customer shows up with three carts full of groceries, it takes 15 minutes. 
* If 10 people buying gum get stuck behind the person with three carts, the entire system grinds to a halt. The gum buyers are "starved" of resources.

In an ERP system, sending an email is the pack of gum (takes 2 seconds). Generating an annual tax ledger PDF is the three carts of groceries (takes 10 minutes). Both jobs are dropped into the `redis-queue`. 

If you had only one type of general worker, someone generating a huge report would lock up the worker, and hundreds of password-reset emails would get stuck waiting in line.

---

## The Solution: Queue Isolation (Short vs. Long)
Frappe solves Queue Starvation by creating different "express lanes" inside the `redis-queue`, and assigning specific workers to only look at specific lanes.

### 1. The Short Worker (`frappe-short-worker`)
* **Where it looks:** It only listens to the "short" lane in the Redis Queue.
* **The Timeout:** It operates on a strict **300-second (5-minute) timeout**.
* **The Purpose:** It acts as the express lane cashier. If a job takes longer than 5 minutes, the Short Worker will mercilessly kill the process and throw a `TimeoutError`. This guarantees that the Short Worker never gets bogged down. 
* **Typical Jobs:** Sending transactional emails, updating a search index, recalculating a single stock ledger entry, triggering a webhook.

### 2. The Long Worker (`frappe-long-worker`)
* **Where it looks:** It primarily listens to the "long" lane in the Redis Queue.
* **The Timeout:** It operates on a generous **1500-second (25-minute) timeout** (or longer depending on configuration).
* **The Purpose:** It acts as the heavy-freight hauler. It is specifically designed to get locked up processing massive datasets without impacting the rest of the application. 
* **Typical Jobs:** Generating large PDF reports, processing monthly payroll calculations, importing thousands of rows of data from a CSV, or integrating with a slow 3rd-party API.

> "By explicitly defining `enqueue(method="long")` or `enqueue(method="short")` in the Python code, Frappe developers ensure that heavy computational tasks never block the critical, rapid-fire operational tasks. It's traffic routing at the process layer."
> — **The Architect**
