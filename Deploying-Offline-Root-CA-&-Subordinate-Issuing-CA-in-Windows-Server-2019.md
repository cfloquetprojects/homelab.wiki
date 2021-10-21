### Introduction:
> Certificate Authorities play a critical role in securing any enterprise infrastructure, namely through the use of encryption and verifying the identity of a certain party or individual through a trusted third party. 

> We will be deploying [Active Directory Certificate Services](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831740(v=ws.11)) onto a `Windows Server Core 2019` box, which will function as our offline root certificate authority (CA). 

> This root certificate authority will be used to provide certificates to our domain-joined `Subordinate Certificate Authority`, which will remain online and be used to issue certificates as they are requested. 

### Pre-Flight Check:
> Installed Windows Server Core 2019 box with atleast 4gb memory, and added proper DNS/network configuration. 

> Retrieved all necessary updates (as well as automatic ones if needed), and enabled remote management of this host. 

### Installing Active Directory Certificate Services (ADCS) on Windows Server Core 2019:
> After our root CA is networked and updated, we are able to add the ADCS feature with the following:

`Add-WindowsFeature Adcs-Cert-Authority`
> Install ADCS & configure it for our specific purposes: 
> - StandaloneRootCA is simply the type of Certificate Authority we are installing
> - Common Name is just the specific hostname or domain name of that root CA. 
> - Validity period defines the lifetime of your CA certificate, which we will use the default of 5 years. 

`Install-AdcsCertificationAuthority -CAType StandaloneRootCa -CACommonName Company-RootCA -ValidityPeriodUnits 5`


