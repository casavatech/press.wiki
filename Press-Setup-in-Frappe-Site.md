In frappe website



## create a new Team ( optional ) 
## create a cluster with AWS as the provider  and fill the following
	- Name 
	- provisioning 
	    - Region 
	    - ssh key ( should be the same name as  press ssh key, you can get value by running `cat ~/.ssh/authorized_keys
` )
	    - Availability Zone
	- AWS
	- check ` Enable Autoscaling`
![Uploading 34dd93c8e1eea53095c5e29a9e7e98d06a8a085f4eab96637133299abfc905fc.png…]()
<img width="1169" height="889" alt="b08e8e5dc568e7dbf023e4681a1f97ed994f5979f23f11ff2cd2b8663326c04a" src="https://github.com/user-attachments/assets/ea874a30-1dda-4fcc-bc85-a4fd159d4b37" />


## server plan & database plan  & proxy plan 
    - Title
    - plan type ( you might need create a new doc for this ) 
    - Price indian : 0 & USD : 0
    - Cloud Provider
<img width="1163" height="865" alt="image" src="https://github.com/user-attachments/assets/26916814-4b09-4d00-827a-62fe4b9cd0a3" />
<img width="1164" height="267" alt="image" src="https://github.com/user-attachments/assets/88ae4559-85de-46fa-bffb-eb0505848e76" />

## press settings
    - details
        - domain: example.com
        - default cluster 
<img width="1170" height="434" alt="image" src="https://github.com/user-attachments/assets/743efca5-4e7d-49b4-8bb8-82fe807ce457" />

    - Infrastructure
        - Certbot Directory: /home/press/.certbot
        - Webroot Directory: /home/press/.certbot/.webroot
        - EFF Registration Email: your_email_address
        - RSA Key Size: 4096
<img width="1169" height="354" alt="image" src="https://github.com/user-attachments/assets/b25a7a4a-3dc6-4f82-815f-7cab371e573e" />

    - Docker
        - Docker Registry URL, 
        - namespace  : my_namespace
        - username : AWS
        - password : aws ecr-public get-login-password --region us-east-1
        - Docker S3 Access Key : the access key by creating a press user which we did earlier
        - Docker S3 Secret Key : the secret key by creating a press user  which we did earlier
        - Clone Directory: /home/press/press-bench/.clones ( NOTE: verify that this is already present in the server)
        - Build Directory: /home/press/press-bench/.docker-builds

 
![18475d37c778ca6f948fa7684b7bb80c6d39fd7de51fb28495f400d35a892dd9 copy](https://github.com/user-attachments/assets/bc895e08-2097-4437-95f7-5b5d0c7752d1)



## setup root domain
    - domain : example.com
    - default cluster 
    - team 
    - DNS Provider : AWS Route s3
    - Aws Access key : the access key by creating a press user ( same as docker access key)
    - aws secret access key : the secret key by creating a press user ( same as docker access key)
    - AWS Region : ap-south-1
    - click `obtain Certificate`

![cf215f56ba55691adb6bf21d63b45de86f12e3bbb033058d5fe48627d8511403 copy](https://github.com/user-attachments/assets/dd8b0116-9611-4632-b34a-da8b22db4844)

