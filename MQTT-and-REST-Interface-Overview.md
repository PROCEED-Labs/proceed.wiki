The Management System and the Engine have an interface to access and modify the data on the respective system. Our goal is to provide the same interfaces for both systems where the same data is handled (e.g. both systems store the processes definitions, so the API path and usage is the same). For the specific endpoints, please have a look onto the main wiki page.

Currently, we provide the interfaces with two technologies: HTTP(S) (REST) and MQTT. The interfaces are mapped in a consistent way between all technologies, i.e. there is a concept between mapping the HTTP verbs (GET, POST, PUT, Delete) to MQTT.

# REST API

- is provided on the Engine and MS
- MS uses it mainly for the Frontend to receive the data

## Authentification

- Currently, only the Management System requires in the production version a (user) authentification

# MQTT

- Currently, only provides on the Engine

## Enabling the MQTT Interface in the Engine

**TODO**: pic of config file

## Mapping of the REST Interface to MQTT

**TODO**

## Publish of Runtime/Instance Data on the Engine (and Subscription)

The Engine can continuously publish data about the process executions to an MQTT topic for monitoring purposes. There are two options to configure this: at the Engine configuration level and inside one process definition.

**TODO**: show pic of config file

**TODO**: show pic of BPMN configuration and XML serialization.

After defining the receiving topic, the following data is sent to it:
- _one time at the process start - on `<base_topic_path>`:_ process meta information and a list of included steps

```
{
processId: <String>, (aus BPMN)
processVersion: <number>, (aus BPMN)
processName: <String>, (aus BPMN)
processInstanceId: <String>,
globalStartTime: <number>,


timePlannedOccurrence: <String>, (Bsp: 2023-05-23T00:00:00+02:00, aus BPMN)
timePlannedDuration: <String>, (Bsp: P1M1DT2H2M, aus BPMN)
timePlannedEnd: <String>, (Bsp: 2023-05-25T00:00:00+02:00, aus BPMN)
costsPlanned: <String>, (aus BPMN)
orderNumber: <String>, (aus BPMN)
orderCode: <String>, (aus BPMN)
customerId: <String>, (aus BPMN)
customerName: <String>, (aus BPMN)

processSteps: [  (aus BPMN)
	{   stepId: <String>, 
		name: <String>, 
		taskType,  
		description, 
		milestones,  
		timePlannedOccurrence: <String>, (Bsp: 2023-05-23T00:00:00+02:00)
		timePlannedDuration: <String>, (Bsp: P1M1DT2H2M)
		timePlannedEnd: <String>, (Bsp: 2023-05-25T00:00:00+02:00)
		costsPlanned: <String>, 
		property1 .. propertyX },
	{},
],

bpmnString: <String>
}
```

- _every time on token change - on `<base_topic_path>/instance`:_ the instance data object (see respective wiki page)

