### Introduction:
- 

### References: 
 - Raspberry Pi Software: [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
 - Pi-hole Docs: [Basic Installation](https://docs.pi-hole.net/main/basic-install/)

### Pre-Flight Check:
> 💡 If you are installing on a Raspberry Pi device, I highly recommend using the [free Pi Imager software](https://www.raspberrypi.com/software/) which is extremely intuitive and has Ubuntu 22.04 as well as many other cool Linux distros you can check out

- Properly networked, updated, patched, Ubuntu 20.04 core host. 
- Preferably 512mb+ of RAM, 4gb memory (depending on your log rotation scheme post installation)

### Installation of Pi-Hole:
 - First things first, we need to make sure our host is updated to the latest version:
```
sudo apt-get -y update && sudo apt-get -y upgrade
```
 - The installation of Pi-Hole on Ubuntu is extremely simple, and requires only one command:  

`curl -sSL https://install.pi-hole.net | sudo bash`

 - This installation process will walk you through the different choices associated with setting up Pi-Hole, namely which upstream DNS provider you would like to use (I chose Cloudflare, or 1.1.1.1):

 - You will be asked to enable the web interface, this is recommended by Pi-Hole developers not not entirely necessary because it opens up a larger attack surface, and we will be feeding our DNS logs to Splunk for analysis later in this guide. 

**Configuring Firewall Rules via UFW:**
 - Ubuntu's native uncomplicated firewall (UFW) is useful for providing an easy method of allowing ports:

```
$ ufw enable
$ ufw allow ssh
```
- The following will allow us to send dnsmasq logs to Splunk later on:

`$ ufw allow 8089/tcp`

- Now let's allow UDP 53 to enable the DNS server to make queries. 

`$ ufw allow 53/udp`

### Sending Pi-Hole Logs to Splunk via Universal Forwarder:
 - Install and do the initial basic config for the Splunk Universal Forwarder using [this guide](https://github.com/cfloquetprojects/homelab/wiki/Install-&-Configure-Splunk-Universal-Forwarder-on-Linux):


