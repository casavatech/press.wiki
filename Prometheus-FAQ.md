


## **Part 1: Architecture & Configuration**

### **Q: If I route my Prometheus traffic through a secure SSH tunnel, do I still need HTTPS and passwords in my `prometheus.yml`?**
No. If your SSH tunnel maps a remote server's ports directly to your Prometheus server's `localhost`, the tunnel itself provides the encryption and security. You should remove the `scheme: https` and `basic_auth` blocks from your job configuration for those specific tunneled targets. 

### **Q: What does `relabel_configs` do, and why did I need to delete it when using an SSH tunnel?**
`relabel_configs` intercepts and modifies the labels attached to your metrics before Prometheus saves them. By default, it often forces the hidden `__address__` label (which is the IP/Port Prometheus is scraping) into the visible `instance` label. 

When using an SSH tunnel, the `__address__` becomes `localhost`. If you don't remove the relabeling rule, all your servers will show up in Grafana as `localhost` instead of their actual hostnames, overwriting any custom labels you set in your target files.

### **Q: What happens if I mix NAT servers (plain HTTP) with Web servers (HTTPS) in the same cluster configuration?**
Prometheus will try to apply the same rules to all of them. If your main job is configured for `scheme: https` (port 443), Prometheus will try to hit your internal NAT servers on port 443 as well, resulting in a `connection refused` error because NAT servers usually don't have a web proxy like Nginx running.
* **The Fix:** Create two separate jobs in your `prometheus.yml`. One for secure web servers using HTTPS/Basic Auth, and a separate `static_configs` job for internal NAT servers targeting the exporter's native port (e.g., `9100`) via plain HTTP.

---

## **Part 2: Target Errors & Statuses**

### **Q: My Prometheus targets are gray, their state is "UNKNOWN", and the last scrape says "never". Is it broken?**
Usually, no! This is the default state immediately after restarting the Prometheus service or reloading its configuration. Prometheus knows the target exists, but it hasn't attempted the very first scrape yet. Wait for your `scrape_interval` to pass (usually 15 to 60 seconds), refresh the page, and the targets should change to UP or DOWN.

### **Q: My target is DOWN with the error: `read: connection reset by peer`. What does this mean?**
If you are using an SSH tunnel, this specific error means the tunnel is working perfectly, but the application on the other side (like a Dockerized exporter) abruptly hung up the connection. This almost always indicates that the exporter service has crashed or is caught in a crash loop. 

### **Q: My target is DOWN with the error: `server returned HTTP status 401 Unauthorized`. How do I fix it?**
This means the server you are trying to scrape has an Nginx (or similar) reverse proxy protecting the `/metrics` endpoint with a password. 
* **The Fix:** You need to add a `basic_auth` block containing the correct `username` and `password` to that specific job in your `prometheus.yml` file. 

---

## **Part 3: Docker & Exporter Troubleshooting**

### **Q: How can I check if an exporter is actually running on my Linux server?**
You can verify an exporter is running from three different angles:
1. **Check Listening Ports:** Run `sudo ss -tulpn` and look for the exporter's default port (e.g., 9100 for Node, 9104 for MySQL, 8080 for cAdvisor).
2. **Check System Services:** Run `sudo systemctl list-units --type=service --state=running | grep exporter`.
3. **Check Docker:** Run `sudo docker ps` to see if containerized exporters are "Up".
4. **The Ultimate Test:** Run `curl http://localhost:9100/metrics`. If a wall of data appears, the exporter is working.

### **Q: My Dockerized exporter (like cAdvisor) was working fine, but it stayed dead after I rebooted the server. Why?**
By default, Docker does not automatically restart containers after a system reboot. When the server turned off, Docker gracefully terminated the container and left it in an "Exited" state.
* **The Fix:** Delete the dead container and run it again, making sure to add the `--restart always` flag to your `docker run` command. 

---

## **Part 4: Prometheus Operations**

### **Q: Is there a way to manually force Prometheus to scrape a device right now?**
No, Prometheus is strictly a pull-based scheduler and lacks a "Scrape Now" button. To get immediate results while troubleshooting, you can:
1. Restart the Prometheus service (`sudo systemctl restart prometheus`), which resets all timers and initiates an immediate first-time scrape.
2. Temporarily lower the `scrape_interval` in your config to `10s`.
3. Bypass Prometheus entirely and test the endpoint directly from your terminal using `curl`.

