### Introduction 


### Resources
 - Splunk Docs: [Install a *nix Universal Forwarder](https://docs.splunk.com/Documentation/Forwarder/9.0.1/Forwarder/Installanixuniversalforwarder)
 - Patrick Bareiss: [Monitoring Linux Servers with Splunk](https://www.patrick-bareiss.com/monitoring-linux-server-with-splunk/)
 - Splunkbase: [Splunk Add-on for Unix and Linux](https://splunkbase.splunk.com/app/833)
 - Splunk Docs: [Secure Linux Universal Forwarders with a Least Privileged User](https://docs.splunk.com/Documentation/Forwarder/9.0.1/Forwarder/Installleastprivileged)

### Obtaining and Installing Required Apps:
While we are on our deployment server, let's quickly also create an app that can be used to test the monitoring of our *nix based hosts as well

```
$ pwd
/opt/splunk/etc/deployment-apps
$ mkdir -p nix_server_inputs/local
```

For the purposes of this initial test we are just going to monitor the `/var/log/messages` file:

```
$ pwd
/opt/splunk/etc/deployment-apps/nix_server_inputs/local
$ vi inputs.conf
[monitor:///var/log]
disabled = 0
index = unix
whitelist=(messages)
```

### Configure Linux Host and UF for Log Forwarding:
Since we have already retrieved and installed the `Splunk Universal Forwarder` using a guide online (or even the [article I wrote for this exact process](https://github.com/cfloquetprojects/homelab/wiki/Install-&-Configure-Splunk-Universal-Forwarder-on-Linux)) we can now move onto assigning the requisite (read) permissions to allow our dedicated `splunk` user to read critical system logs and files before sending them off. 

Within the context of our test RHEL 7 instance that we will be monitoring using the previously created `nix_server_inputs` app, we will just need to grant the `splunk` user read access to our `/var/log/messages` file as well as our `/var/log/secure` file using the `setfacl` command. 

```
# setfacl -m g:splunk:r /var/log/messages
# setfacl -m g:splunk:r /var/log/secure
```

Now that we have the proper permissions to read the files we will be monitoring, the last change we will need to make to the forwarder before starting it and setting our `admin` account credentials is defining the deployment server that will be administrating that host within the `/opt/splunkforwarder/etc/system/local/deploymentclient.conf` file. 

```
$ pwd
/opt/splunkforwarder/etc/system/local/
$ vi deploymentclient.conf
[deployment-client]
[target-broker:deploymentServer]
targetUri= <ip of deployment server>:8089
```

Start the universal forwarder on the *nix-based host by issuing the following command:

`$ /opt/splunk/bin/splunk start`

After a short while, we should see that deployment client appear within the `Forwarder Management` panel on our dedicated Splunk Deployment Server host. 