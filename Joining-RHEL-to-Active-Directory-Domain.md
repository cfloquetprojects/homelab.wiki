### Introduction:
In this lab we will be using the [System Security Services Daemon (SSSD)](https://en.wikipedia.org/wiki/System_Security_Services_Daemon) as well as as [realmd](https://www.freedesktop.org/software/realmd/) as a means of connecting and authenticating a RHEL 7 box on our LAN to our existing `Active Directory (AD)` infrastructure. 

`SSSD` is often used as a means of accessing user directories as a means of authentication because of it's highly configurable nature, as well as the fact that it's capable of user caching, which allows for offline logins using domain credentials. It also includes functionality such as `Pluggable Authentication Modules (PAM)`, `Name Switch Service (NSS)` integration, and thus is the recommended choice by Red Hat as the component to connect any RHEL system with Active Directory servers (or any LDAP or Kerberos server for that matter). 

This guide is based off of an [existing guide written by RedHat](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/integrating_rhel_systems_directly_with_windows_active_directory/connecting-rhel-systems-directly-to-ad-using-sssd_integrating-rhel-systems-directly-with-active-directory) which can be found on their website, along with much more in depth documentation for a host of different functionality. 

### Pre-Flight Check:
It's critical that we have already configured our RHEL 7 instance to receive package updates using `subscription-manager`, as this will allow us to use `yum` to install the requisite packages. 

Ensure that your `Active Directory Domain Controller` is functioning and online, as well as have an `A-record` on your local DNS server created for the host that you are attempting to join. 

### Configuring Proper Encryption Types on DC for RHEL (pre Windows 2016):
`SSSD` is capable of supporting newer AES-128 and AES-256 Kerberos encryption types, while also supporting the older (and deprecated) RC4 encryption, which may not be true of older DCs on some legacy installations. 

> 💡 It's my understanding from [this Microsoft docs article](https://docs.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-configure-encryption-types-allowed-for-kerberos) that the deprecated RC4 encryption is no longer default for the deployment we will be using in today's lab (Windows Server 2019), and so the next step may not be necessary for you:

We can use `ksetup` to configure our encryption types on our local DC, and if this is a required step for you, open up a command prompt on your DC to add the modern encryption types:

```
ksetup /setenctypeattr FQDN>domain.com RC4-HMAC-MD5 AES128-CTS-HMAC-SHA1-96 AES256-CTS-HMAC-SHA1-96
ksetup /setenctypeattr FQDN>yourhost.domain.com RC4-HMAC-MD5 AES128-CTS-HMAC-SHA1-96 AES256-CTS-HMAC-SHA1-96
```

#1


