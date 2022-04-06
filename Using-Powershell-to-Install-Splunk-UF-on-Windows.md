### Introduction:
 - Installing the Splunk Universal forwarder isn't exactly a complicated process, but automating it with the use of `Powershell` makes our jobs as Splunk Administrators much easier than doing it manually.
 - Today we will be installing the latest version (at the time of this writing is v8.2.6) 

### Resources:
 - Splunk: [Universal Forwarder Download](https://www.splunk.com/en_us/download/universal-forwarder.html)
 - Splunk Docs: [Install a Windows UF from the command line](https://docs.splunk.com/Documentation/Forwarder/8.2.5/Forwarder/InstallaWindowsuniversalforwarderfromthecommandline)

### Create Initial Zipped Install Folder
 - First things first, we need to download the `.msi` file that can be found at the Splunk Universal Forwarder [download page found here](https://www.splunk.com/en_us/download/universal-forwarder.html) (after logging in). 

 - Place that `.msi` file **as well as the MD5 bits that are available for download** within the same download folder, name it whatever you want. 

 - 

 - 💣 Ensure that you name your files as they are shown below exactly, or modify the provided `.ps1` file accordingly to point to the correct file names during the installation. 



 - 
