In the server side the library just gives an skeleton of a __Servlet__ implementation (not very tested indeed). The idea is quite simple, the servlet receives the SPMLv2 SOAP message and obtain the internal operation (internal request type as defined in the standard XSD files). Now the servlet uses the executor mapper (a map keyed by the request type and with Spml Executors as values), if the map has a executor for that request the executor is called in order to get the builder, if not the request is not supported and a exception thrown.

So, actually, the server implementation consists in the developing of the executors needed by your organization (standard or extended capabilities). The steps to use the Servlet implementation are two.

First you need to setup your Java container to run the Servlet with the the ServletImpl defined in the web.xml.

    <servlet>
        <servlet-name>es.rickyepoderi.spml4jaxb.server.ServletImpl</servlet-name>
        <servlet-class>es.rickyepoderi.spml4jaxb.server.ServletImpl</servlet-class>
        <init-param>
            <param-name>es.rickyepoderi.spml4jaxb.SpmlMapperExecutorFactory</param-name>
            <param-value>es.rickyepoderi.spml4jaxb.test.TestFactory</param-value>
        </init-param>
        <init-param>
            <param-name>es.rickyepoderi.spml4jaxb.ObjectFactoryClasses</param-name>
            <param-value>es.rickyepoderi.spml4jaxb.msg.dsmlv2.ObjectFactory,
                es.rickyepoderi.spml4jaxb.msg.core.ObjectFactory,
                es.rickyepoderi.spml4jaxb.msg.spmldsml.ObjectFactory,
                es.rickyepoderi.spml4jaxb.user.ObjectFactory</param-value>
        </init-param>
    </servlet>

The ServletImpl manages two parameters to initialize the servlet:

* **es.rickyepoderi.spml4jaxb.SpmlMapperExecutorFactory**: The factory that creates the map that joins requests with executors. This map should be created and filled with all the supported executors of the implementation.
* **es.rickyepoderi.spml4jaxb.ObjectFactoryClasses**: The factory classes for JAXB managed by the Servlet. In the Servlet there is no append, you have to add all of them (standard and custom factories). In the example only the core factory, dsmlv2 (for DSML profile) and the custom user XSD are passed.

Then you need to map the servlet to a URL, for example:

    <servlet-mapping>
        <servlet-name>es.rickyepoderi.spml4jaxb.server.ServletImpl</servlet-name>
        <url-pattern>/rpcrouter2</url-pattern>
    </servlet-mapping>

Besides if you need some kind of security (HTTPS, BASIC or any WSSE security), you have to properly configure your container or extend the Servlet implementation.

Once you have the servlet running the different executors should be implemented. For example the test implementation implements the __execute__ method for the ListTargets executor like this:

```
@Override
public ResponseBuilder execute(RequestAccessor request) {
    ListTargetsRequestAccessor req = request.asListTargets();
    String id = request.getRequestId() == null? UUID.randomUUID().toString() : req.getRequestId();
    ListTargetsResponseBuilder builder = ResponseBuilder.builderForListTargets().requestId(id);
    if (req.isAsynchronous()) {
        return builder.failure()
                .unsupportedExecutionMode()
                .errorMessage("ListTargets should be synchronous by the standard");
    }
    if (req.getProfile() == null || req.isDsml()) {
        builder.target(dsml);
    }
    if (req.getProfile() == null || req.isXsd()) {
        builder.target(xsd);
    }
    return builder.success();
}
```

Each executor should implement the SPMLv2 method as needed and map the executor in the mapper factory. So once you have the executors finished the mapper is filled. The example mapper factory is like this:

```
public class TestFactory implements SpmlMapperExecutorFactory {

    private UserManager um;
    private WorkQueue queue;
    private Map<Class<? extends RequestType>, SpmlExecutor> mapper;

    @Override
    public Map<Class<? extends RequestType>, SpmlExecutor> createMapper(JAXBContext ctx) throws SpmlException {
        try {
            JDBCDataSource dataSource = new JDBCDataSource();
            dataSource.setDatabase("jdbc:hsqldb:mem:mydb");
            dataSource.setUser("SA");
            dataSource.setPassword("");
            queue = new WorkQueue(ctx, dataSource);
            um = new UserManager(dataSource);
            um.initialize();
            mapper = new HashMap<>();
            // core
            mapper.put(ListTargetsRequestType.class, new ListTargetsExecutor());
            mapper.put(AddRequestType.class, new AddExecutor(um, queue));
            mapper.put(LookupRequestType.class, new LookupExecutor(um, queue));
            mapper.put(ModifyRequestType.class, new ModifyExecutor(um, queue, ctx));
            mapper.put(DeleteRequestType.class, new DeleteExecutor(um, queue));
            // async
            mapper.put(StatusRequestType.class, new StatusExecutor(queue));
            mapper.put(CancelRequestType.class, new CancelExecutor(queue));
            // the rest of executors
            // ...
            return mapper;
        } catch (Exception e) {
            throw new SpmlException(e);
        }
    }

    ...
}
```

This TestFactory creates the map of executors to use by the servlet. This class is passed to the Servlet and the operations in the map are supported by the implementation. Obviously you can extend the SPMLv2 standard with new operations and capabilities.

The test packages of the library implement a simple but quite full example SPMLv2 server that exposes a simple user object by two targets (it is indeed the same target but one manages the DSML profile and the other the XSD one). You can check there how the different executors are implemented and mapped to the server. For the unit tests the Servlet implementation is not used and the HTTP server integrated with Java 7 is used.