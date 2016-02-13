The most complicated part of a client is creating the client you need. The library gives several clients for different purposes:

* **SOAPCLient**: A simple SOAP client without any security consideration (just sends the XML over the connection to the server).
* **WSSUsernamePasswordClient**: Extension of the SOAPClient which uses WSSE security to send a UsernameToken with a plain password.
* **BasicAuthSOAPClient**: Extension of the SOAPCLient which adds the Authorization header to be used in a typical HTTP Basic Authentication.
* **SIMClient**: This is another implementation of a SOAPCLient which is a specific sender for the OpenSPML implementation. The old Java implementation used __ListTargets__ with some extensions to send the username and password. The __ListTargets__ response and the following responses return another extension with a session token that should be included in the next request (a kind of session identifier). This client is not in the standard library but in the test packages.

If you need another client for another specific server implementation you have to follow the same ideas presented in the previous clients. Once you have the client it is quite easy constructing and sending SPMLv2 requests (builders), and receiving and checking SPMLv2 responses (accessors).

##Example for CRUD operations using DSML profile

The following example shows how to use the library against a DSML profile target for creating, lookup, modify and delete an example user (the DSML target used for unit tests). Obviously in a DSML profile you need to know what objects the target handles ("user" entity in the test target) and the attributes each entity manages ("uid", "cn", "password", "description" and "role" in the sample user entity).

```
// list targets for the DSML profile target
ListTargetsResponseAccessor ltra = RequestBuilder.builderForListTargets()
        .synchronous()
        .requestId()
        .profileDsml()
        .send(client);
Assert.assertTrue(ltra.isSuccess());
Assert.assertEquals(ltra.getTargets().length, 1);
Assert.assertTrue(ltra.getTargets()[0].isDsml());
String targetId = ltra.getTargets()[0].getTargetId();
// add => create a sample user and add it using attributes
User u = createSampleUser();
AddResponseAccessor ara = RequestBuilder.builderForAdd()
        .synchronous()
        .requestId()
        .targetId(targetId)
        .dsmlAttribute("objectclass", "user")
        .dsmlAttribute("uid", u.getUid())
        .dsmlAttribute("password", u.getPassword())
        .dsmlAttribute("cn", u.getCn())
        .dsmlAttribute("description", u.getDescription())
        .dsmlAttribute("role", u.getRole().toArray(new String[0]))
        .send(client);
Assert.assertTrue(ara.isSuccess());
checkUser(u, ara.getDsmlAttributesMap());
// lookup
LookupResponseAccessor lra = RequestBuilder.builderForLookup()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .returnData()
        .send(client);
Assert.assertTrue(lra.isSuccess());
checkUser(u, lra.getDsmlAttributesMap());
// modify
u.setDescription(null);
u.setPassword("123password");
u.getRole().remove("Admin");
u.getRole().add("Other");
ModifyResponseAccessor mra = RequestBuilder.builderForModify()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .dsmlDelete("description", "me")
        .dsmlReplace("password", u.getPassword())
        .dsmlDelete("role", "Admin")
        .dsmlAdd("role", "Other")
        .send(client);
Assert.assertTrue(mra.isSuccess());
checkUser(u, mra.getDsmlAttributesMap());
// lookup again
lra = RequestBuilder.builderForLookup()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .returnData()
        .send(client);
Assert.assertTrue(lra.isSuccess());
checkUser(u, lra.getDsmlAttributesMap());
// delete user
DeleteResponseAccessor drb = RequestBuilder.builderForDelete()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .send(client);
Assert.assertTrue(drb.isSuccess());
```

##Example for CRUD operations using XSD profile

The XSD profile, instead of custom attributes, use a custom XSD definition to specify the XML interchanged for data objects. In the XSD test target the object interchanged is a general user with the following XSD:

