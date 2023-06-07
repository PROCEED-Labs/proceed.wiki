The Management System and the Engine have an interface to access and modify the data on the respective system. Our goal is to provide the same interfaces for both systems where the same data is handled (e.g. both systems store the processes definitions, so the API path and usage is the same). For the specific endpoints, please have a look onto the main wiki page.

Currently, we provide the interfaces with two technologies: HTTP(S) (REST) and MQTT. The interfaces are mapped in a consistent way between all technologies, i.e. there is a concept between mapping the HTTP verbs (GET, POST, PUT, Delete) to MQTT.

# REST API

- is provided on the Engine and MS
- MS uses it mainly for the Frontend to receive the data

## Authentification

- Currently, only the Management System requires in the production version a (user) authentification

**TODO:** beschreiben der Auth bei Aufrufen

# MQTT

- Currently, only provides on the Engine

## Enabling the MQTT Interface in the Engine

**TODO**: pic of config file

## Concept: Mapping of the REST Interface to MQTT

_Var 1:_ Every REST path is a topic, Gets the Request Methods on the topic and Sends the response on the same topic
- Engine needs to subscribe to every Topic, i.e. HTTP path (bad idea because many topics?)
- Engine receives in this topic the request data, e.g. `{type: request, id: <short-id>, method: POST, headers: ["","",...], body: ""}`
- Engine sends response to same topic (_Var 1.1.:_ use a special `/response` topic): `{type: response, id: <short-id>, headers: ["","",...], body: ""}`

_Var 2:_ Only one topic, Gets the Request Methods and Paths on the topic and Sends the response on the same topic
- Engine needs to subscribe to only one Topic
- Engine receives in this topic the request data, e.g. `{type: request, id: <short-id>,  path: "...",  method: POST, headers: ["","",...], body: ""}`
- Engine sends response to same topic (_Var 2.1.:_ use a special `/response` topic): `{type: response, id: <short-id>, headers: ["","",...], body: ""}`

=> `id` is necessary because of multiple requests at the same time


## Publish of Runtime/Instance Data on the Engine (and Subscription)

The Engine can continuously publish data about the process executions to an MQTT topic for monitoring purposes. There are two options to configure this: at the Engine configuration level and inside one process definition.


### Engine Configuration Level 

**TODO**: show pic of config file
- mqtt-server
- base-topic: ,default = `" "`
- user/pass

If MQTT is configured at Engine level, the monitoring _data_ will be sent for all processes that are running in the Engine.
For every instance the data is sent to another topic, which is `<mqtt-server>/<base-topic>/engine/<engine-id>/<data topics (see later)>`

### BPMN Configuration Level

**TODO**: show pic of BPMN configuration and XML serialization.

If MQTT is configured at BPMN level, the monitoring _data_ will be sent for all instances of the BPMN processes.

The base topic for the data is `<mqtt-server>/<bpmn-configured-topic>`.

### Transmitted Monitoring Data

After defining the receiving topic, the following data is sent to it:
- _one time at the process start - on `<mqtt-server>/<base-topic>/engine/<engine-id>/process/<process-id>/version/<version-id>` :_ process meta information and a list of included steps
  - BPMN Configuration: `<mqtt-server>/<bpmn-configured-topic>`

```
{
processId: <String>, (aus BPMN)
processVersion: <number>, (aus BPMN)
processName: <String>, (aus BPMN)


timePlannedOccurrence: <String>, (Bsp: 2023-05-23T00:00:00+02:00, aus BPMN)
timePlannedDuration: <String>, (Bsp: P1M1DT2H2M, aus BPMN)
timePlannedEnd: <String>, (Bsp: 2023-05-25T00:00:00+02:00, aus BPMN)
costsPlanned: <String>, (aus BPMN)
orderNumber: <String>, (aus BPMN)
orderCode: <String>, (aus BPMN)
customerId: <String>, (aus BPMN)
customerName: <String>, (aus BPMN)

processSteps: [  (aus BPMN)
	{   
                stepId: <String>, 
		name: <String>, 
		taskType,  
		description, 
		milestones,  
		timePlannedOccurrence: <String>, (Bsp: 2023-05-23T00:00:00+02:00)
		timePlannedDuration: <String>, (Bsp: P1M1DT2H2M)
		timePlannedEnd: <String>, (Bsp: 2023-05-25T00:00:00+02:00)
		costsPlanned: <String>, 
		property1 .. propertyX 
        },
	{ ... step2 - stepX ...},
],

bpmnString: <String>
}
```

- _every time on token change - on `<mqtt-server>/<base-topic>/engine/<engine-id>/process/<process-id>/instance/<instance-id>`:_ the instance data object (see respective wiki page)
  - BPMN Configuration: `<mqtt-server>/<bpmn-configured-topic>/instance/<instance-id>`

