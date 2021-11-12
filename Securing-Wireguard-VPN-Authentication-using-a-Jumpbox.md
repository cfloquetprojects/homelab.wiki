### Introduction
So far we have successfully installed `Wireguard VPN` onto a `Centos 7` host and properly configured the routing to allow basically any connection, however in todays lab we are going to attempt to better secure this remote connection by using a `Jump` box. 

> A [Jump Server](https://en.wikipedia.org/wiki/Jump_server) is commonly used to access and manage networks, effectively bottlenecking access to a particular location to a single hardened system. 

While there are many different steps to effectively harden `Centos 7`, the only ones that we will be taking in todays lab are the following: 

- Creating a new uniquely named local user, and disabling root login via `/etc/ssh/sshd_config`
- Enabling and configuring firewall with `firewalld`
- Joining our Jump server to an existing AD domain for user authentication
- Enabling MFA on our domain accounts for the Jump server 

### Pre-Flight Check

- Ensure that you have `Wireguard VPN` installed (maybe using my [previous guide](https://github.com/cfloquetprojects/homelab/wiki/Installing-&-Configuring-Wireguard-on-Centos-7-Minimal)) 

- You can also use [another guide](https://github.com/cfloquetprojects/homelab/wiki/Joining-Linux-Host-to-Existing-AD-Domain) I've previously made on joining both `Fedora` and `Debian` hosts to Windows AD Domains. 









