### Introduction:
 - Endpoints are a major concern for any security specialist in the modern-era of remote work and thus remote network access. Todays lab covers steps to more effectively monitor and log `Windows 10` endpoints in particular, since these are most often used by employees and thus extremely common targets for malware. 
 - The following is not an exhaustive list of notable events to monitor, but for our use cases is what will be covered:
    - Local & Domain Authentication Audit Logs
    - New Process Creation Activity
    - Printer Activity 
    - USB Device Activity
    - New File Creation Activity
    - Audit Logs Cleared

### Resources:
- Splunkbase: [Splunk Add-on for Microsoft Windows](https://splunkbase.splunk.com/app/742/)
- Splunk Blog: [Securing a New Way of Working: Monitoring Those Endpoints](https://www.splunk.com/en_us/blog/security/securing-a-new-way-of-working-monitoring-those-endpoints.html)
- [Malware Archeology: Cheat Sheets](https://www.malwarearchaeology.com/cheat-sheets) 
- Splunkbase: [Splunk Security Essentials](https://splunkbase.splunk.com/app/3435/)
- Splunk .Conf 2016: [Universal Forwarder Security: Don't Input More Than Data Into Your Splunk Environment](https://conf.splunk.com/files/2016/slides/universal-forwarder-security-dont-input-more-than-data-into-your-splunk-environment.pdf)
- Splunk .Conf 2020: [How to Mitigate Insider Threat With Splunk UBA](https://conf.splunk.com/files/2020/slides/SEC1623C.pdf)
 - Splunk Blog: [ATT&CK-ing The Adversary: Episode 1 - A New Hope](https://www.splunk.com/en_us/blog/security/att-ck-ing-the-adversary-episode-1-a-new-hope.html)
 - Splunk Blog: [ATT&CK-ing The Adversary: Episode 2 - Hunting with ATT&CK in Splunk](https://www.splunk.com/en_us/blog/security/att-ck-ing-the-adversary-episode-2-hunting-with-att-ck-in-splunk.htmly)
 - Splunk Blog: [ATT&CK-ing The Adversary: Episode 3 - Operationalizing ATT&CK with Splunk](https://www.splunk.com/en_us/blog/security/att-ck-ing-the-adversary-episode-3-operationalizing-att-ck-with-splunk.html)

### Pre-Flight Check
It's essential that we have already installed/configured `Splunk Enterprise` on a RHEL 7 (or any Linux based host), as well as have at least one Windows and Linux host to be able to populate and test our server classes, if you are unsure how to install the Universal Forwarder give [the guide I wrote](https://github.com/cfloquetprojects/homelab/wiki/Install-&-Configure-Splunk-Universal-Forwarder-on-Linux) a try. 

> 💡 Every `Splunk Enterprise` instance can be configured to be a deployment/license server, while it is recommended in larger environments to have a dedicated server for both/each of these functions. 

Each host should have the `Splunk Universal Forwarder` installed on that host, without the configuration completed since that requires a deployment server to connect to, while this isn't critical to the success of this lab it will be required for future ones that build off of it. 

### Creating Basic Splunk Deployment App:
I've mentioned above that all it takes to activate the deployment server functionality on a `Splunk Enterprise` instance is simply placing an app within the `$SPLUNK_HOME/etc/deployment-apps/` folder on the target instances' filesystem. 

> 💡 The bare minimum file structure required for a Splunk app is simply a named folder within the aforementioned `deployment-apps` folder, and a subfolder to store the configurations named either `local` or `default`, I tend to use `local` for custom apps. 

Let's kick off the process of creating/configuring a `Splunk Deployment Server` by creating our first deployment app within the correct folder path (shown below), which will be called `win_client_inputs`:

```
$ pwd
/opt/splunk/etc/deployment-apps
$ mkdir -p win_client_inputs/local
```

Now that we have our first deployment app created within the proper directory, let's store an `inputs.conf` file within the `local` directory of that app, which will act as the configuration file dictating which files/folders we'd like to monitor on the clients where that app is deployed. 

> 💡 It's important to remember that not all of the clients we will be administrating/managing from this deployment server will have identical apps, with the appropriate apps being assigned to their associated clients/servers through the use of server classes, which we will explore later in the lab. 

```
$ pwd
/opt/splunk/etc/deployment-apps/win_client_inputs/local
$ vi inputs.conf
[WinEventLog://Security]
disabled=0
index=wineventlog
current_only=1
```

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

### 

```
$ 
```

