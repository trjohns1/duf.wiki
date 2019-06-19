# DUF
## DevOps Utilities Framework

This document describes a high level architecture for an application framework to support DevOps utilities. It is intended as a starting point for DevOps development teams to begin discussions around what types of structures will be most appropriate for particular use cases.

### Discussion
In a DevOps environment there is a need to be able to build and deploy numerous small utility applications. These utilities will be built by various people over time often need to respond quickly to network or data center environmental changes. Thus, maintainability is key. It is also the case that many utilities will have a common set of requirements, such as database access, authentication, and a web user interface. If these common services can be included in a framework then they do not need to be reconstructed for each utility, speeding development and deployment.

