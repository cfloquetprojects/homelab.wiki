### Install & Configure Google Auth for SSH on Centos 7:
 - Adding MFA to SSH on CentOS isn't as hard as I expected, and began with me installing the google-authenticator package. 
```
[cfloquet@web01-cfloquet ~]$ sudo yum -y install google-authenticator
[cfloquet@web01-cfloquet ~]$ google-authenticator
```
 - I was then able to scan a QR code allowing me to add that account to my Google Auth app on my phone. I answered 'y' to all security related options, which after reading mostly prevented against MITM attacks by enabling more security features. 
 - I then had to add the following line to the bottom of the /etc/pam.d/sshd file on the web01-cfloquet host. \
`auth required pam_google_authenticator.so`
 - Next I went into /etc/ssh/sshd_config and uncommented "ChallengeResponseAuthentication yes". Also this is an excellent opportunity to prevent root logins as well if you haven't done so already. 
 - Finally I restarted the sshd service, and tested the SSH login from xubuntu-WAN where I was prompted for both my password and my two factor code. 

### Install & Configure Google Auth for SSH on Ubuntu:
 - This process starts in a similar manner:
`sudo apt install libpam-google-authenticator`
