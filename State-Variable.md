The **GCM state variable** indicates the current state of the GCM state machine.  The GCM defines a set of state variables and associates each of them with each key element within the component in such a way that a complete set of these state variables represents the *instantaneous status* ("snapshot") of the entire system.  Considering a component framework-based architecture that has been widely adopted in the robotics community, those key elements are:

 - GCM structural elements (i.e., operational status of provided interfaces and required interfaces)
 - *Application*-specific algorithms or logic (e.g., sensor status, control logic status)
 - *Framework*-specific services provided by component frameworks (e.g., thread overrun status, status of message queue; for data exchange)

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/state-vars.png' alt='State Variables of the Generic Component Model (Component i, Required interface j, and Provided interface k)' style='text-align:center;' width=450>

For the `j`-th provided interface and the `k`-th required interface of the `i`-th component, a set of state variables are defined as follows (a parameter `t` that represents a time is omitted for simplicity):

 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/svar_framework.png' height=17> : Framework state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/svar_app.png' height=17> : Application state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/svar_prv.png' height=18> : Provided interface state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/svar_req.png' height=16> : Required interface state

## State Product Operator

The GCM defines the state product operator, ⊗, that, given two states, chooses the one that is more “severe” (the severity increases in the order of Normal, Warning, and Error). This operator is used to “summarize” multiple states into one state at any level in the system (e.g., system-, component-, and interface-level), and plays a key role in error propagation from one component to another (refer to [Error Propagation](error-propagation)).

## Derived State Variables

The GCM also defines another type of state variable, the **derived state variable**, that is not associated with an actual instance of the GCM state machine, but is derived from other state variables.  Using the state product operator, the derived state variables *collectively* represent the overall status of multiple GCM state machines with a single state.  This type of variables is indicated by the hat symbol notation without a subscript.

There are two derived state variables (the `j`-th provided interface of the `i`-th component) :

 - **Extended component state**, <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/svar_extended.png' height=15> : Overall status of a component considering the entire set of states of the component
 - **Service state**, <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/svar_service.png' height=16> : Overall status of a provided interface indicating whether or not a provided interface can provide its services considering its service dependencies

The definitions of these derived state variables are as follows:

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/svar_ext_comp_state.png' width=500px alt='Framework Independence'>

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm/svar_service_state.png' width=290px alt='Service state'>

where the terms between [ and ] indicate *optional*.