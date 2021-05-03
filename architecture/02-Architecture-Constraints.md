| Documentation                                                 |
| ------------------------------------------------------------- |
| See [description](arc42-template-EN#architecture-constraints) |

Here the core architecture constraints of the project are listed.

These constraints can be considered as communicated requirements and aspects of the project that are non functional.

1. Truly open project and platform. The platform can be:
   1. Installed and configured by anyone (with the required knowledge). "open core" will be avoided.
   2. Enhanced and developed by anyone (with the required knowledge). 
2. Using proven and FOSS building blocks to save implementation effort and reach the maximum maturity in as short a time as possible.
3. The project envisages the use of a gateway device to enable the encapsulation of asset specifics. In this way communication protocols and machine data semantics are unified behind a uniform and consistent interface. Data at the edge server level can then be handled in a unified manner.
4. The system will be deployable on on-premises / edge server hardware and if required in the cloud. This precludes the use of managed services from the cloud providers. To enable this, PaaS / Container-Management will be used wherever possible and applicable.
5. The system will be built in 2 phases:
   1. MVP: limited functionality with the customer StürmSFS as trail-blazer. Project delivery date: end Q1 2020
   2. 1.0: full functionality ready for wider adoption. Project delivery approx. start of 2021

# “The Four Opens”
* Open Source: see below
* Open Design: Open project management with requirements and specifications for the upcoming release
* Open Development: Publicly available source code repository
* Open Community: All processes are documented, open and transparent -> Build a vibrant developer and user community

# Truly FOSS (Apache 2.0)
In its basic version IndustryFusion shall be developed as true FOSS implementation (no “open core”). Thus, for its development the publicly available reference-implementations of required projects/frameworks (e.g. Open Stack) must be used. In this way IndustryFusion can be set up independently from a single distributor. On the other hand, commercially supported deployments and services for IndustryFusion can be developed on top of the Open Source-version.

Existing FOSS-projects that shall be integrated in IndustryFusion must fulfill the following requirements:
* Compatible license
* Production-grade
* Documentation available
* Test cases available

# PaaS / Container-Management
In order to make the system work, the right platform infrastructure must be brought into place to handle the microservice-based, containerized architecture. For a cloud deployment of IndustryFusion, it shall be possible to use every CSP with certified Kubernetes services. For a deployment on premises an appropriate solution (e.g. K3s) shall be implemented.

The underlying OSs should be as lightweight as possible and focus on running containers. For the open source reference-implementation a suitable open source OS shall be chosen for the gateway (e.g. RancherOS, k3OS) and the server level (e.g. StarlingX/CentOS). Further OSs may be supported in future/commercial versions.

# Architecture
The following picture illustrates schematically the general architecture:

![General architecture](architecture/images/msarch.png)

Source: https://docs.oracle.com/en/solutions/learn-architect-microservice/index.html

***
| < [01 Introduction and Goals](01-Introduction-and-Goals) | ^ [index](00-arc42) | [03 System Scope and Context](03-System-Scope-and-Context)  > |
| :------------------------------------------------------- | :-----------------: | ------------------------------------------------------------: |
