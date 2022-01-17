### Introduction:
We have already configured SSL for HTTPS using certificates obtained from our ADCS web server in a [previous guide](https://github.com/cfloquetprojects/homelab/wiki/Adding-ADCS-SSL-Certificates-to-Splunk-Enterprise) so today we will be configuring the traffic encryption of a different segment of the Splunk data architecture. 

This lab will cover the configuration of encrypting the data transfer between universal forwarders residing on different endpoints (in our case will be Windows and RHEL 7 servers) and on-premise `Splunk Enterprise` servers that will act as indexers in this scenario. 


  
 

### Pre-Flight Check:



### 