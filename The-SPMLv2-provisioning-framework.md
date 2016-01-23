The SPMLv2 is a generic XML-based protocol that defines the operations and messages to provision any type of data in a final system. Obviously it is mainly suited to manage users of the system, but it can be also used to provision any other type of data (like groups, containers or any other resource that the application controls). The protocol establishes a client-server communication in which XML requests and responses are interchanged. An operation is a provision procedure which is executed by the server after receiving a request and produces a response. SPMLv2 groups operations in capabilities, any SPMLv2 compatible server should provide all the operations for the core capabilities (basic CRUD -Create, Read, Update, Delete- methods) and can implement any other capability (like suspend, search or password).

For more information about the standard please check OASIS information:
http://docs.oasis-open.org/provision/spml-2.0-cd-01/

##Capabilities and operations

The list of capabilities (and the operations in each capability) are the following:

* **core**:
  listTargets
  add
  lookup
  modify
  delete
* **async**:
  cancel
  status
* **batch**:
  batch
* **bulk**:
  bulkModify
  bulkDelete
* **password**:
  setPassword
  expirePassword
  resetPassword
  validatePassword
* **reference**:
* **search**:
  search
  iterate
  closeIterator
* **suspend**:
  suspend
  resume
  active
* **updates**:
  updates
  iterate
  closeIterator

The SPMLv2 let you to implement custom capabilities just adding the corresponding request / response for each extended operation. You need to define the new request and response messages using XSD and expose the capability in the listTargets operation. All the capabilities and operations defined in the standard comes with the corresponding XSD for each request and response.

##Request / Response inheritance

The SPMLv2 defines all the requests and responses using inheritance. It defines a general Request (with common properties like request id, execution mode and so on) and a general response (properties like status, error messages, request id,...) and all the rest of operations extends from them (sometimes the response is exactly the same than the base one, no more data is needed to be returned).

The list of requests and the attributes managed in each one is represented in the following graphic.

![SPMLv2 requests](https://raw.githubusercontent.com/rickyepoderi/spml4jaxb/master/src/test/resources/spmlv2-requests.png)

The list of responses is the following image (you can see that some responses has no extra information, just the properties given by the base response).

![SPMLv2 requests](https://raw.githubusercontent.com/rickyepoderi/spml4jaxb/master/src/test/resources/spmlv2-responses.png)

##SPMLv2 Profiles

SPML is thought to use different profiles. Each profile is a different way of sending the real data of the provisioned objects. The SPMLv2 specification defines two different profiles that can be used to send the object data or modifications:

* DSML (Directory Services Markup Language). This is another standard from OASIS (https://www.oasis-open.org/standards#dsmlv2) that defines the information managed as the one managed in an LDAP directory. Any object is a bunch of attributes (pairs name/values) than can be added, replaced or removed.

* XSD (XML Schema Definition). The other way of sending the data is using another XML definition (another XSD file) that contains the objects the repository handles. This new XSD is out of SPMLv2, is the specific format to model the internal objects.

A SPMLv2 server can choose what profile wants to use.

##SPMLv2 Targets

Another concept important in SPMLv2 is the target. A SPMLv2 server manages one or more targets, and each target represents a different repository (usually a SPMLv2 target has only one target but it can theoretically has several targets for different backends). Each target should use only one profile (XSD or DSML).

The operation listTargets returns the list of targets that the server handles. Each target in the response specifies the profile used and the schema associated (in DSML the schema is the list of attributes for each object and in XSD is the XSD definition file itself). The idea is a customer should send a listTargets as the first operation in the communication. Studying the response the client can understand how to talk with every target in the server (although usually it is not done this way).

The spml4jaxb tests use a simple JDBC backend that exposes two targets, which indeed is the same repository but using different profiles (the same JDBC backend is exposed using DSML and XSD resulting in two targets in the test server).

##Other comments

As you see the SPMLv2 just defines the operations and the format of the messages interchanged between client and server. The standard that not enforces the protocol channel. Nevertheless SPMLv2 is always related to SOAP because any XML message is very easy to integrate into a SOAP message. In turn SOAP is usually used via HTTP(S) protocol. So finally the typical implementation of a SPMLv2 client or server is using SOAP over HTTP(S).

Although SPMLv2 is quite an old standard (the OASIS standard was defined in 2005), it is still only a draft and it is rarely used in commercial applications. Just some of them gives an SPMLv2 interface (SAP NetWeaver, Oracle Waveset are examples of real commercial implementations). Think also that there is a previous version called SPMLv1 which the spml4jaxb library does not cover.

There is a previous Java implementation OpenSPML (https://java.net/projects/openspml/pages/Home) but it is quite old and abandoned. It covers SPMLv1 and v2 but just manages the DSML profile in the version 2 and it is not based on JAXB or any modern XML technologies (just old DOM). The spml4jaxb is a modest try to have an easier and more complete SPMLv2 implementation in Java.