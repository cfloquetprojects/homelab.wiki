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

 > You will be asked to enable the web interface, this is recommended by Pi-Hole developers not not entirely necessary because it opens up a larger attack surface, and we will be feeding our DNS logs to Splunk for analysis later in this guide. 

### Sending Pi-Hole Logs to Splunk via Universal Forwarder:
 > Install and do the initial basic config for the Splunk Universal Forwarder using [this guide](https://github.com/cfloquetprojects/homelab/wiki/Install-&-Configure-Splunk-Universal-Forwarder-on-Linux):

> Once you have Splunks Universal Forwarder installed and configured, let's add a `splunk` user:

**Fedora/Debian:**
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
> Splunk now runs under the `splunk` user, so let's change to that id and change to the Splunk install directory

```
sudo su – splunk
cd /opt/splunkforwarder/bin
```
> Let's change the admin password of the forwarder to something complex and unique (default: is changeme):
`./splunk edit user admin -password <new password> -role admin -auth admin:changeme`
 
> If you haven't already configured your local Splunk log ingesting server, do that now with the following:

`./splunk add forward-server <host>:<port> -auth admin:<password>`

> Now let's set what to monitor and forward: 

`./splunk add monitor /var/log/`

> Lastly an optional solution to storage problems we could see down the road is simply a log rotation scheme:

> Edit /etc/logrotate.conf and add the following (this will rotate when the size hits 5G, the new log file it creates will be owned by `splunk/splunk` with 740 permissions, and we’ll keep up to 20 files)

```
/var/log/udp514.log {
    size 1g 
    create 740 splunk splunk
    rotate 10
}
```

