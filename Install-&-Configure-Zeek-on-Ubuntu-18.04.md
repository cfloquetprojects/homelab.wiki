## PreFlight Check:
### Lab Prerequisites:
 - We will be installing Zeek on an Linux Ubuntu 18.04 CLI (no desktop) box:
 - Make sure that your Ubuntu 18.04 host is properly networked with DNS servers, if not it's shown below:
 - If you plan on monitoring several subnets, each should have it's own interface and IP. 

### Setting a Static IP & updating Ubuntu Linux 18.04:
![Zeek network](https://github.com/cfloquetprojects/homelab/blob/main/zeekNetworkConfig.PNG)
 - The image above shows how to configure static IPs for different interfaces on Ubuntu. 
 - Below we will use apt to install an update:
```
cfloquet@zeek01:~$ sudo apt update
Downloading and Installing Zeek
Warning, do not use tabs in .yaml files, as this will cause errors. 