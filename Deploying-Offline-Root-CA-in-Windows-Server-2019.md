### Introduction:

Certificate Authorities play a critical role in securing any enterprise infrastructure, namely through the use of encryption and verifying the identity of a certain party or individual through a trusted third party. 

We will be deploying [Active Directory Certificate Services](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831740(v=ws.11)) onto a `Windows Server Desktop 2019` box, which will function as our offline root certificate authority (CA). 

This root certificate authority will be used to provide certificates to our domain-joined `Subordinate Certificate Authority`, which will remain online and be used to issue certificates as they are requested. 

### Pre-Flight Check:
Installed Windows Server Desktop 2019 box with atleast 8gb memory, this is preferably a physical box that can be stored in a secure physical location, but since we are in a lab environment we are just running a VM with a virtual NIC that has a configured IP to receive updates, as well as to the initial exchange of certificates. 

Be sure to set the proper hostnames of both your `Subordinate CA` as well as your `Root CA`, as these cannot be changed once ADCS has been installed on the server. 

Retrieved all necessary updates (as well as automatic ones if needed), and keep in mind that our Root CA will not be joined to any domain, so any security policies like password-complexity enforcement that would normally be enforced via GPO should be applied locally manually.

If you are operating in a production environment, it's highly recommended that you use an external flash drive as a means of storing the Root CA VM (or better yet, and unused laptop), however we won't be covering these steps within the scope of today's lab.

### Installing Active Directory Certificate Services (ADCS) on Windows Server Core 2019:
> 💣 Ensure that your Standalone Root CA is not and has not been joined to any domain, as we want to limit access to this host as much as possible, and keep it completely offline after initial installation & use.

Open notepad on your `Standalone Root CA` and create your `CAPolicy.inf`, using the template shown below as an example. The most important field to change here is the `URL`, which is what you will be working with long term so make sure the name you choose is one that is canonically correct. 

```
[Version]
Signature="$Windows NT$"
[PolicyStatementExtension]
Policies=InternalPolicy
[InternalPolicy]
OID= 1.2.3.4.1455.67.89.5
Notice="Legal Policy Statement"
URL=http://crl.lab.local/pki/cps.txt
[Certsrv_Server]
RenewalKeyLength=2048
RenewalValidityPeriod=Years
RenewalValidityPeriodUnits=20
CRLPeriod=weeks
CRLPeriodUnits=26
CRLDeltaPeriod=Days
CRLDeltaPeriodUnits=0
LoadDefaultTemplates=0
AlternateSignatureAlgorithm=0
```

Now that our `CAPolicy.inf` has been set, we are able to add and configure the ADCS feature, be sure you change the "CACommonName" to what you'd like your RootCA to be named, probably just your hostname. 

```
PS> Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
PS> Install-AdcsCertificationAuthority –CAType StandaloneRootCA –CACommonName "LabRootCA" –KeyLength 4096 –HashAlgorithm SHA256 –CryptoProviderName "RSA#Microsoft Software Key Storage Provider"
```

Using the base url which you defined earlier, run the following commands to set the proper distribution point and avoid some tedious headache via the GUI menu in Server Manager. 

> 💣 It may be tempting to employ the use of `HTTPS` here, but the reason we aren't is since it requires SSL and certificate validation. This insecure URL will only be used to download Certificate Practice Statements (CPS) as well as our Certificate Revocation List (CRL), and we will be able to configure SSL for web enrollment later on in a lab further down the road. 

```
$crllist = Get-CACrlDistributionPoint; foreach ($crl in $crllist) {Remove-CACrlDistributionPoint $crl.uri -Force};
Add-CACRLDistributionPoint -Uri C:\Windows\System32\CertSrv\CertEnroll\%3%8.crl -PublishToServer -Force
Add-CACRLDistributionPoint -Uri http://crl.lab.local/pki/%3%8.crl -AddToCertificateCDP -Force
$aialist = Get-CAAuthorityInformationAccess; foreach ($aia in $aialist) {Remove-CAAuthorityInformationAccess $aia.uri -Force};
```

Now we are able to use the `certutil` combined with the `-setreg` flag to configure the overlap and validity period of our Root CA, which can be set according to your personal or wider organizations' needs:

```
PS> certutil -setreg CA\CRLOverlapPeriodUnits 12
PS> certutil -setreg CA\CRLOverlapPeriod "Hours"
PS> certutil -setreg CA\ValidityPeriodUnits 10
PS> certutil -setreg CA\ValidityPeriod "Years"
PS> certutil -setreg CA\AuditFilter 127
PS> restart-service certsvc
PS> certutil -crl
```

We should now be able to verify that exactly two CRL distribution points have been published using the following command in powershell:

```
PS> certutil –dspublish –f WINCARoot_LabRootCA.crt RootCA
PS> certutil –addstore –f root WINCARoot_LabRootCA.crt
PS> certutil –addstore –f root LabRootCA.crl
```

### Post-Install Configuration of ADCS:

> Upon a restart of the Windows Server, we should see the familiar alert that a newly installed feature/role is ready for configuration within `Windows Server Desktop 2019`:

