### Introduction
During today's lab we will be exploring the ever-popular Linux server distribution [Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/?amazon-linux-whats-new.sort-by=item.additionalFields.postDateTime&amazon-linux-whats-new.sort-order=desc) without racking up fees from a AWS Cloud Environment by installing/running `AL2` on our own self-hosted `VMware vSphere` instance.

This host will be used to host a plethora of different software/infrastructure in the future, so this guide will be a helpful resource for you to refer back to whenever you find yourself needing to reinstall or create new `AL2` boxes from scratch. 

Essentially this process is composed of 2-3 basic steps, first we need to mount the `seed.iso` boot image and make some important configuration changes to it, like adding our public key for SSH access as well as configuring our named administrative user. 

Following the configuration of our `seed.iso` file we need to download the `.ova` file that we will be installing onto our `VMware Sphere` instance before attaching the `.iso` file. 

### Resources:

AWS Docs - [Run Amazon Linux 2 as a virtual machine on premises](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-linux-2-virtual-machine.html)

### Pre-Flight Check
Amazon Linux has provided a publicly accessible index of both the requisite `.iso` file as well as the all-important `.ova`, both of which we should download before moving on, linked below:

[Seed.iso Index](https://cdn.amazonlinux.com/os-images/2017.12.0.20171212.2/)

[amzn2-vmware_esx*.ova](https://cdn.amazonlinux.com/os-images/2017.12.0.20171212.2/vmware/)

> 💡 While this can be done on essentially any ESXi host, I'm choosing to do it on vSphere vCenter since that's the appliance that I've already installed and prefer to use in these scenarios. 

### Configuring Seed.iso:
Once you have downloaded `seed.iso`, mount the file on your local desktop and navigate to the mounted disk to verify the following two files are present:

#1

Open up `meta-data`, where we will configure the hostname for the virtual machine, as well as any static network settings we'd like to apply before the initial boot. 

#2













