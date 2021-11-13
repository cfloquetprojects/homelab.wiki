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

### Configuring ADCS as Enterprise Subordinate Certificate Authority:

> Once the host has rebooted, within `Server Manager 2019` you should see a prompt to configure the newly installed `Active Directory Certificate Services (ADCS)` server on the host. Start the wizard, and if needed, alter the credentials being used to a named domain administrator account for your enterprise domain. 

#1

> When selecting roles to configure, we should choose both `Certificate Authority`, as well as `Certificate Authority Web Enrollment` to allow for hosts on our network to request new certificates. 

#2

> We should configure this CA as our `Enterprise CA`, as it is a member of a domain, and gives us a bit more flexibility in terms of issuing CAs and supporting auto-enrollment through [Kerberos](https://web.mit.edu/kerberos/) (domain) authentication. 

#3

> On the next step, since we have already configured our `Root CA` we can choose the `Subordinate CA` option, and after the installation we will submit an official certificate request to our `Offline Root CA`

#4

> Since this is the first time we are configuring our `Subordinate/Issuing CA` we will need to create a new private key for it:

#5

> When selecting a cryptographic provider and hashing algorithm, SHA1 is the default, however Windows deprecated the use of SHA1 hashes several years ago, so we should use something a bit more secure: SHA256. 

#6

> Choose a name for the CA and inspect the other fields to ensure they match the correct domain you want to be setting this `Subordinate CA` up to serve certificates to:

#7

> Since this is the `Subordinate CA`, we will be saving the CA certificate request locally before sending it manually to the offline root CA:

#8

> Choose the location of the certificate services database and logs location (C:\Windows\System32\Certlog), which should only really be changed if you have specific requirements or a preexisting configuration. 

#9

> Once we hit `Configure` we will get some warning messages about the installation being incomplete (shown below), since we still need to request, approve, and import the CA Certificate from our `Offline Root CA`. 

#10

#11

### Requesting, Approving, & Importing CA Certificate:
> Now that we have both our `Offline Root CA` and our `Enterprise Subordinate CA` installed & configured, it's time to copy the contents of the `C:\Windows\System32\certsrv\CertEnroll` folder on our `Root CA` to our `Subordinate CA`, once completed, the folder of the `Subordinate CA` should look something like this: 

 #12

> We will also need to copy over the request that we saved locally earlier on in this lab from our `Subordinate CA` over to our `Root CA` to be approved. Ensure that your `.req` file is securely transferred and stored in a proper location (I stored mine under a new folder under `C:\Users\Administrator\Documents\cert-requests\`) on the `Root CA` prior to moving onwards. 

> At this point you should be able to use `nslookup` from our `Root CA` to check that our DNS server is resolving to the correct IP address. 

#13

> Now that we've confirmed proper DNS resolution (for both forward and reverse lookups), we can issue our first certificate to our `Subordinate CA` :

#14

> Navigate to and select your imported `.req` file from your `Subordinate CA`:

#15

> Once opened, the certificate request will then be listed under `Pending Requests` on the `Root CA`. Right-click the request, choose `All Tasks` followed by `Issue`.

#16

> Navigate to the newly issued certificate within `Issued Certificates`, right click on the certificate, choose `Open` and then navigate to the `Details` tab before finally copying the certificate to a file:

#17

> Within the `Certificate Export Wizard` make sure that `.pkcs` format has been selected:

#18 

> Give a proper name to your `.pkcs` file and copy it in a similar manner to the files before back to your `Subordinate CA` in order to install the issued certificate. 

### Configuring Enterprise Subordinate Certificate Authority:
> Once the `.pkcs` file has been successfully transferred back to our `Subordinate CA`, I find it to be best to give our host a quick reboot, and ensure that we are logging in with domain admin credentials (rather than local admin) to avoid potential permissions issues. 

> Now that the host is rebooted, and we are signed in as a named domain administrator, we are able to install our new certificate with the following in `Certificate Manager`:

#19

> 