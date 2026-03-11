---
id: press
aliases: []
tags: []
---
# setting up server
1. create 4 ec2 instances with
    - Ubuntu 22.04 LTS (64-bit (x86))
    - t3a.medium ( 4gb cpu )
    - 30 gb disk-space gp3, 3000 ips
    - create a key-pair with  name `key_pair_for_press`
    - allow all traffic from http and https?

2. name each press, f1, n1, m1, create a port 3306 on m1 or DB port in db
3. setting up elastic ip address
4. setup dns with
    - example.com
    - f1.example.com
    - n1.example.com
    - m1.example.com
    - \*.example.com
5. create a registery called my_namespace/example.com/bench-0001
6. create a aws user in IAM user
    - check `Provide user access to AWS Management Console`,
    - select `I want to create and IAM user`,
    - select `Create password` and create your password for the user press-user that you are currently creating and
    - check off `Users must create and new password at next sign-in`
    - then select Next.
    - In the next page, selectAttach policies directly.
    - type this in search: `AmazonElasticContainerRegistryPublicFullAccess`. Click on little plus icon and select Next.
    - Click on `Create User` And you are done.

    - Click on newly created IAM User and go to security credentials
    - Scroll down to Access Keys and Select Create access key.
    - Select as shown and click on Next.
    -  Make sure you download the .csv and save it somewhere safe

# Setting up time 

`timedatectl set-timezone "Asia/Kolkata"` in all instances

# Setup password for ubuntu and create user called press and setup its pswrd

```bash
sudo passwd ubuntu #not set password for user ubuntu
sudo adduser press
sudo usermod -aG sudo press
su press
cd /home/press/
```

# Setting up ssh in local machine

```bash
mkdir -p ~/.ssh

cp /mnt/c/Users/your_user/Downloads/key_pair_for_press.pem ~/.ssh/

# Now, change permissions on the copy in your WSL home directory
chmod 400 ~/.ssh/key_pair_for_press.pem

# Verify the permissions (should now show -r--------)
ls -l ~/.ssh/key_pair_for_press.pem

```

`sudo vim ~/.ssh/config`

```bash
Host press
    HostName example.com
    User press
    IdentityFile ~/.ssh/key_pair_for_press.pem
```

# setting up ssh in press server
```bash
ssh -i ~/.ssh/key_pair_for_press.pem ubuntu@example.com
su press #enter your password when prompted
cd
mkdir .ssh
chmod 700 ~/.ssh
sudo cp /home/ubuntu/.ssh/authorized_keys /home/press/.ssh/authorized_keys
sudo chmod 600 ~/.ssh/authorized_keys
sudo chown press:press ~/.ssh/authorized_keys
```

## installing python essentials

nvm --version: 0.39.7
npm --version: 11.6.2
node --version: v24.12.0
yarn --version: 1.22.22
python3 --version: Python 3.10.12

redis-server --version: v=6.0.16 sha=00000000:0 malloc=jemalloc-5.2.1 bits=64 build=e91d7986ac6d5bb6
mariadb --version: Ver 15.1 Distrib 10.6.23-MariaDB

/usr/bin/python*: \[/usr/bin/python3, /usr/bin/python3.10, /usr/bin/python3.11, /usr/bin/python3.12\]
python3 -m pip --version: pip 22.0.2 from /usr/lib/python3/dist-packages/pip (python 3.10)

pip show setuptools: 81.0.0

```bash
sudo apt-get update -y
sudo apt-get upgrade -y

sudo apt-get install git -y
sudo apt install python3.11 python3.11-dev python3.11-venv python3.11-distutils -y

sudo apt install python3-pip -y
pip install setuptools==81.0.0 -y
```

## installting redis mariadb yarn nvm etc.. 
```bash
sudo apt install redis-server -y
sudo apt install mariadb-server mariadb-client -y

```

```bash
nvm install 24
nvm use 24
npm install -g yarn@1.22
```

```bash

sudo apt-get install xvfb libfontconfig wkhtmltopdf -y
sudo apt-get install libmysqlclient-dev -y
sudo apt install curl -y
sudo mysql_secure_installation
```

Enter current password for root: (Enter your SSH root user password)
Switch to unix_socket authentication [Y/n]: Y
Change the root password? [Y/n]: Y
It will ask you to set new MySQL root password at this step. This can be different from the SSH root user password.
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n]: N
This is set as N because we might want to access the database from a remote server for using business analytics software like Metabase / PowerBI / Tableau, etc.
Remove test database and access to it? [Y/n]: Y
Reload privilege tables now? [Y/n]: Y

