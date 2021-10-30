### Introduction
> This article assumes you have read and completed the steps outlined in the previous iteration of this series: [Deploying an Offline Root CA on Windows Server 2019](https://github.com/cfloquetprojects/homelab/wiki/Deploying-Offline-Root-CA-in-Windows-Server-2019)

> We will continue on on journey to securing local network communications using certificates by installing and configuring a `Subordinate Certificate Authority (CA)`, which will be used to issue certificates to requesting users and devices. 

### Pre-Flight Check:
> Installed Windows Server Desktop 2019 box with atleast 8gb memory, and added proper DNS/network configuration.

> Set your desired hostname of the `Subordinate CA`, as this cannot be changed once ADCS has been installed on the server.

> Retrieved all necessary updates (as well as automatic ones if needed)

### Installing Active Directory Certificate Services on the Subordinate CA:
> Just as we did on the `Root CA` earlier, we will now install ADCS through Server Manager, however this time we will include IIS as well which will be used to serve the certificates to requesting parties:

> A simple one-liner in Powershell should be sufficient to install all of the roles/features we will need:

```
PS> Add-WindowsFeature -IncludeManagementTools -Name ADCS-Cert-Authority, `
ADCS-Web-Enrollment, Web-Default-Doc, Web-Dir-Browsing, Web-Http-Errors, `
Web-Static-Content, Web-Http-Redirect, Web-Http-Logging, Web-Log-Libraries, `
Web-Request-Monitor, Web-Http-Tracing, Web-Stat-Compression, Web-Filtering, `
Web-Windows-Auth, Web-ASP, Web-ISAPI-Ext
```

> Even though a reboot isn't technically necessary for these changes to go into effect, for the purposes of consistency and avoiding any mishaps we can reboot before moving onto the next step. 

> While our `Subordinate/Issuing CA` is rebooting, now is the time to make sure we have a proper DNS entries setup for our corresponding `Root CA` and `Subordinate Enterprise CA`, respectively. 

> 💣: Failure to add DNS entries on your DNS servers for the new CAs will result in `CRL Unavailable` errors down the road, make sure this step is completed and tested as working prior to moving onwards in the lab!

> Once the host has rebooted, within `Server Manager 2019` you should see a prompt to configure the newly installed `Active Directory Certificate Services (ADCS)` server on the host. Start the wizard, and if needed, alter the credentials being used to a named domain administrator account for your enterprise domain. 

#1

> When selecting roles to configure, we should choose both `Certificate Authority`, as well as `Certificate Authority Web Enrollment` to allow for hosts on our network to request new certificates. 

#2

> We should configure this CA as our `Enterprise CA`, as it is a member of a domain, and gives us a bit more flexibility in terms of issuing CAs and supporting auto-enrollment through [Kerberos](https://web.mit.edu/kerberos/) (domain) authentication. 

#3

> On the next step, since we have already configured our `Root CA` we can choose the `Subordinate CA` option, and after the installation we will submit an official certificate request to our `Offline Root CA`

#4

> 