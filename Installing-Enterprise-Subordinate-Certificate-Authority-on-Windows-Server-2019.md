### Introduction
> This article assumes you have read and completed the steps outlined in the previous iteration of this series: [Deploying an Offline Root CA on Windows Server 2019](https://github.com/cfloquetprojects/homelab/wiki/Deploying-Offline-Root-CA-in-Windows-Server-2019)

> We will continue on on journey to securing local network communications using certificates by installing and configuring a `Subordinate Certificate Authority (CA)`, which will be used to issue certificates to requesting users and devices. 

### Pre-Flight Check:
> Installed Windows Server Desktop 2019 box with atleast 8gb memory, and added proper DNS/network configuration.

> Set your desired hostname of the `Subordinate CA`, as this cannot be changed once ADCS has been installed on the server.

> Retrieved all necessary updates (as well as automatic ones if needed)

