### Pre-Flight Check:
 > Properly networked, updated, patched, Ubuntu 20.04 core host. 
 > Preferably 512mb+ of RAM, 4gb memory (depending on your log rotation scheme post installation)

### Installation of Pi-Hole:
 > First things first, we need to make sure our host is updated to the latest version:
```
sudo apt-get -y update && sudo apt-get -y upgrade
```
 > The installation of Pi-Hole on Ubuntu is extremely simple, and requires only one command:  

`curl -sSL https://install.pi-hole.net | sudo bash`

 > This installation process will walk you through the different choices associated with setting up Pi-Hole, namely which upstream DNS provider you would like to use (I chose Cloudflare, or 1.1.1.1):

 > You will be asked to enable the web interface, this is reccomended by Pi-Hole developers not not entirely necessary because it opens up a larger attack surface, and we will be feeding our DNS logs to Splunk for analysis later in this guide. 

### Sending Pi-Hole Logs to Splunk via Universal Forwarder:
 > Install and do the initial basic config for the Splunk Universal Forwarder using [this guide](https://github.com/cfloquetprojects/homelab/wiki/Install-&-Configure-Splunk-Universal-Forwarder-on-Linux):

> Once you have Splunks Universal Forwarder installed and configured, let's add a `splunk` user:

```
sudo useradd splunk
sudo groupadd splunk ## the group may be created already
sudo chown splunk:splunk /opt/splunkforwarder/
sudo -H -u splunk /opt/splunkforwarder/bin/splunk start
```
 > Now let's configure the Universal Forwarder to run on boot:

`sudo /opt/splunkforwarder/bin/splunk enable boot-start -user splunk`

 > We need to make sure the `splunk` user has access to the logs it will be ingesting:

`sudo -R chgrp splunk /var/log/`

> Reboot your pi and confirm splunk is running using the right id (splunk):

```
sudo reboot -r now
ps -ef | grep splunk
```

> cd /opt/splunkforwarder/bin

