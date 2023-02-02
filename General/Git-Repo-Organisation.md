There are two important Git repositories for PROCEED: the _PROCEED Mono-Repository_ and the _PROCEED documentation_. The first one contains the source of every software or component developed within the project. It is organized as a Mono-Repo (A Monorepo has a lot of advantages like easier testing, consistent auxiliary files (linting,...), etc.). The second one contains the public documentation site and the internal wiki.
 
Here you see the structure for the of the [PROCEED Mono-Repository](https://gitlab.com/dBPMS-PROCEED/proceed):

![proceed-repo](uploads/66314df0ba6732615bee49040571b084/proceed-repo.png)

One build job of the CI is to create the JSDoc documentation of the source code. The result is directly deployed to [_/static/api/_ folder inside the _documentation_ Repo](https://gitlab.com/dBPMS-PROCEED/proceed-documentation-website) (with a _Deploy Key_ for `git clone and push`)
Under `src` you find the following software/modules:

_management-system_:
- contains the Management System for PROCEED, which is a Desktop program written in Electron

_engine_: 
- All components for the PROCEED DPE (Distributed Process Engine) with one universal and multiple native parts 

_capabilities_:
- contains example capabilities Repositories for different PROCEED Use Cases
- the included directories have the naming structure: `platform-uc-component`
  - uc: "use case", is *optional*; should only be used if the code can probably not be used for other use cases
  - e.g. raspberry3-button
  - e.g. raspberry3-drone-ardupilot

_config-server_:
- it is a simple central server software for exchanging configuration and cooperation data within one environment
- e.g. it contains the data need for the user authentification, like the ldap-address or the companies client-id

---

[_proceed docs_ The PROCEED Documentation Repo](https://gitlab.com/dBPMS-PROCEED/proceed-documentation-website)
- contains external Documentation
- the external Docu is automatically build with Gitlab Pages via the Hugo static site generator
  - there is a theme included as `git submodule`, so you have to explicitly fetch this submodule, e.g. with `git clone --recursive`
- with the help of _Deploy Keys_ the newest and stable versions of the builded artifacts of the proceed repos, e.g. Electron Mgmt App and Engine, are always pushed to the repo and offers them for download on the external Docu pages (TODO)
- this repo is included in another Gitlab group (_docs_, not in _proceed_), because only this group is enabled for Gitlab Pages