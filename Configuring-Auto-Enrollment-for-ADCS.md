### Introduction
In parts [one](https://github.com/cfloquetprojects/homelab/wiki/Deploying-Offline-Root-CA-in-Windows-Server-2019) and [two](https://github.com/cfloquetprojects/homelab/wiki/Installing-Enterprise-Subordinate-Certificate-Authority-on-Windows-Server-2019) of this series, we installed an offline `Standalone CA` to act as our `Root CA`, and last time we setup our `Enterprise Subordinate CA` to act as our `Issuing CA`, using `IIS` to field requests from other domain-joined computers and issue certificates.

Now, we will be configuring `auto-enrollment`, to allow for domain-joined computers to automatically be issued computer certificates. Microsoft Docs already has a [good article](https://docs.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/configure-server-certificate-autoenrollment) on this process, but for the sake of creating my own documentation for such an important function seemed worthwhile. 

In short, we will just be modifying the GPO settings on our `Subordinate CA` to enable `Auto-Enrollment`, and also create a new certificate template for client to server authentication within our LAN. 

### Pre-Flight Check:
Again, this lab is predicated on the fact that you have completed both iterations of my articles on [Deploying an Offline Root CA](https://github.com/cfloquetprojects/homelab/wiki/Deploying-Offline-Root-CA-in-Windows-Server-2019) as well as [Installing Subordinate Issuing Certificate Authority](https://github.com/cfloquetprojects/homelab/wiki/Installing-Enterprise-Subordinate-Certificate-Authority-on-Windows-Server-2019) 

### Configuring Auto-Enrollment:
Open your `Group Policy Editor` for the `Default Domain Policy` on your `ADDC` server, in my case I have a headless (core) AD server that is managed by a `Windows Server 2019 Desktop` server, and that is what I am using to configure domain-level group policy, shown below:

#1

Within `Computer Configuration > Policies > Windows Settings > Security Settings > Public Key Policies` choose `Certificate Services Client - Auto-Enrollment` and right click to select `Properties`:

#2

Make sure the policy is enabled, as well as both of the options are checked (shown below):

#3

Back on our `Subordinate CA`, go into your CA snap-in (or Certificate Manager) and right click on `Certificate Templates` before choosing to `Manage`:

#4

Our next step is to find the `Workstation Authentication` template, and duplicate that template, so we are able to use it for domain-level authentication for each domain-joined endpoint. 

#5



