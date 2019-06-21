# DUF
## DevOps Utilities Framework

This document describes a high level architecture for an application framework to support DevOps utilities. It is intended as a starting point for DevOps development teams to begin discussions around what types of structures will be most appropriate for particular use cases.

### Discussion
In a DevOps environment there is a need to be able to build and deploy numerous small utility applications. These utilities are built by various people over time and need to respond quickly to network or data center environmental changes. As such, maintainability and quick deployment are key characteristics. It is also the case that many utilities will have a common set of requirements, such as database access, authentication, and a web user interface. If these common resources can be included in a framework then they do not need to be reconstructed for each utility, speeding development and deployment.

### Common Resources
An ideal DevOps framework would provide the following resources so that the application developer would not have to create them for each utility. These elements collectively comprise the DevOps Utility Framework, or DUF.
* **Host**. A server to host the application.
* **Web Server**. A web server to respond to user requests.
* **Database**. A single database to host application and system data.
* **Authentication**. Integration with enterprise SSO.
* **Authorization**. The ability to add and remove users and set their authorization levels.
* **Maintenance Modes**. The ability to place individual utilities or the overall system into a maintenance mode.
* **User Interface**. An overall user interface into which utility elements can be easily placed.

### Registration
In order for utilities to take advantage of the shared resources they will need to be registered with the DUF. An important design decision is this registration process. Will registration be a manual process or automated? Will utilities be able to be enabled and disabled centrally from an administrative interface?

