# PROCEED Project Internal Wiki for Development

PROCEED is an open-source process documentation, analysis and automation tool. It is designed as a fully comprehensive process management system and offers special features for internal Business Process organisation, Industry 4.0, Smart Home and Supply Chains.

The PROCEED system basically consists of two software packages: the _Management System (MS)_ and the _Engine_. These systems in turn consist of several components. 

This wiki documents important information about the internal structures and implementations that are necessary for the further development of the PROCEED software. For easy, immediate start of development, follow the instructions for local execution in the [README](https://github.com/PROCEED-Labs/proceed) and additionally our [recommendations for setting up the development environment](Installation-and-Configuration-for-Development). Also, you should read the [Contribution Guidelines page](Contribution-Guidelines-for-Development) and must sign the [Contributor Agreement](https://cla-assistant.io/PROCEED-Labs/proceed) before we can accept any pull request from you. 


## General Documentation

- [Download, Installation and Configuration for Development](Installation-and-Configuration-for-Development)
- [Contribution Guidelines for Development](Contribution-Guidelines-for-Development)
- [Debugging](Debugging)
- [JSDoc commenting and documentation](PROCEED-JSDoc-Documentation)
- [E2E Testing the GUI with Playwright](E2E-Testing-the-GUI-with-Playwright)
  - [E2E Tests: Not implemented Edge-Cases](E2E-Testing-Edge-Cases)
- [Error Handling and Crashing](Error-Handling)
---
- [Git Repository Organisation](Git-Repo-Organisation)
- [CI/CD: Environments, Servers, MS Systems and Deployment Pipeline](Environments,-Servers,-MS-Systems-and-Deployment-Pipeline)
- [BPMN process serialization to XML: Working with XML and XSD files](PROCEED-working-with-xsd-files) 
- [Working with BPMN in PROCEED: bpmn‐js, diagram‐js, bpmn‐moddle](Working-with-BPMN-in-PROCEED-‐-bpmn‐js,-diagram‐js,-bpmn‐moddle)

---
- [Origin and History of the PROCEED System](History-of-PROCEED)
- [Meeting Notes from our Weekly Meetings](Meeting-Notes)
- [Research Projects, Experiments, First Tests for new Features](Feature-Experiments-in-PROCEED)


## Documentation concerning _MS_ and _Engine_

- [Functional Architecture: Components of the PROCEED System](Functional-Architecture---Components-of-the-PROCEED-System)

- [API/Interface: Common Functionality on Engine and MS (Config, Logging, Machine, Evaluation)]([API]-Common-Functionality)
- [Configuration Files of the MS and Engine -- not in `config_default.json`](Config-Files)
- [Process Validation Rules (for Import, Style Guide and Deployment)](Process-Validation-Rules-(for-Import,-Style-Guide-and-Deployment))


## PROCEED Management System

- [Code Structure and Software Libs](MS-Code-Structure) 
- [Configuration Values](MS-Configuration)
- [Database: Prisma Guide](MS-Prisma-Guide)
- [Storage of large files on the local file system or a Google Cloud Bucket](MS-Storage-of-Large-Files)
- [Startup ‐ Pre‐Fill Database with Seed File](MS-Startup-‐-Pre‐Fill-Database-with-Seed-File)
- [Responsive Design in PROCEED](MS-Responsive-Design-in-PROCEED)
---
- [MS API: REST Interface](MS-API---REST-Interface-Overview)
- [Chatbot LLM: MCP-Interactions with the PROCEED MS](MS-LLM-MCP-Interactions)


#### MS Core and Components

- [Spaces](MS-Spaces)
- [HTML Editor: generated HTML Code](MS-HTML-Editor)
- [Identity & Access Management: Authentication](MS-Authentication)
- [Identity & Access Management: Authorization](MS-Authorization)
- [Scheduler: Triggering Actions after a Defined Timeout](MS-Scheduler)


## PROCEED Engine

- [Platform Independence](Cross-Platform-Framework)
- [Component Overview](Components-Overview)
- [Engine usage, import and build structures](Engine-usage,-import-and-build-structures)
- [NodeJS Native Part Module System](NodeJS-Native-Part-Module-System)
- [PROCEED Engine Installation and Setup](PROCEED-Engine-Installation-and-Setup)
---
- [API/Interface: REST, GraphQL, MQTT Interfaces of the PROCEED Engine](PROCEED-Engine-API-‐-REST,-GraphQL,-MQTT-Interface-Overview)
- [API/Interface: Process Execution Modification at Runtime (Instance Data)](PROCEED-Engine-‐-Process-Instance,-Tokens,-Datastructure-and-REST-Endpoint)
- [API/Interface: Interface and Structure of the Process File and its related Artifacts](PROCEED-Engine-API-‐-Interface-and-Structure-of-the-Process-File-and-its-related-Artifacts)


#### Engine Modules:

- [Process Distribution Module](PROCEED-Engine-Process-Distribution-Module)
  - [Engine Network Discovery](PROCEED-Engine-Network-Discovery)
  - [Network Abstraction: Communication and Procotol Abstraction](PROCEED-Engine-Network-Abstraction)
- [Process (Instance) Manager Module](PROCEED-Engine-Process-Manager-Module)
  - [Process Instance and Tokens and REST Endpoints (API/Interface)](PROCEED-Engine-‐-Process-Instance,-Tokens,-Datastructure-and-REST-Endpoint)
  - [Decider, Constraints and Examples](Decision-Making)
  - [Script execution environment for ScriptTasks and making services for it](Script-Executor)
- Machine Module
  - [Logging and Log Levels](Logging)
  - [Engine Machine Configuration Keys and Internal Keys](Configuration-Keys-and-Internal-Keys)
  - [Environment and User Profiles](Profiles)
  - [Machine Information](Machine-Information)
- [Capability Module](Capability-Module)
  - [Android Capabilities](Capabilities_Android)
- [UI Module](PROCEED-Engine-UI-Module)


## Backup

This section is mainly for backup purposes. It usually links to descriptions of certain aspects of previous versions of the MS or the Engine.

- [Distributed Versioning in the dPMS](Distributed-Versioning-in-the-dPMS)
- [MSv1: Distributed Monitoring in a dPMS](MSv1:-Distributed-Monitoring-in-a-dPMS)
- [MSv1: Architecture of the Server and the Desktop Application](Architecture-Server-and-Desktop-App)
- [MSv1: MS-Server: main Communication Components, Network Ports and Endpoints](MS-Server;-Communication-Components,-Network-Ports-and-Endpoints)
- [MSv1: MS-Server: Development, Ports and Build](MS-Server;-Development,-Ports-and-Build)
- [MSv1: Code Structure, Components and Software Libs](PROCEED-MS-Code-Structure) 
- [MSv1: Architecture of the ProcessForm Components](Architecture-of-the-ProcessForm-Components)
- [MSv1: Storage Structure and Paths](PROCEED-MS-Storage-Structure-and-Data)
- [MSv1: BPMN Editor: Generated BPMN, serialized Properties and `processes.json`](BPMN-serialization-and-processes.json)
- [MSv1: Collaborative Editing](MSv1-Collaborative-Editing)
- [MSv1: Source Code Editor: generated JS Code](PROCEED-MS-JS-Editor)
- [MSv1: Identity & Access Management: Auth0 Setup](Auth0-Setup)
- [MSv1: 5thIndustry Applications](5thIndustry)

