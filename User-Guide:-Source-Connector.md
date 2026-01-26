# Design principal
Source Connector supports `yaml` configuration file. \
User can declare source storage, the way transforming, target storage in a declartive way

# Source Connector
## Full Example
`applicaiton.yaml` example

```yaml
source:
  storage:
    type: local
    paths:
      - file:///Users/milkcoke/Downloads/logs
      - file:///Users/milkcoke/Downloads/logs2

    configs:
      recursive: true
      filters: 
       - type: exclude
         expressions:
          - '.*empty.*'
      - type: extension
        expressions:
          - .ndjson
          - .csv
      - type: include
        expressions:
          - '.*milkcoke.*'

    s3: # AWS S3
      region: ap-northeast-2

    blob: # Microsoft Azure Blob
      containers:
      connectionString:

processing:
  pipelines: 
    - type: trim
    - type: skipBlank

target:
  kafka:
    offsetTopic: offset-topic
    sinkTopic: target-topic

connect:
  workerCount: 3
  taskCount: 8 

offsetManager:
  type: http
  baseUrl: http://localhost:8080 

spring:
  kafka:
    bootstrap-servers:
      - localhost:9092
      - localhost:9093
      - localhost:9094
    producer:
      acks: -1
      compression-type: zstd
      properties:
        compression.zstd.level: 1 # default: 3
        key.serializer: org.apache.kafka.common.serialization.StringSerializer
        value.serializer: org.apache.kafka.common.serialization.ByteArraySerializer
        security.protocol: PLAINTEXT
        sasl.mechanism: PLAIN

    consumer:
      max-poll-records: 50_000 # default: 1000
      isolation-level: read_committed
      properties:
        poll.ms: 100 # default: 100
        session.timeout.ms: 45_000 # default: 45_000
        fetch.max.bytes: 57671680  # default: 57671680 (55MB)
        max.partition.fetch.bytes: 57671680 # default: 1MB
        # static membership
        #        group.instance.id: stateless-group
        key.deserializer: org.apache.kafka.common.serialization.StringDeserializer
        value.deserializer: org.apache.kafka.common.serialization.LongDeserializer
        security.protocol: PLAINTEXT
        sasl.mechanism: PLAIN

    admin:
      security:
        protocol: PLAINTEXT
      properties:
        sasl.mechanism: PLAIN
```




## Source Configuration
### Storage

| Property | Description                                     |
| -------- | ----------------------------------------------- |
| type     | External file storage type e.g. local, s3, blob |
| paths    | Target file path list handled                   |


### Define path in URI format

|Storage Type| Syntax | Example |
|------------|--------|---------|
|LocalFile | `file:///{absolute file path}` | `file:///Users/milkcoke/a.txt` |
|AWS S3 | `s3://{bucket}/{key}` | `s3://my-bucket/my-directory/a.txt` |

### Configs


```yaml
filters:
  - type: FileFilterType
    expressions: <regex | string>
```

You can provide `expressions` using [java regex](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/package-summary.html) or string



## Processing Configuration
User define the way how to procesing each line Log in the Files.

### Pipeline
Consists of multiple processors \
User define the way how to map and filter the log in files.

### Processor
Data transformer supporting operations like filter, map .
The processor is created by `type` keyword in order that you defined.


```yaml
processing:
  pipelines: # Define the way to map and filter the log in files.
    - type: trim
    - type: skipBlank
```

| `type` keyword | Processor            | Description                       |
| -------------- | -------------------- | --------------------------------- |
| trim           | TrimMapperProcessor  | Remove the whitespaces in the Log |
| skipBlank      | EmptyFilterProcessor | Filter out the empty or blank log |


This pipeline consists of two processor (trim, skipBlank) .
So pipeline is trim -> skipBlank

## Target Configuraiton

```yaml
target:
  kafka:
    offsetTopic: offset-topic # Offset topic name for storing offset records 
    sinkTopic: target-topic # Downstream topic name
```

| Property  | Description |
|-----------|-------------|
|offsetTopic| Offset topic name |
|sinkTopic  | Sink topic name |

## Connect Configuration

```yaml
connect:
  workerCount: 3 # should be greater than or equal to 1
  taskCount: 8 # task count should be greater than or equal to the workerCount
```

| Property             | Description                     |
| -------------------- | ------------------------------- |
| workerCount          | Total count of processes (worker) |
| taskCount            | Total count of threads          |


## OffsetManager configuration
You can configure how to use the OffsetManager component.

```yaml
offsetManager:
  type: http
  baseUrl: http://localhost:8080 # OffsetMangaer base url
```

|Property| example | Description |
|--------| ----------  | -----------|
| type | internal | Communication Protocol type with the OffsetManager |
| baseUrl | http://localhost:8080 | OffsetManager base URL|

Supported types are as shown below

- internal \
Scan the offset topic partitions using kafka consumer \
This option means that not using offset manager component. Handle all jobs in the Source Connector itself.

- http \
Query to the OffsetManager based on URL

> ✅ `type` property is case insensitive.


## Spring Kafka configuraiton
```yaml
spring:
  kafka:
    bootstrap-servers:
      - localhost:9092
      - localhost:9093
      - localhost:9094
    # ...
```

You can refer to the docs [Spring Kafka](https://docs.spring.io/spring-boot/reference/messaging/kafka.html) and [Apache Kafka Client configs](https://kafka.apache.org/41/configuration/consumer-configs/)

The properties what they do