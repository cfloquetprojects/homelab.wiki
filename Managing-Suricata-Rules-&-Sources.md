### Introduction
> [Suricata](https://suricata.io/) is an open-source intrusion detection system (IDS) which is developed and maintained by the Open Information Security Foundation (OISF), with the first beta version being released in 2009. 

> Suricata is often preferred by network security engineers for it's ability to be multi-threaded, and leverages external rulesets (like those provided by Proofpoints' Emerging Threats platform) for improved alert accuracy and detection. 

> Additionally, `Suricata` has proven to be more effective in detection in a [white-paper released earlier this year], albeit with the important caveat that it is a slightly larger overhead than `Snort`. 

> It's important to remember that Suricata is not by itself useless without these external rulesets, and can provide ample information (which can be [found here](https://suricata.readthedocs.io/en/suricata-6.0.0/output/) under the `Output` section on their docs page) which would be useful to anyone trying to understand more about their own network traffic. 

### Managing `suricata-update` as non-root user:
> While `Suricata` requires escalated privileges during initial installation, we can set permissions on our host 
