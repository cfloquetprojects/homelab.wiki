### Introduction
 - Indicators of compromise are often the first and best step to take as a incident responder to understand if or how a given workstation or system became compromised. 
 - Ultimately many of the strategies employed by enterprise security controls involve baselining, which involves leveraging some or all of the tools and checks we will discuss to get a better understanding of what is benign (normal), so we can begin to identify anomalous activity which is often tied to something malicious.
 - We will not be discussing how to create baselines or best practices to take for that specifically, but it's important to remember that baselining is often considered a critical task in preparation. 
 

### Pre-Flight Check
 - You must have either a dedicated workstation built for the purpose of testing these commands, or a Windows 10 VM that has atleast 4gb of RAM and 40gb HDD for minimal operations. 
 - While most of the utilities we will leverage in this lab are native to Windows (built-in), a seperate tool that we will be using to test the attribution level of our controls is [Netcat], which can be downloaded and saved to `netcat.exe` file in your chosen directory with the following: 

`curl https://raw.githubusercontent.com/int0x33/nc.exe/master/nc.exe > netcat.exe`

### Overview

### Monitoring Network Usage & Connections:



### 