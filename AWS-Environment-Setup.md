Lets assume these:
- Your public website/base url for this tutorial is example.com
- Press UI will be accessible to users at `example.com/dashboard` after login.

1. Create an ec2 instances with
    - Ubuntu 22.04 LTS (64-bit (x86))
    - t3a.medium ( 4gb cpu )
    - 30 gb disk-space gp3, 3000 ips
    - create a key-pair with  name `key_pair_for_press`
    - allow all traffic from http, https and ssh

2. Name it press 
3. Assign **Elastic IP addresses** for the server
4. Setup DNS following by going to **Route 53** and 
    - example.com : IP address of press
    - \*.example.com : IP of n1 server (be careful to use n1 server’s ip, not press server)
5. Create a AWS Registry called my_namespace/example.com/bench-0001
6. Create a AWS user in IAM user
    - check `Provide user access to AWS Management Console`,
    - select `I want to create and IAM user`,
    - select `Create password` and create your password for the user press-user that you are currently creating and
    - check off `Users must create and new password at next sign-in`
    - then select Next.
    - In the next page, selectAttach policies directly.
    - type this in search: `AmazonElasticContainerRegistryPublicFullAccess` & `PowerUserAccess` Click on little plus icon and select Next.
    - Click on `Create User` And you are done.

    - Click on newly created IAM User and go to security credentials
    - Scroll down to Access Keys and Select Create access key.
    - Select as shown and click on Next.
    -  Make sure you download the .csv and save it somewhere safe

---

<img width="996" height="778" alt="image" src="https://github.com/user-attachments/assets/afa92fff-5945-4ef5-990d-e8a209f89049" />
<img width="974" height="891" alt="image" src="https://github.com/user-attachments/assets/bea5a4a0-af34-4ce3-877f-a79fd506eef0" />

