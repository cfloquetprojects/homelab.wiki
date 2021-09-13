## Prerequisites:
 - CentOS 7 host is properly networked and updated. 

## Install Requisite Packages:
 > We can install all of the important/needed packages with one line shown below:  

```
[cfloquet@centos7 ~]# sudo yum -y install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python`
```
 > Prior to the next line, we need to make sure that /etc/resolve.conf reflects your ADDNS server/domain:

```
[cfloquet@centos7 ~]# sudo cat /etc/resolv.conf
search example.com
nameserver 192.168.1.2
```
 > Now we can go about joining our previously created domain using realm by elevating to root:

```
[cfloquet@centos7 ~]# sudo -i
[root@centos7 ~]# realm join --user=administrator example.com
Password for administrator:
```
 > Finally, we can use `realm list` to show details about the joined domain. 