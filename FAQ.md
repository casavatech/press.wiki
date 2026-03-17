
# FAQ



## 1. Ansible Fails with "HTTP Error 308: Permanent Redirect"

This error occurs when an Ansible playbook attempts to download a resource (like `ca.pub`) from an outdated URL (e.g., `frappecloud.com`) that now requires a secure redirect, but the environment's Python or Ansible configuration isn't handling the redirect correctly.

### The Problem

When upgrading the system to **Python 3.11**, the default `python3-apt` and related libraries often break because they were compiled for Python 3.10. This prevents Ansible from managing packages or handling certain web requests properly.

### How to Fix: Upgrade Python and Rebuild `python3-apt`

If the symlink method mentioned in Section 5 does not work, you must manually build the `python3-apt` module to match your new Python version.

#### Step 1: Update System Python Alternatives

Ensure Python 3.11 is installed and set as the primary selection:


```bash
sudo apt install python3.11 python3.11-venv python3.11-dev -y
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 1
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.11 2

# Select Python 3.11 if prompted
sudo update-alternatives --config python3
```

#### Step 2: Build `python3-apt` from Source

Since the pre-compiled Ubuntu package may still target 3.10, compile it for 3.11:


```bash
# Install build dependencies
sudo apt build-dep python3-apt
apt source python3-apt
cd python3-apt-*/

# Build and install for Python 3.11
python3.11 setup.py build
python3.11 setup.py install --user
```

#### Step 3: Verify the Fix

Run your Ansible playbook (e.g., the SSH certificate playbook) using the bench environment to confirm the 308 redirect and module errors are resolved:


```bash
source /home/press/frappe-bench/env/bin/activate
ansible-playbook /home/press/frappe-bench/apps/press/press/playbooks/user_ssh_certificate.yml -i "[YOUR_SERVER_IP]," -u root
```



### 2. Ansible Fails with "Could not import python modules: apt, apt_pkg"

If you try to run an Ansible playbook (such as installing a certificate or schedule a build via Ansible) and it fails with an `apt_pkg` module error, this typically means:

1. You upgraded the system Python (e.g., from 3.10 to 3.11).
2. The `python3-apt` package on Ubuntu/Debian is compiled specifically for the older Python version (like 3.10).

When Python 3.11 tries to run the Ansible `apt` module, it looks for a compiled C-extension named `apt_pkg.cpython-311-x86_64-linux-gnu.so`. Since only the 3.10 version exists, it throws a `ModuleNotFoundError`.

#### Fix Option 1: Symlink the existing extensions (Quick & Simple)

You can symlink the older 3.10 extensions to have the 3.11 naming convention. They share enough ABI compatibility to work correctly for basic package management.

Run these commands on the server where Ansible is failing to execute:

```bash
# Navigate to the Python system packages directory
cd /usr/lib/python3/dist-packages/

# Link the core apt_pkg module
sudo ln -sf apt_pkg.cpython-310-x86_64-linux-gnu.so apt_pkg.cpython-311-x86_64-linux-gnu.so

# Link the apt_inst module (required for manipulating deb files)
sudo ln -sf apt_inst.cpython-310-x86_64-linux-gnu.so apt_inst.cpython-311-x86_64-linux-gnu.so


/home/frappe/agent/env/bin/python -m ensurepip --upgrade
```

To verify it worked, run:
```bash
python3.11 -c 'import apt, apt_pkg; print("ALL OK")'
```

You can also verify by running the setup essentials playbook against your server:

```bash
# Activate your venv and run the setup essentials playbook
source /home/press/frappe-bench/env/bin/activate
ansible-playbook -i "<IP_ADDRESS>," /home/press/frappe-bench/apps/press/press/playbooks/setup_essentials.yml
```

If it prints `ALL OK` or your playbook succeeds without the `apt_pkg` error, Ansible will now be able to use the `apt` module under Python 3.11.

#### Fix Option 2: Rebuild python3-apt for Python 3.11 (If symlinking doesn't work)

If the symlink approach does not resolve the issue (e.g., due to ABI incompatibility in your specific environment), you can rebuild the `python3-apt` package from source for Python 3.11.

