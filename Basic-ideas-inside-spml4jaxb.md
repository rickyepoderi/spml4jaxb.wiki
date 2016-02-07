The spml4jaxb is thought to be easy to use and, for that reason, every request or response has always two different wrappers in the library: 

  * An Accessor which is used to read a received request / response.
  * A Builder which is used to write a new request / response to be sent.

So the basic idea in the library is, depending on the use of the request / response, you better use a builder (if the object is going to be filled or written) or an accessor (if the object is going to be accessed or read). Usually a client builds requests and accesses responses and the server vice-versa, reads requests and writes responses. 

##Builders

The implementation of the builders and the accessors is quite different. The builder is thought to easily assign the variables and always returns the same builder in order to allow concatenation. For example an easy example of an __AddRequest__ building process is the following:

    RequestBuilder.builderForAdd()
                .synchronous()
                .requestId()
                .targetId("ddbb-spml-xsd")
                .xsdObject(user)
                .send(client)

The idea is building a request for the Add operation; then the operation is marked as synchronous (in SPMLv2 most operations usually can be executed synch or asynch if the async capability is supported by the server); a default request ID is assigned (spml4jaxb uses __UUID__ to create a unique ID for operations); then a target ID is associated to the request (which target in the server is used, in this case the XSD profile target of the test project server); finally the user to create is passed (this point requires that the JAXB definition for user class was previously associated to the client); finally the request is sent to the server.

Sometimes the SPMLv2 request or response has very complicated properties to assign (for example a query for the search capability request). In those cases another builder is used for that complicated property. Let's see a search request example:

    RequestBuilder.builderForSearch()
        .synchronous()
        .requestId()
        .query(RequestBuilder.builderForQuery()
            .scopeSubTree()
            .targetId("ddbb-spml-dsml")
            .dsmlAttributes()
            .dsmlFilter(
                FilterBuilder.or(
                    FilterBuilder.and(
                        FilterBuilder.approxMatch("role", "User"),
                        FilterBuilder.greaterOrEqual("description", "description1"),
                        FilterBuilder.lessOrEqual("uid", "ricky1"),
                        FilterBuilder.contains("uid", "ricky"),
                        FilterBuilder.endsWith("uid", "ky1"),
                        FilterBuilder.startsWith("uid", "ricky"),
                        FilterBuilder.present("role")
                    ),
                    FilterBuilder.equals("description", "description1")
                )
            )
        )
        .send(client)

