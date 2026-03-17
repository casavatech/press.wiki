Lets assume these:
- Your public website/base url for this tutorial is example.com
- Press UI will be accessible to users at `example.com/dashboard` after login.
1. Create an ec2 instances with
    - Ubuntu 22.04 LTS (64-bit (x86))
    - t3a.medium ( 4gb cpu )
    - 30 gb disk-space gp3, 3000 ips
    - create a key-pair with  name `main-press`
    - allow all traffic from http, https and ssh


2. Name it press
 
<img width="976" height="796" alt="image" src="https://github.com/user-attachments/assets/3403a840-b5a0-43a0-8b48-5bd96096fdfd" />
<img width="974" height="891" alt="image" src="https://github.com/user-attachments/assets/bea5a4a0-af34-4ce3-877f-a79fd506eef0" />

3. Assign **Elastic IP addresses** for the server

<img width="1481" height="559" alt="image" src="https://github.com/user-attachments/assets/125c2316-3e0d-4e50-af96-19289a7af682" />

4. Setup DNS following by going to **Route 53** and 
    - example.com : IP address of press
    - \*.example.com : IP of n1 server (be careful to use n1 server’s ip, not press server)

<img width="879" height="71" alt="image" src="https://github.com/user-attachments/assets/74476cb6-a5b8-42aa-ab34-8e211d83def8" />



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




