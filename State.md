To represent the operational status in a generic and abstract manner, SAFECASS uses states as a means of abstraction.  States enable generic and expressive abstraction of the run-time information of the system, thereby allowing us to capture and describe various properties of the system in a comprehensive and consistent manner.

The GCM defines three states that are adapted from the *dependability formalism* [1,2] of the dependable computing domain: *Normal*, *Warning*, and *Error*.

## State Definition

 * **Normal**: A state where no threat is present and the system is working properly as specified.
 * **Warning**: A state where an error has not yet occurred but may possibly happen.
 * **Error**: A state where the delivered service deviates from the correct service.

**Normal** is an initial state where no threat is present and the system is working properly and correctly as specified. **Warning** is an informative state where an error has not yet occurred but may possibly happen, and the system is still working properly up to some extent (e.g., degraded mode or performance). With this state, the system can have a chance to prevent errors in advance by reacting to events accordingly (e.g., fault prevention using prognostic information). **Error** is a state where the delivered service deviates from the correct service. 

With these three states and transitions between two different states, the GCM defines its [state machine](State Machine), which is an event-driven finite-state machine.  An instance of the GCM state machine is associated with each key element of the system and is defined as a [state variable](State Variable).   A set of state variables collectively captures and represents the run-time status of the system.

## References

[1] A. Avizienis, J.-C. Laprie, B. Randell, and C. Landwehr, “Basic concepts and taxonomy of dependable and secure computing”, *IEEE Trans. on Dependable and Secure Computing*, 1:11–33, Jan. 2004 | [Publisher](http://dx.doi.org/10.1109/TDSC.2004.2)

[2] F. Salfner, M. Lenk, and M. Malek, “A survey of online failure prediction methods,” ACM Comput. Surv., vol. 42, no. 3, pp. 10:1–10:42, Mar. 2010 | [Publisher](http://dx.doi.org/10.1145/1670679.1670680)