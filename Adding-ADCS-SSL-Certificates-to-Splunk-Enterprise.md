### Introduction:
In previous labs we have installed both our `Root CA` as well as our `Subordinate CA` onto standalone and domain-joined (enterprise) hosts, respectively. 

We have also spent time installing and configuring `Splunk` to run on a RHEL 7 instance as a non-root user, the guide that I made for which is [linked here](https://github.com/cfloquetprojects/homelab/wiki/Install-Splunk-Enterprise-on-RHEL-7-as-Non-Root-User). 

I will be making a guide for setting up SAML authentication for easier authentication and user tracking shortly, however within the context of this lab we will only be discussing the process of configuring SSL certificates for Splunk ES using our existing two-tier ADCS infrastructure. 

### Pre-Flight Check:

