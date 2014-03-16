The WPI Suite system follows the basic client-server architecture:
  * Client
    * used to access projects
    * display module GUIs
  * Server (Core)
    * provides user and project management functionality
    * coordinates storage and retrieval of project and module data
    * implements the public REST API

# Architecture Diagram
![Architecture diagram for the WPI Suite system](images/Architecture-Overview.png)

The diagram above shows the main components of the WPI Suite system. These components consist of the following:

* [Desktop Swing Client](#desktop_client)
  * [Janeway](#janeway)
  * [Network Library](#network_library)
* [Core](#core)
  * [Public REST API](#rest_api)
  * [Core Servlet](#core_servlet)
  * [Manager Layer](#manager_layer)
  * [Session Manager](#session_manager)
  * [Entity Managers](#entity_managers)
  * [Database (currently db4o)](#database)

## <a id='desktop_client' />Desktop Swing Client
The desktop client is implemented in Java. It consists of a library that is used to generate, send, and manage HTTP requests/responses and sessions as well as a Swing-based application that dynamically loads and displays the client-side GUIs for each WPI Suite module.

### <a id='janeway' />Janeway
The swing application that displays module GUIs is known as [Janeway](http://en.wikipedia.org/wiki/Kathryn_Janeway). Each WPI Suite module provides a .jar file containing a class that implements the IJanewayModule interface. The Janeway client loads all necessary modules from their .jar files dynamically when the client is run. Each module can make use of the network library to make requests to the server.

### <a id='network_library' />Network Library
The network library simplifies the process of creating HTTP requests to send and receive model entities from the core. The library provides a Network factory that can be used to easily create requests. Clients using the library can simply create a request, add an observer to be notified when the response is received, and then send the request. The network library takes care of spawning a new thread to send the request, allowing all HTTP requests to be asynchronous without clients needing to manage threads. More detailed information on the network library can be found on the [[Networking with janeway]] page.

## <a id='core' />Core
The core consists of all the components that manage users and projects, implement the public REST API, handle retrieving and storing models, and persist model data.

### <a id='rest_api' />Public REST API
The public REST API is used by client applications to communicate with the core. It is accessed using HTTP, so it is accessible by almost any type of client implementation. The primary functions of the API are storing and retrieving models. It also manages login and authentication and project selection. Data is passed back and forth by the API using JSON. This necessitates that models be serialized into JSON before being transferred, and then be deserialized upon being received. [This article](http://www.restapitutorial.com) explains the concept of a REST API very well. For more specific details on the functionality of the WPI Suite API, visit the [[REST API]] page.

### <a id='core_servlet' />Core Servlet
put content here

### <a id='manager_layer' />Manager Layer
put content here

### <a id='session_manager' />Session
A [Session](https://github.com/WPI-Suite/wpi-suite/blob/dev/Core/WPISuite-Interfaces/src/edu/wpi/cs/wpisuitetng/Session.java) object contains important information about a particular query. The most useful things are references to the User whose Session it is and what Project is being worked on. This information is maintained by the WPI Suite Core and made available only to the EntityManager every time it has to handle a request. 

### <a id='entity_managers' />Entity Managers
Entity Managers are located on the server side of WPI Suite and handle interactions with the database. The Core automatically routes network requests to the appropriate methods in the Entity Manager and sends the values returned back to the client. See [[Networking with janeway]] for a mapping of network requests to Entity Manager methods.

The method headers are located in the [EntityManager interface](https://github.com/WPI-Suite/wpi-suite/blob/dev/Core/WPISuite-Interfaces/src/edu/wpi/cs/wpisuitetng/modules/EntityManager.java), most of which must be implemented by all Entity Managers. Basic examples of Entity Managers include: [Defect Manager] (https://github.com/WPI-Suite/wpi-suite/blob/dev/DefectTracker/src/edu/wpi/cs/wpisuitetng/modules/defecttracker/entitymanagers/DefectManager.java) and [PostBoardEntityManager](https://github.com/WPI-Suite/wpi-suite/blob/dev/PostBoard/src/edu/wpi/cs/wpisuitetng/modules/postboard/model/PostBoardEntityManager.java)


### <a id='database' />Database
There is a database framework designed specifically for WPI Suite. The interface that outlines the methods for expected use of the database can be seen [here](https://github.com/WPI-Suite/wpi-suite/blob/dev/Core/WPISuite-Interfaces/src/edu/wpi/cs/wpisuitetng/database/Data.java). [DataStore](https://github.com/WPI-Suite/wpi-suite/blob/dev/Core/WPISuite/src/edu/wpi/cs/wpisuitetng/database/DataStore.java) is a fully implemented database using db4o and will be passed into Entity Managers upon initialization of the Core.

**Known Issues:**
* The database is not configured to work with large objects like image files. 
* The database must be configured to work with certain Java objects, like Calendar or GregorianCalendar, that don't get serialized properly. The following line must be added to the database constructor. For [DataStore](https://github.com/WPI-Suite/wpi-suite/blob/dev/Core/WPISuite/src/edu/wpi/cs/wpisuitetng/database/DataStore.java), it is the getDataStore() function that must be modified. 
`			config.common().objectClass(YOUR_CLASS_HERE.class).callConstructor(true);
`
