# Why should I care?
Because GIS cares and we don't want to upset GIS. Below are the best practices as stipulated by GIS/A*STAR as of December 2022. Some are easier/more practical than others, but please do your best to adhere to these guidelines. Briefly, the guidelines are listed below, and then elaborated upon.

# Overview
**DO:**   
1. [SSH access must be restricted, no source of 0.0.0.0/0.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#a-ssh-access-must-be-restricted-no-source-of-00000)  
2. [Disable all ports that are not in use.](https://github.com/scgeiger/awswiki/wiki/EC2-Beast-Practices#2-disable-all-ports-that-are-not-in-use)  
3. [Internet facing ports opened must be audited.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#3-internet-facing-ports-opened-must-be-audited)  
4. [EBS has to be encrypted with at least default encryption.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#3-internet-facing-ports-opened-must-be-audited)  
5. [Inbound traffic must be encrypted, with at least TLS v1.2 and HTTPS](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#5-inbound-traffic-must-be-encrypted-with-at-least-tls-v12-and-https)  
6. [System logs must be enabled, stored for minimum 1 year](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#6-system-logs-must-be-enabled-stored-for-minimum-1-year)  
i) [Auth/secure logs](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#i-authsecure-logs)  
ii) [Web server logs](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#ii-web-server-logs)  
iii) [Rsyslogs](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#iii-rsyslogs)  
7. [ELB, SSL and all resources must use safe ciphers, Key Algorithms and MAC protocols.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#7-elb-ssl-and-all-resources-must-use-safe-ciphers-key-algorithms-and-mac-protocols-refer-to-this-list)  
8. [Regular clean up of old/not in user resources (at least quarterly):](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#8-regular-clean-up-of-oldnot-in-user-resources-at-least-quarterly)  
i) [Security groups](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#i-security-groups)  
ii) [SSH key pairs.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#ii-ssh-key-pairs)  
9. [Patch, update and secure operating system in instance regularly or when major security vulnerability is found.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#9-patch-update-and-secure-operating-system-in-instance-regularly-or-when-major-security-vulnerability-is-found)   
i) [Keep patch/update log(s) for at least 1 year.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#i-keep-patchupdate-logs-for-at-least-1-year)  
10. [Install anti-virus program with latest signatures to protect against malicious programs. E.g. ClamAV.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#10-install-anti-virus-program-with-latest-signatures-to-protect-against-malicious-programs-eg-clamav)  

**DO NOT:**  
1. [Use 0.0.0.0/0 if the instance is not to be public facing.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#1-use-00000-if-the-instance-is-not-to-be-public-facing)  
2. [Use “All traffic” where all ports are opened whenever possible.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#2-use-all-traffic-where-all-ports-are-opened-whenever-possible)  
3. [Share any credentials](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#3-share-any-credentials)  
4. [Use default security groups.](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#4-use-default-security-groups)  


# DO 
## 1. SSH access must be restricted, no source of 0.0.0.0/0.  
SSH from anywhere (0.0.0.0/0) is convenient, but not secure. Access to your machine needs to be specific; this can be done by selecting the proper **security groups**. You encounter this setting when you first set up an EC2 instance.  

![awswiki-secgroup-1](https://user-images.githubusercontent.com/45379939/206081171-14b48b9b-a3c0-439f-8211-dbb0b75f0e01.png)
  
You can select either an existing security group (already configured), or you can [create your own](https://github.com/scgeiger/awswiki/wiki/Creating-a-custom-security-group). Select a group that contains the IP addresses you most often frequent (home, GIS, or another institution). You can check the security group of your machine by navigating to your instance on the console and checking the "Security" tab. 
  
![awswiki-ec2bp-1](https://user-images.githubusercontent.com/45379939/206082411-eb2e5cfc-6ca4-49fe-81af-9542d6470a7f.png)  
  
After your instance is stopped, you can modify your security group. You do not need to remake your instance.  
    
![awswiki-ec2bp-2](https://user-images.githubusercontent.com/45379939/206082740-9a04d176-7991-49dd-bbcd-97520aafdb8b.png)
   
   
## 2. Disable all ports that are not in use.    
When setting up your machine, you can give it multiple ports of access. By default, we typically only use ssh as an inbound port. Other ports could allow web access, SQL access, etc. If you are not using a port to access your machine, remove its permissions. _**Do not** select "All Traffic" for obvious reasons_.

![awswiki-ec2bp-3](https://user-images.githubusercontent.com/45379939/206084998-9e62ab94-d3f3-4f18-8175-7bebec732628.png)
  
  
## 3. Internet facing ports opened must be audited.  
When setting up your machine, there is an option to allow for HTTP or HTTPS access to your EC2 instance (either on the default screen or in the extended network settings options. If you choose to allow web access to your machine, you must request access by _______.
  
![awswiki-ec2bp-4](https://user-images.githubusercontent.com/45379939/206085836-07268e67-da12-4ce3-b8c1-342f8462be18.png)  
  
  
## 4. Elastic block storage has to be encrypted with at least default encryption.  
When attaching elastic block storage to your instance (EBS), it must be encrypted. Check the "Encrypt this volume" box, and then select a custom or default AWS key. **Save the key information somewhere secure.** _Are we allowed to use the default key?_  
  
![awswiki-ebsbp-5](https://user-images.githubusercontent.com/45379939/206089089-8964947e-e681-4d35-a1e1-46837c123816.png)  
  
  
## 5. Inbound traffic must be encrypted, with at least TLS v1.2 and HTTPS  
Inbound traffic refers to the connection between your local machine (laptop/desktop) to your instance. In most cases, you'll be accessing your instance via ssh. However, sometimes you may be accessing an AWS resource through the internet.
  
  
## 6. System logs must be enabled, stored for minimum 1 year  
### i) Auth/secure logs  
  
### ii) Web server logs  
  
### iii) Rsyslogs  
  
  
## 7. ELB, SSL and all resources must use safe ciphers, Key Algorithms and MAC protocols. Refer to this [list.](https://infosec.mozilla.org/guidelines/openssh)  
  
## 8. Regular clean up of old/not in user resources (at least quarterly):  
### i) Security groups  
  
### ii) SSH key pairs.  
  
  
## 9. Patch, update and secure operating system in instance regularly or when major security vulnerability is found.  
### i) Keep patch/update log(s) for at least 1 year.  
  
  
## 10. Install anti-virus program with latest signatures to protect against malicious programs. E.g. ClamAV.  
  
  
# DO NOT:  
## 1. Use 0.0.0.0/0 if the instance is not to be public facing.  
See [point 1](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#a-ssh-access-must-be-restricted-no-source-of-00000) above.  
  
## 2. Use “All traffic” where all ports are opened whenever possible.  
_Not sure where this comes in- referring to HTTP or HTTPS access?_  
  
## 3. Share any credentials    
This pretty much goes without saying. Your keypairs are what let you get into your machine, and will have a .pem or .ppk extension. Don't share them. Your username and password are what allow you to log into the AWS console. Don't share them. Your access key was given to you when you were assigned an IAM role and allows you to configure your account from within your EC2 instance. Don't share it.  
Not sure? Don't share it.  
    
## 4. Use default security groups  
The security groups are what allow you to access your machine from different IP addresses. Do not use the default security group- select or customise your own. For more information, see [point 1](https://github.com/scgeiger/awswiki/wiki/EC2-Best-Practices#a-ssh-access-must-be-restricted-no-source-of-00000) above. _This is redundant, can combine with DONOT1_  
  