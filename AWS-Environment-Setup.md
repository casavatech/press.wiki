Lets assume these:
- Your public website/base url for this tutorial is example.com. Your users when they enter example.com on the browser, they will see something like in frappecloud.com.
- Press UI will be accessible to users at example.com/dashboard after they signup in your [example.com](http://example.com/).

1. Create an ec2 instances with
    - Ubuntu 22.04 LTS (64-bit (x86))
    - t3a.medium ( 4gb cpu )
    - 30 gb disk-space gp3, 3000 ips
    - create a key-pair with  name `key_pair_for_press`
    - allow all traffic from http and https

2. Name it press 
3. assign **Elastic IP addresses** for the server
4. Setup DNS following by going to **Route 53** and 
    - example.com for ip address of press
    - \*.example.com for ip address of 
5. create a registery called my_namespace/example.com/bench-0001
6. create a aws user in IAM user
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