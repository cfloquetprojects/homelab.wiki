## Prerequisites:
 - Linux host (preferably Centos 7/Ubuntu 20.04) is properly networked and updated. 

## Install Requisite Packages:
 > Let's first make sure our host has all the required updates before moving forward:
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
 > Prior to the next line, we need to make sure that /etc/resolve.conf reflects your ADDNS server/domain:

```
[cfloquet@centos7 ~]# sudo cat /etc/resolv.conf
search example.com
nameserver 192.168.1.2
```
 > Now we can go about joining our previously created domain using realm by using the following:

```
[cfloquet@centos7 ~]# sudo realm join --user=administrator example.com
Password for administrator:
```
 > Finally, we can use `realm list` to show details about the joined domain. 

**Adding Domain Admin to Local Administrators:**
 > If you are looking to manage your Linux host via a domain admin account, add your account to `sudoers`:

**💣: Ensure to use the `>>` rather than a single `>` operator, to append these changes to end of the file, rather than overwriting the `/etc/sudoers file!**

`$ sudo echo "administrator@domain.local ALL=(ALL) ALL" >> /etc/sudoers`

> If you have removed root's ability to login (even locally) by removing the password, consider adding a named local admin account to this file as well. 

`$ sudo echo "localAdmin ALL=(ALL) ALL" >> /etc/sudoers`
