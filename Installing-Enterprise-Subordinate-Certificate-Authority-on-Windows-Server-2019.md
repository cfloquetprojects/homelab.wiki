### Introduction
This article assumes you have read and completed the steps outlined in the previous iteration of this series: [Deploying an Offline Root CA on Windows Server 2019](https://github.com/cfloquetprojects/homelab/wiki/Deploying-Offline-Root-CA-in-Windows-Server-2019)

We will continue on on journey to securing local network communications using certificates by installing and configuring a `Subordinate Certificate Authority (CA)`, which will be used to issue certificates to requesting users and devices. 

In this lab we will be installing `Active Directory Certificate Services (ADCS)` on Windows Server 2019, as well as the `Internet Information Services (IIS)` feature to allow us to field certificate requests from other hosts on the network. 

> Note: the hostnames I will be using for my root and subordinate CAs are respectively `rootca01` and `issuingca01` with my subordinate CA being joined to a fictional domain called `yellowstone.local`, be sure to replace these names with the corresponding hostnames/domain in your environment throughout the lab. 

### Pre-Flight Check:
Installed Windows Server Desktop 2019 box with at least 8gb memory, and added proper DNS/network configuration, and make sure the host is joined to the proper domain.

Set your desired hostname of the `Subordinate CA`, as this should not be changed once ADCS has been installed on the server.

Ensure that you have a forward and reverse lookup `A record` within your local DNS server for both the `CRL` as well as the `Subordinate CA` host, which will be used for publishing your online CA info. For just lab purposes I kept it simple and stuck with just `issuingca01` as the hostname and `crl` for our `CRL`. 

> 💣 Failure to add both of these A Records will result in an unsuccessful deployment of PKI in your environment, so double check this step has been completed and is confirmed working prior to moving on. 

As a best practice, lastly make sure you've retrieved all necessary operating system and security updates. 

### Installing IIS on Subordinate CA:
First thing we need to do is install IIS, which will be used to delegate `Certificate Practice Statement (CPS)` as well as `Certificate Revocation List (CRL)` information to requesting clients over http. 

Log into your `Subordinate CA` as the local administrator and run the following command in powershell to install IIS, as well as the tools required to manage the web server:

`PS> Install-WindowsFeature Web-WebServer -IncludeManagementTools`

#2

Now open an elevated PowerShell prompt, and create a new directory called `pki` within the `C:\` directory using the following:

`PS> new-item -path C:\pki -type directory`

If you already have an existing CPS drafted that you would like to use, you can skip the next step and just copy and paste that into our `C:\pki` directory, however if you dont than you can just create a sample one using the following:

```
PS> write-output "This is a sample CPS." | out-file C:\pki\cps.txt
PS> new-smbshare -name pki C:\pki -FullAccess SYSTEM,"YELLOWSTONE\Domain Admins" -ChangeAccess "YELLOWSTONE\Cert Publishers"
```
Within `Server Manager` on your `Subordinate CA` open the `IIS Manager` and right click on `Default Web Site` to add a virtual directory, which is shown below:

#3

Configure the virtual directory to map to the physical path of the directory we just created a few steps earlier, shown below:

#4

Navigate to the `pki` folder under `Default Web Site` in `IIS Manager` and edit the permissions of the `Authentication` option on the middle menu, like below:

#5

Under the `Security` tab choose to `Edit` the group permissions, and add the `Cert Publishers` group 

#6

Click `OK` and then make sure to check the box to allow `Modify` permissions for the `Cert Publishers` group. 

#7

Now that our `Cert Publishers` group is added, we need to add a user to have regular (read only) permissions for pki, which is the `DefaultAppPool` user within `IIS AppPool`, shown below:
> 💡 Note: You will need to change the `Location` of the `User or Group` search from your domain to the local computer, which is also shown below. 

#8

Confirm that the `DefaultAppPool` identity has been added to the permissions for pki, notably without modification privileges, finally click `Apply`:

#9

It's a good time to quickly restart your IIS Webserver from the `Default Web Site` page, before checking that you've properly configured your `C:\pki` folder by viewing your CPS file through the web application. 

#10

The last leg of configuring IIS is just enabling double escaping, which if you are curious of the security implications of there is a solid `Stack Overflow` post about this configuration on IIS [linked here](https://stackoverflow.com/questions/1453218/is-enabling-double-escaping-dangerous), however since this is just in a lab/learning environment, we will proceed normally. Execute the following commands in an escalated command prompt to enable double escaping, before finally resetting our `IIS Web Server`. 

#11

### Installing Active Directory Certificate Services on Subordinate CA:
> 💡 Remember that our `Subordinate CA` will act as our online issuing CA, which will field requests from other domain-joined hosts on our network, and be online 100% of the time. It's important that we monitor the integrity of this system later on, ideally using an advanced Security Incident and Event Management (SIEM) platform like `Splunk`, which will be discussed and potentially deployed for this purpose in later articles down the road. 

Let's start the installation process in a manner similar to what we did to install `ADCS` on our `Root CA`, by configuring a `CAPolicy.inf` file and storing it on our `C:\Windows` folder to be used in the installation, shown below are the contents of the `CAPolicy.inf` file for our `Subordinate CA`:

```
[Version]
Signature="$Windows NT$"
[PolicyStatementExtension]
Policies=InternalPolicy
[InternalPolicy]
OID= 1.2.3.4.1455.67.89.5
Notice="Legal Policy Statement"
URL=http://crl.yellowstone.local/pki/cps.txt
[Certsrv_Server]
RenewalKeyLength=2048
RenewalValidityPeriod=Years
RenewalValidityPeriodUnits=10
LoadDefaultTemplates=0
AlternateSignatureAlgorithm=0
```

Now as a named domain-administrator open up a `Powershell` prompt and run the following commands to install `ADCS` as well as the required features to have automatic web-enrollment for domain-joined computers. 

```
PS> Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
PS> Add-WindowsFeature Adcs-web-enrollment
PS> Add-WindowsFeature Adcs-Enroll-Web-Svc
```













