## Middleware for requests to engine endpoints

Requests to the engine pass through a middleware that allows for response objects to be filtered on the engine before they are sent back to the requesting client. 
The attributes that are to be sent back are specified using the `entries` query parameter.

If the complete response would look like the following: 
```js
{
  "processId": "<process-id>",
  "processVersion": <number: date-time in ms since 1.1.1970>,
  "processInstanceId": "<random uuid>",
  "globalStartTime": <number: date-time in ms since 1.1.1970>,
  ...
  "tokens": [{
      "tokenId": "<random 7 char ID with numbers and letters>",
      "currentFlowElementId": "<flow-element-id>",
      "currentFlowElementStartTime": <number: date-time in ms since 1.1.1970>,
      "localStartTime": <number: date-time in ms since 1.1.1970>,
      "localExecutionTime": <number: time in ms>,
      "currentFlowNodeProgress": <number: 0-100>,
      ...
    }
  ],
  "variables": {},
  "log": [
      {
        "tokenId": "_safdss...",
        "flowElementId": "<flow-node-id>",
        "machine": { "id": "<machine-id>", "ip": "<ip>", "name": "<machine-name>"},
        "startTime": <number: date-time in ms since 1.1.1970>,
        "endTime": <number: date-time in ms since 1.1.1970>,
        ...
      },
  ],
  ...
}
```
then adding the query `?entries=processId,processInstanceId,log` to the request will return:
```js
{
  "processId": "<process-id>",
  "processInstanceId": "<random uuid>",
  "log": [
      {
        "tokenId": "_safdss...",
        "flowElementId": "<flow-node-id>",
        "machine": { "id": "<machine-id>", "ip": "<ip>", "name": "<machine-name>"},
        "startTime": <number: date-time in ms since 1.1.1970>,
        "endTime": <number: date-time in ms since 1.1.1970>,
        ...
      },
  ],
}
```
It is also possible to filter nested objects or objects inside arrays by defining the required attributes for the nested object in parentheses following the name of the nested object. An example can be seen for the following query `?entries=processId,processInstanceId,tokens(tokenId,currentFlowElementId)`.
```js
{
  "processId": "<process-id>",
  "processInstanceId": "<random uuid>",
  "tokens": [{
      "tokenId": "<random 7 char ID with numbers and letters>",
      "currentFlowElementId": "<flow-element-id>",
    }
  ],
}
```


## Deploying and Instantiating of Process Artifacts

see: [Process Artifacts Endpoints](Engine-and-MS/Process-Artifacts)

