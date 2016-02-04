The SPMLv2 is a generic XML-based protocol that defines the operations and messages to provision any type of data in a final system. Obviously it is mainly suited to manage users of the system, but it can be also used to provision any other type of data (like groups, containers or any other resource that the application controls). The protocol establishes a client-server communication in which XML requests and responses are interchanged. An operation is a provision procedure which is executed by the server after receiving a request and produces a response. SPMLv2 groups operations in capabilities, any SPMLv2 compatible server should provide all the operations for the core capabilities (basic CRUD -Create, Read, Update, Delete- methods) and can implement any other capability (like suspend, search or password).

For more information about the standard please check OASIS information:
http://docs.oasis-open.org/provision/spml-2.0-cd-01/

##Capabilities and operations

The list of capabilities (and the operations in each capability) are the following:

* **core**: Any SPMLv2 complaint server should support the core capability which gives basic CRUD methods plus the discovery of the server. 
  * listTargets: The listTargets operation enables a requestor to determine the set of targets that a provider makes available for provisioning, the set of capabilities that the provider supports and the data format (profile) to use for each target.
  * add: The add operation enables a requestor to create a new object on a target and (optionally) to bind the object beneath a specified parent object (thus forming a hierarchy of containment).
  * lookup: The lookup operation enables a requestor to obtain the XML that represents an object on a target.
  * modify: The modify operation enables a requestor to change an object on a target.
  * delete: The delete operation enables a requestor to remove an object from a target.
* **async**: The async capability gives to the requestor the ability to send and manage other operations asynchronously.
  * cancel: The cancel operation enables a requestor to stop the execution of an asynchronous operation.
  * status: The status operation enables a requestor to determine whether an asynchronous operation has completed successfully or has failed or is still executing.
* **batch**: The batch capability supports sending several other requests grouped in a big batch operation. Not all the operations defined in SPMLv2 can be batched.
  * batch: Operation to group in a single request several other requests.
* **bulk**: Capability to perform a modify or a delete operation to a lot of objects in the target. This capability is related to search because it uses the same idea to identify what objects are affected by the bulk operation.
  * bulkModify: Operation to perform the same modification to a list of objects that matches a criteria.
  * bulkDelete: Operation to perform the delete of a list of objects that matches a criteria.
* **password**: Capability to manage passwords to certain object entities in the target (users).
  * setPassword: The setPassword operation enables a requestor to specify a new password for an object.
  * expirePassword: The expirePassword operation marks as invalid the current password for an object.
  * resetPassword: The resetPassword operation enables a requestor to change (to an unspecified value) the password for an object and to obtain that newly generated password value.
  * validatePassword: The validatePassword operation enables a requestor to determine whether a specified value would be valid as the password for a specified object.
* **reference**: The Reference Capability defines no operation. Instead, the Reference Capability allows a provider to declare, as part of each target, which types of objects support references to which other types of objects.
* **search**: The search and iterate operations together allow a requestor to obtain in a scalable manner the XML representation of every object that matches specified selection criteria. The search operation returns in its response a first set of matching objects. Each subsequent iterate operation returns more matching objects. The closeIterator operation allows a requestor to tell a provider that it does not intend to finish iterating a search result.
  * search: The search operation obtains every object that matches a specified query.
  * iterate: The iterate operation obtains the next set of objects from the result set that the provider selected for a search operation.
  * closeIterator: The closeIterator operation tells the provider that the requestor has no further need for the search result that a specific iterator represents.
* **suspend**: The suspend capability lets a requestor to enable or disable an object in the target.
  * suspend: The suspend operation enables a requestor to disable an object.
  * resume: The resume operation enables a requestor to re-enable an object that has been suspended.
  * active: The active operation enables a requestor to determine whether a specified object has been suspended.
* **updates**: Capability that allows a requestor to obtain in a scalable manner every recorded update (i.e., modification to an object) that matches specified selection criteria. The updates operation returns in its response a first set of matching updates. Each subsequent iterate operation returns more matching updates. The closeIterator operation allows a requestor to tell a provider that it does not intend to finish iterating a result set and that the provider may therefore release the associated resources).
  * updates: The updates operation obtains records of changes to objects.  A requestor may select change records based on changed-related criteria and (may also select change records) based on the set of objects.
  * iterate: The iterate operation obtains the next set of objects from the result set that the provider selected for a updates operation.
  * closeIterator: The closeIterator operation tells the provider that the requestor has no further need for the updates result set that a specific iterator represents.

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