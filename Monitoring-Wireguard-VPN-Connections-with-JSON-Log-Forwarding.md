### Introduction:
> This guide is a continuation of my [first guide](https://github.com/cfloquetprojects/homelab/wiki/Installing-&-Configuring-Wireguard-on-Centos-7-Minimal) for installing & configuring [Wireguard](https://www.wireguard.com/) on a `Centos 7` minimal host to use as a VPN server. 

> While `Wireguard` is known for it's high speeds and simple design, it unfortunately lacks somewhat in providing easy to configure logging capabilities straight out of the box on the server side of things.

> That is why today, we will be leveraging the `wireguard-tools` repository (specifically wg-json) to convert the output of wg-show into a `json` file which we can forward to a centralized SIEM for management and analysis. 

> The reason why we will be using [JSON](https://www.json.org/json-en.html) specifically, rather than a different format is simply that it is widely accepted across many different SIEMs and also offers decent performance. 

### Pre-Flight Check:
> We will be making changes to an already networked, updated, and installed `Wireguard VPN Server` on `Centos 7`. If you aren't at this stage of deployment yet please read my previous post that I linked earlier in the document. 

> Be sure that your system has both `wireguard-tools`,`wget`, as well as the latest `epel-release` installed on it, if you aren't sure if you do just run the commands below:

```
$ yum -y install epel-release
$ yum -y install wget wireguard-tools
```

### Test wireguard-tools and create json directory:
> Before we proceed further let's test our wireguard-tools installation by issuing the `wg show`

``
[cfloquet@wireguard01]$ wg show
interface: wg0
  public key: hD1I9tpsPoOOxxMm3gpoXDMUMIIJGxrfQ6vhXCH6oQo=
  private key: (hidden)
  listening port: 51263

peer: quDzy...
  preshared key: (hidden)
  endpoint: 73.17.150.243:4826
  allowed ips: 10.0.4.3/32
  latest handshake: 35 seconds ago
  transfer: 185.12 MiB received, 989.15 MiB sent
```

> If `wg show` outputted something similar to what is shown above, you have successfully installed `wireguard-tools`, and we can now move onto creating the folder structure for the `wg-json` script. 

> If you plan on taking advantage of more (or all) features of wireguard-tools feel free to clone their entire [GitHub Repo](https://github.com/WireGuard/wireguard-tools), however for our purposes we will only be using `wg-json`, so that is the only file we will download and use. 

> Create whatever directory structure (or lackthereof) for storing your `wg-json` and `logger.bash` scripts, I have chosen to follow `wireguard-tools` structure within my existing `wireguard` folder incase I choose to get more packages in the future, so my scripts will be stored under `/etc/wireguard/wireguard-tools/contrib/json/`

`$ mkdir -p /etc/wireguard/wireguard-tools/contrib/json/`

### Retrieve `wg-json` & logger.bash script from WireGuard on GitHub:
> We will retrieve the `wg-json` [script](https://github.com/WireGuard/wireguard-tools/blob/master/contrib/json/wg-json) which converts `wg-show` output into JSON format from WireGuard's Github which can be [found here](https://github.com/WireGuard). 

> All credit for the script goes to the owners, and developers of `wg-json` and `wireguard-tools`, with me only having worked on a much smaller bash script which trims out private info after these fields have been retrieved, and stores the log file under a new timestamped name in a separate folder (/var/log/wireguard)

> While we are getting `wg-json` we can also grab my `logger.bash` script which I have [uploaded here](https://github.com/cfloquetprojects/homelab/blob/main/Wireguard/logger.bash):

```
$ pwd
/etc/wireguard/wireguard-tools/contrib/json
$ wget https://raw.githubusercontent.com/WireGuard/wireguard-tools/b906ecb614d93a69ef78c67bfd240554fbc95270/contrib/json/wg-json
$ wget https://raw.githubusercontent.com/cfloquetprojects/homelab/main/Wireguard/logger.bash
```