> Start the GUI Wizard for configuring Active Directory Certificate Services (ADCS) (shown below):

![2](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/2.png)

> Now we are able to set the credentials that will be used when doing the initial configuration of ADCS, in our case for this standalone Root CA, we will be using the local Administrator account to authenticate:

![3](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/3.png)

> Since this is our Root CA, we really only have one role to configure (that will change for the Enterprise Subordinate CA), which is the `Certificate Authority` role:

![4](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/4.PNG)

> When specifying the setup type of the CA, we are forced to choose `Standalone CA` since we will not be joining our Root CA to any domain (for security reasons). 

![5](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/5.PNG)

> Be sure to mark this CA as your `Root CA`, rather than the `Subordinate CA` that we will be installing/configuring later on. 

![6](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/6.PNG)

> Since this is the first CA we have deployed in our environment, we don't have an existing private key to use, so we will need to create a new one:

![7](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/7.PNG)

> After choosing to create a new private key, we have the option or selecting the cryptographic provider and hash algorithm. It's important to remember that Windows has since [deprecated the use of SHA1 hashing algorithms](https://social.technet.microsoft.com/wiki/contents/articles/32288.windows-enforcement-of-sha1-certificates.aspx) so we will need to use at the very least a SHA256 hashing algorithm:

![8](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/8.PNG)

> Let's specify the name of our Root CA, which should ideally follow a simple, meaningful naming convention:

![9](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/9.png)

> One of the last steps in configuration is choosing the validity period for the Root CA, the default period is typically 5 years, but I'm going to choose 1 year for the context of this lab. 

![10](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/10.PNG)

> Finally we need to choose the location of the certificate services database, as well as the logs location, which can be configured for a specific environment but for now we will keep it at `C:\Windows\System32\Certlog`:

![11](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/11.PNG)

> Before deploying our configuration there will be a page to review the configuration, which should look similar to the one shown below, hit `Configure` once you have confirmed the settings:

![12](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/12.png)

> You should now see a notification indicating the successful configuration of ADCS on Windows Server Manager:

![13](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/13.png)

### Configuring CA Extensions
> The next step is to configure our `Certificate Revocation List (CRL)` Distribution Point, which by default use both `ldap://` as well as `file://` locations, but since this server will remain offline most of the time, so we will need to apply some additional configuration. 

> Begin this configuration by going to ADCS within Windows Server Manager, and going into the Certificate Authority management:

![14](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/14.png)

> Right click on the specific CA (name of which you defined earlier) you will be configuring, and click on `View Certificate` and navigate to the `Details` tab to confirm the settings are applied which you configured earlier, shown below:

![15](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/15.png)

> Next we can begin configuration of our CA extensions by going to the `Extensions` tab within our existing CA properties screen:

> Before adding our `Subordinate CA` as a distribution point, ensure that ‘Publish CRLs to this location’ and ‘Publish Delta CRLs to this location’ are selected on the default `C:\Windows\System32\CertSrv\CertEnroll` location, which should be the default setting. 

> Additionally, for each existing distribution point (DP), remove any check marks enabled for `Include in CRLs`

> Now we should be ready to add the correct DP to our Root CA, which can be done by adding a new entry within the `CRL Distribution Point (DP)` extension:
> Note: I have only copied the existing location configuration and replaced <ServerDNSName> with the FQDN of the `Subordinate CA` that we will be installing later on. 

>**EX:**
> - Default of `http://<ServerDNSName>/CertEnroll/<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl`
> - to: `http://yourSubCAFQDN.domain.com/CertEnroll/<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl`

![16](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/16.png)

> Now that we have configured the `CRL Distribution Point`, we need to configure the `Authority Information Access (AIA) locations` for the CA:
> We will need to do a similar task of unchecking `Include in the AIA extensions of issued certificates for all existing locations`, copying the existing `http://` location, and adding a new one while changing the `<ServerDNSName>` field to the FQDN of the `Subordinate CA`:

![17](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/17.png)

> You should be prompted to restart Active Directory Certificate Services (ADCS) for the changes to take effect, which you should do immediately. 

> Once it has restarted, exit out of the CA properties and navigate to the `Revoked Certificates` node to configure the `CRL Publication Interval` for the `Root CA` to be 1 year:

![18](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/18.png)

> Now that we have configured our `CRL Publishing Interval` we can publish our revoked certificates, shown below:

![19](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/19.png)

> If the certificates were successfully published, we should be able to view them via the directory we configured earlier on `C:\Windows\System32\CertSrv\CertEnroll` and view the CRL as well as the root CA certificate.

![20](https://github.com/cfloquetprojects/homelab/blob/main/ADCS/offline-rootca-guide/20.png)

> We have now successfully deployed a new offline root CA, and can move onto [Step 2](https://github.com/cfloquetprojects/homelab/wiki/Installing-Subordinate-Issuing-Certificate-Authority-on-Windows-Server-2019) which is installing the domain-joined `Enterprise Subordinate CA` which will have an IIS web server installed for issuing certificates on demand. 

