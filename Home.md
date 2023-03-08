# PROCEED Project Internal Wiki for Development


For Quick Starting the Management System (MS) or the Engine, have a look at the [README](https://gitlab.com/dBPMS-PROCEED/proceed/-/blob/master/README.md)

## General Documentation concerning MS and Engine

[test](Git-Repo-Organisation)

- [Git Repository Organisation](General/Git-Repo-Organisation)
- [Download, Installation and Configuration for Development](General/Installation-and-Configuration-for-Development)
- [Environments, Servers, MS Systems and Deployment Pipeline](General/Environments,-Servers,-MS-Systems-and-Deployment-Pipeline)
- [Working with XML and XSD files for BPMN processes](General/PROCEED-working-with-xsd-files) 
- [How the processes are versioned](https://docs.proceed-labs/concepts/versioning/)
- [Contribution](General/Contribution)

---

- [REST Endpoints: Process Artifacts on Engine and MS](Engine-and-MS/Process-Artifacts:-Content-and-REST-Endpoints-on-the-Management-System-and-Engine)
- [REST Endpoints: Common Functionality on Engine and MS (Config, Logging, Machine, Evaluation)](Engine-and-MS/REST:-Common-Functionality)
- [Configuration files of the MS and Engine -- not in `config_default.json`](Engine-and-MS/Config-Files)
- [Debugging](Engine-and-MS/Debugging)
- [JSDoc commenting and documentation](Engine-and-MS/PROCEED-JSDoc-Documentation)
- [Error Handling and Crashing](Engine-and-MS/Error-Handling)

### PROCEED Engine

- [Platform Independence](Engine/Cross-Platform-Framework)
- [Component Overview](Engine/Components-Overview)
- [Engine usage, import and build structures](Engine/Engine-usage,-import-and-build-structures)
- [NodeJS Native Part Module System](Engine/NodeJS-Native-Part-Module-System)


#### Modules:

- [Process Distribution Module](Engine/Universal/Distribution/PROCEED-Engine-Process-Distribution-Module)
  - [Engine Network Discovery](Engine/Universal/Distribution/PROCEED-Engine-Network-Discovery)
  - [Network Abstraction: Communication and Procotol Abstraction](Engine/Universal/Distribution/PROCEED-Engine-Network-Abstraction)
- [Process (Instance) Manager Module](Engine/Universal/Process/PROCEED-Engine-Process-Manager-Module)
  - [Process Instance and Tokens and REST Endpoints](Engine/Universal/Process/Process-Instance,-Tokens,-Datastructure-and-REST-Endpoint)
  - [Decider, Constraints and Examples](Engine/Universal/Process/Decision-Making)
  - [Script execution environment for ScriptTasks and making services for it](Engine/Universal/Process/Script-Executor)
- Machine Module
  - [Logging and Log Levels](Engine/Universal/Machine/Logging)
  - [Engine Machine Configuration Keys and Internal Keys](Engine/Universal/Machine/Configuration-Keys-and-Internal-Keys)
  - [Environment and User Profiles](Engine/Universal/Machine/Profiles)
  - [Machine Information](Engine/Universal/Machine/Machine-Information)
- [Capability Module](Engine/Universal/Capability-Module/Capability-Module)
  - [Android Capabilities](Engine/Universal/Capability-Module/Capabilities_Android)
- [UI Module](Engine/Universal/UI/PROCEED-Engine-UI-Module)



### PROCEED Management System

- [Architecture of the Server and the Desktop Application](MS/Architecture-Server-and-Desktop-App)
- [Source Code Structure, Components and Software Libs](MS/PROCEED-MS-Code-Structure) 
- [Storage Structure and Paths](MS/PROCEED-MS-Storage-Structure-and-Data)
- [BPMN Editor: Generated BPMN, serialized Properties and `processes.json`](MS/BPMN-serialization-and-processes.json)
- [Configuration Values](MS/PROCEED-MS-Configuration)
- [HTML Editor: generated HTML Code](MS/PROCEED-MS-HTML-Editor)
- [Source Code Editor: generated JS Code](MS/PROCEED-MS-JS-Editor)
- [Architecture of the ProcessForm Components](MS/Architecture-of-the-ProcessForm-Components)

### Identity & Access Management

- [IAM Architecture](IAM/IAM-Architecture)
- [Auth0 Setup](IAM/Auth0-Setup)
- [Authorization](IAM/Authorization)

### Extensions

- [5thIndustry Applications](extensions/5thIndustry)