You can see that the __FilterBuilder__ class has special methods to create filters (in the DSML profile - LDAP like profile) which can be recursively joined. The previous builder example, using a LDAP query syntax, creates a filter similar to the following one:

    (|(&(role=User)(description>=description1)(uid<=ricky1)(uid=*ricky*)(uid=*ky1)(uid=ricky*)(role=*))(description=description1) 

##Accessors

The accessors play the opposite function, they return properties or make comparisons to easy access the request or response objects. For that reason they do not return themselves (like builders) but the property we want to check. For example an accessor for the previous __AddRequestType__ has access methods like:

* getTargetId(): returns the String that represents the target ID associated
* getXsdObject(Class<T> clazz): returns the XSD object (JAXB class) that the client sent (again the JAXB class that represents the object should be previously associated to the server and client).
* isSynchronous(): This is a general method (defined in the BaseAccessorResponse) that returns if the request was defined synch or asynch.
* isReturnEverything(): This is also a general method that returns if the operation wants to return all the data associated with the response objects.
* ...

In general the idea is clear, the accessors implements easy access to requests and responses. Besides the base accessor implementation (for requests or responses) has another special set of methods to convert a generic accessor to a specific accessor. Those methods are the asXXX methods. The request builders have two different send methods: __sendGeneric__, which returns the generic accessor, and the __send__ method, which returns the proper accessor and should be overrided by any real accessor. Nevertheless in some occasions you need to manually convert the accessor, for example to retrive the status of an asynch request (status operation):

    // request an add asynch
    AddResponseAccessor ara = RequestBuilder.builderForAdd()
        .requestId()
        .asynchronous()
        .targetId("ddbb-spml-xsd")
        .xsdObject(u)
        .send(client);
    Assert.assertTrue(ara.isPending());
    // retrieve status until not pending
    boolean executed = false;
    StatusResponseAccessor sra = null;
    while (!executed) {
        sra = RequestBuilder.builderForStatus()
            .requestId()
            .asyncRequestId(requestId)
            .returnResults(returnResults)
            .send(client);
        executed = !sra.getNestedResponse().isPending();
    }
    Assert.assertTrue(sra.isSuccess());
    // transform into an add response
    ara = sra.getNestedResponse().asAdd();
    Assert.assertTrue(ara.isSuccess());

As you can see the __getNestedResponse__ can return any response, the __asAdd__ method transform it into a proper __AddResponseAccessor__. There is an __asXXX__ method for any accessor in the standard and a generic __asAccessor__ to convert the accessor to custom extensions of the protocol.

##Builders to accessors and vice-versa

Obviously the builder and the accessor for a specific response or request are related (indeed they are only the two sides of the same coin), and the library gives ways to transform one into the other. Besides SPMLv2 also relates a request with the corresponding response (every request has a corresponding response). So the spml4jaxb library permits the following transformations:

![accessor and builders relationship](https://raw.githubusercontent.com/rickyepoderi/spml4jaxb/master/src/test/resources/accessors-builders.png)

The methods __asAccessor__ and __toBuilder__ let us change the view of the request / response (the same underlying object is presented as a builder to be written or as an accessor to be read). The method __responseBuilder__ from a request accessor gives the specific builder to the response counterpart but empty (it is quite useful having this method for server implementations). 

##JAXB implementation

The name of this library explicits the use of JAXB inside the implementation. All the XSD files that the OASIS group gives for the standard were converted into Java classes using the **xjc** command (all the classes inside __es.rickyepoderi.spml4jaxb.msg__ packages are the results of those conversions). Besides if you are starting a client to be used against to a XSD profile target, the XSD profile should also be integrated into your project in order to send objects to that target.

For example in the test classes a XSD target ("ddbb-spml-xsd") is used that manages users inside a hsqldb database. In order to be able to send a User Java object in a client you have to first create the corresponding JAXB classes and add them to your project (the test package __es.rickyepoderi.spml4jaxb.user__ is exactly that). Finally when you instantiate the client or the server the ObjectFactory just created needs to be passed. For example:

    SpmlRequestor client = new SOAPClient("http://localhost:8000/rpcrouter2", 
            true, es.rickyepoderi.spml4jaxb.user.ObjectFactory.class);

This example creates a __SOAPClient__ adding the JAXB ObjectFactory for the User object to the all factories defined in the SPMLv2. The second argument (true) means that the argument classes should be added to the default ones (if false is set only the factories passed to the constructor are used).

##Clients and Servers

As it is explained in the SPMLv2 introduction, the standard does not cover the channel or protocol for the transmission. For that reason the library cannot define a final client or server implementation. The library gives four interfaces as the first point:

* **SpmlRequestor**: Interface with a **send** method to transmit any request to a server. It is used by the RequestBuilder class to send the constructed request type and receive the corresponding response.
* **SpmlReponder**: Interface with a **write** method used to write a response by a server.
* **SpmlExecutor**: Interface to execute a __RequestAccessor__ and return a __ResponseBuilder__ ready to be written into a responder. A server implementation will give several executors for all the SPML operations it supports.
* **SpmlMapperExecutorFactory**: Interface to create a map of executors, the map is keyed by the request type (the object received as a request accessor) and the value is the executor for that type of requests. This map is used by the server to execute the executor for a specific request received.

In the client part four more classes are commented:

* **SpmlClient**: An abstract class that implements __SpmlRequestor__ and __Closeable__ and knows the default JAXB factories (the factories for classes generated by xjc over OASIS XSD standard files).
* **SOAPClient**: The client is a fully functional SOAP client that extends the previous class. No security is managed.
* **WSSUsernamePasswordClient**: SOAPClient has no wsse extensions to provide login functionality (SPMLv2 recommends WSSE to provide security to SPML). This class extends the previous to give WSSE username and password login using WSSE 1.0 header tokens (plain password). It can be used as example to other type of logins.
* **SIMCLient**: This class is not part of the basic library and it is placed inside the test packages. This client is a perfect example of extending the SOAP client. This client is used to connect to Waveset Identity Manager (old Sun Identity Manager product). This software does not manage wsse and it uses instead a custom login and session attributes (the login is done inside the ListTargets request and after that a session identifier should be interchanged).

In the server part things are a bit different and the library gives two different implementations, a Servlet (JavaEE Servlet implementation) and a Handler (HTTP server implementation in Java 7). This implementations are just two skeletons that need a fully mapper of executors to be developed.

* **HttpServletResponder**: Implementation of the __SpmlResponder__ that writes the response as a SOAP message to a Servlet output stream.
* **HttExchangeResponder**: Implementation of the __SpmlResponder__ that writes the response as a SOAP message but in the HttpExchange of the Java 7 http server implementation.
* **ServletImpl**: The servlet implementation recovers the SOAP message sent by post and uses the mapper to find the corresponding executor for the request received. Executes it and returns the builder returned. 
* **HandlerImpl**: Same idea but with the Java 7 HTTP server instead of JavaEE servlet (this is mainly used for the unit tests).

As it was said before, the Servlet and Handler implementation are nothing. Both need executors for processing the requests the server needs to support. Those executors should be implemented to provide a real server implementation. The library uses a sample server (a simple server that manages users inside a hsqldb) to test the library itself, it can be used as an example to develop your own server implementations.