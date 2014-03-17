Janeway communicates with the server by using the Network library, which consists of four key classes and one [addressing system](#HTTP):
  * [Network](#network)
  * [NetworkConfiguration](#config)
  * [Request](#request)
  * [RequestObserver](#observer)

![Class diagram of the Network library](images/Network-Library-Class-Diagram.png)

###<a name='network' /> The Network Class
The Network class is a singleton class designed to allow Janeway modules to easily create Requests using the default `NetworkConfiguration`, as well as access and change the default `NetworkConfiguration`. `Network`'s `makeRequest` method will construct and return a `Request` which uses the default `NetworkConfiguration`. The `getDefaultNetworkConfiguration` method returns the default `NetworkConfiguration`. This allows you to get the configuration information necessary to construct your own `Request`.

###<a name='config' />The NetworkConfiguration Class
The NetworkConfiguration class stores information on how Requests should be made. Each instance of NetworkConfiguration stores the URL to the WPISuite API, a set of default request headers, and a set of RequestObservers. Request headers in a NetworkConfiguration, such as cookies, will be sent to the server by any Request using that NetworkConfiguration.

###<a name='HTTP' />HTTP Requests and Addressing in WPI Suite
~~ UNDER CONSTRUCTION ~~

Say there was a module called PostBoard, and it has a model class called PostBoardMessage. In order to save a PostBoardMessage in the core, a client would send a PUT HTTP request to the URL _postboard/postboardmessage_ with the body of the request containing the message to save in JSON form. To retrieve all of the messages that have been saved, the client would issue a GET request to the url _postboard/postboardmessage_ and they would get back a response whose body contains an array of PostBoardMessage in JSON form. To retrieve a specific message, a GET request can be made to _postboard/postboardmessage/id_ where id is an identifier of the particular message to retrieve.


See [[Advanced API]] for instructions on addressing and using the advanced functions in the Entity Managers.

###<a name='request' /> The Request Class
The Request class is used for setting up and initiating a request to the server. By default, all Requests are made asynchronously. This means that Janeway will continue to operate and accept input from the user while the Request is made. A request will be sent to the server after the send method is called.

The Janeway Network library makes it easy to send GET and PUT requests (along with most other types of HTTP request). To save a PostBoardMessage in the core you can use the Network library like this:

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