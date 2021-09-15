### Introduction:
 > [Rsyslog](https://www.rsyslog.com/doc/master/index.html) is a highly flexible, modular, and high-performance system for log processing. 

> A potential use case would be using `Rsyslog` to forward logs from a variety of different devices/platforms, to a centralized server, which then would use Splunks `Universal Forwarder` to send them to a log aggregration/visualization tool (such as Splunk, Kibana, etc.)

> However for the purposes of this lab we will be combining our Splunk application host and centralized logging server into one, simply named `logger01`. 

### Pre-Flight Check:
> Ensure you have a properly updated, networked, and patched CentOS 7 Minimal box. 

> Additionally, we will be forwarding our logs from an Ubuntu 20.04 Host 