```bash
# Install build dependencies
sudo apt build-dep python3-apt

# Get the source code
apt source python3-apt
cd python3-apt-*/                # adjust the directory name as needed

# Edit setup.py to target Python 3.11 (if necessary)
sed -i 's/python3-dev/python3.11-dev/' setup.py

# Build and install for Python 3.11
python3.11 setup.py build
sudo python3.11 setup.py install
```

This compiles the C extensions specifically for Python 3.11 and installs them into the system's Python 3.11 site-packages. After this, the `apt` module should work with Ansible.

> **Note**: Rebuilding system packages can lead to conflicts if not done carefully. The symlink method is preferred for most cases.

---


### 3. How do I fix the "fatal: detected dubious ownership in repository" (Git safe.directory) error?

**Q:** During the `bench init` step in my Docker build, it fails with a Git error about "dubious ownership" and says to add a `safe.directory`. How do I fix this?

**A:** You need to configure Git to trust the directory. Add the following line to your Dockerfile **before** the `bench init` command runs:

Dockerfile

```
RUN git config --global --add safe.directory '*'
```

---

### 4. Why does the Docker build fail with "chmod: changing permissions of '/usr/local/bin/get_cached_app.py': Operation not permitted" when installing Frappe Press?


**Answer:**  
This error occurs because the Dockerfile runs a `RUN chmod +x` command **after** switching to the `frappe` user, but the file is located in `/usr/local/bin`, which is owned by `root`. The unprivileged `frappe` user cannot change permissions on a file it doesn't own, even if the execute bit is already set.

**Why this happens in newer builds**  
- The `get_cached_app.py` script is copied into `/usr/local/bin` using a `COPY` instruction (as `root`).  
- Later in the Dockerfile, after the `USER frappe` directive, a separate `RUN chmod +x` is attempted, which fails because the `frappe` user lacks write permission to `/usr/local/bin`.

**How to fix it (permanent solution)**  
Modify the Dockerfile to set the executable permission **during the copy step**, while the build is still running as `root`. Replace:
```dockerfile
COPY get_cached_app.py /usr/local/bin/get_cached_app.py
RUN chmod +x /usr/local/bin/get_cached_app.py
```
with:
```dockerfile
COPY --chmod=0755 get_cached_app.py /usr/local/bin/get_cached_app.py
```
This ensures the file is executable immediately after copying, eliminating the need for a separate `chmod` command.

**Note:** This error is **unrelated** to the Git `safe.directory` issue (which occurs during `bench init`). It is purely a Dockerfile permission design flaw.


--- 

### 5. **Why does the agent job fail with `ERROR 2002 (HY000): Can't connect to server on 'IP' (115)`?**

**Cause:** The MySQL/MariaDB server is not reachable on the specified IP and port. Error 115 means the connection attempt timed out—typically a network/firewall issue or the server not listening on that port.

**Solution:**
- Verify the database server is running: `sudo systemctl status mariadb`
- Check which ports the server is listening on: `sudo ss -tlnp | grep mariadbd`
- Ensure the port in your site config (`db_port`) matches the actual listening port.
- Confirm firewall/security group allows inbound traffic on that port from the agent’s IP.

---

### 6. **Why do I get `ERROR 1130 (HY000): Host '...' is not allowed to connect to this MariaDB server` after opening the port?**

**Cause:** The MySQL user (e.g., `root`) is not granted access from the specific hostname or IP that the client is connecting from. MySQL performs a reverse DNS lookup and checks against the `mysql.user` table.

**Solution:**
- Grant privileges for the exact hostname or IP that appears in the error.
  ```sql
  GRANT ALL PRIVILEGES ON *.* TO 'root'@'ip-172-31-17-170.ap-south-1.compute.internal' IDENTIFIED BY 'password' WITH GRANT OPTION;
  FLUSH PRIVILEGES;
  ```
- Alternatively, disable reverse DNS lookup by adding `skip-name-resolve` under `[mysqld]` in MariaDB config (restart required). This makes MySQL treat all connections as IP-based.

---

### 7. **Why are my agent jobs stuck in "Pending" state?**

