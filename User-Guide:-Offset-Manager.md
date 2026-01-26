

## Full Example
```yaml
server:
  port: 8080 # default: 8080

app:
  offset-topic: offset-topic

spring:
  kafka:
    bootstrap-servers:
    - kafka-local-cluster-kafka-bootstrap.kafka.svc.cluster.local:9092
    
    consumer:
      max-poll-records: 50_000 # default: 1000
      isolation-level: read_committed
      auto-offset-reset: earliest
      properties:
        poll.ms: 100 # default: 100
        session.timeout.ms: 45_000 # default: 45_000
        fetch.max.bytes: 57671680  # default: 57671680 (55MB)
        max.partition.fetch.bytes: 57671680 # default: 1MB
        key.deserializer: org.apache.kafka.common.serialization.StringDeserializer
        value.deserializer: org.apache.kafka.common.serialization.LongDeserializer
        security.protocol: PLAINTEXT
        sasl.mechanism: PLAIN
    admin:
      security:
        protocol: PLAINTEXT
      
  mvc:
    apiversion:
      default: v1
      supported:
        - v1
      use:
        header: X-API-Version
```

## Server Configuration
`server.port`: The TCP port where the embedded web server will listen for HTTP(S) API requests.


## Application Configuration
`app.offset-topic`: (Required) Specifies the name of the Kakfa topic from which the `OffsetManager` consumes file offset updates.

## Spring configuration
### Kafka
|Property|Description|
|-------|------------|
|bootstrap-servers|Kafka BootStrap Endpoint URLs|
|consumer| Kafka Consumer Client configuration|
|admin| Kafka Admin Client configuration|

You can refer to the [Kafka Configuration](https://kafka.apache.org/41/configuration/consumer-configs/) 

### MVC Configuration
The `OffsetManager` exposes HTTP API for querying its internal state. \
This section configures the API's versioning scheme.
```yaml
  mvc:
    apiversion:
      default: v1
      supported:
        - v1
      use:
        header: X-API-Version
```

|Property|Description|
|--------|-----------|
|`apiversion.use`|Specifies that the API version should be passed in an HTTP header (e.g. `X-API-Version: v1`).|
|`apiversion.default`| The default version accepted when client ommits the request HTTP header|
|`apiversion.supported`|A list of API versions supported by this service instance.|

