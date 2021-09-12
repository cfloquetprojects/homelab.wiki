### Pre-Flight Check:
 > Installed, configured, & properly networked Ubuntu 20.04 LTS Core. 
 
> Installed Docker, which can be done following [this guide](https://github.com/cfloquetprojects/homelab/wiki/Install-Docker-on-Ubuntu-20.04-Core-LTS). 

### Create Splunk Container
> Let's start by pulling the latest Splunk container image available:

`docker pull splunk/splunk:latest`

> Now we need to setup our Splunk admin user, and accept the initial license agreement, which can be done with the following command:

`docker run -d -p 8000:8000 -e SPLUNK_START_ARGS='--accept-license' -e SPLUNK_PASSWORD='<password>' splunk/splunk:latest`

> You should now be able to access your Splunk Enterprise Appliance via `http://ip_of_docker_server:8000`

> A useful docker-compose.yml file has been [uploaded here](https://github.com/cfloquetprojects/homelab/blob/main/Docker/Splunk/docker-compose.yml) to use for launching the container after the initial configuration and setup. 