```
<?xml version="1.0"?>
<xs:schema version="1.0" targetNamespace="urn:ddbb-spml-dsml:user"
           xmlns="http://www.w3.org/2001/XMLSchema" 
           xmlns:xs="http://www.w3.org/2001/XMLSchema" 
           xmlns:spml="urn:oasis:names:tc:SPML:2:0" 
           elementFormDefault="qualified">
    <element name="user">
        <complexType>
            <sequence>
                <element name="uid" type="string" minOccurs="1" maxOccurs="1"/>
                <element name="password" type="string" minOccurs="0" maxOccurs="1"/>
                <element name="cn" type="string" minOccurs="1" maxOccurs="1"/>
                <element name="description" type="string" minOccurs="0" maxOccurs="1"/>
                <element name="role" type="string" minOccurs="0" maxOccurs="unbounded"/>
            </sequence>
            <attribute name="disabled" type="date" use="optional"/>
            <attribute name="enabled" type="date" use="optional"/>
            <attribute name="expired" type="int" use="optional" default="-1"/>
        </complexType>
    </element>
</xs:schema>
```

So the user is defined as a simple XML that will be sent inside SPMLv2 operations like add or lookup. In the spml2jaxb library you have to first use **xjc** to transform the custom XSD into JAXB classes. In my test packages the output classes were packaged in __es.rickyepoderi.spml4jaxb.user__. Once you have the output classes you can create your client adding your custom JAXB factory to it. For example:

    SOAPClient client = new SOAPClient("http://localhost:8000/rpcrouter2", true,
            es.rickyepoderi.spml4jaxb.user.ObjectFactory.class);

The previous client appends to the default factories defined by SPMLv2 standard the factory created when using the **xjc** command over the XSD file that defines the user document.

With that client, performing the same CRUD operations is even easier because now User objects are used instead of DSML attributes.

```
// list targets for the XSD target
ListTargetsResponseAccessor ltra = RequestBuilder.builderForListTargets()
        .synchronous()
        .requestId()
        .profileXsd()
        .send(client);
Assert.assertTrue(ltra.isSuccess());
Assert.assertEquals(ltra.getTargets().length, 1);
Assert.assertTrue(ltra.getTargets()[0].isXsd());
String targetId = ltra.getTargets()[0].getTargetId();
// add
User u = createSampleUser();
AddResponseAccessor ara = RequestBuilder.builderForAdd()
        .synchronous()
        .requestId()
        .targetId(targetId)
        .xsdObject(u)
        .send(client);
Assert.assertTrue(ara.isSuccess());
Assert.assertEquals(u, ara.getXsdObject(User.class));
// lookup
LookupResponseAccessor lra = RequestBuilder.builderForLookup()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .returnData()
        .send(client);
Assert.assertTrue(lra.isSuccess());
Assert.assertEquals(u, lra.getXsdObject(User.class));
// modify whole object
u.setDescription(null);
u.setPassword("123password");
u.getRole().remove("Admin");
u.getRole().add("Other");
ModifyResponseAccessor mra = RequestBuilder.builderForModify()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .xsdReplace("/user", u)
        .send(client);
Assert.assertTrue(mra.isSuccess());
Assert.assertEquals(u, mra.getXsdObject(User.class));
// lookup again
lra = RequestBuilder.builderForLookup()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .returnData()
        .send(client);
Assert.assertTrue(lra.isSuccess());
Assert.assertEquals(u, lra.getXsdObject(User.class));
// modify user in different parts
u.getRole().add("Test");
u.getRole().remove("User");
u.setCn("Ricardo Martin");
mra = RequestBuilder.builderForModify()
        .requestId()
        .synchronous()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .xsdAdd("/user", "<usr:role xmlns:usr=\"urn:ddbb-spml-dsml:user\">Test</usr:role>")
        .xsdDelete("/user/role[text()='User']")
        .xsdReplace("/usr:user/usr:cn", "<usr:cn xmlns:usr=\"urn:ddbb-spml-dsml:user\">Ricardo Martin</usr:cn>")
        .send(client);
Assert.assertTrue(mra.isSuccess());
Assert.assertEquals(u, mra.getXsdObject(User.class));
// lookup again
lra = RequestBuilder.builderForLookup()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .returnData()
        .send(client);
Assert.assertTrue(lra.isSuccess());
Assert.assertEquals(u, lra.getXsdObject(User.class));
// delete user
DeleteResponseAccessor drb = RequestBuilder.builderForDelete()
        .synchronous()
        .requestId()
        .psoId(u.getUid())
        .psoTargetId(targetId)
        .send(client);
Assert.assertTrue(drb.isSuccess());
```
