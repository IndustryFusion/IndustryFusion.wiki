| Documentation                                                 |
| ------------------------------------------------------------- |
| See [description](arc42-template-EN#system-scope-and-context) |

The following is a schematic view of the context:

![Industry Fusion](architecture/images/context.png)

# Business Context
The MVP business context is as follows:  
![Industry Fusion Business Context](architecture/images/BusinessContext.png)

All users interact with the factory server running Fusion OS. The factory server is connected to one or several gateways which are in turn connected to the physical assets. No further interfacing with the surroundings is envisaged. 

The gateway may be physically connected to the asset or using a network. The network may be the existing factory network or a dedicated network provided by the hoster for the sole purpose of IndustryFusion integration.

# Technical / Deployment Context

See [07 Deployment View](07-Deployment-View)

***
| < [02 Architecture Constraints](02-Architecture-Constraints) | ^ [index](00-arc42) | [04 Solution Strategy](04-Solution-Strategy)  > |
| :----------------------------------------------------------- | :-----------------: | ----------------------------------------------: |
