You could use `org.apache.http.localserver.LocalServerTestBase` to create a mock server. And then configure the client to use server's generate URL as the base URL.

A showcase of the configuration could be found in [~/kontent-delivery/src/test/java/kentico/kontent/delivery/DeliveryClientTest.java](https://github.com/Kentico/kontent-java-packages/blob/master/kontent-delivery/src/test/java/kentico/kontent/delivery/DeliveryClientTest.java#L287-L326)

```java
this.serverBootstrap.registerHandler(
    String.format("/%s/%s", projectId, "items/on_roasts"),
    (request, response, context) -> {
        response.setEntity(
            new InputStreamEntity(
                this.getClass().getResourceAsStream("SampleContentItem.json")
            )
        );
    }
);

HttpHost httpHost = this.start();
String testServerUri = httpHost.toURI();
DeliveryOptions deliveryOptions = new DeliveryOptions();
deliveryOptions.setProjectId(projectId);
deliveryOptions.setProductionEndpoint(testServerUri);

DeliveryClient client = new DeliveryClient(deliveryOptions, null);
```