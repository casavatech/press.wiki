NOTE:
- follow the same steps for all the server here we are just using proxy ( n1 ) as an example

# Setting up Time 
`timedatectl set-timezone "Asia/Kolkata"`


# Setting up SSH

`sudo vim ~/.ssh/config`

```vim
Host n1_public_ip 
    HostName n1_public_ip
    User root
    IdentityFile ~/.ssh/key_pair_for_press.pem

Host n1
    HostName n1.example.com
    User root
    IdentityFile ~/.ssh/key_pair_for_press.pem
```

# In n1.server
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
ssh root@n1.example.com
usermod -u 1001 ubuntu
exit
```
# and only for Server( App server) 
```bash
ssh root@f1.example.com
chmod 666 /var/run/docker.sock 
exit
```
