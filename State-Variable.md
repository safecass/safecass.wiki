The **GCM state variable** indicates the current state of the GCM state machine.  The GCM defines a set of state variables and associates each of them with each key element within the component in such a way that a complete set of these state variables represents the *instantaneous status* ("snapshot") of the entire system.  Considering a component framework-based architecture that has been widely adopted in the robotics community, those key elements are:

 - GCM structural elements (i.e., operational status of provided interfaces and required interfaces)
 - *Application*-specific algorithms or logic (e.g., sensor status, control logic status)
 - *Framework*-specific services provided by component frameworks (e.g., thread overrun status, status of message queue; for data exchange)

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/state-vars.png' alt='State Variables of the Generic Component Model (Component i, Required interface j, and Provided interface k)' style='text-align:center;' width=450>

For the `j`-th provided interface and the `k`-th required interface of the `i`-th component, a set of state variables are defined as follows:

 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_framework.png' height=17> : Framework state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_app.png' height=17> : Application state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_prv.png' height=18> : Provided interface state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_req.png' height=16> : Required interface state

In addition, GCM defines the *derived* state variable that is not associated with an actual instance of the GCM state machine, but is derived from other state variables in order to *collectively* represent the overall status of multiple GCM state machines.  This type of variables is indicated by the hat symbol notation without a subscript.

There are two derived state variables:

 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_extended.png' height=15> : Extended state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_service.png' height=16> : Service state

The extended state represents the overall status of a component considering all the states of the entire set of state machines within a component.  The service state indicates whether or not a provided interface can provide its services considering its service dependencies.