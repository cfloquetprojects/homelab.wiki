### Introduction
> Today we will be installing [Active Directory Certificate Services](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831740(v=ws.11)) (ADCS) within our lab environment as a means of securing communications between our different networked devices using PKI. 

> Our main goal of securing these communications is achieved with ACDS using the CIA triad:  
> 1. Ensuring the _Confidentiality_ of data through robust encryption
> 2. Maintaining the _Integrity_ of our data using digital signatures and hashes
> 3. Achieving lasting _Availability_ in part by securing our web servers against common attacks and eavesdropping.  

> Our deployment will consist of two distinct Windows Server 2019 (Desktop) hosts, one being our dedicated `root` certificate authority (CA), and the other being the designated `issuing` CA. 

> The diagram below describes the process in which we will be using to verify and sign our SSL certificates, with the `root` CA only being turned on (and thus vulnerable to attack) when it is used to sign the `intermediate/issuing` CA:

![RootCA](https://www.thesslstore.com/blog/wp-content/uploads/2018/08/Certificate-Chain.jpg)

[Image Source: The SSL Store](https://www.thesslstore.com)

### Pre-Flight Check:

