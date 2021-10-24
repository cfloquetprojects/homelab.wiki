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
