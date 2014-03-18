Janeway communicates with the server by using the Network library, which consists of four key classes and one [addressing system](#HTTP):
  * [Network](#network)
  * [NetworkConfiguration](#config)
  * [Request](#request)
  * [RequestObserver](#observer)

![Class diagram of the Network library](images/Network-Library-Class-Diagram.png)

###<a name='network' /> The Network Class
The Network class is a singleton class designed to allow [[Janeway|Janeway Architecture]] modules to easily create [Requests](#request) using the default `NetworkConfiguration`, as well as access and change the default `NetworkConfiguration`. `Network`'s `makeRequest` method will construct and return a `Request` which uses the default `NetworkConfiguration`. The `getDefaultNetworkConfiguration` method returns the default `NetworkConfiguration`. This allows you to get the configuration information necessary to construct your own `Request`.

###<a name='config' />The NetworkConfiguration Class
The NetworkConfiguration class stores information on how [Requests](#request) should be made. Each instance of NetworkConfiguration stores the URL to the WPISuite API, a set of default request headers, and a set of [RequestObservers](#observer). Request headers in a NetworkConfiguration, such as cookies, will be sent to the server by any Request using that NetworkConfiguration.

###<a name='HTTP' />HTTP Requests and Addressing in WPI Suite
WPI Suite uses HTTP requests and an addressing system to send those HTTP requests to the right places in the Core. The four HTTP requests used are; PUT, GET, DELETE, and POST for putting new Models, getting Models, deleting Models, and updating updating Models respectively. The address of each Entity Manager is a string of the form `module/model`, where _module_ and _model_ correspond to the Model you want and the module it is a part of. Each [Entity Manager](https://github.com/WPI-Suite/wpi-suite/wiki/Architecture-Overview#entity_managers) should only work with one type of Model. These addresses won't work unless you [[register your Entity Manager in the Manager Layer|Adding a Model (Data Entity)]]. 

To differentiate between functions like `getEntity` and `getAll` in the [Entity Manager](https://github.com/WPI-Suite/wpi-suite/wiki/Architecture-Overview#entity_managers), simply append `/id`, where id is the unique identifier of the object you want, to the end of the address. This extra component of the address will cause `getEntity` to be used instead of `getAll` because only one has an argument that needs to be passed in. This [example](#example) shows how to put the address and the HTTP request into a Request. The table below shows the mapping between addresses, HTTP requests and Entity Manager methods as well as noting whether or not the [Requests](#request) should have a body. 

<table style="width:300px">
<tr>
  <th>HTTP</th>
  <th>Args</th> 
  <th>Request Body</th>
  <th>EntityManager</th>
  <th>Usage</th>
</tr>
<tr>
  <td>PUT</td>
  <td> </td> 
  <td>Model.toJSON() to be saved</td>
  <td>makeEntity(...)</td> 
  <td>New Models</td>
</tr>
<tr>
  <td>GET</td>
  <td> </td> 
  <td> </td>
  <td>getAll(...)</td> 
  <td>Get all Models from database</td>
</tr>
<tr>
  <td>GET</td>
  <td>id </td> 
  <td></td>
  <td>getEntity(id)</td> 
  <td>Get all Models with id</td>
</tr>
<tr>
  <td>POST</td>
  <td> </td> 
  <td>Model.toJSON() to be updated</td>
  <td>update(...)</td> 
  <td>Update/Change existing Model</td>
</tr>
<tr>
  <td>DELETE</td>
  <td> </td> 
  <td> </td>
  <td>deleteAll(...)</td> 
  <td>Delete all Models</td>
</tr>
<tr>
  <td>DELETE</td>
  <td>id</td> 
  <td> </td>
  <td>deleteEntity(id)</td> 
  <td>Deletes first Model with given id</td>
</tr>
</table>


See [[Advanced API]] for instructions on addressing and using the advanced functions in the Entity Managers.

###<a name='request' /> The Request Class
The Request class is used for setting up and initiating a request to the server. By default, all Requests are made asynchronously. This means that Janeway will continue to operate and accept input from the user while the Request is made. A request will be sent to the server after the send method is called.

Say there was a module called PostBoard, and it has a model class called PostBoardMessage. In order to save a PostBoardMessage in the core, a client would send a PUT HTTP request to the URL _postboard/postboardmessage_ with the body of the request containing the message to save in JSON form. To retrieve all of the messages that have been saved, the client would issue a GET request to the url _postboard/postboardmessage_ and they would get back a response whose body contains an array of PostBoardMessage in JSON form. To retrieve a specific message, a GET request can be made to _postboard/postboardmessage/id_ where id is an identifier of the particular message to retrieve.

The Janeway Network library makes it easy to send GET and PUT requests (along with most other types of HTTP request). To save a PostBoardMessage in the core you can use the Network library like this:
<a name='example' /> 
```java
PostBoardMessage message; // the message to send

Request request = Network.getInstance().makeRequest("postboard/postboardmessage", HttpMethod.PUT);
request.setBody(message.toJSON());
request.addObserver(new AddMessageRequestObserver());
request.send();
```

The above snippet starts with a PostBoardMessage that should be sent. It then uses the Network library to generate a new request to the given URL using the given HTTP method. It then puts the message into the body of the request. Next, it adds an observer and sends the request. That's it! The request will automatically be sent using a different thread and your code beneath the `send()` call will continue to execute immediately.

###<a name='observer' /> The RequestObserver Class
The RequestObserver class is used for taking action when a Request completes or fails. They can be added to a Request via the `Request#addObserver(RequestObserver)` method. Observers are of type RequestObserver and they contain a method called `responseSuccess()` that is called automatically when a successful response is received from the core. There are also `responseError()` and `fail()` methods that are called when the server returns an error, and when some other network error occurrs, respecively. Finally, if the Request is unable to be sent to the server due to a timeout or some other error, the fail method of the requestObservers attached to the Request will be called. If you do not need to react to the response to a request (which is unlikely) you do not need to add an observer to the request. 