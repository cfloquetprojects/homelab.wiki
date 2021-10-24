### Introduction:
> Certificate Authorities play a critical role in securing any enterprise infrastructure, namely through the use of encryption and verifying the identity of a certain party or individual through a trusted third party. 

> We will be deploying [Active Directory Certificate Services](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831740(v=ws.11)) onto a `Windows Server Desktop 2019` box, which will function as our offline root certificate authority (CA). 

> This root certificate authority will be used to provide certificates to our domain-joined `Subordinate Certificate Authority`, which will remain online and be used to issue certificates as they are requested. 

### Pre-Flight Check:
> Installed Windows Server Desktop 2019 box with atleast 8gb memory, and added proper DNS/network configuration. 

> Be sure to set the proper hostnames of both your `Subordinate CA` as well as your `Root CA`, as these cannot be changed once ADCS has been installed on the server. 

> Retrieved all necessary updates (as well as automatic ones if needed), and enabled remote management of this host. 

### Installing Active Directory Certificate Services (ADCS) on Windows Server Core 2019:
> After our root CA is networked and updated, we are able to add the ADCS feature by going to `Manage > Add Roles and Features > Role-based Installation`

> Select your local server to install ADCS on, and on the next page check `Active Directory Certificate Services` (shown below):

#picture

> We are also able to install ADCS using a simple one-liner using an escalated powershell, if you'd prefer that method:

`PS> Add-WindowsFeature -Name ADCS-Cert-Authority -IncludeManagementTools`

> Upon a restart of the Windows Server, we should see the familiar alert that a newly installed feature/role is ready for configuration within `Windows Server Desktop 2019`:

> Start the GUI Wizard for configuring Active Directory Certificate Services (ADCS) (shown below):

#2

> Now we are able to set the credentials that will be used when doing the initial configuration of ADCS, in our case for this standalone Root CA, we will be using the local Administrator account to authenticate:

#3

> Since this is our Root CA, we really only have one role to configure (that will change for the Enterprise Subordinate CA), which is the `Certificate Authority` role:

#4

> When specifying the setup type of the CA, we are forced to choose `Standalone CA` since we will not be joining our Root CA to any domain (for security reasons). 

#5

> Be sure to mark this CA as your `Root CA`, rather than the `Subordinate CA` that we will be installing/configuring later on. 

#6

> Since this is the first CA we have deployed in our environment, we don't have an existing private key to use, so we will need to create a new one:

#7

> After choosing to create a new private key, we have the option or selecting the cryptographic provider and hash algorithm. It's important to remember that Windows has since [deprecated the use of SHA1 hashing algorithms](https://social.technet.microsoft.com/wiki/contents/articles/32288.windows-enforcement-of-sha1-certificates.aspx) so we will need to use at the very least a SHA256 hashing algorithm:

#8

> Let's specify the name of our Root CA, which should ideally follow a simple, meaningful naming convention:

#9

> One of the last steps in configuration is choosing the validity period for the Root CA, the default period is typically 5 years, but I'm going to choose 1 year for the context of this lab. 

#10

> Finally we need to choose the location of the certificate services database, as well as the logs location, which can be configured for a specific environment but for now we will keep it at `C:\Windows\System32\Certlog`:

#11

# Later

> Our Root CA is now installed, we just have some configuration left to do, starting with reiterating our choice for the length of the Root CA to be 5 years:




```
certutil -setreg CA\ValidityPeriod "Years"
certutil -setreg CA\ValidityPeriodUnits 5
```

> The DSConfigDN and DSDomainDN are important parameters for adding an domain joined Enterprise Subordinate CA (which we will do later on) So you need to replace the “DC=” values with your actual AD Domain values:

```
certutil -setreg CA\DSConfigDN "CN=Configuration,DC=intra,DC=domain,DC=ch"
certutil -setreg CA\DSDomainDN "DC=intra,DC=domain,DC=ch"
```
