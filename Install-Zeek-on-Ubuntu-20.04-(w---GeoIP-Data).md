### Lab Pre-Requisites:
> We will be installing Zeek on an Linux Ubuntu 20.04 LTS Core, and integrating the `libmaxminddb` for geo-
locating IP addresses. 

> You will need to create a [free MaxMind account here](https://www.maxmind.com/en/geolite2/signup) for the `GeoLite2` updated database. 
 
> After creating the account, generate a (free) license key before requesting the download of `GeoLite2 City`

> Make sure that your Ubuntu 20.04 host is properly networked (via /etc/netplan/*.yml) with DNS servers, if not it's shown below:

> If you plan on monitoring several subnets, each should have it's own interface and IP. 

### Installation of Requisite Packages & System Preparation:
 > First we can confirm the distro and version we are running by using the following:

```
cfloquet@zeek:# lsb_release --all
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 20.04.3 LTS
Release:        20.04
Codename:       focal
```

> We will be installing a bevy of different dependencies to run Zeek, which we can do easily with the following, followed by a system update. 

```
$ sudo apt-get -y install cmake make gcc g++ flex bison libpcap-dev libssl-dev python-dev swig zlib1g-dev
$ sudo apt -y update
$ sudo apt -y upgrade
```

> If you have decided to include geo-location data within the Zeek application, you can use an GUI based application such as `WinSCP` or simply `scp` the file onto your Ubuntu 20.04 host. 

> Once the `.tar.gz` file has been successfully transferred over, you can install `libmaxminddb` using the following, and extract the file:

```
$ sudo apt-get -y install libmaxminddb-dev build-essential python3-dev
$ tar --extract --verbose --gunzip --file GeoLite*
```

> With GeoLite2 City extracted, lets copy the `.mmdb` file into a new directory:

```
$ sudo mkdir --parents /usr/share/GeoIP
$ sudo cp GeoLite2-City_20210914/GeoLite2-City.mmdb /usr/share/GeoIP/
```

> Now that we have setup our system and configured the GeoIP dataset for later use, we can install Zeek

## Installing Zeek Network Security Monitor:
> We can use `git` to clone into the official Zeek GitHub page and pull down a copy. 

`$ sudo git clone --recursive https://github.com/zeek/zeek`

> Now we can navigate to the newly installed/added Zeek directory, and begin the configuration. 
```
$ cd zeek/
$ sudo make distclean
$ sudo ./configure --with-geoip=/usr/share/GeoIP
```
> Before proceeding, ensure the previous process completed without any errors. It should give a clear indication of a successful build upon completion. 

> Now we can move onto the make process, which **will likely take a while**, depending on your system resources. 


```
$ cfloquet@zeek:/zeek:# sudo make
$ cfloquet@zeek:/zeek:# sudo make install
```
> Now that the installation has completed, let's create a few symbolic links, and test them with `which`:

```
$ cd ~
$ sudo ln --symbolic /usr/local/zeek/bin/zeek /usr/bin/zeek
$ sudo ln --symbolic /usr/local/zeek/bin/zeekctl /usr/bin/zeekctl
$ which zeek
/usr/bin/zeek
$ which zeekctl
/usr/bin/zeekctl
```
> Adding symbolic links works well, however incase we need to use more functionality of Zeek in the future let's add it's PATH variable 

```
$ echo "export PATH=$PATH:/usr/local/zeek/bin" >> .bashrc
$ tail --lines 1 .bashrc
```

 > At this point the basic installation/setup of Zeek is essentially completed, but we still need to do some manual configurations for specific networks and interfaces we will be monitoring. 

```
cfloquet@zeek:/usr/local/zeek/etc$ cat networks.cfg
<..>

#10.0.0.0/8          Private IP space
#172.16.0.0/12       Private IP space
AA.BB.CC.DD/CIDR     DESC_OF_MONITORED_NETWORK
```









***
 ## Reconfigure System for Cloud-Init, Install NTP, etc. 
 - Now that we have our static interfaces set, lets reconfigure the system for cloud-init (this will reduce the time during reboots):
```
sudo dpkg-reconfigure cloud-init
sudo apt-get purge cloud-init
```
> Now let's backup our existing cloud configuration, to recover from incase we need to:

```
sudo mkdir backup
sudo mv /etc/cloud/ ~/backup
sudo mv /var/lib/cloud/ ~/backup/cloud-lib
```
> Before restarting to apply our changes, let's install NTP to avoid any outdated or improperly dated packages:

```
apt -y update
apt-get install -y ntp
systemctl start ntp
ntpq -p
date
reboot
```
***
## Installing Zeek from OpenSUSE
 - We are now able to use wget to fetch the installation file for Zeek from the [official zeek website](https://zeek.org/get-zeek/) using OpenSUSE. 
 - Let's start by copying the installation file directory pertaining to our chosen host OS (Ubuntu 18.04) to the `.list` file in `/etc/apt/sources.list.d`:  
```
sudo sh -c "echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_20.04/ /' > /etc/apt/sources.list.d/security:zeek.list" 
```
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

### Assigning Zeek Listening Interfaces:
 - Now that we have Zeek installed, let us go ahead and configure it. 
 - Start by opening the `node.cfg` file at `/opt/zeek/etc` and configuring your Zeek system to something similar to the screenshot below:

 - ![Zeek Interfaces](https://github.com/cfloquetprojects/homelab/blob/main/ZeekDocs/int.PNG)

 - Navigate to this file and open it using the text editor of your choice (nano is easier for beginners, but I would recommend Vim.)
```
cd /opt/zeek/etc
cfloquet@zeek01:/opt/zeek/etc# vi node.cfg
```
 - Adjust the hostnames and corresponding interfaces for the adjacent DMZ and MGMT networks. 
 - We will be creating a "Cluster Setup", which allows us to control different nodes froma single ZeekControl manager system, which you can find out more at [Zeeks Online Documentation Hub](https://docs.zeek.org/en/current/cluster-setup.html). 

 - Now while we are still inside of the `/opt/zeek/etc` folder, we will need to add a couple of lines to our `networks.cfg` file. 
`cfloquet@zeek01:/opt/zeek/etc# vi networks.cfg`
 - Add as many lines is required to define the different networks/interfaces we will be monitoring using zeek:
```
X.X.X.X/YY Network-Name
X.X.A.A/BB Network-Name
```
 - It's also important that we tell Zeek to look for our newly created local configurations, we can do that by editing `local.zeek` within that same `/opt/zeek/etc` folder that we should already be in. 
 - Open the local.zeek file and add the line below to the end:
`@load policy/tuning/json-logs`
 - Lastly we need to change the rate in which our logs are forwarded, which can be done inside of the `zeekctl.log` file within `/opt/zeek/etc`
 - Find the `LogRotationInterval` setting and **make the appropriate change to 86400** to allow for optimized log sending. 
