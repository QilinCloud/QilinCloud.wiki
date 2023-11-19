# Qilin cloud platform architecture
***

![Qillin-Qilin_Modules_Components_Diagram](https://github.com/QilinCloud/QilinCloud/assets/7514574/b46513ba-877d-4986-9388-0cd16c4aff60)



Following Composable Thinking and Composable Architecture, Qilin Cloud Platform is a Composable Cloud Platform with the adoption deeply MATCH and JAM stack.

Each module on the Qilin Cloud Platform was standardized in the ability of extension and integration and was documentation fully. It would help partners and 3rd developers build their products based on Qilin Cloud technology. Even if they think any components of Qilin are not good or functional enough for their business requirements, they can build their own by using Qilin APIs

***

# Qilin Cloud Modules
![Qillin-Qilin_Modules_Components_Diagram_2](https://github.com/QilinCloud/QilinCloud/assets/7514574/d77c2311-8318-460b-b830-e4e45e7206be)

## Qilin Connector

- [Qilin Channel](https://github.com/QilinCloud/QilinCloud/wiki/Definitions-&-Terminology#channel)
- [Qilin Connector](https://github.com/QilinCloud/QilinCloud/wiki/Definitions-&-Terminology#connector)

## Qilin Portal

The end user experiences are researched and developed by Qilin's UI/UX experts based on 10+ years of experience developing Unicorn2 (the predecessor of Qilin Cloud) and using major e-commerce marketplaces.
All actions on the Qilin Portal are performed via Qilin API. That means you can build your own UI Portal module.

## Qilin API

The Qilin Rest API provides programmatic access to Qilin Data storage, and commands, and controls the Qilin process in real-time. Read, and write data, set up data routing, start and stop data flows, query provenance data, and more. Each endpoint below includes a description, definitions of the expected input and output, potential response codes, and the authorizations required to invoke each service.

## Qilin Ingression Data

Qilin Ingression Data Module is responsible for:

- Receive data from Connector
- Verify and Combine data
- Store data in data storage

## Qilin Egression Data

The Qilin regression data module is responsible for:
- Transport data to the Connector
- Schedule management
- Traffic management

## Qilin Data Orchestrator
The Data Orchestrator module is responsible for:
- Data routing management
- Data filtering
- Data Enrichment

## Qilin Shared Services
The Qilin Shared Services module is responsible for:
- Authentication and Authorization services
- Qilin Subscription & User management
- Customer Services and Helping Center
 

## Qilin Data Storage
The Data Storage module is responsible for:
- Database
- Blob files
- Data analysis
- Centralized Logging and Auditing

## Azure Cloud
Qilin Cloud partners with Microsoft Azure Cloud to deliver the most flexible, reliable, scalable, and secure cloud computing environment with the highest quality global network performance available today. 


topics:

- api
- n:n
- celonis
- nifi
- ingress & egress
- messagebroker
- log
- connectors
- processors
- process chains/trees
- endpoint subscriptions
- backchannel
- middleware