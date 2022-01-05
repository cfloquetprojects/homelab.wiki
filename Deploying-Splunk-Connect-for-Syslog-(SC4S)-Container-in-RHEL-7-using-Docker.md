### Introduction
In this lab we will be installing a brand new turnkey solution for the so-called "GDI" (Get Data In) problem in many enterprises, using a novel open-source approach which has since been validated by Splunk and is now branded [Splunk Connect for Syslog](https://splunk.github.io/splunk-connect-for-syslog/1313/)

I'd encourage you to read more about this piece of software using the link I've provided above, but within the context of this lab, we will be providing a reliable means of forwarding syslog events from remote network hosts to our Splunk search head (often cloud hosted) using `Splunk Connect for Syslog (SC4S)`

Due to the complexity of this process, this lab will have several parts embedded within, including the installation of `Docker` and `syslog-ng` on a `RHEL 7` server as well as the actual configuration and setup of the `SC4S` container itself. 

