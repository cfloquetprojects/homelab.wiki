### Introduction
Today we will be using a [Splunk Deployment Server](https://docs.splunk.com/Documentation/Splunk/8.2.4/Updating/Aboutdeploymentserver) to manage and distribute configurations, apps, and content updates to our `Universal Forwarders`, but it's important to note that it can also be used to manage other `Splunk Enterprise` instances like indexers, heavy forwarders, and search heads. 

The main steps in this process are the following:
- Activate the deployment server by placing atleast one app into the `$SPLUNK_HOME/etc/deployment-apps` folder on our dedicated `Splunk Deployment/License Server`

- Create logical mappings of server classes and deployment clients to distribute the proper apps to their associated server classes. 

- Establish connection between the UFs on their associated clients and deployment server to deploy our apps.  

### Pre-Flight Check



