# Press Server Installation Guide

## Server configuration
The guide assumes that, you are configuring Press Server on AWS env, but this can apply for other cloud providers like (Azure, Hetzner, OCP ..etc).
Following is the configuration which we have tried out.

Create an AWS EC2 instance with the below configuration

| Category              | Details                          |
|----------------------|----------------------------------|
| Operating System     | Ubuntu                           |
| Version              | 22.04                            |
| Instance Type        | t3a.medium                       |
| CPU / Memory         | 4 GB RAM                         |
| Disk Space           | 30 GB (gp3)                      |
| Disk Performance     | 3000 IOPS                        |
 
The current disk space is set as 30 GB, this is to reduce the cost, AWS always gives an option to increase the size of the EBS volume, the vice versa is not possible, which means you cannot downgrade the size of the EBS volume.

Once EC2 instance is up and running, Create an Elastic IP and attach it to the instance, 
1. The elastic IP is required to have a static IP for the press server. 
2. Create a key pair (.pem) and download it to your local machine, save it to users download folder

```bash
~/Downloads/<aws>.pem
```

## Configuring the local machine (user's Laptop)
Once the EC2 instance is up and running, the user's local machine needs to be configured, so that user can ssh to the newly created Press server. 
if you are using a Linux / Mac machine, follow the below steps
### 1. Linux / Mac Machine (Laptop)
setting up ssh folder, copying the key and its permissions

```bash
cd #navigate the user to home directory

#Create a .ssh folder inside the user's home directory
mkdir -p ~/.ssh 

# copy the earlier downloaded .pem file to the newly created .ssh folder inside the user's home directory
cp ~/Downloads/main-press.pem ~/.ssh/ 

# Now, change permissions of the copied .pem file in your home directory
chmod 400 ~/.ssh/main-press.pem

# Verify the permissions (should now show -r--------)
ls -l ~/.ssh/main-press.pem

```
Create the ssh config file and open the same using vim editor
`sudo vim ~/.ssh/config`

Add the below entries to the config file
```bash
Host press
    HostName example.com #Provide the right host name or the Public IP address from the AWS EC2 Instance
    User frappe # this user will be used to login for ssh
    IdentityFile ~/.ssh/main-press.pem  #Location of =the .pem file
```
### 2. Windows Machine
TODO: To be added

## Connecting to the Press Server
Given, we have configured the ssh, keys and the host file, now you will be able to login to the press server by ssh to the press server
at this step you will be logging in using the default ubuntu user. Once the user is logged in using the ubuntu user, we will be creating the frappe user on the press server

```bash
ssh ubuntu@press #We are logging in using the ubuntu user, as the press user is not yet created.
```