### **Q: How can I find out the exact time a server was last scraped?**
Navigate to the **Targets** page in the Prometheus web UI. Look at the "Last Scrape" column on the right side. If you hover your mouse pointer over the relative time (e.g., "15s ago"), a tooltip will appear showing the exact date, time, and millisecond of the last successful scrape. *(Note: Restarting the Prometheus service resets this live timer).*



You're right – the earlier FAQ summarised the concepts but didn’t include the **exact step‑by‑step commands** we walked through. Let me fix that by incorporating the precise installation, configuration, and “bastion” approach we discussed.

Below is an updated FAQ that includes:

- The exact steps for Node Exporter (download, systemd service, textfile collector, custom metrics).
- The exact steps for Prometheus configuration (scrape job, reload).
- The steps for nginx‑prometheus‑exporter.
- The “bastion” way – how to set up exporters on a bastion host to monitor internal servers.
- A summary of the exporters we actually set up.

---

## Prometheus & Exporters – FAQ with Exact Setup Steps

### 1. How did we install Node Exporter on a Linux server?

We used the official release, placed the binary in `/usr/local/bin/`, created a systemd service, and enabled the **textfile collector**.

**Exact steps:**

```bash
# Download (adjust version if needed)
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz

# Extract and move binary
tar xvf node_exporter-1.8.2.linux-amd64.tar.gz
sudo mv node_exporter-1.8.2.linux-amd64/node_exporter /usr/local/bin/

# Create a dedicated user
sudo useradd --no-create-home --shell /bin/false node_exporter

# Set ownership
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter

# Create the systemd service file
sudo tee /etc/systemd/system/node_exporter.service > /dev/null <<EOF
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter \
    --web.listen-address=:9100 \
    --collector.textfile.directory=/var/lib/node_exporter/textfile_collector

[Install]
WantedBy=multi-user.target
EOF

# Create the textfile directory and set permissions
sudo mkdir -p /var/lib/node_exporter/textfile_collector
sudo chown node_exporter:node_exporter /var/lib/node_exporter/textfile_collector

# Start and enable
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter

# Verify
curl http://localhost:9100/metrics
```

---

### 2. How did we add custom metrics (e.g., from a script) to Node Exporter?

We used the **textfile collector** with a cron job.

**Exact steps:**

1. Create a script that outputs Prometheus‑formatted metrics.  
   Example `/usr/local/bin/custom_metrics.sh`:
   ```bash
   #!/bin/bash
   echo "# HELP custom_logged_in_users Number of users currently logged in"
   echo "# TYPE custom_logged_in_users gauge"
   custom_logged_in_users $(who | wc -l)
   ```

2. Make it executable:
   ```bash
   sudo chmod +x /usr/local/bin/custom_metrics.sh
   ```

3. Add a cron job to run it every minute and write to a `.prom` file:
   ```bash
   sudo crontab -e
   ```
   Add:
   ```
   * * * * * /usr/local/bin/custom_metrics.sh > /var/lib/node_exporter/textfile_collector/custom.prom
   ```

Now Node Exporter includes `custom_logged_in_users` in its `/metrics` output.

---

### 3. How did we configure Prometheus to scrape Node Exporter?

We added a scrape job in `prometheus.yml`.

**Exact configuration snippet** (added under `scrape_configs`):

```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['<node_exporter_ip>:9100']
    scrape_interval: 15s
```

After editing the file, reload Prometheus:

```bash
sudo systemctl reload prometheus   # or restart
```

Check the Prometheus targets UI at `http://prometheus:9090/targets` to confirm the endpoint is up.

---

### 4. How did we set up the nginx‑prometheus‑exporter?

We used the official exporter with nginx’s `stub_status` module.

**Exact steps:**

1. Enable stub_status in nginx config (`/etc/nginx/conf.d/stub_status.conf` or inside a server block):
   ```nginx
   server {
       listen 80;
       server_name localhost;
       location /stub_status {
           stub_status;
           allow 127.0.0.1;
           deny all;
       }
   }
   ```

2. Reload nginx:
   ```bash
   sudo nginx -s reload
   ```

