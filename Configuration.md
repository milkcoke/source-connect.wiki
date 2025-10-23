

## Example

```yaml
app:
  workerCount: 3 # should be greater than or equal to the 1
  taskCount: 8 # task count should be greater than or equal to the workerCount
  offsetManagerBaseUrl: localhost://8080 # OffsetMangaer base url

  storage:
    type: local # local, s3, azure
    paths:
      - C://Users/milkcoke/Downloads/logs
      - C://Users/milkcoke/Downloads/logs2

    configs:
      filters: # Make the CompositeFileValdiator in order
       - type: exclude
         expressions:
          - '*empty*'
      - type: extension
        expressions:
          - .ndjson
          - .csv
      - type: include
        expressions:
          - '*milkcoke*'

    s3: # AWS S3
      bucket: my-bucket
      region: ap-northeast-2

    blob: # Microsoft Azure Blob
      containers:
      connectionString:
```



### App Configuration

| Name                 | Description                     |
| -------------------- | ------------------------------- |
| workerCount          | Total count of process (worker) |
| taskCount            | Total count of threads          |
| offsetManagerBaseUrl | OffsetManager base URL          |


### Storage Configuration

| Name  | Description                                     |
| ----- | ----------------------------------------------- |
| type  | External file storage type e.g. local, s3, blob |
| paths | Target file path list handled                   |
| filters | File filter conditions, this is can be ommitted (No Condition) |

#### Filters 
```yaml
filters:
  - type: FileFilterType
    expressions: <regex | string>
```

You can provide `expressions` using [java regex](https://docs.oracle.com/javase/8/docs/api/java/util/regex/package-summary.html) or sting