### Setup password for ubuntu
Given there is no default password is not set for ubuntu, we are now setting up the password for ubuntu user
```bash
#The below command will prompt the user for new password 
sudo passwd ubuntu 
```
![New Password setup](https://github.com/user-attachments/assets/af0e5a92-4286-484a-ab8a-fe5ac9e090b0)


### Setup frappe user and password
Now we will be creating a new user called frappe, it is recommended to have a new user created and name it as frappe, this will ensure that you have more control on the user and you will exactly know which user you are working with.

```bash
# Create new user frappe
sudo adduser frappe 

#Provide sudo permission to the new user
sudo usermod -aG sudo frappe

#switch to frappe user
su frappe

# switch to new user's home directory 
cd /home/frappe/
```

### Setting up ssh in press server
Once the Press server is setup and frappe user is configured, it is important to copy the authorized keys from the default ubuntu user to the frappe user, this is required for the user to login to press server from the laptop or users system, if this is not configured, the user will be able to login only as ubuntu user and not as frappe user even if the .pem key is present.

Below we do the following
1. copy the authorized keys from ubuntu user to frappe user.
Login to the press server as ubuntu user

```bash
ssh -i ~/.ssh/main-press.pem ubuntu@example.com
```
2. After login as ubuntu user, switch to frappe user

```bash 
su frappe #enter your password when prompted
```
3. Once logged in as frappe user, you will be in the home directory of the frappe user, create an .ssh folder in the frappe user home directory. This is required to copy the authorized keys from ubuntu to frappe user, the authorized keys will be residing in the .ssh folder.

```bash
# This command defaults to the logged in user's home directory
cd 

# Create .ssh folder
mkdir .ssh 
chmod 700 ~/.ssh #set folder permissions

#copy authorised keys from ubuntu user to frappe user
sudo cp /home/ubuntu/.ssh/authorized_keys /home/frappe/.ssh/authorized_keys 

#set permissions to the copied keys
sudo chmod 600 ~/.ssh/authorized_keys 

#set ownership for frappe user
sudo chown frappe:frappe ~/.ssh/authorized_keys 
```

## Pre-requisites

We have now have a clean version of the ubuntu machine, In order to start setting up frappe framework and installing press application. Following pre-requisites needs to be installed. 

The press server needs the following software's to be locally installed on the machine

| Serial No. | Tools              | Version                       | Command (Check current version)                                 |
|------------|--------------------|-------------------------------|----------------------------------------------|
| 1          | libfontconfig1     | 2.13.1-4.2ubuntu5             | dpkg -l \| grep libfontconfig                |
| 2          | xvfb               | 2:21.1.4-2ubuntu1.7~22.04.16  | dpkg -s xvfb \| grep Version                 |
| 3          | libmysqlclient-dev | 8.0.45-0ubuntu0.22.04.1       | dpkg -s libmysqlclient-dev \| grep Version   |
| 4          | git                | 2.34.                         | git --version                                |
| 5          | wkhtmltopdf        | 0.12.6                        | wkhtmltopdf --version                        |
| 6          | curl               | 7.81.0                        | curl --version                               |
| 7          | nvm                | 0.39.7                        | nvm --version                                |
| 8          | npm                | 11.6.2                        | npm --version                                |
| 9          | node               | v24.12.0                      | node --version                               |
| 10         | yarn               | 1.22.22                       | yarn --version                               |
| 11         | python3            | 3.10.12                       | python3 --version (default python on ubuntu 22.04)                            |
| 12         | redis-server       | v=6.0.16                      | redis-server --version                       |
| 13         | mariadb            | Ver 15.1 Distrib 10.6.23-MariaDB | mariadb --version                         |
| 14         | python3-pip        | 22.0.2                        | python3 -m pip --version                     |
| 15         | python3            | 3.14.0                        | apt list --installed | grep '^python3\.[0-9]'|

**Note**: python 3.14 version is required on press server, as the system is checking if version 3.14 exists under ```/user/bin/python3.14``` in `app_release.py`

```bash
def get_python_path(dirpath: str) -> str:
	"""Check for python version in the pyproject.toml file if present else return bench python path"""
	pyproject_path = os.path.join(dirpath, "pyproject.toml")
	if os.path.isfile(pyproject_path):
		# To handle broken toml files or missing fields
		with open(pyproject_path, "rb") as f, contextlib.suppress(Exception):
			pyproject_data = tomli.load(f)
			requires_python = pyproject_data.get("project", {}).get("requires-python")
			if requires_python:
				version_spec = sv.SimpleSpec(requires_python)
				if version_spec.match(sv.Version("3.14.0")):
					# try to resolve python3.14 path
					python_path = shutil.which("python3.14")
					if python_path:
						return python_path
					return "/usr/bin/python3.14"  
                                        # Temporary hardcoding until python 3.14 until we move to build server

	return _get_python_path()
```

Inside frappe bench after `cd frappe-bench && source env/bin/activate`

| Serial No. | Tools      | Version  | Command             |
| ---------- | ---------- | -------- | ------------------- |
| 1          | python     | 3.11.15  | python --version    |
| 2          | bench      | 5.29.1   | bench --version     |
| 3          | frappe     | 15.101.5 | bench list-apps     |
| 4          | press      | 0.7.0    | bench list-apps     |
| 5          | setuptools | 81.0.0   | pip show setuptools |

```bash
sudo apt-get update -y
sudo apt-get upgrade -y

sudo apt-get install git -y
sudo apt install python3.11 python3.11-dev python3.11-venv python3.11-distutils -y

sudo apt install python3-pip -y
pip install setuptools==81.0.0 -y
```
### Installing python ver 3.14 on ubuntu 22.04
On Ubuntu 22.04, Python 3.14 is not in the default repos, so you must either use the Deadsnakes PPA (simpler) or a source/pyenv install. [documentation.ubuntu](https://documentation.ubuntu.com/ubuntu-for-developers/reference/availability/python/)

Below is the safer Deadsnakes method, plus a note on pyenv.

***

### 1. Check current Python

```bash
python3 --version
lsb_release -rs
```

Ubuntu 22.04 normally shows Python 3.10 as the system version. [[documentation.ubuntu](https://documentation.ubuntu.com/ubuntu-for-developers/reference/availability/python/)](https://documentation.ubuntu.com/ubuntu-for-developers/reference/availability/python/)

***

### 2. Install Python 3.14 via Deadsnakes PPA

1. Update packages and install PPA helper:

```bash
sudo apt update
sudo apt install -y software-properties-common
```


2. Add Deadsnakes PPA:

```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
```


3. Install Python 3.14:

```bash
sudo apt install -y python3.14 python3.14-venv python3.14-distutils
```


You can verify:

```bash
python3.14 --version
```


This installs Python 3.14 alongside the system 3.10; it does **not** overwrite it. [[bitlaunch](https://bitlaunch.io/blog/how-to-install-python-on-ubuntu/)](https://bitlaunch.io/blog/how-to-install-python-on-ubuntu/)

***

### 3. (Optional) Make Python 3.14 the default `python3`

Only do this if you understand the risk: changing the system `python3` can break Ubuntu tools. The safer option is to use `python3.14` explicitly or only inside virtualenvs. [[bitlaunch](https://bitlaunch.io/blog/how-to-install-python-on-ubuntu/)](https://bitlaunch.io/blog/how-to-install-python-on-ubuntu/)

If you still want to switch:

```bash
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 310
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.14 314
sudo update-alternatives --config python3
```
Then choose the entry pointing to `/usr/bin/python3.14`. [tecadmin](https://tecadmin.net/how-to-install-python-3-14-on-ubuntu/)

***

### 4. Use Python 3.14 in a virtual environment (recommended)

```bash
python3.14 -m venv ~/venvs/py314
source ~/venvs/py314/bin/activate
python --version  # should show 3.14.x
pip install -U pip
```

Use this venv for your apps instead of touching system Python.

***



## installting redis mariadb yarn nvm etc.. 

```bash
sudo apt install redis-server=5:6.0.16-1ubuntu1.1 -y
sudo apt install mariadb-server=1:10.6.23-0ubuntu0.22.04.1 mariadb-client=1:10.6.23-0ubuntu0.22.04.1 -y
```
or

```bash
sudo apt install redis-server=6:6.0.16-1 -y

# Add repo key and sources (example for Ubuntu jammy)
curl -LsS https://mariadb.org/mariadb_release_signing_key.pgp | sudo gpg --dearmor -o /etc/apt/keyrings/mariadb-keyring.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/mariadb-keyring.gpg] https://deb.mariadb.org/10.6/ubuntu jammy main" | sudo tee /etc/apt/sources.list.d/mariadb.list
sudo apt update
sudo apt install mariadb-server=1:10.6.23-mariadb1

# Add MariaDB 10.6 repo (Ubuntu jammy example)
sudo apt install software-properties-common dirmngr apt-transport-https lsb-release ca-certificates
sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] https://mirror1.mariadb.org/repo/10.6/ubuntu jammy main'
sudo apt update
sudo apt install mariadb-client=1:10.6.23-mariadb1


```

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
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

* Enter current password for root: (Enter enter)
* Switch to unix_socket authentication [Y/n]: Y
* Change the root password? [Y/n]: Y
* It will ask you to set new MySQL root password at this step. This can be different from the SSH root user password.
* Remove anonymous users? [Y/n] Y
* Disallow root login remotely? [Y/n]: N
* This is set as N because we might want to access the database from a remote server for using business analytics software like Metabase / PowerBI / Tableau, etc.
* Remove test database and access to it? [Y/n]: Y
* Reload privilege tables now? [Y/n]: Y


# setting up press

`sudo vim /etc/mysql/my.cnf`

Add the below code block at the bottom of the file;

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

bench init frappe-bench --frappe-branch version-15 --python python3.11

cd frappe-bench/

chmod -R o+rx /home/press/

bench new-site example.com

bench get-app press

curl -o requirements_locks.txt https://raw.githubusercontent.com/casavatech/press/requirements/docs/requirement.txt

./env/bin/pip install --no-deps -r requirements_locks.txt --force-reinstall

bench --site example.com install-app press
```

# configuring nginx and ssl
```bash
bench --site example.com enable-scheduler

bench --site example.com set-maintenance-mode off

sudo bench setup production press

bench setup nginx

sudo supervisorctl restart all

sudo bench setup production press

cd /home/press/frappe-bench/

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



# Setting up https & other utitlities

```bash
cd
mkdir .certbot
cd .certbot
mkdir .webroot
cd
cd frappe-bench # or whatever your bench directory is
mkdir .clones
mkdir .docker-builds
cd
sudo pip3 install certbot-dns-route53 # run this outside bench directory, don't miss the sudo
```

```bash
ssh press # or whatever your setup was.
cd frappe-bench/sites/

```
`sudo vim common_site_config.json`

```vim
{
    "background_workers": 1,
    "dns_multitenant": true,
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
        "build": {
            "timeout": 2400
        },
        "sync": {
            "timeout": 300
        },
        "auto-scale": {
            "timeout": 18000
        }
    }
}
```
