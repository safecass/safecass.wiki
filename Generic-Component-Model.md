The **Generic Component Model (GCM)** is a generic, abstract component model that enables representation of any component-based system without delving into the details of a particular component model or implementation.

The GCM is comprised of the following two elements:

 - **Structural elements**
 - **Semantics** 

These two elements represent the *operational status* of component-based robot systems in an explicit, structured, and component model-independent manner.

## Structural Elements

The *structural elements* of the GCM is an abstraction of various component models and thus have a minimal set of elements.  They include:

 - *Component*
 - *Provided interface*
 - *Required interface*

A *connection* between a provided interface of one component and a required interface of another component defines service dependency between the two components.

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/gcm.png' width=170px alt='Structural elements of the Generic Component Model' align='middle'>

## Semantics

The GCM adopts *states* as a means to generically represent the current status of component-based systems.  Specifically, the *state-based semantics* of the GCM systematically captures and represents the *operational status* of components with support for *error propagation* using its structural elements.

The semantics is essentially represented by the **internal processing pipeline** where *inputs* from other components or from the environment are processed by *[filters](../Filter)*, which generate *[events](../Event)* that may possibly initiate *[state](../State)* changes.  The following figure illustrates this concept:

<img src='https://raw.githubusercontent.com/wiki/safecass/safecass/images/pipeline.png' width=500 alt='Internal processing pipeline of the Generic Component Model' align='middle'>