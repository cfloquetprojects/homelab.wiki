### Introduction
 - The [Pi-hole project](https://github.com/pi-hole/pi-hole) was started in 2015 and has evolved into one of the most popular network-level advertisement and internet tracker blocking application, acting as a DNS sinkhole (and even DHCP server) for private network clients. 

```mermaid
graph LR
    A[Local Network Device] <-- 53/UDP --> B{Pi-hole}
    B -- Malicious/Suspicious Query --> D(Not forwarded, but logged and rejected)
    B <--> C[Upstream Recursive DNS such as Cloudflare, OpenDNS]
    B <-- Conditionally Forwarded Internal Query --> E[Local DNS Server]
```

### References: 
 - Raspberry Pi Software: [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
 - Pi-hole Docs: [Basic Installation](https://docs.pi-hole.net/main/basic-install/)

### Pre-Flight Check:
> 💡 If you are installing on a Raspberry Pi device, I highly recommend using the [free Pi Imager software](https://www.raspberrypi.com/software/) which is extremely intuitive and has Ubuntu 22.04 as well as many other cool Linux distros you can check out. 

1. Properly networked, patched, Ubuntu 22.04 core host. 

    1a. Preferably 512mb+ of RAM, 4gb memory (depending on your log retention/export configuration post-deployment).

2. Requisite software includes `net-tools`, `curl`, and optionally `firewalld` which I use to configure firewalls, but `ufw` is a native firewall for Ubuntu and works just as well. 

> 💣 I strongly recommend taking additional steps to harden your device running pi-hole such as changing any default account passwords, disabling remote login as root, etc. 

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


