### Introduction:
 > [Zeek](https://zeek.org/) is an extremely powerful open-source network monitoring solution that was developed in 1994 by [Vern Paxson](https://en.wikipedia.org/wiki/Vern_Paxson) at Lawrence Berkeley National Labs. 

 > [Suricata](https://suricata.io/) is an open-source threat detection engine, developed by the Open Information Security Foundation (OISF) in late 2009. Suricata separates itself by being multi-threaded, and thus highly scalable/balanceable in larger workload/enterprise environments.

> We will be combining the forces of both `Zeek/Bro` as well as `Suricata` to deliver powerful network security monitoring and intrusion detection capabilities to our SOC, and security personnel. 

### Pre-Flight Check:
> Ensure that your RedHat Enterprise Linux 8 host is properly networked, and has been registered to an existing RedHat account using `subscription-manager` in order to get access to the latest patches & updates:
