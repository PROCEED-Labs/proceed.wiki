There are some important Git repositories for PROCEED: 
- the [_main PROCEED Mono-Repository_](https://github.com/PROCEED-Labs/proceed): contains the source of every related software or component developed within the PROCEED System. It is organized as a Mono-Repo (A Monorepo has a lot of advantages like easier testing, consistent auxiliary files (linting,...), etc.)
- the [_Environment Repository_](): private repository, contains some sensitive configurations for the deployment pipeline and environments
- the [_User Documentation_](https://github.com/PROCEED-Labs/docs): contains the public documentation site

Here you see the structure for the of the PROCEED Mono-Repository:
![proceed-repo](https://user-images.githubusercontent.com/70608052/224486365-04fc4d58-8ca5-44ff-b145-88877d7a826d.png)

Under `src` you find the following software/modules:

_management-system_:
- contains the Management System for PROCEED, which is Server System with a Backend and a Frontend
- it also contains Code for compiling the Management System as a Desktop application with Electron

_engine_: 
- All components for the PROCEED DPE (Distributed Process Engine), which has one Universal Part and multiple Native Parts
  - the Universal Part is written with pure JavaScript and contains most of the code
  - the Native Part is specific to the OS/Architecture where the DPE should run and imports the Universal Part  

_capabilities_:
- contains example capabilities Repositories for different PROCEED Use Cases
- the included directories have the naming structure: `platform-uc-component`
  - uc: "use case", is *optional*; should only be used if the code can probably not be used for other use cases
  - e.g. raspberry3-button
  - e.g. raspberry3-drone-ardupilot

_helper-modules_:
- self-written libraries that are used in multiple components

---

_Old (not active anymore):_ One build job of the CI was to create the JSDoc documentation of the source code. The result was directly deployed to `/static/api/` folder inside the _documentation_ repository (with a _Deploy Key_ for `git clone and push`).
