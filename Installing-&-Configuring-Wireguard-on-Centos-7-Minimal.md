## Pre-Flight Check:
 ### Requisites:
 - Centos 7 box is properly networked. 

### Installation:
 - Let's start by getting an update and installing the latest versions of what we need. 
```
[cfloquet@wireguard ~]$ sudo yum -y install yum-utils epel-release
[cfloquet@wireguard ~]$ sudo yum -y update
```
- Luckily, a signed module is available as built-in to CentOS's kernel-plus, let's install that now:
```
[cfloquet@wireguard ~]$ sudo yum-config-manager --setopt=centosplus.includepkgs=kernel-plus --enablerepo=centosplus --save
[cfloquet@wireguard ~]$ sudo sed -e 's/^DEFAULTKERNEL=kernel$/DEFAULTKERNEL=kernel-plus/' -i /etc/sysconfig/kernel
[cfloquet@wireguard ~]$ sudo yum install kernel-plus wireguard-tools
[cfloquet@wireguard ~]$ reboot
```

## Configuring Wireguard VPN Server:
 - The default installation directory is located at `/etc/wireguard`, which we will navigate into to create the public/private key pair that is needed for this wireguard server. 
```
root@sec440wg:~# cd /etc/wireguard
# we can create our key pair for wireguard using this one liner
root@sec440wg:/etc/wireguard# wg genkey | tee privatekey | wg pubkey > publickey
# this will set our private key to read only for everyone, eliminating tampering
root@sec440wg:/etc/wireguard# chmod 400 privatekey
```
 - Now that we have our key pair, we can create the config file for Wireguard:
```
root@sec440wg:/etc/wireguard# vi wg0.conf
...
[Interface]
PrivateKey = private_key_of_wg_server
Address = internal_wg_server_ip (ex: 10.20.10.1/24)
ListenPort = 51263 (must be allowed through firewalls)

[Peer]
PublicKey = public_key_of_peer
PreSharedKey = preshared_key
AllowedIPs = ip_of_VPN_client/32
...
root@sec440wg:/etc/wireguard# cat wg0.conf
```
 - The only port you need to open on the firewall is the port you specified for listening. 
 - Now lets move over to our Wireguard client (Linux) to begin the client setup before returning to the server. 

### Wireguard Client Installation & Config (Ubuntu Linux):
 - Similarly to the server, lets start by updating our host packages before installing Wireguard:
```
cfloquet@wgclient:~$ sudo apt -y update
cfloquet@wgclient:~$ sudo apt -y upgrade
cfloquet@wgclient:~$ sudo apt-get -y install wireguard
# We are able to verify a successful installation by running the following:
cfloquet@wgclient:~$ sudo dpkg -l | grep wireguard
```
 - Next let's navigate into Wireguards installation directory and generate a key pair for authentication:
```
root@wgclient:~# cd /etc/wireguard
# Generate public and private keys with one command using piping
root@wgclient:/etc/wireguard# wg genkey | tee privatekey | wg pubkey > publickey
root@wgclient:/etc/wireguard# nano wg0.conf
...
# client config
[Interface]
PrivateKey = client_private_key
Address = ip_of_client_within_target_subnet/24
DNS = 10.8.0.1,8.8.8.8
ListenPort = 4826
MTU = 1280

[Peer]
AllowedIPs = 0.0.0.0/0,::/0
Endpoint = _public_ip_of_target_vpn_server
PersistentKeepalive = 25
PresharedKey = pre_shared_key
PublicKey = server_pubic_key

...
cfloquet@wgclient:/etc/wireguard# sudo wg-quick up wg0
```
## Configure Routing, Tunneling, and NAT for WireGuard:
 - First we need to set the wireguard server to be able to route traffic. 
```
root@wireguard:~# cat /proc/sys/net/ipv4/ip_forward
0
# If the returned result is 1, skip the next step, where we make it permanent
root@wireguard:~# echo "net.ipv4.ip_forward = 1" > /etc/sysctl.conf
root@wireguard:~# sysctl -w net.ipv4.ip_forward=1
root@wireguard:~# cat /proc/sys/net/ipv4/ip_forward
1
```
 - Now we can add two lines to our existing wg0.conf file, PostUp and PostDown:
```
root@wireguard:~# nano /etc/wireguard/wg0.conf
<...>
[Interface]
PrivateKey = private_key_of_wg_server
Address = internal_wg_server_ip (ex: 10.20.10.1/24)
ListenPort = 51263 (must be allowed through firewalls)

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o <name_of_interface> -j MASQUERADE; iptables -A INPUT -s <vpn_network/CIDR> -p udp -m udp --dport 53 -m conntrack --ctstate NEW -j ACCEPT
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o <name_of_interface> -j MASQUERADE; iptables -D INPUT -s <vpn_network/CIDR> -p udp -m udp --dport 53 -m conntrack --ctstate NEW -j ACCEPT

[Peer]
PublicKey = public_key_of_peer
PreSharedKey = preshared_key
AllowedIPs = ip_of_VPN_client/32
<...>
root@wireguard:~#
```

### Client Config for Split/Full Tunnel
 - Now we are able to configure the client to forward all traffic, or just traffic destined for the remote LAN. 
```
[Peer]
PublicKey = public_key_of_wireguard_server
PreSharedKey = preshared_key
AllowedIps = desired_network_ID/CIDR, 0.0.0.0/0 # use this if you want all VPN traffic (full-tunnel)
EndPoint =  public_ip_of_vpn_server:port
```


