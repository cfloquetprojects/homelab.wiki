## PreFlight Check:
### Lab Prerequisites:
 - We will be installing Zeek on an Linux Ubuntu 18.04 CLI (no desktop) box:
 - Make sure that your Ubuntu 18.04 host is properly networked with DNS servers, if not it's shown below:
 - If you plan on monitoring several subnets, each should have it's own interface and IP. 

### Setting a Static IP & updating Ubuntu Linux 18.04:
![Zeek network](https://github.com/cfloquetprojects/homelab/blob/main/ZeekDocs/zeekInt.PNG)
 - The image above shows how to configure static IPs for different interfaces on Ubuntu. 
 - You should now be able to ping google.com, as well as any other resolvable WAN address. 
 - Below we will use apt to install an update:

```
cfloquet@zeek01:~$ sudo apt update
Downloading and Installing Zeek
Warning, do not use tabs in .yaml files, as this will cause errors.
```

***
 ## Reconfigure System for Cloud-Init, Install NTP, etc. 
 - Now that we have our static interfaces set, lets reconfigure the system for cloud-init (this will reduce the time during reboots):
```
dpkg-reconfigure cloud-init
apt-get purge cloud-init
mkdir backup
mv /etc/cloud/ ~/backup
mv /var/lib/cloud/ ~/backup/cloud-lib
```
- Before restarting to apply our changes, let's install NTP to avoid any outdated or improperly dated packages:
```
apt update
apt-get install ntp
systemctl start ntp
ntpq -p
date
reboot
```
***
## Installing Zeek from OpenSUSE
 - We are now able to use wget to fetch the installation file for Zeek from the [official zeek website](https://zeek.org/get-zeek/) using OpenSUSE. 
 - Let's start by copying the installation file directory pertaining to our chosen host OS (Ubuntu 18.04) to the `.list` file in `/etc/apt/sources.list.d`  
`sudo sh -c "echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_18.04/ /' > /etc/apt/sources.list.d/security:zeek.list" `
 - Now we are able to issue a wget request for the Request.Key file and save it within the output file of Release.key
`wget -nv https://download.opensuse.org/repositories/security:zeek/xUbuntu_18.04/Release.key -O Release.key`
 - Now we will be adding the downloaded key to our own GPG keyring to be able to verify Zeek's release file. 
```
sudo apt-key add - < Release.key
sudo apt-get -y update
sudo apt-get -y install zeek
```
***
## Configuring Zeek in Ubuntu 18.04:
- All zeek files will be under the path: /opt/zeek
- Configurations will be under the directory: /opt/zeek/etc
- Log files will be under the directory: /opt/zeek/logs