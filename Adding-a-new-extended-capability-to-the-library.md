The SPMLv2 standard lets the server to implement custom capabilities (extra operations customized for the environment). The idea is the same, each capability should define one or more operations and each operation should define a request and a response (in turn both should extend the base request and response given by the standard) with the interchanged data in XSD.

The test packages include a clone capability (a operation to create a new user using another one as a template) that can be checked in order to include new custom capabilities. The steps to include a new capability are not quite difficult:

1.- First, the XSD for the request and the response data should be defined. So in my clone method I have just copied the add data (indeed I could have also extended from the AddRequest and AddResult but I preferred to do it normally to be a simple example). Here I present the XSD file for the close capability:

```
<schema targetNamespace="urn:ddbb-spml-dsml:user:clone" 
        xmlns:clone="urn:ddbb-spml-dsml:user:clone"
        xmlns:spml="urn:oasis:names:tc:SPML:2:0"
        xmlns="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified">

	<import namespace="urn:oasis:names:tc:SPML:2:0" schemaLocation="pstc_spmlv2_core.xsd"/>

        <complexType name="CloneRequestType">
                <complexContent>
                        <extension base="spml:RequestType">
                                <sequence>
                                        <element name="psoTemplateID" type="spml:PSOIdentifierType" minOccurs="0"/>
                                        <element name="psoID" type="spml:PSOIdentifierType" minOccurs="0"/>
                                        <element name="containerID" type="spml:PSOIdentifierType" minOccurs="0"/>
                                        <element name="data" type="spml:ExtensibleType" />
                                        <element name="capabilityData" type="spml:CapabilityDataType" minOccurs="0" maxOccurs="unbounded"/>
                                </sequence>
                                <attribute name="targetID" type="string" use="optional"/>
                                <attribute name="returnData" type="spml:ReturnDataType" use="optional" default="everything"/>
                        </extension>
                </complexContent>
        </complexType>

        <complexType name="CloneResponseType">
                <complexContent>
                        <extension base="spml:ResponseType">
                                <sequence>
                                        <element name="pso" type="spml:PSOType" minOccurs="0"/>
                                </sequence>
                        </extension>
                </complexContent>
        </complexType>

        <element name="cloneRequestType" type="clone:CloneRequestType"/>
        <element name="cloneResponseType" type="clone:CloneResponseType"/>

</schema>
```

The clone capability just adds a psoTemplateID to reference the template object. With this definition the **xjc** command is used to create the JAXB classes for the new capability (the package __es.rickyepoderi.spml4jaxb.test.clone__ contains the resulting classes for the previous XSD definition).

2.- Now it is the time to implement the accessors and the builders for the operations. In this case just one operation means four new classes. You have to extend the proper accessor and builder base and implement the abstract methods and the needed methods to access / read the request and response.

* [CloneRequestAccessor](https://github.com/rickyepoderi/spml4jaxb/blob/master/src/test/java/es/rickyepoderi/spml4jaxb/test/clone/CloneRequestAccessor.java)
* [CloneRequestBuilder](https://github.com/rickyepoderi/spml4jaxb/blob/master/src/test/java/es/rickyepoderi/spml4jaxb/test/clone/CloneRequestBuilder.java)
* [CloneResponseAccessor](https://github.com/rickyepoderi/spml4jaxb/blob/master/src/test/java/es/rickyepoderi/spml4jaxb/test/clone/CloneResponseAccessor.java)
* [CloneResponseBuilder](https://github.com/rickyepoderi/spml4jaxb/blob/master/src/test/java/es/rickyepoderi/spml4jaxb/test/clone/CloneResponseBuilder.java)

In the clone example the request has some special properties that should be correctly implemented (in the corresponding accessor and builder) but the response is almost done (because the base classes have all the needed properties and only the abstract methods are needed). Take special care with the class definition, the final implementation has a lot of generics (in order to provide a really easy use) and each accessor or builder depends on each other, which complicates the initial definition.

3.- At this point the new capability is ready for the client, but for the server the SpmlExecutor should be implemented. In the clone example the executor is implemented in the following class:

* [CloneExecutor] (https://github.com/rickyepoderi/spml4jaxb/blob/master/src/test/java/es/rickyepoderi/spml4jaxb/test/CloneExecutor.java)

The class just receive the request, read the template and clone the user to create a new one.

4.- To finalize the server part the previous clone executor should be added in the factory mapper to include it. In the test classes the [TestFactory](https://github.com/rickyepoderi/spml4jaxb/blob/master/src/test/java/es/rickyepoderi/spml4jaxb/test/TestFactory.java) adds a new line to include it as a proper executor:

    mapper.put(CloneRequestType.class, new CloneExecutor(um, queue));

Now the factory returns that the __CloneRequestType__ can be executed by the new executor just developed. Obviously the server should also include the __ObjectFactory__ class to marshal and unmarshal the clone data. Finally, as a reminder, the __ListTargets__ should also include that this extended capability is supported by the server implementation (just to inform to the clients).

5.- With all these modifications you can create a client and send a clone request to the server:

    // create the client with the Clone factory appended
    SOAPClient client = new SOAPClient("http://localhost:8000/rpcrouter2", true,
            es.rickyepoderi.spml4jaxb.user.ObjectFactory.class,
            es.rickyepoderi.spml4jaxb.test.clone.ObjectFactory.class);
    // create a user to be used as template
    User u = createSampleUser();
    AddResponseAccessor ara = RequestBuilder.builderForAdd()
            .synchronous()
            .requestId()
            .targetId(targetXsdId)
            .xsdObject(u)
            .send(client);
    Assert.assertTrue(ara.isSuccess());
    Assert.assertEquals(u, ara.getXsdObject(User.class));
    // call the clone
    User cloned = new User();
    cloned.setUid("ricky2");
    cloned.setPassword("ricky2");
    CloneResponseAccessor cra = CloneRequestBuilder.builderForClone()
            .synchronous()
            .requestId()
            .targetId(targetXsdId)
            .xsdObject(cloned)
            .templateId(u.getUid())
            .templateTargetId(targetXsdId)
            .send(client);
    Assert.assertTrue(cra.isSuccess());
    User u2 = new User();
    u2.setUid(cloned.getUid());
    u2.setPassword(cloned.getPassword());
    u2.setCn(u.getCn());
    u2.setDescription(u.getDescription());
    u2.getRole().addAll(u.getRole());
    Assert.assertEquals(u2, cra.getXsdObject(User.class));

And that is all. Now the clone operation can be used in the client and the server.
