The process package is actually not one file but multiple files. It contains all process artefacts that are needed to independently run the process on a DPE. The files are not compressed, because this would require calculation power and more external dependencies for the Engine.
| Process Artefact | REST Method | REST URL | Return Value | Notes |
|------------------|-------------|----------|--------------|-------|
| All Deployed Processes | `GET`<br>`POST` | `/process` | List of processes with some general process information (`definitionId, definitionName, deploymentMethod, deploymentDate`) | _GET:_ list all stored processes<br>_Default:_ returns process meta data with the bpmn<br>_POST:_ add a new process, the body must contain `{ "bpmn": "bpmn-xml", ... }` with a valid definitions _id_ and definitions _name_, Engine requires a numerical definitions _version_<br>_Engine only_: Validates if the transmitted BPMN file only contains one `<process>` element => if not, it returns an error<br>_MS only_: body may contain additional information |

## Process Artefacts and REST endpoint (Engine and MS)
| Process Artefact | Connection to the BPMN | REST Method | REST URL | Return Value | Notes |
|------------------|------------------------|-------------|----------|--------------|-------|
| BPMN XML file |  | `GET`<br>(_`PUT`_)<br>`DELETE` | `/process/{definition-id}` | `{ "bpmn": "bpmn-xml", ... }` | _GET:_ Besides the `bpmn`, it gives back some meta info about the process<br>_PUT:_ (MS only) updates process and checks id and name<br>_DELETE:_ deletes a process |
| User Task File Names | all available files for `proceed:fileName` | `GET` | `/process/{definition-id}`<br><br>---> `/user-tasks` | `\[`<br>`{file-name-1},`<br>`...`<br>`\]` |  |
| User Task HTML Views | `userTask` attribute `proceed:fileName` | `PUT`<br>`GET` | `/process/{definition-id}`<br><br>---> `/user-tasks/{userTask-filename}` |  | REQUIRED, if User Task is included |
| Process Versions | all available versions for a process | `GET` | `/process/{definition-id}/versions` | `\[`<br>`{version-identifier-1},`<br>`...`<br>`\]` | |
| Process Version Info | `definitions` attribute `proceed:version` | `GET` | `/process/{definition-id}/versions/{version-id}` | `{ "bpmn": "bpmn-xml", ... }` | BPMN of a specific process version<br>_Engine only_: additional meta information about the version|

## Storage structure of the process "packages"

see: https://dbpms-proceed.gitlab.io/proceed-documentation-website/concepts/bpmn/bpmn-subprocesses/#exporting-sub-processes

## Reasons for multiple files instead of one package

**Goals**: Deploy all necessary process files for independent execution

**Requirements**:

- constrained IoT devices that don't have much 1. calculation power and 2. much storage
- easy _Native_ Part for node, mobile, MC and browser

**Decision**: send multiple files instead of only one process package

**Reasons**:

- Splitting means to to not send everything in one file
  - good for constrained MCs, since they only have a small RAM and maybe can't receive a big file all in one
  - **(?)** you can send only the parts that are needed (also a package can contain only the needed files)
- multiple files means more separated, specialized endpoints for a process, its HTML files, its JS files, etc.
- one compressed package would need calc power to be zipped and unzipped (bad for MCs) **(how much power is really needed? and: maybe the ability to compress a file inside an engine can be requested before?)**
- compression of files would probably mean to extend the Native Part **(or is there a pure, small JS lib?)**
  - compression at http level would mean to extend the HTTP lib for every Native Part (not good, must be as easy as possible)
- multiple connections are faster, then one (only important for constraint MCs)
- versioning can be very effective with separate files (no duplicates)
- caching possible with separate files

**Consequences**:

- (+) only the needed files can be transmitted
- (+) every endpoint can get files in different mime-types (better for the Internet Architecture)
- (-) larger files get transmitted
- (-) with only one process package the DPE engine could check if the package is complete (i.e. if all dependencies are there), with multiple endpoints this can first be checked at process start
- (-) human users need to send multiple files instead of one
- (-) transaction is necessary for sending all process artefacts to transmit everything. e.g. portable machines can loose the connection -> everything or nothing should be transmitted