# setting up frappe & press in app server

`sudo vim /etc/mysql/my.cnf`

```vim
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
```

```bash
sudo service mysql restart
```
installing frappe-bench & press with exact **requirements_locks**
```bash
sudo pip3 install frappe-bench

bench init --frappe-branch version-15 frappe-bench

cd frappe-bench/

chmod -R o+rx /home/press-user/

bench new-site example.com

bench get-app press

./env/bin/pip install --no-deps -r requirements_locks.txt --force-reinstall
# use our requirements_locks file here!
bench --site example.com install-app press
```

# configuring nginx and ssl
```bash
bench --site example.com enable-scheduler

bench --site example.com set-maintenance-mode off

sudo bench setup production press-user

bench setup nginx

sudo supervisorctl restart all

sudo bench setup production press-user

cd /home/press-user/frappe-bench/

bench config dns_multitenant on

bench setup add-domain cloud.example.com --site example.com

bench setup nginx
sudo service nginx reload

sudo snap install core

sudo snap refresh core

sudo snap install --classic certbot

sudo ln -s /snap/bin/certbot /usr/bin/certbot

sudo apt install python3-certbot-nginx

sudo certbot --nginx

```
# setting up access from press to  f1 , n1 , m1

```bash
ssh press
mkdir -p ~/.ssh
```


```bash
scp -i ~/.ssh/key_pair_for_press.pem ~/.ssh/key_pair_for_press.pem  press@example.com:~/.ssh/
ssh press #ssh into press server
chmod 400 ~/.ssh/key_pair_for_press.pem
# Verify the permissions (should now show -r--------)
ls -l ~/.ssh/key_pair_for_press.pem
```

`sudo vim ~/.ssh/config`

```vim
Host f1_public_ip
    HostName f1_public_ip
    User root
    IdentityFile ~/.ssh/key_pair_for_press.pem

Host n1_public_ip 
    HostName n1_public_ip
    User root
    IdentityFile ~/.ssh/key_pair_for_press.pem

Host m1_public_ip
    HostName m1_public_ip
    User root
    IdentityFile ~/.ssh/key_pair_for_press.pem

Host f1
    HostName f1.example.com
    User root
    IdentityFile ~/.ssh/key_pair_for_press.pem

Host m1
    HostName m1.example.com
    User root
    IdentityFile ~/.ssh/key_pair_for_press.pem

Host n1
    HostName n1.example.com
    User root
    IdentityFile ~/.ssh/key_pair_for_press.pem
```

# f1.server
```bash
ssh  ubuntu@f1.example.com
sudo -i # this take you to root user without asking for password
```
then do the following

`vim /etc/ssh/sshd_config`


```vim
PermitRootLogin yes
PasswordAuthentication no
```
```bash
cp /home/ubuntu/.ssh/authorized_keys /root/.ssh/authorized_keys
chmod 700 /root/.ssh
chmod 600 /root/.ssh/authorized_keys
systemctl restart sshd
exit
exit
```

# m1.server
```bash
ssh ubuntu@n1.example.com
sudo -i
```

`vim /etc/ssh/sshd_config`

```vim
PermitRootLogin yes
PasswordAuthentication no
```
```bash
cp /home/ubuntu/.ssh/authorized_keys /root/.ssh/authorized_keys
chmod 700 /root/.ssh
chmod 600 /root/.ssh/authorized_keys
systemctl restart sshd
exit
exit
```



# n1.server
```bash
ssh ubuntu@n1.example.com
sudo -i
```

`vim /etc/ssh/sshd_config`

```vim
PermitRootLogin yes
PasswordAuthentication no
```
```bash
cp /home/ubuntu/.ssh/authorized_keys /root/.ssh/authorized_keys
chmod 700 /root/.ssh
chmod 600 /root/.ssh/authorized_keys
systemctl restart sshd
exit
exit
```

# Other configurations

```bash
ssh root@f1.example.com
usermod -u 1001 ubuntu
exit
ssh root@n1.example.com
usermod -u 1001 ubuntu
exit
ssh root@m1.example.com
usermod -u 1001 ubuntu
exit
```

