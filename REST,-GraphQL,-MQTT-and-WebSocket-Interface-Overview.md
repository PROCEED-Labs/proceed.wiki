The Management System and the Engine have an interface to access and modify the data on the respective system. Our goal is to provide the same interfaces for both systems where the same data is handled (e.g. both systems store the processes definitions, so the API path and usage is the same). For the specific endpoints, please have a look onto the main wiki page.

Currently, we provide the interfaces with two technologies: HTTP(S) (REST) and MQTT. The interfaces are mapped in a consistent way between all technologies, i.e. there is a concept between mapping the HTTP verbs (GET, POST, PUT, Delete) to MQTT.

# REST API

- The REST API is provided on the Engine and MS
- The API interface description is separated content-wise to multiple wiki pages. See:
  - [Process-Instance,-Tokens,-Datastructure-and-REST-Endpoint](Process-Instance,-Tokens,-Datastructure-and-REST-Endpoint)
  - [Interface-and-Structure-of-the-Process-File-and-its-related-Artifacts]([API]-Interface-and-Structure-of-the-Process-File-and-its-related-Artifacts)
  - [Common-Functionality]([API]-Common-Functionality)
- MS uses it mainly for the Frontend to receive the data

## Authentification

- Currently, only the Management System requires in the production version a (user) authentification for REST API calls

**TODO:** beschreiben der Auth bei Aufrufen



# MQTT

- Currently, MQTT is only provided on the Engine. There is has two purposes

## Enabling the MQTT Interface in the Engine

To enable mqtt messaging in the engine a `serverAddress` has to be set in the Engine config file

```
{
...
"messaging": {
  "serverAddress": <String>, // url or ip (and port) of a mqtt broker, this will enable the base mqtt functionality as described here
  "username": <String>, // optional, needed if the mqtt broker requires some kind of user authentication
  "password": <String>, // optional
  "baseTopic": <String>
}
...
}
```

## Monitoring data via MQTT

If MQTT is configured at Engine level, the monitoring _data_ will be sent for all processes that are running in the Engine.
For every instance, the data is sent to another topic, which is `<mqtt-server>/<base-topic>/engine/<engine-id>/<data topics (see later)>`

## Mapping of the REST Interface to MQTT

Every REST path is a topic, the message contains the request method and the response is sent on the same topic
- Engine needs to subscribe to every topic, i.e. _Networking_ path => based on the configuration it is `<mqtt-server>/<base-topic>/engine/<engine-id>/api/<Networking-Path>`
- Engine receives in this topic the request data, e.g. `{"type": "request", "id": "<short-id>", "method": "POST", "body": {...}, "query": {<query-object>}, "page": <number>  }`
- Engine sends response to same topic: `{"type": "response", "id": "<short-id>", "statusCode": <number>, "body": {...}, "page": <number>, "pageCount": <number>, "statusCode": <number> }`
- If there is some error the response differs: `{"type": "response", "id": "<short-id>", error: <string>, "statusCode": <number>}`

=> `id` is necessary because of multiple requests at the same time


## Publish of Runtime/Instance Data on the Engine (and Subscription)

The Engine can continuously publish data about the process executions to an MQTT topic for monitoring purposes. There are two options to configure this: at the Engine configuration level and inside one process definition.

### BPMN Configuration Level

**TODO**: show pic of BPMN configuration and XML serialization.

If MQTT is configured at BPMN level, the monitoring _data_ will be sent for all instances of the BPMN processes.

The base topic for the data is `<mqtt-server>/<bpmn-configured-topic>`.

### Transmitted Monitoring Data

After defining the receiving topic, the following data is sent to it:

- _one time at the Engine start - on `<mqtt-server>/<base-topic>/engine/<engine-id>/status`:_ Status that the Engine is alive and able to receive/communicate via MQTT 
  - has _Last Will Message_ activated: if Engine goes down, then `running` is set to `false`
```
{
"running": <Boolean>,
"version": <String> //version number of the package.json file from the compiled Engine
}
```

- _one time at the deployment of a process version - on `<mqtt-server>/<base-topic>/engine/<engine-id>/process/<definitions-id>/version/<version-id>` (message is retained for new subscriptions):_ process meta information and a list of included steps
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
> Hint: `processId` is actually the `<definitions-id>` of a BPMN file


- _every time on token change - on `<mqtt-server>/<base-topic>/engine/<engine-id>/process/<definitions-id>/instance/<instance-id>`:_ the instance data object (see respective wiki page)
  - BPMN Configuration: `<mqtt-server>/<bpmn-configured-topic>/instance/<instance-id>`

