### Introduction:
We have already configured SSL for HTTPS using certificates obtained from our ADCS web server in a [previous guide](https://github.com/cfloquetprojects/homelab/wiki/Adding-ADCS-SSL-Certificates-to-Splunk-Enterprise) so today we will be configuring the traffic encryption of a different segment of the Splunk data architecture. 

This lab will cover the configuration of encrypting the data transfer between universal forwarders residing on different endpoints (in our case will be Windows and RHEL 7 servers) and on-premise `Splunk Enterprise` servers that will act as indexers in this scenario. 

### Resources Used:
- Splunk Docs - [How to obtain certificates signed by a third-party for inter-Splunk communication](https://docs.splunk.com/Documentation/Splunk/8.2.4/Security/Howtogetthird-partycertificates)

- Splunk Docs - [Configure Splunk forwarding to use your own SSL certificates](https://docs.splunk.com/Documentation/Splunk/latest/Security/ConfigureSplunkforwardingtousesignedcertificates)

### Pre-Flight Check:



### 