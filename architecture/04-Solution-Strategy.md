| Documentation                                          |
| ------------------------------------------------------ |
| See [description](arc42-template-EN#solution-strategy) |

Here the design of core components or aspects of the system are detailed.

# OISP and Overall Architecture
The following is the big-picture architecture describing the use of StarlingX, OpenStack, K8S, K3S and OISP.
It also illustrates the integration of OISP with the Fusion Application.
![Ecosystem Overall Arch](architecture/images/EcosystemDeployment.png)

# Gateway runtime 

[04.1 Solution Strategy - Gateway runtime](04.1-Solution-Strategy-Gateway-Runtime)

# Asset Discovery and enrollment

TODO

# Asset installation

TODO 

Clarify 
* fähigkeitsverzeichnis and typenschild 
* if and how these are generated for a specific device (user interface for this?)
* How these are used to generate a container, pod, etc. + config for a gateway (see above)
* How PLC4X gets onto the device and how it is configured

# Edge server environment

TODO 

Clarify
* WHat infrastructure needs to be made available here
  * DB (which?)
  * OISP
* StarlingX / EVE

# Auth and User management

TODO

Describe details of authentication, authorization and user management
* RBAC?
* Which roles 

# 3rd party apps

TODO
* On GW and FS?

# Manufacturer data access

TODO

***
| < [03 System Scope and Context](03-System-Scope-and-Context) | ^ [index](00-arc42) | [05 Building Block View](05-Building-Block-View)  > |
| :----------------------------------------------------------- | :-----------------: | --------------------------------------------------: |
