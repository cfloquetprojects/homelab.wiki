### Pre-Flight Check:
 > Updated, patched, and properly networked Windows Server box with `DNS Manager` installed. 
 
> Tested & working Pi-Hole AD Blocker with necessary ports allowed through firewall (53/udp), a guide for which can be [found here](https://github.com/cfloquetprojects/homelab/wiki/Install-&-Configure-Pi-Hole-on-Ubuntu-20.04)

### Configuring AD DNS Forwarder via DNS Manager:
> Within `Server Manager` GUI, go to `Manage\DNS Manager`

![1](https://github.com/cfloquetprojects/homelab/blob/main/WinDocs/PiHoleDNSIntegration/1.png)

> Right click on the server you want to edit, and select Properties:

![2](https://github.com/cfloquetprojects/homelab/blob/main/WinDocs/PiHoleDNSIntegration/2.png)

> On the `Forwarders` tab click on the `Edit` button, you make notes of the existing upstream DNS servers prior to removing them, incase things go sideways.

![3](https://github.com/cfloquetprojects/homelab/blob/main/WinDocs/PiHoleDNSIntegration/3.png)

> Click `Apply` button, then click on the `Root Hints` tab.

> We should write down or save a copy of all the existing entries in this window, and make a backup before removing them. Once that has been done and safely/securely stored, remove ALL entries from this list and click 'OK'. 

> You should now begin seeing DNS queries from ADDS on Pi-Hole's web interface or your Splunk Dashboard!


