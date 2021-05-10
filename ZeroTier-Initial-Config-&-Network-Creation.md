### PreFlight Check & Prerequisites:
 - [Register for a ZeroTier Account](https://accounts.zerotier.com/auth/realms/zerotier/login-actions/registration?execution=20ac8125-e026-452c-9c0a-c21025c7459b&client_id=zt-central&tab_id=Tm558Ie3AtY) and confirm your email prior to continuing, as you will need this to create the global area network. 
 - Ensure you have atleast two devices to connect to this network already networked and accessible. 
 
### Creating your first network:
 - After you have created your ZeroTier account, navigate to your [ZeroTier Central Network Page](https://my.zerotier.com/network) and create a network. 
 - The first page (shown below) details what the basic information of your network will entail, including a Network ID, Name, Description, and level of access control. 
<img src="https://github.com/cfloquetprojects/homelab/blob/main/ZeroTier%20Docs/1.png" height="300"  />

- We can set our name and description to anything we'd like, but the Network ID is assigned to our network. 
 - After the basic setup is finished, we can choose the private /24 subnet that we can use for our clients, shown below:

<img src="https://github.com/cfloquetprojects/homelab/blob/main/ZeroTier%20Docs/2.png" height="300"  />

- Now it's time (if you haven't already) to install ZeroTier One on the client's your hoping to connect remotely. If you are on Windows you can follow [this link](https://download.zerotier.com/dist/ZeroTier%20One.msi), or if you're on Linux I've outlined the steps below:
 - Let's install ZeroTier with the following command, the first will work if you're in a non-production environment but **if security matters and gpg is at your disposal use the second one**. 
 - Less secure installation:  
`curl -s https://install.zerotier.com | sudo bash`
 - More secure installation:
```
curl -s 'https://raw.githubusercontent.com/zerotier/ZeroTierOne/master/doc/contact%40zerotier.com.gpg' | gpg --import && \
if z=$(curl -s 'https://install.zerotier.com/' | gpg); then echo "$z" | sudo bash; fi
```
 - After downloading and installing ZeroTier we can use `zerotier-cli` to join our existing network:  
`sudo zerotier-cli join <network_id>`
 - This should return a `200 OK` response, which should upon refreshing our ZeroTier Central web client show up as a joined node on our network, which we can authenticate shown below:



<img src="https://github.com/cfloquetprojects/homelab/blob/main/ZeroTier%20Docs/3.png" height="300"  />

- 

<img src="https://github.com/cfloquetprojects/homelab/blob/main/ZeroTier%20Docs/4.png" height="300"  />

