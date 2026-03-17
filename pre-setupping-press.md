# in frappe website

- create a new Team ( optional ) 
- create a cluster with AWS as the provider  and fill the following
> >   - Name 
> >   - provisioning 
> >       - Region 
> >       - ssh key ( should be the same name as  press ssh key )
> >       - Availablity Zone
> >   - AWS 
> >   - check  Enable Autoscaling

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
