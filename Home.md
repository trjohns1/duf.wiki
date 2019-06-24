# DUF
## DevOps Utilities Framework

This document describes a high level architecture for an application framework to support DevOps utilities. It is intended as a starting point for DevOps development teams to begin discussions around what types of structures will be most appropriate for particular use cases.

### Discussion
In a DevOps environment there is a need to be able to build and deploy numerous small utility applications. These utilities are built by various people over time and need to respond quickly to network or data center environmental changes. As such, maintainability and quick deployment are key characteristics. It is also the case that many utilities will have a common set of requirements, such as database access, authentication, and a web user interface. If these common resources can be included in a framework then they do not need to be reconstructed for each utility, speeding development and deployment.

This architecture is not intended for standalone applications, where specific and extensive functionality will dictate the architecture.

### Common Resources
An ideal DevOps framework would provide the following resources so that the application developer would not have to create them for each utility. These elements collectively comprise the DevOps Utility Framework, or DUF.
* **Host**. A server to host the application.
* **Web Server**. A web server to respond to user requests.
* **Database**. A single database to host application and system data.
* **Authentication**. Integration with enterprise SSO.
* **Authorization**. The ability to add and remove users and set their authorization levels.
* **Maintenance Modes**. The ability to place individual utilities or the overall system into a maintenance mode.
* **User Interface**. An overall user interface into which utility elements can be easily placed.

![](https://github.com/trjohns1/duf/blob/master/duf.png)

### Registration
In order for utilities to take advantage of the shared resources they will need to be registered with the DUF. An important design decision is this registration process. Will registration be a manual process or automated? Will utilities be able to be enabled and disabled centrally from an administrative interface?
Registration may include the following activities
* Database
  * Obtain a connection to the database
  * Grant privileges
  * Create tables
* Auth
  * Create roles for the application
* General
  * Register application name
  * Register maintenance mode parameters
* Web Service
  * Register web services with routing engine (if applicable)
* User Interface
  * Register HTML pages
  * Register javascript scripts

### API
_Utilities should not generate their own HTML or other user interface elements_ but should instead present REST interfaces through the web server. Utilities should return information to the requestor via a structured data format (e.g JSON). This accomplishes several important things:
* Allows other utilities within the DUF to access services provided by their peer utilities.
* Allows external systems to utilize utility services.
* Separates user interface design into a separate activity potentially executed by UI enthusiasts, leading to a better UX.
This architectural decision likely means that an individual utility should not directly call code in other utilities, but rather rely on the REST interface. Code reuse should happen via the creation of libraries instead.
Another consideration with regard to the web API is whether the framework should include routing logic to direct URLs to the appropriate utility, or whether utilities will publish their own APIs directly. If routing logic is included then there is the possibility that this layer can also provide registration and URL argument validation services.

### Languages
Whether to require all utilities to be written in a common language is key decision. A common language is especially helpful for the application registration process and access to shared resources. Without a common language explicit interfaces will need to be defined for each shared resource. Likely languages and protocols would include:
* User Interface: HTML & Javascript
* Web Service: HTTP returning JSON
* DUF share components: Python
* Utility applications: Python
* Database: mySQL

### File System Conventions
File system conventions should be followed to make the code easier to maintain. These should be developed as part of the DUF as in the example below.

```
duf
    /duf_core        # All of the DUF structure and shared resources
    /utility_1       # All of the files for utility application number 1
        /main        # Main code
        /etc         # Supporting code and scripts
        /config      # Configuration data
        /bin         # Executables
        /lib         # Library components
        /db          # Database access code
        /ui          # Javascript and HTML
    /utility_2
        /main
        /etc
        /config
        /bin
        /lib
        /db
```

### Database Access
Whether to employ a database abstraction layer is an important decision. Many DevOps environments may not require this because they plan to stick with the same database for the life of the system. In this case it may be sufficient to simply require that all code that accesses the database be stored in the utility's /db directory. In the unlikely event that a database system is changed the code that needs refactoring can be quickly identified and tested.

### Getting Started
Once the framework is in place development can begin in an organized fashion as follows:
1. **Document API**. The first step is to write complete documentation for the REST API. Share that documentation with team members and management to get approval to move forward. Argue over architecture and function during the documentation phase and before writing code.
2. **Stub & Unit Test**. Write stub code that makes calls to the API and that responds from the API using canned data. This will allow the user interface and core utility coding efforts to proceed independently and in parallel. This also means the code is ready for regression testing from the beginning.
3. **Build Core Code**. Write the core code to provide the utility or UI functionality as described in the API documentation. Test it against the unit tests.
4. **Cleanup**. Augment documentation and unit tests as necessary to reflect final code disposition.