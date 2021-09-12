### Pre-Flight Check:
 > Ensure you have a working & running Pi-Hole host, with firewall ports open for forwarding `dnsmasq` logs.
 > An updated, patched, & properly networked Ubuntu 20.04 LTS Core Server with Spunk running in a docker container, a guide for which can be [found here](https://github.com/cfloquetprojects/homelab/wiki/Splunk-Docker-Container-on-Ubuntu-20.04)

### Configuring Pi-Hole for sending logs to Splunk:
> Ensure you install the Splunk Universal Forwarder on Pi-Hole using [a guide I recently created](https://github.com/cfloquetprojects/homelab/wiki/Install-&-Configure-Splunk-Universal-Forwarder-on-Linux)

> Next SSH into your Pi-Hole and add the following configuration by creating a new `.conf` file:

```
$ vi /etc/dnsmasq.d/02-pihole-splunk.conf
log-queries=extra
```
> Now simply restart your Pi-Hole with the following:

`pihole restartdns`

### Creating Splunk Pi-Hole Receiver:
> 
