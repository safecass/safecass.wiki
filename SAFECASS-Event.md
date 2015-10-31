In SAFECASS, [GCM events](Event) are defined in the [JSON](http://www.json.org) format.  This page describes how each attribute of the GCM event can be specified using JSON.

## Name

The name of a GCM event defines a unique ID of the event.  Although any arbitrary string can be used as a name, the recommended convention is to use ``[prefix][component_name][description]`` where

 * ``[prefix]]``: ``EVT_`` for onset events and ``/EVT_`` for completion events.  Optionally, ``EVT(B)_`` and ``/EVT(B)_`` can be used to represent events that should be broadcasted (e.g., emergency power shutdown).
 * ``[component_name]``: Name of an *object* (in a generic context, rather than as in object-oriented programming) that a GCM event is associated with.  In component-based software systems, a GCM event is typically defined within a component and thus a component name is used.
 * ``[description]``: Brief description of a GCM event (user-defined).

## Severity

The severity is the degree of criticality used for determining the relative priority of events.  It is a numeric integer value ranging from 1 (least severe; lowest priority) to 255 (most severe; highest priority).  Considering the design of the [GCM state variables](State Variable), three classes of severity is defined:

 * 1 - 200 for application-specific events
 * 201 - 250 for framework-specific events
 * 251 - 255 for broadcasting events

## Transitions

The transition defines a set of possible state transitions that may occur due to an event, and each transition is represented as a pair of the current state and the next state. The [GCM state machine](State Machine) defines six possible transitions, which are represented as

 * ``"N2W"``, ``"N2E"``, ``"W2E"`` for [onset events](Event#onset-and-completion-events)
 * ``"E2N"``, ``"E2W"``, ``"W2N"`` for [completion events](Event#onset-and-completion-events)

Transitions to the same state, i.e., ``"N2N"``, ``"W2W"``, ``"E2E"``, are internally defined by SAFECASS when an event is registered.  SAFECASS uses these implicit transitions to handle the [outstanding event](Event#outstanding-event).

## Timestamp

The timestamp is the time when an event is generated.  Currently, time resolution up to millisecond is supported.

NOTE: There is a plan to improve time-related facility by importing external libraries (e.g., ``boost::chrono``).  See [#1](/safecass/safecass/issues/1)

## Description

The description can include additional information about an event (e.g., error description in human readable form).

# JSON Specification

One GCM event is defined as a JSON object and a set of GCM events are defined as a JSON array under the key name ``event``.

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