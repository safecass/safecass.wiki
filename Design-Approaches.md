SAFECASS aims to be a *safety-oriented software architecture* that can effectively address practical challenges with developing large and complex safety-critical robot systems.  The fundamental design prin- ciple that governs the overall design of the architecture is **reusability**. This is primarily due to (1) a proliferation of component models in robotics, i.e., numerous robot software frameworks, and (2) an inability to reuse experience and knowledge with safety design in a systematic and structured manner.  Thus, the goal is to (1) be applicable to various component-based frameworks in the same manner, and (2) allow the system designers to capture, represent, and reuse the design of safety features across different applications, systems, and component-based frameworks.  These considerations lead to the two design approaches: **framework independence** and **safety design decomposition**.

## 1. Framework Independence

SAFECASS is a *stand-alone* software framework that is not dependent on any particular component-based framework, and thus can be reused by various component frameworks in the same manner. This is achieved by separating the *framework-specific* parts from the *framework-independent* parts that maintain the key information about all the components in the system.  This separation necessitates (1) a **framework extension** within the framework that provides framework-specific functionalities for the framework-independent part, and (2) **generic APIs** through which component frameworks can access the key information maintained by the framework-independent part.

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/safecass/approach-independence.png' width=500px alt='Framework Independence' align='middle'>

The key element of this design is the framework-independent part that enables us to represent the structure and operational status of component-based systems in a systematic and component model-independent manner.  Specifically, this framework-independent part refers to the [Generic Component Model (GCM)](Generic-Component-Model).

## 2. Safety Design Decomposition

### Reusable Mechanism and Configurable Specification

SAFECASS decomposes a safety feature into a **reusable mechanism** and a **configurable specification**, and handles each part separately.  This approach, called the *safety design decomposition*, has two goals:

 1. To make the mechanisms generic, configurable, and adaptable, thereby reusable.
 2. To make the specifications expressive and comprehensive such that various application-specific safety requirements can be captured.

This separation facilitates reuse of safety mechanisms across different applications and different systems.  The following figure depicts this concept:

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/safecass/approach-decomp1.png' width=450px alt='Safety Desgin Decomposition' align='middle'>

### Improving Testability

Another benefit of this design is that it is possible to test safety features in terms of mechanisms and specifications, both *together* and *individually*. Typically, safety features are tested *as a whole* at the *system level* when the system is *online*. Given test inputs, the system is checked if the system behavior is correct in terms of outputs. In the following figure, this is represented as the *safety feature testing*.

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/safecass/approach-decomp2.png' width=450px alt='Safety Desgin Decomposition' align='center'>

Once safety features are decomposed into mechanisms and specifications, we can test each part individually (e.g., unit tests on the mechanism to verify the correctness, validation of consistency of the specification). These concepts are illustrated as the *mechanism testing* and the *specification validation*.  It should be noted that (1) these decomposition-based tests can be performed *individually* at the *subsystem or module level*, even when the parts of the system that are irrelevant to the tests are *offine*, and (2) the conventional tests are still available as before (as represented by the *safety feature testing*).