**Cause:** The background scheduler (`frappe-bench-frappe-schedule`) that polls for pending jobs is likely not running. This process is managed by `supervisor`. If it has exited, no new jobs will be picked up.

**Solution:**
- Check supervisor status: `supervisorctl status`
- Look for `frappe-bench-workers:frappe-bench-frappe-schedule` – it may show `EXITED`.
- Restart the schedule worker:
  ```bash
  supervisorctl restart frappe-bench-workers:frappe-bench-frappe-schedule
  ```
- If it exits immediately, check its log: `tail -f ~/frappe-bench/logs/schedule.error.log`
- Common fix: use full path to `bench` in supervisor config (e.g., `/home/frappe/.local/bin/bench schedule`).
- After fixing, manually trigger job polling from Press: `bench --site press.yourdomain.com execute press.press.doctype.agent_job.agent_job.poll_pending_jobs`

---


### 8. **How do I manually trigger pending agent jobs in Press?**

From the Press site’s bench console:
```bash
bench --site press.yourdomain.com execute press.press.doctype.agent_job.agent_job.poll_pending_jobs
```
Or in the Press UI, go to **Scheduled Jobs** and run `poll_pending_jobs` manually.

---

### 9. Why are my Agent Jobs stuck in "Pending" or Scheduling?

If you notice that Agent Jobs (like `New Site` or `Add Site to Upstream`) are permanently stuck in the **Pending**/ **Scheduling**  status and only process when you manually run `bench execute press.press.doctype.agent_job.agent_job.poll_pending_jobs`, here is how to troubleshoot and fix the issue.

#### 1. The press app's scheduler hooks aren't synced

**The Problem:**
Frappe runs background jobs using a scheduler that relies on a database table called `Scheduled Job Type`. The [poll_pending_jobs](file:///home/press/frappe-bench/apps/press/press/press/doctype/agent_job/agent_job.py#599-629) function is configured in [hooks.py](file:///home/press/frappe-bench/apps/press/press/hooks.py) to run every 5 seconds (`* * * * * 0/5`), but sometimes `bench migrate` fails to sync these hooks into the database. If this happens, your Frappe site thinks it has 0 scheduled jobs for the `press` app.

**The Fix:**
You need to explicitly force Frappe to sync the scheduled jobs into the database. Run this command on your main frappe-bench server (where the press site lives):

```bash
bench --site <your-site-name> execute frappe.core.doctype.scheduled_job_type.scheduled_job_type.sync_jobs
```

You can verify it worked by checking if [poll_pending_jobs](file:///home/press/frappe-bench/apps/press/press/press/doctype/agent_job/agent_job.py#599-629) now exists in the Scheduled Job Type list.

#### 2. The Frappe Scheduler isn't running

**The Problem:**
Even if the jobs are synced, Frappe needs its background scheduler workers running to actually execute them.

**The Fix:**
Run this command from your `frappe-bench` directory:

```bash
bench doctor
```

Look for `Workers online: X`. If it says 0 workers are online, your background workers are down. Restart them using Supervisor or systemd (e.g., `supervisorctl restart frappe-bench-workers:frappe-bench-frappe-schedule`)

---


### 10. **How do I find the MariaDB root password stored in Press?**

**Solution:**
- In Press, open the **Database Server** document.
- Look for the field named `mariadb_root_password` (or `database_password`).
- Click the “Show Password” eye icon to reveal it.
- Alternatively, from the Press bench console:
  ```python
  server = frappe.get_doc("Database Server", "your-server-name")
  print(server.get_password("mariadb_root_password"))
  ```

---

### 11. "mv: cannot move '/etc/exports' to '/home/frappe/exports'" (NFS Server Role)
**Error:** `mv: cannot move '/etc/exports' to '/home/frappe/exports': No such file or directory`
**Cause:** This task failed because the destination directory (`/home/frappe` or `/home/frappe/exports`) did not exist. The `nfs_server.yml` playbook omitted the `user` role, which is responsible for provisioning the `frappe` user system account and its home directory. Because the home directory was missing, the `mv` command failed.
**Resolution:** The fix was to explicitly include the `- role: user` dependency in the `nfs_server.yml` playbook before the `nfs_server` role executes.
