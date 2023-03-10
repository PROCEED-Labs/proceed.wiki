**Legend:**

- **_end_ state**: refers to a state value of _FORWARDED, ENDED, ABORTED, FAILED, TERMINATED, ERROR-SEMANTIC, ERROR-TECHNICAL, ERROR-CONSTRAINT-UNFULFILLED or STOPPED_

#### General

This page explains the execution of a process by looking at the internal instance state. The exact instance data, explanation and REST endpoints are explained later. The following diagram depicts the state changes and what is done in the background:

![PROCEED-BPMN-Engine_Execution_and_Deployment_States_2022_01_17](uploads/3e46793295cf520e095d91dfb2ff05e5/PROCEED-BPMN-Engine_Execution_and_Deployment_States_2022_01_17.png)

If a process was started, the instance data is never deleted again. Even not if the instance ended. The PROCEED engine then just stores the last state of the instance data in the internal database (it does that if the `instanceState` changes to an _end_ state, see _Legend_). This persistent storage is useful and necessary to monitor the process execution ([_pull monitoring_](https://docs.proceed-labs.org/concepts/monitoring/#where-to-get-the-data-for-the-pull-method)), even if it already ended on one Machine.

#### The Instance

An Instance in a PROCEED Engine has the following data structure:

```js
{
  "processId": "<process-id>",
  "processVersion": <number: date-time in ms since 1.1.1970>,
  "processInstanceId": "<random uuid>",
  "globalStartTime": <number: date-time in ms since 1.1.1970>,
  "instanceState": [
    "PAUSING||PAUSED||STOPPED", // variant 1: single status
    "RUNNING", // variant 2: mixed status if tokens have different state
    "READY", // variant 2
    "DEPLOYMENT-WAITING", // variant 2
    "FORWARDED", // variant 2
    "ENDED", // variant 2
    "ABORTED", // variant 2
    "FAILED", // variant 2
    "TERMINATED", // variant 2
    "ERROR-SEMANTIC", // variant 2
    "ERROR-TECHNICAL", // variant 2
    "ERROR-CONSTRAINT-UNFULFILLED" // variant 2
  ],
  "tokens": [{
      "tokenId": "<random 7 char ID with numbers and letters>",
      "state": "RUNNING|READY|PAUSED|DEPLOYMENT-WAITING|FORWARDED|ENDED|ABORTED|FAILED|TERMINATED|ERROR-SEMANTIC|ERROR-TECHNICAL|ERROR-CONSTRAINT-UNFULFILLED|SKIPPED|STOPPED",
      "currentFlowElementId": "<flow-element-id>",
      "previousFlowElementId": "<flow-element-id>",
      "currentFlowNodeState": "READY|ACTIVE|EXTERNAL|COMPLETED|FAILED|TERMINATED",  //  <-- cleared after FlowNode
      "currentFlowElementStartTime": <number: date-time in ms since 1.1.1970>,
      "localStartTime": <number: date-time in ms since 1.1.1970>,
      "localExecutionTime": <number: time in ms>,
      "currentFlowNodeProgress": <number: 0-100>,  //  <-- cleared after FlowNode
      "intermediateVariablesState": {  // cleared after flow node
        "a": 20
      },
      "milestones": {     //  <-- optional, cleared after FlowNode
            "<milestone-id>": <number: 0-100>,
            "<milestone-id>": <number: 0-100>,
            ...
      },
      "costsRealSetByOwner": <string: costs with specified currency>
      "deciderStorageRounds": 0,
      "deciderStorageTime": <number: time in ms>,
      "machineHops": 0,
      "nextMachine": { "id": "<machine-id>", "ip": "<ip>", "port": "<port>","name": "<machine-name>"}
    },{
      "tokenId": "<concatenated tokenIds, e.g., 4r90id6|2-3-dfui83e_65efxmn|1-2-pkle9q1#w3a5azs>",
      "state": "RUNNING|READY|PAUSED|DEPLOYMENT-WAITING|FORWARDED|ENDED|ABORTED|FAILED|TERMINATED|ERROR-SEMANTIC|ERROR-TECHNICAL|ERROR-CONSTRAINT-UNFULFILLED|SKIPPED|STOPPED",
      "currentFlowElementId": "flow-element-id",
      "previousFlowElementId": "<flow-element-id>",
      "currentFlowNodeState": "READY|ACTIVE|EXTERNAL|COMPLETED|FAILED|TERMINATED",  //  <-- cleared after FlowNode
      "currentFlowElementStartTime": <number: date-time in ms since 1.1.1970>,
      "localStartTime": <number: date-time in ms since 1.1.1970>,
      "localExecutionTime": <number: time in ms>,
      "currentFlowNodeProgress": <number: 0-100>,  //  <-- cleared after FlowNode
      "intermediateVariablesState": {  // cleared after flow node
        "b": 35
      },
      "milestones": {     //  <-- optional, cleared after FlowNode
            "<milestone-id>": <number: 0-100>,
            "<milestone-id>": <number: 0-100>,
            ...
      },
      "costsRealSetByOwner": <string: costs with specified currency>
      "deciderStorageRounds": 0,
      "deciderStorageTime": <number: time in ms>,
      "machineHops": 0,
      "nextMachine": { "id": "<machine-id>", "ip": "<ip>", "port": "<port>", "name": "<machine-name>"}
    }
  ],
  "variables": {
    "a": {
      "value": 10,
      "log": [
        { "changedTime": <number: date-time in ms since 1.1.1970>, "changedBy": "<flow-node-id>", "oldValue": <old-process-value> },
        { "changedTime": <number: date-time in ms since 1.1.1970>, "changedBy": "<flow-node-id>", "oldValue": <old-process-value> },
        ...
      ]
    },
    "name": {
      "value": "max",
      "log": [
        { "changedTime": <number: date-time in ms since 1.1.1970>, "changedBy": "<flow-node-id>", "oldValue": <old-process-value> },
        { "changedTime": <number: date-time in ms since 1.1.1970>, "changedBy": "<flow-node-id>", "oldValue": <old-process-value> },
        ...
      ]
  },
  "log": [
      {
        "executionState": "COMPLETED|ABORTED|FAILED|TERMINATED|ERROR-SEMANTIC|ERROR-TECHNICAL|ERROR-CONSTRAINT-UNFULFILLED|SKIPPED|STOPPED",
        "tokenId": "_safdss...",
        "flowElementId": "<flow-node-id>",
        "machine": { "id": "<machine-id>", "ip": "<ip>", "name": "<machine-name>"},
        "startTime": <number: date-time in ms since 1.1.1970>,
        "endTime": <number: date-time in ms since 1.1.1970>,
        "milestones": {     //  <-- optional
            "<milestone-id>": <number: 0-100>,
            "<milestone-id>": <number: 0-100>,
            ...
        },
        "costsRealSetByOwner": <string: costs with specified currency>
        "external": boolean,
        "stopped": boolean,
      },
      {
        "executionState": "ERROR-SEMANTIC|ERROR-TECHNICAL|ERROR-CONSTRAINT-UNFULFILLED",
        "tokenId": "_safdss...",
        "flowElementId": "<flow-node-id>",
        "machine": { "id": "<machine-id>", "ip": "<ip>", "name": "<machine-name>"},
        "startTime": <number: date-time in ms since 1.1.1970>,
        "endTime": <number: date-time in ms since 1.1.1970>,
        "milestones": {     //  <-- optional
            "<milestone-id>": <number: 0-100>,
            "<milestone-id>": <number: 0-100>,
            ...
        },
        "errorMessage": "<error msg in case of a fault>",
      },
      {
        "executionState": "FORWARDED",
        "tokenId": "_safdss...",
        "flowElementId": "<flow-element-id>",
        "startTime": <number: date-time in ms since 1.1.1970>,
        "endTime": <number: date-time in ms since 1.1.1970>,
        "nextMachine": { "id": "<machine-id>", "ip": "<ip>", "port": "<port>", "name": "<machine-name>"}
      },
      ...
  ],
  "adaptationLog": [
      {
        "type": "MIGRATION|TOKEN-ADD|TOKEN-REMOVE|TOKEN-MOVE|VARIABLE-ADAPTATION",
        "time": <number: date-time in ms since 1.1.1970>,
        "sourceVersion": <number: version that was used prior to a migration>,
        "targetVersion": <number: version that is used after a migration>,
        "currentFlowElementId": <string: id of the element a token was added to in case of TOKEN-ADD or TOKEN-MOVE>,
        "targetFlowElementId": <string: id of the element a token was removed from in case of TOKEN-REMOVE or TOKEN-MOVE>,
      }
  ],
  "isCurrentlyExecutedInBpmnEngine": false
}
```

<table>
<tr>
<th>Var Name</th>
<th>Explanation</th>
<th>Set by PROCEED Engine</th>
<th>Set by BPMN Engine</th>
<th>Given to the BPMN Engine at process start</th>
</tr>
<tr>
<td>processId</td>
<td>

id of the _main_ `<process>` where the instance has started
</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>processVersion</td>
<td>id of the process version that is used for execution</td>
<td>X</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>instanceId</td>
<td>globally unique identifier for an instance</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>instanceState</td>
<td>

indicates the current State of a Process Instance. Usually, this Array is calculated by the `state` of every token - we call this the _mixed_ state. If all tokens have the same state, it contains only this one entry. If the tokens have different states, the Array contains every unique state only one time.<br>There is also a _single_ state with only one entry in the array. This state is set via the API, overriding and indicating the intended state which is valid for all tokens.<br><br>_RUNNING_ = instance is executing <br>_PAUSING_ = instance will be paused in the future and is waiting for every token to be paused. This can need some time because every activity (especially Script Tasks) needs to finish its execution first to not be in an inconsistent state. PAUSING is a _single_ state and will override all other states to indicate that the instance is going to pause.<br>_PAUSED_ = indicates that the instance is completely paused. After an instance is in PAUSING mode, it needs to wait for every _active_ token to go into the PAUSED state. This can take a while since the running activity is first fully executed. If all tokens are in PAUSED state or in an _end_ state, the instanceState also goes into PAUSED. PAUSED is a _single_ state and will override all other states to indicate that the instance is paused.<br>_READY_ = waiting at a GW for further tokens or at an (intermediate) catching event for the event to occur <br>_DEPLOYMENT-WAITING_ = waiting to find an appropriate next Machine for deployment <br>_FORWARDED_ = all instance tokens are forwarded to other engines, instance ended on this machine <br>_ENDED_ = all tokens have ended <br>_ABORTED_ = a Terminate end event ended all open tokens (not named "terminated" because ambiguity with the BPMN Spec for interrupting boundary events) <br>_FAILED_ = an Interrupting Error Event had occured (on a boundary or in an event subprocess)<br>_TERMINATED_ = an Interrupting Non-Error Event had occured, e.g. Timer, Condition, etc. (on a boundary or in an event subprocess)<br>_ERROR-SEMANTIC_ = for functional error within the BPMN diagram. For example, if an activity throws an error, but there is no error handler available (e.g. no error boundary event) <br>_ERROR-TECHNICAL_ = occurs if the token notices critical technical problems, e.g. a syntax error in a script <br>_ERROR-CONSTRAINT-UNFULFILLED_ = the token/instance is stopped because an execution constraint was not fulfilled (e.g. maxStorageTime) <br>_STOPPED_ = instance was stopped by an external application via the API, e.g. by an MS (not in mixed state)<br>_SKIPPED_ = is a very short status of a token. It occurs if a token is set to another FlowElement by an external application via the API, e.g. by an MS. The status is set, the log is written and then the token is put to the new FlowElement, resulting in overriding the token with another state like RUNNING. <br><br>The start of a process, _PAUSING/PAUSED_ and _STOPPED_ state is set by an external program via the API for the whole instance (see `/instanceState` endpoint). <br><br>If an error happens during token execution (state _ERROR-SEMANTIC or ERROR-TECHNICAL_) only this one token is stopped not the whole instance (Reason: to don't interrupt parallel processes and allow manual recovery).
</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>globalStartTime</td>
<td>time and date of the instance start</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>variables</td>
<td>the process variables</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>log</td>
<td>

contains entries about the execution of a FlowNode by the tokens (not FlowElement, i.e. no Sequence Flow). It is usually filled _after_ a FlowNode was executed. But there are also some more situations when an entry is written: if the token is forwarded to another Engine, if a splitting Gateway is reached (the incoming token is logged and deleted, new outgoing tokens are then generated), and if a boundary event occurs.<br>There are different _types_ of log entries: normal execution entry, error entry, and forwarding entry <br><br>Error Entry: _errorMessage_ is optional and only filled in case of the state _ERROR-SEMANTIC_, _ERROR-TECHNICAL_ or _ERROR-CONSTRAINT-UNFULFILLED_. <br><br>Forwarding Entry: If the token gets into the state _FORWARDED_, the PROCEED Engine logs the _tokenId, flowNodeId_ (which is a SequenceFlow), the _startTime_ (time before the Decider started), the _endTime_ (time when the Token is sent to the next Machine) and _nextMachine_ info.
</td>
<td>X</td>
<td>X</td>
<td>

</td>
</tr>
<tr>
<td>adaptationLog</td>
<td>contains entries about changes to the instance state that were triggered by a user and are not a result of regular execution</td>
<td>

</td>
<td>X</td>
<td>

</td>
</tr>
<tr>
<td>isCurrentlyExecutedInBpmnEngine</td>
<td>if the local execution of the instance is still running</td>
<td>X</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>token.tokenId</td>
<td>

a uniquely identifying string for a token. It usually has 7 characters with numbers and letters. Because during process runtime there are often _"new"_ tokens generated, there is a convention how these tokenIds are generated depending on the trigger:

<span dir="">_inclusive_</span> or _parallel_ Split or Boundary Event: every outgoing sequence flow contains a new, cloned token based on the incoming token (which is deleted afterwards). The id has the form <span dir="">`<random-7-char-ID of incoming token>|<sequenceFlow-Number>-<quantity-of-all-outgoing-sequence-flows>-<random-7-char-ID>`</span> with a `|` as separator, e.g., for the token on sequence flow 2 out of 3 outgoing sequence flows <span dir="">`4r90id6|2-3-dfui83e`</span>

<span dir="">_inclusive_</span> or _parallel_ Merge: the outgoing sequence flow(s) contains a new, cloned token based on the incoming tokens (which are deleted afterwards). The id has the form <span dir="">`<incoming tokenId>\_<incoming tokenId>\_<incoming tokenId>\_...`</span> with a <span dir="">`\_`</span> as separator, e.g., for two incoming tokens on a parallel GW the outgoing sequence flow has <span dir="">`4r90id6|2-3-dfui83e_4r90id6|3-3-kjdf79y`</span>. Only in special cases (structured diagrams) the beginning of a token is merged and the trailing part is deleted.

<span dir="">_Embedded Subprocesses_</span>: a new token based on the parent token is generated. The id has the form <span dir="">`<parent tokenId>#<childTokenId random-7-char-ID>`</span> with a <span dir="">`#`</span> as separator, e.g., <span dir="">`4r90id6#ieu7io1`</span>. The subprocesses tokens stay ended inside the token array after the token has been consumed. The parent token is continued in the parent process.
</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>token.state</td>
<td>

the current state of a token, see `instanceState` for explanations; does **not** contain _PAUSING_ and _STOPPED_; <br>_DEPLOYMENT-WAITING, FORWARDED, ERROR-CONSTRAINT-UNFULFILLED_ is set by the PROCEED Engine; _READY, RUNNING, PAUSED, FAILED, TERMINATED, ERROR-SEMANTIC, ERROR-TECHNICAL, ENDED_ is set by the BPMN engine; _ABORTED_ is set by both
</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>token. currentFlowElementId</td>
<td>the id of the element where the token current is. This can be a FlowNode (Activity, GW, Event) or a SequenceFlow.</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>token. previousFlowElementId</td>
<td>the id of the element the token came from when it reached the current flow element. This can be a FlowNode (Activity, GW, Event) or a SequenceFlow.</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>token. currentFlowNodeState</td>
<td>

Indicates the state of the currently executed FlowNode, on which the token currently resides. Attention: this is about a FlowNode (Activity, Gateway, or Event) not about a FlowElement (e.g. not a Sequence Flow). <br>_Status:_ Currently, only a simple state diagram for Activities is implemented with the following states: READY, ACTIVE, EXTERNAL, COMPLETED, FAILED, TERMINATED. See the BPMN Spec. 13.3.2 for most state explanations.<br>"READY": an activity is waiting in state READY if it has the `external` attribute set to true in the process model. <br>"EXTERNAL" means that the activity is executed by an external program (see API).
</td>
<td>X</td>
<td>X</td>
<td>

</td>
</tr>
<tr>
<td>token. currentFlowElementStartTime</td>
<td>the time when the currently executed FlowElement was started</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>token.localStartTime</td>
<td>

time and date of the token start (on the local Engine). Is not always the same with _globalStartTime_ because a token can be transferred during execution to other Machines. So, multiple parallel tokens of a process can have different _localStartTimes_. If multiple tokens are merged at a GW, the earliest start time of all merged tokens is taken.
</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>token.localExecutionTime</td>
<td>

relative time in milli-seconds a token has already needed for executing the BPMN elements on the local Machine. Every finished _FlowNode_ adds the needed seconds to this value (That means, no Sequence Flow or Decider time is added). If multiple tokens are merged at a GW, the longest time of all merged tokens is taken.
</td>
<td>

</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>token. currentFlowNodeProgress</td>
<td>Indicates the current progress of a FlowNode (currently only Script Task Activities are supported).</td>
<td>X</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>token.milestones</td>
<td>

Indicates the current progress of multiple milestones. A UserTask and ScriptTask can set Milestones with a `<milestone-id>` and the progress between 0 and 100. E.g. `"M1": 87`. The milestones object is written to the log and deleted from the token after the FlowNode has completed and the token moves on.
</td>
<td>X</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>token.intermediateVariablesState</td>
<td>variable changes made during the execution of the current flow node that were not written to the global instance state yet. When the flow node is successfully completed the variables will be written to the instances variable object</td>
<td>

</td>
<td>X</td>
<td>

</td>
</tr>
<tr>
<td>token.costsRealSetByOwner</td>
<td>The actual costs of the current activity, which are revealed during execution</td>
<td>X</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>token.deciderStorageRounds</td>
<td>The number of Decider rounds a Token already waits for deployment</td>
<td>X</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>token.deciderStorageTime</td>
<td>The milliseconds (number) of Storage Time inside the re-evaluation storage a Token already waits for deployment. This time is not completely correct, since it gets only updated once out of the re-evaluation storage and, again, in the decider for another round.</td>
<td>X</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>token.machineHops</td>
<td>The number of Machines a token was already on (hopping)</td>
<td>X</td>
<td>

</td>
<td>X</td>
</tr>
<tr>
<td>token.nextMachine</td>
<td>Infos where the token was transmitted to</td>
<td>X</td>
<td>

</td>
<td>X</td>
</tr>
</table>

#### Rest Endpoints: Interacting with processes instances

<table>
<tr>
<th>Process Artefact</th>
<th>REST Method</th>
<th>REST URL</th>
<th>Body/Return Value</th>
<th>Notes</th>
</tr>
<tr>
<td>Get ALL Process Instances</td>
<td>

`GET`
</td>
<td>

`/process/{definitions-Id}`

`---> /instance \[?state=<processState>\]`
</td>
<td>Returns: a list of all instances</td>
<td>also includes "old" instances (ENDED, FORWARDED or STOPPED)</td>
</tr>
<tr>
<td>New Process Instance</td>
<td>

`POST`
</td>
<td>

`/process/{definitions-Id}/versions/{version-id}`<br><br>---> `/instance`
</td>
<td>

Return: sends an _Instance-ID_ (and URL with 201) back
</td>
<td>POST starts a new process instance of a specific process version, the request body can contain all variable values</td>
</tr>
<tr>
<td>Continue Instance on another Engine</td>
<td>

`PUT`
</td>
<td>

`/process/{definitions-Id}`<br><br>---> `/instance/{instanceId}`
</td>
<td>Request Body: contains the complete instance info, but only with the forwarded token</td>
<td>

Forwards and starts an instance on another machine (the token is not deleted on the machine it is coming from, just put into the _FORWARDED_ state)
</td>
</tr>
<tr>
<td>Get Instance / Tokens</td>
<td>

`GET`
</td>
<td>

`/process/{definitions-Id}`<br><br>---> `/instance/{instanceId}`
</td>
<td>

</td>
<td>Gets the current process status and all tokens</td>
</tr>
<tr>
<td>Set Instance Status</td>
<td>

`PUT`
</td>
<td>

`/process/{definitions-Id}`<br><br>---> `/instance/{instanceId}/` `instanceState`
</td>
<td>

Body: `{ instanceState: "<newState>" }`, where "" can be `"paused"`, `"resume"`, `"stopped"` or `"aborted"`
</td>
<td>

Sets the state of the whole process instance. It can pause (with `paused`), resume (with `resume`), stop (with `stopped`) or terminate (with `aborted`) the instance execution. It changes the `instanceState` to _PAUSING/PAUSED, RUNNING or STOPPED_ and the tokens state to _ABORTED_
</td>
</tr>
<tr>
<td>Create new Token</td>
<td>

`POST`
</td>
<td>

`/process/{definitions-Id}` `/instance/{instanceId}` `/tokens`
</td>
<td>

Body: `{ currentFlowElementId }`
</td>
<td>

Creates a new Token on the specified Instance at the specified `currentFlowElementId`
</td>
</tr>
<tr>
<td>Update Token: position on specific FlowElement</td>
<td>

`PUT`
</td>
<td>

`/process/{definitions-Id}` `/instance/{instanceId}` `/tokens/{tokenId}`
</td>
<td>

Body: `{ currentFlowElementId: "<flowElementId>" }` <br><br>returns an Error if `"<flowElementId>"` does not exist in the process
</td>
<td>

This modifies the place of a token. The token can be placed 1. on a Sequence Flow (that results in giving it to the decider) or 2. on any FlowNode of the process. In either case, it interrupts the execution of the currently executed FlowElement. <br>If the token execution is continued on another FlowElement, then the state _SKIPPED_ is written to the log for the previous FlowNode.
</td>
</tr>
<tr>
<td>Delete a Token</td>
<td>

`DELETE`
</td>
<td>

`/process/{definitions-Id}` `/instance/{instanceId}` `/tokens/{tokenId}`
</td>
<td>

</td>
<td>

Deletes the specified Token from the Instance. This functionality is indicated in the flowNode log with the `stopped: true` property.
</td>
</tr>
<tr>
<td>Update instance variables</td>
<td>

`POST`
</td>
<td>

`/process/{definitions-Id}` `/instance/{instanceId}` `/variables`
</td>
<td>

Body: `{ <variable-name>: <variable-value>, ... }`
</td>
<td>Changes the variables of an instance according to the changes proposed in the request body</td>
</tr>
<tr>
<td>Migrate instances from one process version to another</td>
<td>

`POST`
</td>
<td>

`/process/{definitions-Id}` `/versions/{source-version-id}` `/instance/migration`
</td>
<td>

Body: <br>`{`<br>`"targetVersion": <number>,`<br>`"instanceIds": <uuid>\[\],`<br>`"tokenMapping": {`<br>`"add": \[{ "targetFlowElementId": <element-id>, ...}, ...\],`<br>`"move": \[{ "tokenId": <token-id>, "targetFlowElementId": <element-id>}, ...\],`<br>`"remove": \[<token-id>, ...\]`<br>`},`<br>`"flowElementMapping": { <source-element-id>: \[<target-elemet-id>, ...\], ...}`<br>`}`
</td>
<td>

Will migrate the given instances from the one version of the process to another <br><br>_tokenMapping_: (Only when migrating a single instance) Defines the token changes that should be made while migrating the instance <br><br>_flowElementMapping_: Defines which elements should be activated after a migration if a specific element is active before the migration
</td>
</tr>
<tr>
<td>

Set FlowNode/ Activity Status for `external` FlowNodes
</td>
<td>

`PUT`
</td>
<td>

`/process/{definitions-Id}` `/instance/{instanceId}` `/tokens/{tokenId}` `/currentFlowNodeState`
</td>
<td>

Body: `{ currentFlowNodeState: "<cFNState>", \[variables\], \[boundaryEventReference\] }` where "" is either `'EXTERNAL', 'EXTERNAL-COMPLETED', 'EXTERNAL-TERMINATED', or 'EXTERNAL-FAILED'` <br><br><br>returns an Error if try to set to state `EXTERNAL` but `external` attribute is not enabled for the current FlowNode<br><br>returns an Error if try to set other states but `currentFlowNodeState` is != `EXTERNAL`
</td>
<td>

Sets the `currentFlowNodeState` of the currently executed FlowNode to `EXTERNAL`, meaning the activity is executed somewhere else. This can only be set for Flow Nodes (currently only Activities are supported) waiting in state READY (i.e., the `external` attribute is set to `true` in the process model). <br><br>Afterwards, the external application can set the state a second time to "COMPLETED" (normal end, with `'EXTERNAL-COMPLETED'`), "FAILED" (interrupting error event, with `'EXTERNAL-FAILED'`), or "TERMINATED" (other interrupting event, with `'EXTERNAL-TERMINATED'`) which usually ends the flowNode execution to go on. In this case, the property `external` with `true` is written to the log. <br><br>Process data in form of `variables` can be added from the external application.<br><br>The "FAILED" and "TERMINATED" state triggers a new token on boundary events. It is possible that there are multiple boundary events on one activity. Therefore, `boundaryEventReference` can select which one to use, [see here](https://docs.proceed-labs.org/concepts/bpmn/bpmn-script-task/#trigger-events).<br><br>_Exception:_ "EXTERNAL-TERMINATED" can also trigger non-interrupting boundary events. In this case a new token is spawn and the `currentFlowNodeState` stays in "EXTERNAL" state.
</td>
</tr>
</table>

