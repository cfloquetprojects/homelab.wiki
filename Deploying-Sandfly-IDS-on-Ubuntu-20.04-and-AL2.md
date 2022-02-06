### Introduction:
Today we will be deploying an agentless intrusion detection system (IDS) built for Linux systems called [Sandfly](https://www.sandflysecurity.com/) to monitor many hosts at once for malicious activity without installing any endpoint protection software on those hosts, which may require updates/patches over time. 

Sandfly has an intuitive web interface which, in later guides we will be adding SSL (using certs from our existing ADCS PKI setup) to in order to secure it a bit further, but for now this will not be covered in todays tutorial. 

[Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/?amazon-linux-whats-new.sort-by=item.additionalFields.postDateTime&amazon-linux-whats-new.sort-order=desc) is based on the long time enterprise staple of Red Hat Enterprise Linux (RHEL), but is essentially free to download and use in your own environment, as well as running in AWS ECS, aside from the normal costs of operating an EC2 instance, that is. 

[Ubuntu](https://ubuntu.com/) has been the bedrock for many servers for many years given that it is open-source, and rather stable while being extremely compatible/flexible. In this case we will be using `Ubuntu v20.04] given it has support until 2030. 



I will be showing how to install `Docker` as well as `Sandfly IDS` on both types of systems using their [maximum security installation architecture](https://support.sandflysecurity.com/support/solutions/articles/72000078450-standard-security-vs-maximum-security-install) in a series of tutorials going forward, since I've found `Sandfly IDS` to be a remarkably useful and effective tool for any investigator/engineer tasked with monitoring/maintaining the security of Linux systems. 

### Resources:
 - [Sandfly Installation Docs](https://support.sandflysecurity.com/support/solutions/folders/72000044380)

 - [Sandfly Standard vs. Maximum Security Installation](https://support.sandflysecurity.com/support/solutions/articles/72000078450-standard-security-vs-maximum-security-install)

 - [Sandfly GitHub](https://github.com/sandflysecurity)

 - [AWS Docs: Installing Docker on ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html)

### Pre-flight Check:

### Installing Docker on AL2 and Ubuntu 20.04:
The first step is to install `Docker` on the system that will be acting as our server within the server/scanning node architecture that I referred to earlier. 

### Setting Firewall Rules for Web Access and REST API:

### Installing Sandfly IDS:




