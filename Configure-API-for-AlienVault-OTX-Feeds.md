### Introduction
Today we will be leveraging the use of AT&T Cybersecuritys' [AlienVault Open Threat Exchange](https://otx.alienvault.com/) (OTX) platform to provide better threat hunting and detection capabilities to our security personnel. 

Go ahead and create a free account using their website to register, using the link I provided above. 

OTX allows for security engineers to both submit and receive updates on new threats, indicators of compromise, and other important information that is critical in defending infrastructure from a variety of threats. 

To improve the speed and effectiveness of this integration, we will be using a Python 3 API to automatically fetch the latest information from subscription feeds within OTX called `pulses`. The information obtained from these `pulses` will be integrated into our security controls on a regular basis for better detection and response. 

> 💡 [Mandiant Advantage](https://www.mandiant.com/advantage) is another free threat intelligence platform delivered by Mandiant, a world-renowned, intelligence driven, cyber defense solution provider. However this requires a legitimate business email to use, and this won't be explored in today's lab. 

Agenda:
- Install git, pip, python2 (for legacy apps), python3, and on our heavy forwarder. 

### Pre-Flight Check
We will be using a networked, patched/updated RHEL 8 host which will function as a heavy forwarder that we use will use to host the script which will be reaching out to OTX for threat intelligence data. 

As mentioned above in the introduction, a free OTX account is required for this lab, as there is no other way to subscribe to specific feeds or generate the all important API key.

### Installing Requisite Packages
Let's start out by installing `git` using `dnf`, which is essentially the next generation of `yum` on `Red Hat Enterprise Linux (RHEL)`

`[cfloquet@splhwf01 ~]$ sudo dnf install -y git python2 python3 python3-pip`

We are able to test the installations of both `Python 3` as well as `pip` with the following commands:

```
[cfloquet@splhwf01 ~]$ python3 --version
Python 3.6.8
[cfloquet@splhwf01 ~]$ pip3 --version
pip 9.0.3 from /usr/lib/python3.6/site-packages (python 3.6)
```



