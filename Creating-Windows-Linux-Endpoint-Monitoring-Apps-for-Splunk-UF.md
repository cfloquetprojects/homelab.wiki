### Introduction:
Endpoints are a major concern for any security specialist in the modern-era of remote work and thus remote network access. Today we will be creating custom apps to be distributed by our `deployment server` (which we will cover in a later lab) to various different server classes composed of `Windows` and `Linux` hosts. 

### Resources:

- [Securing a New Way of Working: Monitoring Those Endpoints](https://www.splunk.com/en_us/blog/security/securing-a-new-way-of-working-monitoring-those-endpoints.html) is a great article that helped me get my footing in the world of endpoint monitoring using `Universal Forwarders`. 

- [Malware Archeology: Cheat Sheets](https://www.malwarearchaeology.com/cheat-sheets) is a terrific resource for learning what Splunk UF is capable of in terms of applying granular rules to filter out (or whitelist) certain data from application/security logs to reduce the strain on your bandwidth/license requirements. 

- Finally the [Splunk Security Essentials](https://splunkbase.splunk.com/app/3435/) is a terrific Splunk-built app to bolster the toolset of any Splunk security admin from the novice to the professional.

### Pre-Flight Check
It's essential that we have already installed/configured `Splunk Enterprise` on a RHEL 7 (or any Linux based host), as well as have at least one Windows and Linux host to be able to populate and test our server classes. 

> 💡 Every `Splunk Enterprise` instance can be configured to be a deployment/license server, while it is recommended in larger environments to have a dedicated server for both/each of these functions. 

Each host should have the `Splunk Universal Forwarder` installed on that host, without the configuration completed since that requires a deployment server to connect to, while this isn't critical to the success of this lab it will be required for future ones that build off of it. 

### Creating Basic Windows Event Monitoring App:
I've mentioned above that all it takes to activate the deployment server functionality on a `Splunk Enterprise` instance is simply placing an app within the `$SPLUNK_HOME/etc/deployment-apps/` folder on the target instances' filesystem. 

> 💡 The bare minimum file structure required for a Splunk app is simply a named folder within the aforementioned `deployment-apps` folder, and a subfolder to store the configurations named either `local` or `default`, I tend to use `local` for custom apps. 




### Creating Basic Linux Monitoring App: