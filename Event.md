The **GCM event** initiates state changes. System designers define GCM events after performing a safety analysis that identifies potential hazards of the system.

## Event Attributes

The GCM event has five attributes:

| Attribute   	| Definition                                         	| Determined at 	|
|-------------	|----------------------------------------------------	|---------------	|
| [Name](Event#name)        	| Unique identifier                                  	| Design-time   	|
| [Severity](Event#severity)    	| Relative degree of criticality                     	| Design-time   	|
| [Transitions](Event#transitions) 	| State transitions that may occur due to this event 	| Design-time   	|
| [Timestamp](Event#timestamp)   	| Time when an event was detected or generated       	| Run-time      	|
| [Description](Event#description) 	| Extra information                                  	| Run-time              |

The first three attributes – name, severity, and transitions – are specified by the system designer as part of the system development process, whereas the other two – timestamp and description – are determined at run-time.

## Onset and Completion Events

The GCM event semantics defines two different types of events:

 - **Onset event** indicates the occurrence of an event.
 - **Completion event** represents the resolution or completion of the event handling process for an associated onset event.

The idea is to represents an event and related activities in terms of the two individual GCM events and handle them separately.

By convention, the name of a completion event has a prefix `/`. For example, a sensor error event can be handled as a combination of two separate events: a `sensor_error` event – as the onset event – that is generated if any sensor error is detected, and a `/sensor_error` event – as the completion event – that is generated after the system has recovered from the sensor error.

It is not always possible to handle an event with a combination of an onset and a completion event. Some events do not necessarily cause adverse effects on the system, and thus the completion event is unnecessary or undefined. In such cases, completion events can be undefined because these events do not typically initiate state transitions.

## Outstanding Event

Each instance of the GCM state machine maintains information about an onset event that caused the last state transition, and this event is called the **outstanding event**. The outstanding event is undefined if the current state is Normal; otherwise, it is set as the *latest onset event* that caused a state transition to the current state.

The outstanding event changes if (1) a new GCM event of equal or higher severity occurs, or (2) the current outstanding event is resolved. This implies that newer GCM events of lower severity are not handled until the current outstanding event is resolved. Furthermore, the current outstanding event can change even if it is not resolved yet. The rationale is that handling the root cause of higher-priority events may also resolve the problems causing lower priority events.

## Events in SAFECASS

Within SAFECASS, GCM events are defined by [JSON](http://www.json.org).  Each attribute of the event can be defined as follows.

### Name

The name of a GCM event defines a unique ID of the event.  Although any arbitrary string can be used as a name, the convention is to use ``[prefix][component_name][description]``

### Severity

### Transitions

### Timestamp

### Description