## Prerequisites:
 - Linux host (preferably Centos 7/Ubuntu 20.04) is properly networked and updated. 

## Install Requisite Packages:
> First thing is we need to do some basic setup for our Debian (Ubuntu) systems, namely adding additional repositories to our `sources.list` file:

**Debian:**
```
$ sudo tee -a /etc/apt/sources.list <<EOF
deb http://us.archive.ubuntu.com/ubuntu/ bionic universe
deb http://us.archive.ubuntu.com/ubuntu/ bionic-updates universe
EOF
```
> Additionally, Ubuntu comes with the built-in systemd-resolve service that we will need to disable manually so we are able to directly access the local DNS server:

**Debian:**
```
$ sudo systemctl stop systemd-resolved
$ sudo systemctl disable systemd-resolved
```

> You may need to manually insert your local DNS Server into `/etc/resolv.conf` upon systemd-resolved stopping, which can be done with the syntax shown below:

**Debian:**
```
$ vi /etc/resolv.conf
search example.com
nameserver <ipv4.address.of.nameeserver>
```

 > Next make sure our host has all the required updates before moving forward:

**Fedora:**
```
$ sudo yum -y update
$ sudo yum -y upgrade
```

**Debian:**
```
$ apt -y update
$ apt -y upgrade
```

 > We can install all of the important/needed packages with one line shown below:  

**Fedora:**
```
$ sudo yum -y install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python
```

**Debian:**
```
$ sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
```

 > Prior to the next line, we need to make sure that /etc/resolve.conf reflects your ADDNS server/domain:

**Fedora/Debian:**
```
[cfloquet@linux ~]# sudo cat /etc/resolv.conf
search example.com
nameserver <ipv4.address.of.nameeserver>
```

 > Now we can go about joining our previously created domain using realm by using the following:

**Fedora:**
```
[cfloquet@centos7 ~]# sudo realm join --user=administrator example.com
Password for administrator:
```

**Debian:**
```
$ sudo realm join -U Administrator example.com
Password for Administrator:
```

 > Finally, we can use `realm list` on either distro to show details about the joined domain. 

**Adding Domain Admin to Local Administrators:**
 > If you are looking to manage your Linux host via a domain admin account, add your account to `sudoers`:

**💣: Ensure to use the `>>` rather than a single `>` operator, to append these changes to end of the file, rather than overwriting the `/etc/sudoers file!**

`$ sudo echo "administrator@domain.local ALL=(ALL) ALL" >> /etc/sudoers`

> If you have removed root's ability to login (even locally) by removing the password, consider adding a named local admin account to this file as well. 

`$ sudo echo "localAdmin ALL=(ALL) ALL" >> /etc/sudoers`
