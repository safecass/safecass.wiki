The **GCM state machine** is an event-driven finite-state machine with the three states – *Normal*, *Warning*, and *Error* – and six state transitions among the states, as in the following figure:

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/statemachine.png' alt='State Machine of the Generic Component Model' style='text-align:center;' width=450>

Transitions are defined between two different states; given a state, any state except the same state can be the next state. The GCM state machine does not explicitly define transitions to the same state, although the GCM handles such transitions by updating information about the event that initiated the last state transition.