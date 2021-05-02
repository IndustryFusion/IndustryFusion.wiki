| Documentation                                               |
| ----------------------------------------------------------- |
| See [description](arc42-template-EN#introduction-and-goals) |

# Introduction
IndustryFusion is an initiative of the Industry Business Network 4.0 e.V. whose goal it is to provide a fully-fledged Industry 4.0 connectivity solution that can connect and manage any asset in any manufacturing environment. By linking assets on a semantic level, IndustryFusion creates true cross-vendor interoperability – regardless of their communication protocols. The deployment options are intentionally kept flexible, allowing IndustryFusion to run on an edge server, any cloud, or in a hybrid environment. Besides its flexible deployment, IndustryFusion also has the goal to serve the highest industrial standards of IT security & reliability.

# Challenge

![Industrie 3.0 & 4.0](images/i3i4.png)

Many of the SMEs in Germany are currently at the Industry 3.0 level in that they profit from computerization and connectivity of their manufacturing assets but few have yet to profit from the possibilities offered by Industry 4.0. Many see the benefits involved and are keen to acquire capabilities on these levels but are reluctant to or are unsure how to take the step for a number of reasons:

1. Large number of proprietary and expensive solutions and fear of the lock-in involved.
2. Large number (> 400) of open source components and platforms with prohibitive effort and skills required to sew them together to a functioning IIoT Platform.
3. High one-off costs and efforts involved in out-sourcing this effort.
4. Machine/manufacturer-specific customized solutions lead to silos with lack of interoperability to other machines in the factory

The goal of IndustryFusion is to create a platform to provide a solution to SMEs by connecting software development companies with manufacturing companies and industrial machine manufacturers.

Initially the focus of the platform will be the visibility and transparency of data from assets. This corresponds to the following:
1. Extraction of data from industrial machines / assets.
2. Persistence of the data.
3. Presentation of current state of machines based on the current data.
3. Presentation of historical state of machines based on the current data.
4. Enable analysis of the historical data.

Prediction / intelligence is a further extension of these capabilities that will be handled at a later date. The architecture should however be built to accommodate this.

# Requirements Overview

Here the pure functional requirements are listed. All of the requirements surrounding the use of open-source, vendor lock-in etc. are detailed under [Architecture constraints](02-Architecture-Constraints).

IndustryFusion is an IIoT ecosystem comprising of a number of components:
1. FusionOS connect: will run on a 1-1 asset gateway and will handle the on-boarding of the asset and the generation of data in a standard format which will be transmitted to the factory server.
2. FusionOS: will run on the edge factory server and in the future on the cloud server of a factory. The FusionOS will comprise a number of components:
   1. FactoryManager: the factory manager will use this to create and manage his assets and gain visibility and insights into the operation of his assets.
   2. FleetManager: the machine manufacturer will use this to provide the asset profiles of his installed fleet of machine in the local factory setup. He will also use this to gain visibility and insights into his installed fleet of machines at the local site and later across many factories and sites.
3. Ecosystem services
   1. Auth and User Management: control access and authorization of users to the ecosystem

![Industry Fusion](images/context.png)

## Top level requirements

1. Factory server / FusionOS
   1. Factory Manager
      1. The system will enable the creation of an asset hierarchy representing the physical reality of the assets (levels: company, factory site, room, asset)
      2. Each level (factory site, room, asset) will allow the input of data about this asset including the upload of a photo of the object in question.
      3. A current status view of the machine is shown oriented to the asset hierarchy
         1.  Question: see alarms / events here?
         2.  Question: Automatic display widget selection per sensor type?
         3.  Question: Always all sensors?
         4.  Question: 1 sensor pro widget?
      4. Each hierarchy level shows a summary of the contained assets and their status.
      5. A dashboard view is possible in which it is possible to create a view of a number of sensors independent of the assets.
          1.  Question: Dynamically creatable and configurable dashboards?
      6.  An alerting system is included
          1.  It will be possible to create new alerting rules which apply a threshold to a sensor.
          2.  An alerting rule has 1 or many subscribers
          3.  If a rule is fired then each subscriber receives an email.
          4.  No further email is sent from an alert until the alert has resolved
          5.  A flapping protection will be available.
      7.  An ad-hoc analysis component will be available.
   2. Fleet Manager: a machine manufacturer can create asset profiles for a concrete asset detailing the connectivity and the data fields and mapping. Specifying an asset profile will lead to the on-boarding of the asset:
      1. The required gateway runtime components will be installed
      2. The required connectivity drivers will be installed to the gateway
      3. The asset profile will be transmitted to the gateway
   3. Launchpad
2. Gateway / FusionOS connect
   1. The system will enable the discovery of new assets / gateways.
   2. The system will enable the on-boarding of discovered assets.
      1. FusionOS connect will receive asset profiles
      2. On-boarded assets will fully automatically transmit data from the asset using the gateway to the server.
   3.  Manufacturer-specific (proprietary) modules. IndustryFusion shall enable machine manufacturers to offer specific features / services for their machines. Therefore, IndustryFusion must offer the possibility to integrate manufacturer-specific (proprietary) modules, whose source code is only known to the manufacturer.
3. Ecosystem
   1. The system will provide a fully-fledged authentication and authorization concept with accompanying user management
   2. User interface for creation of Fähigkeitsverzeichnis?

# Quality Goals

## Security
Security is of the utmost importance in IndustryFusion as in any IIoT environment. Even in purely sensor or read-only based use-cases errors or security breaches may carry a wide range of consequences from material wastage, revenue loss, manufacturing downtime, machine damage all the way up to damage to human life.

All security aspects of the system will be considered including:
* Secure communications (TLS secured, mutually authenticated)
* Secure on-boarding
* Industry standard authentication and authorization
* Secure coding
* Security best practices
* Security of third party software
* Secure OS
* Secure OS Updates
* Secure infrastructure

## Scalability
Scalability will be one of the major prerequisites in the development of IndustryFusion. As described in a microservice based architecture, scalability for IndustryFusion shall be considered in three dimensions:
* Horizontal duplication: Scalability by cloning with more CPU and memory, when consumption is high
* Functional decomposition: Scalability by splitting different things into different microservices
* Data partitioning: Scalability by separating (sharding) data across multiple machines

## Consistent UX
Although the different features shall be provided by microservices, the user shall experience IndustryFusion with a consistent “look & feel”. A respective unified frontend-design shall be considered in the implementation.

## Code Quality and testing
All commits and especially new commits to the project must contain tests and documentation. A suite of code-quality tools, testing tools, scanners, linters etc. will be established and integrated into CI in order to test the quality of new commits.

# Stakeholders

| Role/Name                                  | Description                                                                                                                                  |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Factory Owner / Fertigungsbetreiber        | wants visibility and transparency into his factory assets.                                                                                   |
| Machine Manufacturer / Maschinenhersteller | will enable the implementation of assets manufactured by him and is also interested in visibility into his fleet of assets across factories. |
| Retrofitter                                | will install gateways onto assets and enable the implementation of assets if not done by Machine Manufacturer.                               |
| System Hoster                              | may be involved as a third party to provide, host and operate infrastructure for a factory using Fusion.                                     |
| Industry Business Network 4.0              | wants to advance IndustryFusion and ensure a high rate of adoption across the SME sector of the industry                                     |

***
| < no previous | ^ [index](00-arc42) | [02 Architecture Constraints](02-Architecture-Constraints)  > |
| :------------ | :-----------------: | ------------------------------------------------------------: |