see: [Engine: Process Instance Rest Endpoint](Engine/Universal/Process/Process-Instance,-Tokens,-Datastructure-and-REST-Endpoint#rest-endpoints-interacting-with-processes-instances)

## Requesting config, profiles, logging and machine information

| Artefact  | Valid On | REST Method | REST URL | Body/Return Value | Notes |
| --- | --- | --- | --- | --- | --- |
| Status of the Engine | Engine | `GET` | `/status` | `{ "running": true,`<br>`"version": "0.0.1"`<br>`}` |  shows if the engine is running, is already initialized and which version it has |
||
| All Configurable Keys of the Engine | MS, Engine | `GET`<br><br>`PUT`<br><br>`DELETE` | `/configuration` | `{ "key": value, ... }` |  Gets, sets and deletes an engine's [configurable keys](Engine/Universal/Machine/Configuration-Keys-and-Internal-Keys). `GET`: the values are already combined from the cli, config.json and default values. `PUT`: sets and overrides the values in config.json |
| Gets a specific config keys of the Engine | Engine | `GET` | `/configuration/{key}` | `{ "key": value, ... }` |  Gets a specific [config key](Engine/Universal/Machine/Configuration-Keys-and-Internal-Keys). |
||
| All Logs  | Engine | `GET`<br>`DELETE` | `/logging[?entries={100}]` |  | **GET** gets all process and standard logs. Optionally it is possible to set the amount of returned entries, <br>_Default:_ the last 100 entries <br>**DELETE** removes all stored standard and process log entries.  |
| Logging Meta-Data  | Engine | `GET` | `/logging/status` |  | **GET** gets all the meta data about the logging system: how many tables, how many entries, which processes have logs, next log rotation  |
| All _standard_ Logs  | Engine | `GET`<br>`DELETE` | `/logging/standard[?entries={100}]` |  | **GET** gets all standard logs. Optionally it is possible to set the amount of returned entries, <br>_Default:_ the last 100 entries <br>**DELETE** removes all stored standard log entries.  |
| All _process_ Logs  | Engine | `GET`<br>`DELETE` | `/logging/process[?entries={100}]` |  | **GET** gets all process logs. Optionally it is possible to set the amount of returned entries, <br>_Default:_ the last 100 entries <br>**DELETE** removes all stored standard log entries.  |
| All _process_ Logs of a process  | Engine | `GET`<br>`DELETE` | `/logging/process/{file-name}[?entries={100}]` |  | **GET** gets all process logs of a specific process. Optionally it is possible to set the amount of returned entries, <br>_Default:_ the last 100 entries <br>**DELETE** removes all stored standard log entries.  |
| All _process_ Logs of a process instance | Engine | `GET`<br>`DELETE` | `/logging/process/{file-name}`<br>`/instance/{id}[?entries={100}]` |  | **GET** gets all process logs of a specific process instance. Optionally, it is possible to set the amount of returned entries, <br>_Default:_ the last 100 entries <br>**DELETE** removes all stored standard log entries.  |
||
| Machine Properties  | Engine | `GET` | `/machine` | `{...}` | returns all machine properties. For a list of all available properties, see [here](Engine/Universal/Machine/Machine-Information) | 
| Machine Properties  | Engine | `GET` | `/machine/{property},{property}` | `{...}` | Returns the specified machine properties. For a list of all available properties, see [here](Engine/Universal/Machine/Machine-Information) | 
||
| Machines known to the MS  | MS | `GET` | `/machines` | `[...]` | returns all stored or discovered Machines and their last machine properties |
| Machine Properties  | MS | `POST` | `/machines` | `{...}` | allows adding a new machine with some meta information |
||
| Machine Properties  | MS | `GET` | `/machines/{machineId}` | `{ meta-data...,`<br>`"machine": {`<br>` machineInfo... `<br>`}, "deployedProcesses": {`<br>` deploymentInfo... `<br>`}`<br>`}` | returns the known information about a machine, machine contains the information that one would get via the engine machine endpoint without fast changing information like cpu/mem/disk load (this information is only available through websocket api |
| None | MS | `DELETE` | `/machines/{machineId}` |  | deletes the machine from the store if it is currently stored (doesn't affect machines that are only discovered |


## Engine: Requesting Hard Constraint Evaluation

| Artefact  | REST Method | REST URL | Request Body | Return Body | Notes |
| --- | --- | --- | --- | --- | --- |
| Trigger local Hard Constraint evaluation | `POST` | `/evaluation`   | Constraints, see below | `200 OK`<br>Negative: `501 Not Implemented`<br>maybe Soft Constraint values, if requested | If `softConstraints` object is given in the body and not empty, the Engine can decide (profile keys `machine.env.allowSCValuesForHomeEnv` and `machine.env.allowSCValuesForExternalEnv`) if it returns the internal values | 

_Request Body_:
```js
{
  "requestingMachine": { id, name, hostname, homeEnvId, homeEnvName },
  "processInfo": { id, name, creatorEnvId, creatorEnvName, nextFlowNode },
  "hardConstraints": {
     "user.name": {
       "condition": "===",
       "value": [ "Max", "Jens" ]
     },
     "machine.mem.load": {
       "condition": ">=",
       "value": "10"
     } 
  },
  "softConstraints": [ 
     "machine.cpu.speed",
     "machine.cpu.currentLoad",
     ...
  ]
}
```

_Response Body_ (if positive):
```js
{
  "machine.cpu.speed": …,
  "machine.cpu.currentLoad": …,
  … 
}
```

## Engine: Requesting capability information

| Artefact  | REST Method | REST URL | Body/Return Value | Notes |
| --- | --- | --- | --- | --- |
| Return a [_compacted_ JSON-LD list](Engine/Universal/Capability-Module) with all capabilities on the machine | `GET` | `/capabilities` |  `{ ...JSON-LD...}` | |
| Run Capability and Return Result | `POST` | `/capabilities/execute` | `{ "CapabilityName": <Name>,`<br>`"Parameter": {`<br>`  "para1": 42,`<br>`  "para2": {`<br>`    "value": 42,`<br>`    "unit": "px" },`<br>  `  ...},`<br>`"Webhook": <URL>`<br>`}`| This is for testing purposes and does not conform with the Capability concept of the dBPMS. The _Webhook_ is optional. If given one (or multiple) response will be sent via HTTP POST to the given URL (JSON encoded) |

---

## Future Endpoints not yet Implemented

| Artefact  | REST Method | REST URL | Body/Return Value | Notes |
| --- | --- | --- | --- | --- |
| All Combined Configurable Keys of the Engine (Profiles and Config Keys) | `GET` | `/configuration` | `{ "key": value, ... }` |  Gets an engine configurable keys. Represents all combined key-values of the configuration and the currently active  profiles: Home Env > Current Envs > Current User Profile > Default Profile.   |
| All Config Keys | `GET`<br><br>`PUT`<br><br>`DELTE` | `/configuration/engine` | `{ "key": value, ... }` |  Gets, sets or deletes an engine configuration.<br> **GET**: Represents all key-values configuration pair: if there is nothing manually configured (_config.json_), it returns the default values from _config_default.json_. <br>**PUT**: all manually values, even if they are the default values, will be stored in _config.json_. values, that are not mentioned will be reseted to their default value (will be deleted from _config.json_)<br>**DELETE**: resets everything to the default values (== empty _config.json_)    |
| Config Key | `GET`<br><br>`PUT`<br><br>`DELTE` | `/configuration/engine/{config-key}` | `{ "key": value }` | reads or writes a specific config-key |
||
| All User Profiles | `GET` | `/configuration/user-profiles` | `{ ... }` | Read the profiles of all stored user profiles  |
| User Profile | `GET` | `/configuration/user-profiles/{user-id}` | `{ ... }` | Read the profile of one specific stored user profile  |
| Active User | `GET` | `/configuration/user-profiles/active` | `{ ... }` | Read the user profile of the currently logged in user  |
||
| All Environment Profiles | `GET` | `/configuration/environment-profiles` | `{ ... }` | Read the profiles and sub-profiles of all environments stored on the engine |
| Home Environment Profiles | `GET` | `/configuration/` `environment-profiles/home` | `{ ... }` | Read the base, external and class profiles of the home environment |
| Home _Base_ Environment Profile | `GET`<br><br>`PUT`<br><br>`DELETE` | `/configuration/` `environment-profiles/home/base` | [`{ ... }` (see here)](Engine/Universal/Machine/Profiles) | Reads, sets and deletes the base profile of the home environment. It is the default profile of the home environment. |
| Home _External_ Environment Profile | `GET`<br><br>`PUT`<br><br>`DELETE` | `/configuration/` `environment-profiles/home/external` | [`{ ... }` (see here)](Engine/Universal/Machine/Profiles) | Reads, sets and deletes the external profile of the home environment. The external profile is sent to Machines not belonging to the same home environment to be stored as an external environment profile. |
| Home _Class_ Environment Profile | `GET`<br><br>`PUT`<br><br>`DELETE` | `/configuration/` `environment-profiles/home/{class-name}` | [`{ ... }` (see here)](Engine/Universal/Machine/Profiles)| Reads, sets and deletes a class profile, e.g. a special profile only for Drones. It Extends the restrictions of the base profile for specific classes. |
| External Environment Profile | `GET`<br><br>`PUT`<br><br>`DELETE` | `/configuration/` `environment-profiles/{environment-id}` | [`{ ... }` (see here)](Engine/Universal/Machine/Profiles) | Reads, sets and deletes the (base) profile of the external environment. There is no differentiation between _base_, _external_ and _class_ profiles for External Profile on an Engine.  |