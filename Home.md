![spml4jaxb](https://raw.githubusercontent.com/rickyepoderi/spml4jaxb/master/src/main/resources/META-INF/spml4jaxb.png)The spml2jaxb library is a SPMLv2 (Service Provisioning Markup Language Version 2) implementation based on Java and JAXB. SPMLv2 is a XML standard protocol developed by OASIS for exchanging user, resource and service provisioning information between cooperating organizations. The aim of the standard is giving a standardized set of operations and messages to provision any data (although users is always the main target) against a repository. The SPMLv2 documents produced by OASIS (draft and xsd defining files) can be accessed here: http://docs.oasis-open.org/provision/spml-2.0-cd-01/.

The main idea inside the library is using JAXB to create Java classes from the XSD definition files produced by the OASIS committee. But the resulting objects are quite raw and, therefore, for any operation request and response the library provides an Accessor (a class to easy access and consult the request or response) and a Builder (a class to quickly construct and fill a request/response). Accessors and Builders are used separately inside clients (a client will use request builders and response accessors) and servers (a server will use request accessors and response builders).

More information:

* [Introduction to the SPMLv2 provisioning standard.](https://github.com/rickyepoderi/spml4jaxb/wiki/The-SPMLv2-provisioning-framework)
* [Basic ideas inside spml4jaxb.](https://github.com/rickyepoderi/spml4jaxb/wiki/Basic-ideas-inside-spml4jaxb)
* [How to use the library as a client.](https://github.com/rickyepoderi/spml4jaxb/wiki/How-to-use-the-library-as-a-client)
* [How to use the library as a server.](https://github.com/rickyepoderi/spml4jaxb/wiki/How-to-use-the-library-as-a-server)
* [Adding a new extended capability to the library.](https://github.com/rickyepoderi/spml4jaxb/wiki/Adding-a-new-extended-capability-to-the-library)
