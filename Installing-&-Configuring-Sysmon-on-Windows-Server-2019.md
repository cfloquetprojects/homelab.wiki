### Introduction
In a world of frustrating obscurity behind various Windows Event codes that seem to be notorious among the likes of Microsoft Systems Administrators, [Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon) has the unique ability to report on granular details at the operating system level while filtering out much of the noise. 

`Sysmon`, from the `Sysinternals` suite, is ideal for advanced threat detection, as it gives us unparalleled insight into the processes, connections, and other activity on a particular system that we can monitor against high-confidence indicators obtained from different threat intelligences sources. 

Sysmon is capable of monitoring the following activities on the local operating system:
* Process creation (with full command line and hashes)
* Process termination
* Network connections
* File creation timestamps changes
* Driver/image loading
* Create remote threads
* Raw disk access
* Process memory access

While we will not be implementing all of these options today, it's important to realize the potential of this tool in the wider scope of security monitoring, and how powerful it is not only in threat detection and prevention, but incident response as well. 

### Downloading Sysmon
Sysmon can be downloaded from [here](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon) to kick off our installation process. 

While the default installation for `Sysmon` is functional and fine for lab purposes, we can also get a jump start on a very impressive set of logging capabilities by employing the use of SwiftOnSecuritys' [sysmonconfig-export.config](https://github.com/SwiftOnSecurity/sysmon-config/blob/master/sysmonconfig-export.xml) configuration. 