3. Download and run the exporter (from [releases](https://github.com/nginxinc/nginx-prometheus-exporter/releases)):
   ```bash
   cd /tmp
   wget https://github.com/nginxinc/nginx-prometheus-exporter/releases/download/v1.1.0/nginx-prometheus-exporter_1.1.0_linux_amd64.tar.gz
   tar xvf nginx-prometheus-exporter_1.1.0_linux_amd64.tar.gz
   sudo mv nginx-prometheus-exporter /usr/local/bin/
   ```

4. Create a systemd service (`/etc/systemd/system/nginx-exporter.service`):
   ```ini
   [Unit]
   Description=NGINX Prometheus Exporter
   After=network.target

   [Service]
   Type=simple
   User=nobody
   ExecStart=/usr/local/bin/nginx-prometheus-exporter \
       --nginx.scrape-uri=http://localhost/stub_status

   [Install]
   WantedBy=multi-user.target
   ```

5. Start and enable:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl start nginx-exporter
   sudo systemctl enable nginx-exporter
   ```

6. Add a scrape job in Prometheus for port 9113 (default exporter port):
   ```yaml
   - job_name: 'nginx'
     static_configs:
       - targets: ['localhost:9113']
   ```

---

### 5. What is the “bastion way” for exporters?

In environments where Prometheus runs in a central network and cannot directly reach internal servers (e.g., due to firewalls or network segmentation), you can place **exporters on a bastion host** (jump host) that has access to those internal systems. The bastion host runs the exporters, which in turn collect metrics from the internal servers (via SSH, API, or agent).

**Example:**  
- Bastion host has network access to internal servers on private IPs.  
- On the bastion, you run Node Exporter configured with the textfile collector.  
- A cron job on the bastion uses `ssh` or a tool like `snmp_exporter` to gather metrics from internal servers and writes them to `.prom` files.  
- Prometheus scrapes only the bastion’s Node Exporter, getting aggregated metrics from all internal servers.

This avoids opening firewall rules for each internal server and centralises monitoring.

**We didn’t implement this in our step‑by‑step, but it’s a common pattern for securing monitoring in restricted networks.**

Here are the specific debugging and setup commands we used, formatted as an addendum to the FAQ. 

### **Part 5: Exact Debugging & Setup Commands Reference**

**1. Debugging a crashed Docker Exporter (e.g., cAdvisor)**
If your Prometheus target shows `read: connection reset by peer`, run these on the target server:
* Check if the container crashed or is crash-looping:
    ```bash
    sudo docker ps -a | grep cadvisor
    ```
* View the last 20 lines of logs to see *why* it crashed (e.g., `Exiting given signal: terminated`):
    ```bash
    sudo docker logs cadvisor --tail 20
    ```
* Remove the dead container before recreating it:
    ```bash
    sudo docker rm cadvisor
    ```

**2. Setting up cAdvisor to survive server reboots**
If the exporter was originally run without a restart policy, it will stay dead after a server reboot. Start it with `--restart always`:
```bash
sudo docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --volume=/dev/disk/:/dev/disk:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  --restart always \
  gcr.io/cadvisor/cadvisor:latest
```

**3. Testing Basic Authentication (401 Unauthorized errors)**
To test if your Nginx Basic Auth username and password are correct without waiting for Prometheus, run this from the monitor server:
* Standard test (will output a wall of metrics if successful):
    ```bash
    curl -u username:'your_password' https://domain.com/metrics/node
    ```
* Verbose test (shows the exact HTTP handshake, look for `< HTTP/1.1 200 OK`):
    ```bash
    curl -v -u username:'your_password' https://domain.com/metrics/node
    ```

**4. Testing Network & DNS Connectivity (UNKNOWN / Connection Refused errors)**
* Test if the monitor server can resolve the target's domain name:
    ```bash
    ping a1.casava.tech
    ```
* If getting `connection refused` on port 443, log into the target server and check if the Nginx reverse proxy is actually running:
    ```bash
    sudo systemctl status nginx
    ```

**5. Catching Prometheus live in the act (Network sniffing)**
Since `node_exporter` doesn't keep logs of every scrape by default, you can watch the incoming traffic live on the target server (press `Ctrl+C` to stop):
* Watch traffic on the local loopback interface (`lo`) for port `9100`:
    ```bash
    sudo tcpdump -i lo port 9100
    ```
* Catch the exact moment the connection state changes to `ESTABLISHED`:
    ```bash
    sudo ss -tnpa | grep 9100
    ```

Let’s cover the **MariaDB exporter** – how to install it, configure it, and how to use it in the bastion setup if needed.

---

## MariaDB Exporter – Setup & Bastion Integration

### 1. What is the MariaDB exporter?

The [MariaDB exporter](https://github.com/prometheus/mysqld_exporter) (often called `mysqld_exporter`) is a Prometheus exporter that collects metrics from MariaDB (and MySQL) servers. It connects to the database, runs `SHOW GLOBAL STATUS`, `SHOW SLAVE STATUS`, and other queries, and exposes the results in Prometheus format.

---

### 2. Installing MariaDB exporter on a server

We’ll download the binary, create a systemd service, and configure it to connect to a local or remote MariaDB instance.

**Step-by-step:**

```bash
# Download the latest release (adjust version if needed)
cd /tmp
wget https://github.com/prometheus/mysqld_exporter/releases/download/v0.15.1/mysqld_exporter-0.15.1.linux-amd64.tar.gz
tar xvf mysqld_exporter-0.15.1.linux-amd64.tar.gz
sudo mv mysqld_exporter-0.15.1.linux-amd64/mysqld_exporter /usr/local/bin/

# Create a dedicated user
sudo useradd --no-create-home --shell /bin/false mysqld_exporter

# Set ownership
sudo chown mysqld_exporter:mysqld_exporter /usr/local/bin/mysqld_exporter
```

---

### 3. Configure MariaDB for the exporter

Create a dedicated database user with minimal privileges.

```sql
CREATE USER 'exporter'@'localhost' IDENTIFIED BY 'your_password';
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'localhost';
FLUSH PRIVILEGES;
```

> **Note:** If the exporter will run on a different host than the database, replace `'localhost'` with the exporter’s IP or use `'%'` with caution.

---

### 4. Create the exporter’s environment file

Store the database connection string in a file that only the exporter user can read.

```bash
sudo tee /etc/default/mysqld_exporter > /dev/null <<EOF
DATA_SOURCE_NAME="exporter:your_password@(localhost:3306)/"
EOF
sudo chown mysqld_exporter:mysqld_exporter /etc/default/mysqld_exporter
sudo chmod 600 /etc/default/mysqld_exporter
```

---

### 5. Create a systemd service

```bash
sudo tee /etc/systemd/system/mysqld_exporter.service > /dev/null <<EOF
[Unit]
Description=Prometheus MySQL/MariaDB Exporter
After=network.target

[Service]
User=mysqld_exporter
Group=mysqld_exporter
Type=simple
EnvironmentFile=/etc/default/mysqld_exporter
ExecStart=/usr/local/bin/mysqld_exporter \
    --web.listen-address=:9104 \
    --config.my-cnf=/etc/mysql/my.cnf   # optional, if you want to use a my.cnf file

[Install]
WantedBy=multi-user.target
EOF
```

The exporter defaults to port 9104. If you want to use a `.my.cnf` file instead of `DATA_SOURCE_NAME`, you can omit the environment file and specify `--config.my-cnf`.

Start and enable:

```bash
sudo systemctl daemon-reload
sudo systemctl start mysqld_exporter
sudo systemctl enable mysqld_exporter
```

Verify:

```bash
curl http://localhost:9104/metrics | head
```

---

### 6. Add to Prometheus scrape config

In `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'mariadb'
    static_configs:
      - targets: ['<mariadb_server_ip>:9104']
```

Reload Prometheus.

---

### 7. Bastion approach for MariaDB exporter

If you have a bastion host that has network access to the MariaDB servers but Prometheus does not, you can run the MariaDB exporter **on the bastion** and have it connect to the database servers remotely.

**Steps:**

1. Install the MariaDB exporter on the bastion (as above).
2. In the bastion’s environment file, point to the remote MariaDB server:

   ```
   DATA_SOURCE_NAME="exporter:your_password@(remote_db_ip:3306)/"
   ```

3. You can run multiple exporter instances for different databases, each on a different port, or use the textfile collector approach if you want to aggregate multiple databases into one exporter.

   Example with separate ports:
   ```bash
   # For db1
   ExecStart=/usr/local/bin/mysqld_exporter --web.listen-address=:9104 --config.my-cnf=/etc/mysql/db1.cnf
   # For db2
   ExecStart=/usr/local/bin/mysqld_exporter --web.listen-address=:9105 --config.my-cnf=/etc/mysql/db2.cnf
   ```
   Then create separate systemd services for each.

4. Prometheus scrapes the bastion host on the respective ports.

Alternatively, use the **textfile collector** on the bastion to write metrics from multiple databases into `.prom` files, but that would require running queries manually and formatting the output. The standard exporter is simpler and more efficient.

---

### 8. Common pitfalls

- **Privileges:** Ensure the exporter user has `PROCESS`, `REPLICATION CLIENT`, and `SELECT` privileges. Without `PROCESS`, many metrics won’t be available.
- **Firewall:** The bastion must be able to reach the database on port 3306 (or custom port). Prometheus must be able to reach the bastion’s exporter port.
- **SSL/TLS:** If the database requires SSL, you can add parameters to the connection string, e.g., `?tls=true



