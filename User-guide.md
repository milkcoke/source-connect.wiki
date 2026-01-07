## Design principal
Source Connector support `yaml` configuration file. \
User can declare source storage, the way transforming, target storage in a declartive way

## Example Overview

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
```




# Source
### Storage Configuration

| Property | Description                                     |
| -------- | ----------------------------------------------- |
| type     | External file storage type e.g. local, s3, blob |
| paths    | Target file path list handled                   |


### Define path in URI format

|Storage Type| Syntax | Example |
|------------|--------|---------|
|LocalFile | `file:///{absolute file path}` | `file:///Users/milkcoke/a.txt` |
|AWS S3 | `s3://{bucket}/{key}` | `s3://my-bucket/my-directory/a.txt` |


### Why URI format?
#### (1) URI supports OS-neutral syntax.
OS uses different separator in File System.

```yaml
- C:\\Users\milkcoke\a.txt # Windows `\`
- Users/milkcoke/a.txt # MacOS `/`
- home/milkcoke/a.txt # Linux `/`
```

URI supports OS-neutral syntax as shown below.

```yaml
- file:///C:/Users/milkcoke/a.txt # Windows
- file:///Users/milkcoke/a.txt # MacOS
- file:///home/milkcoke/a.txt # Linux
```


#### (2) One abstraction over all FileSystem.
Support multiple storage types using a uniform URI-based syntax. \
Suppose you later extend your system to support additional storage backends such as Google Cloud Storage (GCS) and Azure Blob Storage.

| Storage Type | Syntax | Example |
|--------------|--------|---------|
| Local File | `file:///{absolute-file-path}` | `file:///Users/milkcoke/a.txt` |
| AWS S3 | `s3://{bucket}/{key}` | `s3://my-bucket/my-directory/a.txt` |
| Google Cloud Storage | `gs://{bucket}/{object}` | `gs://my-gcs-bucket/data/file.txt` |
| Azure Blob Storage | `https://{account}.blob.core.windows.net/{container}/{blob-path}` | `https://myaccount.blob.core.windows.net/images/photo.jpg` 


### Configs


```yaml
filters:
  - type: FileFilterType
    expressions: <regex | string>
```

You can provide `expressions` using [java regex](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/package-summary.html) or sting



# Processing
User define the way how to procesing each line Log in the Files.

### Pipeline
Consists of multiple processors \
User define the way how to map and filter the log in files.

### Processor
Data transformer supporting operation like filter, map .
Processor is created by `type` keyword in order you defined.


```yaml
processing:
  pipelines: # Define the way how to map and filter the log in files.
    - type: trim
    - type: skipBlank
```

| `type` keyword | Processor            | Description                       |
| -------------- | -------------------- | --------------------------------- |
| trim           | TrimMapperProcessor  | Remove the whitespaces in the Log |
| skipBlank      | EmptyFilterProcessor | Filter out the empty or blank log |


This pipeline consists of two processor (trim, skipBlank) .
So pipeline is trim -> skipBlank

# Target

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

# Connect

```yaml
connect:
  workerCount: 3 # should be greater than or equal to the 1
  taskCount: 8 # task count should be greater than or equal to the workerCount
```

| Property             | Description                     |
| -------------------- | ------------------------------- |
| workerCount          | Total count of process (worker) |
| taskCount            | Total count of threads          |


# OffsetManager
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
Scan the offset topic partitions using kafka consumer
- http \
Query to the OffsetManager based on URL

> ✅ `type` property is case insensitive.

