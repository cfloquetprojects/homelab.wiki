### Introduction:
> This guide is a continuation of my [first guide](https://github.com/cfloquetprojects/homelab/wiki/Installing-&-Configuring-Wireguard-on-Centos-7-Minimal) for installing & configuring [Wireguard](https://www.wireguard.com/) on a `Centos 7` minimal host to use as a VPN server. 

> While `Wireguard` is known for it's high speeds and simple design, it unfortunately lacks somewhat in providing easy to configure logging capabilities straight out of the box on the server side of things.

> That is why today, we will be leveraging the `wireguard-tools` repository (specifically wg-json) to convert the output of wg-show into a `json` file which we can forward to a centralized SIEM for management and analysis. 
