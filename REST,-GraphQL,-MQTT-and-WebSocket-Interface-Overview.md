The Management System and the Engine have APIs to access and modify the data on the respective system. Our goal is to provide the same interfaces for both systems where useful (because both systems handle the same process data). For the specific endpoints, please have a look onto the linked pages of the main wiki page.

Currently, we provide the interfaces with two technologies: HTTP(S) (REST), self-implemented GraphQL and MQTT. The interfaces are mapped in a consistent way between all technologies, i.e. there is a concept between mapping the HTTP verbs (GET, POST, PUT, Delete) to MQTT.

# REST API

> Available on the following Systems: Engine, Management System

- The REST API is provided on the Engine and MS
- The API interface description is separated content-wise to multiple wiki pages. See:
  - [Process-Instance,-Tokens,-Datastructure-and-REST-Endpoint](Process-Instance,-Tokens,-Datastructure-and-REST-Endpoint)
  - [Interface-and-Structure-of-the-Process-File-and-its-related-Artifacts]([API]-Interface-and-Structure-of-the-Process-File-and-its-related-Artifacts)
  - [Common-Functionality]([API]-Common-Functionality)
- MS uses it mainly for the Frontend to receive the data

## Authentification

- Currently, only the Management System in the production version requires a (user) authentification for REST API calls

**TODO: Descibe the Auth System for REST API calls** 



# GraphQL

> Available on the following Systems: Engine

The Engine enables an self-implemented version of an GraphQL interface on all of our REST APIs. 

Requests to the Engine pass through a middleware that allows for response objects to be filtered on the Engine before they are sent back to the requesting client - resulting in kind of an GraphQL API. 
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

Then adding the query `?entries=processId,processInstanceId,log` to the request URL will return:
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

It is also possible to filter nested objects or objects inside arrays by defining the required attributes for the nested object in parentheses following the name of the nested object. For example: `?entries=processId,processInstanceId,tokens(tokenId,currentFlowElementId)`.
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



# MQTT

> Available on the following Systems: Engine, Management System

- If configured, an Engine sends _monitoring data_ to topics and enables the _usage of the REST API_ via MQTT
- The Management System _receives monitoring_ data via MQTT. Currently it does not send data to MQTT.

## Enabling the MQTT Interface in the Engine

To enable MQTT messaging in the engine a `serverAddress` has to be set in the Engine config file

```
{
...
"messaging": {
  "serverAddress": <String>, // url or ip (and port) of a mqtt broker, this will enable the base MQTT functionality on the Engine
  "username": <String>, // optional, needed if the MQTT broker requires some kind of user authentication
  "password": <String>, // optional
  "baseTopic": <String>, // optional, possible topic-name which is prepended to the usual topics
}
...
}
```

## REST API on MQTT: Mapping of the HTTP Interface to MQTT

We support the same REST API also via MQTT.
Every REST path is a topic, the message contains the request method and the response is sent on the same topic:
- Engine needs to subscribe to every topic, i.e. _Networking_ path => based on the configuration it is `<mqtt-server>/<base-topic>/engine/<engine-id>/api/<Networking-Path>`
- Engine receives in this topic the request data, e.g. `{"type": "request", "id": "<short-id>", "method": "POST", "body": {...}, "query": {<query-object>}, "page": <number>  }`
- Engine sends response to same topic: `{"type": "response", "id": "<short-id>", "statusCode": <number>, "body": {...}, "page": <number>, "pageCount": <number>, "statusCode": <number> }`
- If there is some error the response differs: `{"type": "response", "id": "<short-id>", error: <string>, "statusCode": <number>}`

=> `id` is necessary and makes the request unique, because multiple requests at the same time are possible and without an `id` the response could not be mapped to a request

_Hint: the REST API is only available for MQTT Engine configuration and not for process level configuration._

## Monitoring data: publishing of Runtime Data

The Engine can continuously publish data about the process executions to an MQTT topic for monitoring purposes. There are two options to configure this: at the Engine configuration level (global for all processes) and inside a process definition (only for one process and all its instances).

### Engine Configuration level

If MQTT is configured at Engine level, the monitoring _data_ will be sent for all processes and all instances that are running on the Engine.
For every instance, the data is sent to another topic. The _starting path_ of the topic is `<mqtt-server>/<base-topic>/engine/<engine-id>/...>`

### BPMN Configuration Level

MQTT can be configured inside the meta-data of a BPMN process:

![image](https://github.com/PROCEED-Labs/proceed/assets/70608052/14b3ede4-0bc9-4a40-b0ba-efed828214f9)

In BPMN XML it serializes like this:
![image](https://github.com/PROCEED-Labs/proceed/assets/70608052/5c446fea-0d6b-44b3-bff0-87ccf634c17c)

The monitoring data will be sent for all instances of the BPMN processes.
The _starting path_ of the topic for the data is `<BPMN-MQTT-Server-URL>/<BPMN-configured-Topic>/...`.

### Transmitted Monitoring Data

After configuring MQTT on the Engine or process level, the following data is sent to `<starting path>/<topic...>`:

- _one time at the Engine start - on `/status`:_ Status that the Engine is alive and able to receive/communicate via MQTT 
  - has _Last Will Message_ activated: if Engine goes down, then `running` is set to `false`
  - e.g. on `<mqtt-server>/<base-topic>/engine/<engine-id>/status` (Engine level configuration)
  - e.g. on `<BPMN-MQTT-Server-URL>/<BPMN-configured-Topic>/status` (Process level configuration)

```
{
"running": <Boolean>,
"version": <String> //version number of the package.json file from the compiled Engine
}
```

- _one time at the deployment of a process version - on `/process/<definitions-id>/version/<version-id>` (message is retained for new subscriptions):_ process meta information and a list of included steps
  - e.g. on `<mqtt-server>/<base-topic>/engine/<engine-id>/process/<definitions-id>/version/<version-id>` (Engine level configuration)
  - e.g. on `<BPMN-MQTT-Server-URL>/<BPMN-configured-Topic>/process/<definitions-id>/version/<version-id>` (Process level configuration)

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


- _every time on token change - on `/process/<definitions-id>/instance/<instance-id>`:_ the instance data object (see respective wiki page)
  - e.g. on `<mqtt-server>/<base-topic>/engine/<engine-id>/process/<definitions-id>/instance/<instance-id>` (Engine level configuration)
  - e.g. on `<BPMN-MQTT-Server-URL>/<BPMN-configured-Topic>/process/<definitions-id>/instance/<instance-id>` (Process level configuration)




# WebSockets

> Available on the following Systems: Management System

A WebSocket API is available on the Management System. This is used for editing and changing process diagrams collaboratively. 

For editing a process, the BPMN is loaded normally via the REST interface. Afterwards, every change a sent as event from the client to the server via WebSockets. On the server, the change is distributed to all other clients that has the process loaded, so that every client can built a correct version of the current process diagram.

**_%%TODO: explain WebSocket interface (see source code)_**
