The **GCM state machine** is an event-driven finite-state machine with the three states – *Normal*, *Warning*, and *Error* – and six state transitions among the states, as depicted in the following figure:

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/statemachine.png' alt='State Machine of the Generic Component Model' style='text-align:center;' width=450>

Transitions are defined between two different states; given a state, any state except the same state can be the next state.

The GCM state machine does not explicitly define transitions to the same state, although the GCM handles such transitions by updating information about the event that initiated the last state transition.
A transition may or may not occur when an event is generated, and the state machine maintains information about the event that caused the last state transition.  Please refer to [event](Event) for more details about this event maintenance mechanism.

## Transition Types

The GCM state machine defines two types of state transitions:

 * **Error detection**: Normal → { Warning | Error }, Warning → Error
 * **Error recovery**: Error → { Warning | Normal }, Warning → Normal

