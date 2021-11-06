### Introduction
> Today we will be exploring how to leverage our own hardware resources (in this case a [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/?variant=raspberry-pi-4-model-b-8gb) to use as compute hardware for an ECS (Elastic Container Service) Cluster. 

> Amazon Elastic Container Service (ECS) works well in orchestrating containerized application development & deployment, but up [until recently](https://aws.amazon.com/about-aws/whats-new/2021/05/amazon-elastic-container-service-anywhere-is-now-generally-available/) has been strictly limited to running solely on AWS managed hardware. 

> We will be adding to our existing homelab setup (none of which has involved AWS thus far) a single Raspberry Pi 4 host which will serve as a trial run for our journey into AWS ECS to begin. 

### Pre-Flight Check:
> 