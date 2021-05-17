### EdgeRouter X PreFlight:
 - [EdgeRouter X](https://store.ui.com/collections/operator-edgemax-routers/products/edgerouter-x) is made by Ubiquiti Networks and includes 5 physical ports with two including PoE capabilities. 
 - Upon first installation we should factory reset the device, which can be done in a variety of ways [outlined by Ubiquiti here.](https://help.ui.com/hc/en-us/articles/205202620-EdgeRouter-Reset-to-Factory-Defaults)
 - I also made sure to download the latest firmware for the product I was working with, which was available for free at [Ubiquiti's download site.](https://www.ui.com/download/edgemax/edgerouter-x/default/edgerouter-er-xer-x-sfpep-r6er-10x-firmware-v209-hotfix1)

### Initial Console Connection:
 - Ensure the router has been reset using the docs I linked above, and also ensure that the device you wish to manage this router from is connected to the router's `eth0` port. 
 - We also need to set a static IP of `192.168.1.2/24` for our managing device, as this will be used to communicate with the default gateway at `192.168.1.2`. 
 - Using your preferred remote CLI client (I used PuTTY) SSH into your EdgeRouter and login using the default factory username/password of `ubnt:ubnt`:  
 - Now we enable configure mode using `configure` and we can set our preferred hostname as well as create our named user:
```
configure
set system host-name edge01
set system login user cfloquet authentication plaintext-password "your_pw_here"
set system login user cfloquet level admin
set system login user cfloquet level admin
```
 - Now that we've got our basics down, we can edit some of the interfaces for future use using descriptions and also set eth1 IP address allowing us to reconnect after our initial setup.
```
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 description LAN
set interfaces ethernet eth2 description DMZ
set interfaces ethernet eth3 description MGMT
delete interfaces ethernet eth1 address dhcp
set interfaces ethernet eth1 address 10.0.1.1/24
set system gateway-address 192.168.1.1
set system name-server 8.8.8.8
#create nat rules above 5000
```



