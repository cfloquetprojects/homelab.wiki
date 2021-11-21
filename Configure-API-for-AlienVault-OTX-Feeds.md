### Introduction
Today we will be leveraging the use of AT&T Cybersecuritys' [AlienVault Open Threat Exchange](https://otx.alienvault.com/) (OTX) platform to provide better threat hunting and detection capabilities to our security personnel. 

Go ahead and create a free account using their website to register, using the link I provided above. 

OTX allows for security engineers to both submit and receive updates on new threats, indicators of compromise, and other important information that is critical in defending infrastructure from a variety of threats. 

What we will be doing today is using a Python 3 API that will be used to automatically fetch the latest information from subscription feeds within OTX called "pulses". The information obtained from these `pulses` will be integrated into our security controls on a regular basis for better detection and response. 

> 💡 [Mandiant Advantage](https://www.mandiant.com/advantage) is another free threat intelligence platform delivered by Mandiant, a world-renowned, intelligence driven, cyber defense solution provider. However this requires a legitimate business email to use, and this won't be explored in today's lab. 

Agenda:
- Install git, pip, python3, and on our heavy forwarder. 