```bash
cd
mkdir .certbot
cd .certbot
mkdir .webroot
cd
cd press-bench # or whatever your bench directory is
mkdir .clones
mkdir .docker-builds
cd
sudo pip3 install certbot-dns-route53 # run this outside bench directory, don't miss the sudo
```

```bash
ssh press # or whatever your setup was.
cd press-bench/sites/

```
`sudo vim common_site_config.json`

```vim
{
 "background_workers": 1,
 "dns_multitenant": true,
 "default_site": "example.com",
 "file_watcher_port": 6787,
 "frappe_user": "press",
 "gunicorn_workers": 5,
 "live_reload": true,
 "rebase_on_pull": false,
 "redis_cache": "redis://127.0.0.1:13000",
 "redis_queue": "redis://127.0.0.1:11000",
 "redis_socketio": "redis://127.0.0.1:13000",
 "restart_supervisor_on_update": true,
 "restart_systemd_on_update": false,
 "serve_default_site": true,
 "shallow_clone": true,
 "socketio_port": 9000,
 "use_redis_auth": false,
 "webserver_port": 8000,

  "workers": {
    "sync": {
      "timeout": 300
    },
    "build": {
      "timeout": 2400
    }
  }

}
```

```bash
ssh root@f1.example.com
chmod 666 /var/run/docker.sock 
exit
```


# in frappe website

- press settings
    - details
        - domain: example.com
        - default cluster : default
    - Infrastructure
        - Certbot Directory: /home/press/.certbot
        - Webroot Directory: /home/press/.certbot/.webroot
        - EFF Registration Email: your_email_address
        - RSA Key Size: 4096
    - Docker
        - Docker Registry URL, 
        - namespace  : my_namespace
        - username : AWS
        - password : aws ecr-public get-login-password --region us-east-1
        - Docker S3 Access Key : the access key by creating a press user which we did earlier
        - Docker S3 Secret Key : the secret key by creating a press user  which we did earlier
        - Clone Directory: /home/press/press-bench/.clones ( NOTE: verify that this is already present in the server)
        - Build Directory: /home/press/press-bench/.docker-builds

- server plan
    - Title
    - plan type
    - Price indian : 0 & USD : 0

- setup root domain
    - domain : example.com
    - default cluster : default
    - team : Administrator
    - DNS Provider : AWS Route s3
    - Aws Access key : the access key by creating a press user ( same as docker access key)
    - aws secret access key : the secret key by creating a press user ( same as docker access key)
    - AWS Region : ap-south-1
    - click `obtain Certificate`

- proxy server
    - cluster: default
    - public ip
    - private ip
    - storage : 10 to 50
    - ngnix : \[example.com\]

- dbms server
    - Enter public and private IP of m1 server
    - Click on Save and then Actions->Setup Server
    - DB port: 3306 ( dont try to use custom port it will cause error)

- server ( app server ) 
    - cluster: Default
    - Provider: Generic
    - public
    - Set Proxy Server to n1.example.com
    - Set Database Server to m1.example.com
    - save and Actions → Setup Server
    - tick Use for Build in SSH section
    - Select your build server : f1.example.com
- new App & App Source
    - Name: frappe
    - Title: Frappe
    - check Frappe & enabled & public
    - repostory URL: https://github.com/frappe/frappe
    - Branch : version-15
    - Version : \[Version 15\]
    - approve the release created after saving
    
- Release Group, candidate server ( deploy server & setup bench ) 
    1. Name it V-15.
    2. Version: Select Version 15
    3. Team: Administrator
    4. Tick: Emabled, Default (Lets make v15 default). You may leave Public off.
    5. Under servers, add a row and select your app server: f1.example.com
    6. Under Build server: select f1.example.com
    7. Go to Apps tab.
    8. Under Apps table, add new rows as required and select all the apps (in App column) that you want to make available in this release group.
    9. In Source column, carefully select the app sources for version -15. Go to app source doctype to confirm the names if necessary.
    10. Then save.
    11. Then click on Actions → Create Deploy Candidate.
    12. Open the deploy candidate and Click on Deploy → `Schedule Build and Deploy.`
    13. Open the Deploy Candidate Build
    15. if server is pending run  `bench worker --queue build`



- create site
    - subdomain
    - db server
    - released group
    - team: administrator
    - cluster: default
    - deploy candidate
    - Apps: \[frappe\]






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
