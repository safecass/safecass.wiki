The **GCM event** initiates state changes. System designers define GCM events after performing a safety analysis that identifies potential hazards of the system.

## Event Attributes

The GCM event has five attributes:

| Attribute | Definition | Determined at |
|---- |---- |---- |
| [Name](Event#name) | Unique identifier | Design-time |
| [Severity](Event#severity) | Relative degree of criticality | Design-time |
| [Transitions](Event#transitions) | State transitions that may occur due to this event | Design-time |
| [Timestamp](Event#timestamp) | Time when an event was detected or generated | Run-time |
| [Description](Event#description) | Extra information | Run-time |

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

Each attribute of the event is defined as follows.

### Name

The name of a GCM event defines a unique ID of the event.  Although any arbitrary string can be used as a name, the recommended convention is to use ``[prefix][component_name][description]`` where

 * ``[prefix]]``: ``EVT_`` for onset events and ``/EVT_`` for completion events.  Optionally, ``EVT(B)_`` and ``/EVT(B)_`` can be used to represent events that should be broadcasted (e.g., emergency power shutdown).
 * ``[component_name]``: Name of an *object* (in a generic context, rather than as in object-oriented programming) that a GCM event is associated with.  In component-based software systems, a GCM event is typically defined within a component and thus a component name is used.
 * ``[description]``: Brief description of a GCM event (user-defined).

### Severity

The severity is the degree of criticality used for determining the relative priority of events.  It is a numeric integer value ranging from 1 (least severe; lowest priority) to 255 (most severe; highest priority).  Considering the design of the [GCM state variables](State Variable), three classes of severity is defined:

 * 1 - 200 for application-specific events
 * 201 - 250 for framework-specific events
 * 251 - 255 for broadcasting events

### Transitions

The transition defines a set of possible state transitions that may occur due to an event, and each transition is represented as a pair of the current state and the next state. The [GCM state machine](State Machine) defines six possible transitions, which are represented as

 * ``"N2W"``, ``"N2E"``, ``"W2E"`` for [onset events](#onset-and-completion-events)
 * ``"E2N"``, ``"E2W"``, ``"W2N"`` for [completion events](#onset-and-completion-events)

Transitions to the same state, i.e., ``"N2N"``, ``"W2W"``, ``"E2E"``, are internally defined by SAFECASS when an event is registered.  SAFECASS uses these implicit transitions to handle the outstanding event.

### Timestamp

The timestamp is the time when an event is generated.  Currently, time resolution up to millisecond is supported.

NOTE: There is a plan to improve time-related facility by importing external libraries (e.g., ``boost::chrono``).  See [#1](/safecass/safecass/issues/1)

### Description

The description can include additional information about an event (e.g., error description in human readable form).

### JSON Specification

In SAFECASS, GCM events are defined in the [JSON](http://www.json.org) format.  One GCM event is defined as a JSON object and a set of GCM events are defined as a JSON array under the key name ``event``.

The following shows an example of a JSON specification that defines a pair of warning events ``(/)EVT_Component1_WARNING`` and another pair of error events ``(/)EVT_Component1_ERROR``:

```javascript
{
  "event": [
    // Warning event
    {
       // Name of events
       "name"            : "EVT_Component1_WARNING",
       // Severity (1-255)
       // 1: lowest priority, ..., 255: highest priority
       // 1-200: For application events
       // 201-250: Reserved for framework events
       // 251-255: For event broadcast
       "severity"        : 10,
       // Possible transitions:
       // { "N2W" | "N2E" | "W2E" } for onset event
       // { "E2N" | "E2W" | "W2N" } for completion event
       "state_transition": [ "N2W" ]
    },
    {
       "name"            : "/EVT_Component1_WARNING",
       // severity of completion event should be the same as that of
       // associated onset event
       "severity"        : 10,
       "state_transition": [ "W2N" ]
    },
    // Error event
    {
       "name"            : "EVT_Component1_ERROR",
       "severity"        : 15,
       "state_transition": [ "N2E", "W2E" ]
    },
    {
       "name"            : "/EVT_Component1_ERROR",
       "severity"        : 15,
       "state_transition": [ "E2N", "W2N" ]
    }
  ]
}
```