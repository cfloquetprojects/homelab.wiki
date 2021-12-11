### Introduction
 - Today we will be using a free Splunk enterprise instance as a primary heavy forwarder in an example enterprise logging environment. Later labs will cover the use of custom APIs, integrations, and apps that we will implement to achieve more value from these tools. 

 - While we will be performing the initial installation steps for `Splunk` as the `root` user, we will be running Splunk from an dedicated service account, and severely restricting access to our `root` user account for security purposes. 

### Pre-Flight Check
 > 💡 We will be registering our host for updates, so ensure you have created a valid [Red Hat Developer Account](https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/registrations?client_id=rhd-web&redirect_uri=https%3A%2F%2Fdevelopers.redhat.com&state=3f6b0055-5ecb-4291-b0d4-2d44693ee41e&response_mode=fragment&response_type=code&scope=openid&nonce=2a42f4ef-ef32-476b-8fe6-85d4be794d86), which is not only free, but includes up to 16 different licenses for personal use, which is more than enough for us to get by in our lab environment. 

- Now that we have our `Red Hat Developer Account` created, we can link it to our host for updates, and attach the account to complete the linkage using the commands below:

```
# subscription-manager register
*enter developer account credentials*
# subscription-manager attach --auto
# subscription-manager status
```

- Now that we have our host registered, we can update our system using `yum -y update`, and while it's updating make sure you read on about creating a Splunk.com account for downloading the free enterprise installer. 

`# yum -y update`

- While we are still `root` user, it's important that we create our designated `splunk` user, and use the `setfacl` to set our Splunk installation directory access controls (`/opt/splunk`):

```
# useradd splunk
# mkdir /opt/splunk
# setfacl -m u:splunk:rwx /opt/splunk 
# chown -R splunk:splunk /opt/splunk
```


> 💡 It'd also be a good idea to create your own Splunk.com account using their [Get Started](https://www.splunk.com/page/sign_up?redirecturl=https://www.splunk.com/en_us/download/splunk-cloud.html) page, this will allow us to obtain links to the latest free version of `Splunk Enterprise`. 

- As of this writing, the current version of `Splunk Enterprise` is v8.2.3, however you should use your newly created Splunk.com account to check out their [free download](https://www.splunk.com/en_us/download/splunk-enterprise.html?utm_campaign=google_amer_en_search_brand&utm_source=google&utm_medium=cpc&utm_content=Splunk_Enterprise_Demo&utm_term=splunk%20enterprise%20download&_bk=splunk%20enterprise%20download&_bt=439715964910&_bm=p&_bn=g&_bg=43997960527&device=c&gclid=EAIaIQobChMIk9jfrc3N9AIV9MmUCR3iJghrEAAYASAAEgIlaPD_BwE) for `Splunk Enterprise`, or follow the command-line installation I will walk through below.

### Installing Python v3.8 using Subscription Manager:
 - We need to be `root` to use `subscription-manager` to enable the correct repo before installing `Python v3.8`

```
# subscription-manager repos --enable=rhel-server-rhscl-7-rpms
# yum install -y rh-python38.x86_64 
```

- Now that we have installed `Python v3.8`, we need to enable it within `/etc/profile.d/rh-python38.sh` for it to work permanently:

```
# vi /etc/profile.d/rh-python38.sh
# cat /etc/profile.d/rh-python38.sh
#!/bin/bash
source scl_source enable rh-python38
# reboot
```

### Downloading Splunk and Installing Requisite Packages:
 - Before we try to download Splunk using a tool like `wget`, we need to install it first using `yum`

`$ sudo yum -y install wget net-tools git`

- Now we can use `wget` to pull down a specific version of Splunk defined within the URL, ensure this is the latest version for Splunk Enterprise by checking the [download page here](https://www.splunk.com/en_us/download/splunk-enterprise.html?utm_campaign=google_amer_en_search_brand&utm_source=google&utm_medium=cpc&utm_content=Splunk_Enterprise_Demo&utm_term=splunk%20enterprise%20download&_bk=splunk%20enterprise%20download&_bt=439715964910&_bm=p&_bn=g&_bg=43997960527&device=c&gclid=EAIaIQobChMIk9jfrc3N9AIV9MmUCR3iJghrEAAYASAAEgIlaPD_BwE), as of this writing the version is v8.2.3, so the command for that version is as follows:

`$ wget -O splunk-8.2.3-cd0848707637-linux-2.6-x86_64.rpm 'https://download.splunk.com/products/splunk/releases/8.2.3/linux/splunk-8.2.3-cd0848707637-linux-2.6-x86_64.rpm'`

> 💡 It's a good idea to download the MD5 checksum from Splunk's website as well for the specific version you downloaded, and check it against the MD5 of the `.rpm` file that you retrieved using `wget`, this can be done by viewing the MD5 hash of the `.rpm` using `md5sum`, as shown below:
> `$ md5sum splunk-8.2.3-cd0848707637-linux-2.6-x86_64.rpm`


