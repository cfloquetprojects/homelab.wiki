### Pre-Flight Check:
 > Ensure you have an properly patched, updated, and networked Ubuntu 20.04 LTS Core host. 
 
### Begin Docker Installation:

> Let's update the apt package index and install packages to allow apt to use a repository over HTTPS:
```
sudo apt-get -y install \
    apt-transport-https \
    ca-certificates \
```

> Now we need to install a few prerequisite packages, which let apt use packages over HTTPS:

`sudo apt -y install apt-transport-https ca-certificates curl software-properties-common gnupg lsb-release`

> Let's add the GPG key for the official Docker repository to our system:

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`

> Use the following command to set up the stable repository:

```
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

> Install the latest version of Docker Engine and containerd:

`sudo apt-get -y install docker-ce docker-ce-cli containerd.io`

> We also need to alter the existing permissions to allow us to run Docker compose:

`sudo chmod +x /usr/local/bin/docker-compose`

> Add the Docker repository to APT sources:

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

> Lets update once again with the new repos added:

`sudo apt -y update`

> Now we can finally begin the actual docker installation:

```
sudo apt install -y docker-ce
sudo apt install -y docker-compose
```

> Display the status of the docker service using this nifty one-liner:

`systemctl is-active sshd >/dev/null 2>&1 && echo "YES" || echo "NO"`