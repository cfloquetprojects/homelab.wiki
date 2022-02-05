### Introduction
[Powershell](https://en.wikipedia.org/wiki/PowerShell) is a tool commonly used by attackers and sysadmins alike to gather information from a specific host or environment, and is built-in to nearly every installation of windows so it's often readily available to be exploited for those already in your network. 

That is why today we will be leveraging domain-level group policy objects as well as a `Splunk` universal forwarder to both transcribe and centralize logs from distinct systems on any & all `Powershell` commands. 

This will allow us to have much greater visibility into the movements and intentions of our adversaries and detect them much more quickly before they are able to achieve lateral movement or establish a foothold. 

### Resources

- [Powershell Power Hell: Hunting For Malicious Powershell With Splunk](https://conf.splunk.com/files/2016/slides/powershell-power-hell-hunting-for-malicious-use-of-powershell-with-splunk.pdf)

 - Malware Archaeology: [Windows Logging Cheat Sheet](https://static1.squarespace.com/static/552092d5e4b0661088167e5c/t/5c586681f4e1fced3ce1308b/1549297281905/Windows+Logging+Cheat+Sheet_ver_Feb_2019.pdf)

 - Splunk Docs: [Admin Manual for Props.conf](https://docs.splunk.com/Documentation/Splunk/8.2.4/Admin/Propsconf)

### 