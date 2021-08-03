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
 - We need to add the line below to `/etc/pam.d/sshd` file (exactly like Cent7):  
`auth required pam_google_authenticator.so`
 - Let's modify `/etc/ssh/ssh_config` to both block root login (if you haven't already) and accept the challenge response tokens that it will be asking for. 
 - We can do this manually, or alternatively I've included some `sed` commands that do this work for us:
```
sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin no/g' /etc/ssh/sshd_config 
sed -i 's/ChallengeResponseAuthentication no/ChallengeResponseAuthentication yes/g' /etc/ssh/sshd_config
```
```
<...>
ProhibitRootLogin no
<...>
# Change to yes to enable challenge-response passwords (beware issues with
# some PAM modules and threads)
ChallengeResponseAuthentication yes
<...>
```
 - Next we need to configure our Google Authenticator module to become synced with our phone app, which we will do using a QR code. We can start this process at anytime using the `google-authenticator` command:
 - It will ask you a series of questions, make sure to use your personal phone to capture and verify the QR code it prints out (I've found the QR code printed more clearly on powershell than PuTTY), and here is a recommended configuration:
```
Make tokens “time-base””: yes
Update the .google_authenticator file: yes
Disallow multiple uses: yes
Increase the original generation time limit: no
Enable rate-limiting: yes
```
 - Finally we should restart sshd using the command shown below:
`sudo systemctl restart sshd`



