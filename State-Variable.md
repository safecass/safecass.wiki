The **GCM state variable** indicates the current state of the GCM state machine.  The GCM defines a set of state variables and associates each of them with each key element within the component in such a way that a complete set of these state variables represents the *instantaneous status* ("snapshot") of the entire system.  These key elements include the followings:

 - GCM structural elements (i.e., provided interfaces and required interfaces)
 - *Application*-specific algorithms or logic
 - *Framework*-specific services provided by component frameworks

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/state-vars.png' alt='State Variables of the Generic Component Model (Component i, Required interface j, and Provided interface k)' style='text-align:center;' width=450>

For `i`-th component, `j`-th provided interface and `k`-th required interface of `i`-th component, a set of state variables are defined as follows:

 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_framework.png' height=17> : Framework state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_app.png' height=17> : Application state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_prv.png' height=18> : Provided interface state
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_req.png' height=16> : Required interface state

In addition, two *derived* state variables are defined: the *extended* state variable and the *service* state variable.  These derived state variables *collectively* represent the overall status of a component and a set of provided interfaces, respectively.

 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_extended.png' height=15> : Extended state => Need to mention flexibility of definition
 - <img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/svar_service.png' height=16> : Service state => Need to mention service state dependencies

TODO:

 - derived states vs. original states
 - two layers
 - state product operator
 - extended component state 