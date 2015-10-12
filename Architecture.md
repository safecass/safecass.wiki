With the [two design approaches](Design-Approaches), we built a software framework called **Safety Architecture for Engineering Computer-Assisted Surgical Systems (SAFECASS)**.  This framework provides a run-time software environment based on the [Generic Component Model (GCM)](Generic-Component-Model), and allows us to dynamically verify the design of the GCM and evaluate its effectiveness.

## SAFECASS-based Architecture

The following fiture shows different architectural styles with which safety features can be implemented:
 
![Evolution of Robot System Architectures](images/safecass/arch-concept.png)

 - *Monolithic architecture*: Safety features are “embedded” in the system along with other functional elements of the system, thereby achieving highly application-specific safety features. At the same time, however, it is hard to reuse those safety features for other systems or applications due to the same reason.
 - *Framework-based architecture*: This style represents typical component-based systems. A system with this architecture consists of two layers: the *framework layer* and the *application layer*. Although each layer maintains its own safety features, this structure is similar to the monolithic architecture from the safety perspective, in that safety features are still embedded in the system.

The **SAFECASS-based architecture** extends the framework-based architecture by (1) applying the concept of *[safety design decomposition](Design-Approaches#2.-Safety-Design-Decomposition)* to each layer, and (2) introducing a new layer called the *SAFECASS* layer. In this architecture, safety features of each layer are decomposed into mechanisms and specifications. The mechanisms are moved to the SAFECASS layer, whereas the specifications remain at each layer as before. In this way, this architecture realizes separation between mechanisms and specifications.

## Architecture

The following figure illustrates a more detailed view of the architecture of SAFECASS:

![Safety Architecture for Engineering Computer- Assisted Surgical Systems (SAFECASS)](images/safecass/arch-full.png)

### SAFECASS Layer

The SAFECASS layer at the bottom is mainly comprised of three parts: the core library, the middleware, and the back-end tools.

 - *Core Library*: Provides a code-level (C++) implementation of the [internal processing pipeline of the GCM](Generic-Component-Model) and its elements in a form of the base mechanisms (i.e., base state machine, base event, base filter, base coordinator).
 - *Middleware*: Enables inter-process communication within SAFECASS.
 - *Back-end Tools*: Enable access (read/write) to the internal processing pipeline of the GCM, thereby allowing the system designers to easily inject faults into the system, manually generate events, and introspect the system status in terms of the GCM elements.

Currently, SAFECASS relies on IceStorm [1], a publish-subscribe event distribution service from [ZeroC](http://zeroc.com), as its middleware.

### Framework Layer

The framework layer enables a component-based environment for the system, which is typically provided by an existing component-based framework (e.g., cisst [2], ROS [3], Orocos [4]).  This layer is augmented by the *extension for SAFECASS* that provides (1) a set of *framework-specific mechanisms* derived from the core library of the SAFECASS layer (i.e., state machine, event, filter, coordinator), and (2) the *framework-specific features* required by SAFECASS. Depending on a framework, the base mechanisms can be directly used without specialization. The framework-specific features represent a set of “glue” code that provides framework-specific services required by SAFECASS, such as SAFECASS bootstrapping code and access to internal data structures of the framework.

Currently, SAFECASS uses the [cisst package](https://github.com/jhu-cisst/cisst) [1] as a component-based framework, and provides the cisst extension for SAFECASS.

### Application Layer

The application layer is a thin and lightweight layer in terms of the safety-related mechanism. This is a result of the SAFECASS-based architecture where the two underlying layers – the framework and the SAFECASS layers – provide most of the necessary mechanisms. Typically, this layer contains components that implement application-specific logic and the functional behavior of the system.

## References

[1] M. Henning, "A new approach to object-oriented middleware," *IEEE Internet Computing*, 8(1):66–75, Jan-Feb 2004. | [Publisher](http://dx.doi.org/10.1109/MIC.2004.1260706)

[2] M. Y. Jung, M. Balicki, A. Deguet, R. H. Taylor, and P. Kazanzides, "Lessons learned from the development of component-based medical robot systems," *Journal of Software Engineering for Robotics (JOSER)*, 5(2):25–41, Sep. 2014. | [Publisher](http://joser.unibg.it/index.php?journal=joser&page=article&op=view&path%5B%5D=75)

[3] M. Quigley, K. Conley, B. Gerkey, J. Faust, T. B. Foote, J. Leibs, R. Wheeler, and A. Y. Ng, "ROS: an open-source robot operating system," *IEEE Intl. Conf. on Robotics and Automation (ICRA), Workshop on Open Source Software,* 2009.

[4] H. Bruyninckx, P. Soetens, and B. Koninckx, "The real-time motion control core of the Orocos project," *IEEE Intl. Conf. on Robotics and Automation (ICRA)*, volume 2, pages 2766–2771, Sep. 2003.