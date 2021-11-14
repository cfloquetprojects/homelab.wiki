### Introduction
So far we have successfully installed `Wireguard VPN` onto a `Centos 7` host and properly configured the routing to allow basically any connection, however in todays lab we are going to attempt to better secure this remote connection by using a `Jump` box. 

> A [Jump Server](https://en.wikipedia.org/wiki/Jump_server) is commonly used to access and manage networks, effectively bottlenecking access to a particular location to a single hardened system. 

While there are many different steps to effectively harden `Centos 7`, the only ones that we will be taking in todays lab are the following: 

- Creating a new uniquely named local user, and disabling root login via `/etc/ssh/sshd_config`
- Enabling and configuring firewall with `firewalld`
- Joining our Jump server to an existing AD domain for user authentication
- Enabling MFA on our domain accounts for the Jump server 

### Pre-Flight Check

- Ensure that you have `Wireguard VPN` installed on a separate VM (maybe using my [previous guide](https://github.com/cfloquetprojects/homelab/wiki/Installing-&-Configuring-Wireguard-on-Centos-7-Minimal)) 
 within the same subnet as the one we will be using as our Jump server, likely both on a DMZ network.

- You can also use [another guide](https://github.com/cfloquetprojects/homelab/wiki/Joining-Linux-Host-to-Existing-AD-Domain) I've previously made on joining both `Fedora` and `Debian` hosts to Windows AD Domains. 

- Make sure you have a Windows 10 host that we can use to RDP into for accessing other systems on the network from a controlled environment. 

### Adjust iptables Rules on Wireguard to Limit Network Access:
First thing we need to do is adjust what hosts our `Wireguard VPN` server can talk to, since right now we are essentially allowing it to interact and connect with any hosts on the network. 

Since we already have our iptables rules configured via a `.bash` scripts that reside within our `/etc/wireguard` folder, we can make some simple changes to the iptables rules within our `PostUp` and `PostDown` configurations to only allow our clients to interact with our Jump server:

```
cfloquet@wireguard01:/etc/wireguard/helper# vi addRules.bash
<...>
## IPv4 ##
$IPT -t nat -I POSTROUTING 1 -s $SUB_NET -o $IN_FACE -j MASQUERADE
$IPT -I INPUT 1 -i $WG_FACE -j ACCEPT
# allow anything inbound to VPN client
$IPT -I FORWARD 1 -i $IN_FACE -o $WG_FACE -j ACCEPT
# limit outbound traffic to just jump server
$IPT -I FORWARD 1 -i $WG_FACE -d 10.0.0.0/16,192.168.1.0/24 -j DROP
$IPT -I FORWARD 1 -i $WG_FACE -d 10.0.2.4/32 -j ACCEPT
$IPT -I INPUT 1 -i $IN_FACE -p udp --dport $WG_PORT -j ACCEPT
<...>
```


```
cfloquet@wireguard:/etc/wireguard/helper# vi delRules.bash
<...>
# IPv4 rules #
$IPT -t nat -D POSTROUTING -s $SUB_NET -o $IN_FACE -j MASQUERADE
$IPT -D INPUT -i $WG_FACE -j ACCEPT
$IPT -D FORWARD -i $IN_FACE -o $WG_FACE -j ACCEPT
# limit outbound traffic to just jump server
$IPT -D FORWARD 1 -i $WG_FACE -d 10.0.0.0/16,192.168.1.0/24 -j DROP
$IPT -D FORWARD 1 -i $WG_FACE -d 10.0.2.4/32 -j ACCEPT
$IPT -D INPUT -i $IN_FACE -p udp --dport $WG_PORT -j ACCEPT
<...>
cfloquet@wireguard:/etc/wireguard/helper# systemctl restart wg-quick@wg0.service
```







