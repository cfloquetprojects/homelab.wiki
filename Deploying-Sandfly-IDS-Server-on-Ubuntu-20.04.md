### Introduction:
Today we will be deploying an agentless intrusion detection system (IDS) built for Linux systems called [Sandfly](https://www.sandflysecurity.com/) to monitor many hosts at once for malicious activity without installing any endpoint protection software on those hosts, which may require updates/patches over time. 

Sandfly has an intuitive web interface which, in later guides we will be adding SSL (using certs from our existing ADCS PKI setup) to in order to secure it a bit further, but for now this will not be covered in todays tutorial. 

[Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/?amazon-linux-whats-new.sort-by=item.additionalFields.postDateTime&amazon-linux-whats-new.sort-order=desc) is based on the long time enterprise staple of Red Hat Enterprise Linux (RHEL), but is essentially free to download and use in your own environment, as well as running in AWS ECS, aside from the normal costs of operating an EC2 instance, that is. 

[Ubuntu](https://ubuntu.com/) has been the bedrock for many servers for many years given that it is open-source, and rather stable while being extremely compatible/flexible. In this case we will be using `Ubuntu v20.04 LTS` given it has support until 2030. 

I will be showing how to install `Docker` as well as `Sandfly IDS` on both types of systems using their maximum security [installation architecture guide](https://support.sandflysecurity.com/support/solutions/articles/72000078450-standard-security-vs-maximum-security-install) in a series of tutorials going forward, since I've found `Sandfly IDS` to be a remarkably useful and effective tool for any investigator/engineer tasked with monitoring/maintaining the security of Linux systems. 

### Resources:
 - [Sandfly Installation Docs](https://support.sandflysecurity.com/support/solutions/folders/72000044380)

 - [Sandfly Standard vs. Maximum Security Installation](https://support.sandflysecurity.com/support/solutions/articles/72000078450-standard-security-vs-maximum-security-install)

 - [Sandfly GitHub](https://github.com/sandflysecurity)

 - [AWS Docs: Installing Docker on ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html)

### Pre-flight Check:
- I will be showing instructions for both `AL2` as well as `Ubuntu v20.04` operating systems, but technically you only will need two hosts of a one or the other, and only one for what we will be doing in todays lab. 

- Ensure that both hosts have been networked with static IPv4 addresses within your internal lab environment, if you have a DHCP server with reservations created thats terrific, but if not you can set your static IPv4 address for `Ubuntu` using the `/etc/netplan/*.yaml` file and for `AL2` I used [cloud-inits docs](https://cloudinit.readthedocs.io/en/latest/topics/network-config-format-v1.html#network-config-v1) to set a static IP within `/etc/cloud/cloud.cfg.d/99_onprem.cfg`. 

- Make sure that your host that will be acting as your server has a **resolveable DNS entry in your local DNS server**, this will play a role in the `Sandfly IDS` installation process, as well as is good practice for private networks. 

- It's a good idea to get Sandflys' 12-month free [starter license](https://www.sandflysecurity.com/get-sandfly/#plan-starter), since it is free for up to 500 hosts which well exceeds the volume of our lab environment. 

- Prior to moving onto the guide, make sure you have retrieved the latest packages from their respective distributors with the following:

**AL2:**  
`$ sudo yum -y update`

**Ubuntu:**
```
$ sudo apt-get -y update
$ sudo apt-get -y upgrade
```

### Installing Docker on AL2 and Ubuntu 20.04:
The first step is to install `Docker` on the system that will be acting as our server within the server/scanning node architecture that I referred to earlier. 

Log into your AL2/Ubuntu instance as a user with `sudoer` privileges, we will be creating a `sandfly` user to add to the `docker` group to perform the installation without `sudoer` privileges but for the initial installation we will need them. 

`$  sudo amazon-linux-extras install docker`

Next, as a matter of convenience, we will be installing both `net-tools` as well a `firewalld` to both apply firewall rules as well as manage listening connections and confirm our containers are working properly. 

`$  sudo yum install -y net-tools firewalld`

Now we will create our `sandfly` user and add them to the `docker` group in order for them to be able to run and manage the containers that will be used to run `Sandfly IDS`. 

```
$ sudo useradd sandfly
$ sudo usermod -aG docker sandfly
```

### Setting Firewall Rules for Web Access and REST API:
Since `ufw` is built into `Ubuntu`, we will be using that for simple firewalling, whereas on `AL2` we will be using the more complex but far more robust `firewalld`. 

Below are shown the commands to install/enable firewalls on their respective distributions, which you will again need to run as a user with `sudoer` privileges:
> 💡 The port 5673/tcp that we will be enabling is for the [RabbitMQ](https://www.rabbitmq.com/) messaging protocol (AMQP) that `Sandfly` nodes use to communicate back to our central server. 

 **AL2:**
```
$ sudo yum -y install firewalld
$ sudo firewall-cmd --add-service=https --permanent
$ sudo firewall-cmd --add-service=http --permanent
$ sudo firewall-cmd --add-port=5673/tcp --permanent
$ sudo firewall-cmd --reload
$ sudo firewall-cmd --list-all
```

**Ubuntu:**
```
$ sudo ufw allow ssh
$ sudo ufw allow https
$ sudo ufw allow http
$ sudo ufw allow 5673/tcp
```


### Installing Sandfly IDS:




