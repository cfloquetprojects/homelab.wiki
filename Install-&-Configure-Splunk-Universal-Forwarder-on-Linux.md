### Pre-Flight Check:
 - Ensure you have a properly networked, updated, and patched Linux hosted system (Fedora or Debian based)

### Installation of Splunk Forwarder:
 > Let's install any & all updates, as well as `net-tools` as well as `wget` which we will use to fetch the Universal Forwarder.  

**Fedora:**
```
yum -y update
yum -y upgrade
yum -y install wget && yum -y install net-tools
```
**Debian:** 
```
apt-get -y update
apt-get -y upgrade
apt-get -y install wget && apt-get -y install net-tools
```
 > Next let's become root to download Splunk's universal forwarder RPM (updated for v8.2.2 as of 9/9/21)
```
sudo -i
cd /root
wget -O splunkforwarder-8.2.2-87344edfcdb4-linux-2.6-x86_64.rpm 'https://d7wz6hmoaavd0.cloudfront.net/products/universalforwarder/releases/8.2.2/linux/splunkforwarder-8.2.2-87344edfcdb4-linux-2.6-x86_64.rpm' 
```
 > Now lets install the Universal Forwarder from the downloaded file using the `rpm` command:
```
rpm –ihv splunkforwarder-6.0.2-196940-linux-2.6-x86_64.rpm
yum -y localinstall splunkforwarder-6.0.2-196940-linux-2.6-x86_64.rpm
```
 > We also need to add Splunk to our $PATH variable, which we can do within ~./bashrc:
```
$ vi ~/.bashrc export 
SPLUNK_HOME="/opt/splunkforwarder" 
export PATH=$PATH:$SPLUNK_HOME/bin 
$ exec bash
```
 > Now we should be able to enable the Splunk forwarder on boot, and start the forwarder:
```
splunk enable boot-start 
splunk start —accept-license
```
### Configuring Splunk Universal Forwarder:
 > Start the configuration by adding your local Splunk log indexer as the forward server:  

`splunk add forward-server <splunk-indexer-hostname>:9997 -auth admin:changeme`
 > Now lets configure the folders we want to monitor/forward using `inputs.conf`  

```
$ vi $SPLUNK_HOME/etc/system/local/inputs.conf
[monitor:///var/log] ## example folder entry
```

 > This just forwards all logs under the directory /var/log to the configured Splunk indexer
 > Now let's restart our Universal Forwarder:  

`splunk restart`



