
# Data Flow Diagram

<img width="1080" height="1920" alt="source-connect-dataflow_diagram" src="https://github.com/user-attachments/assets/f07440cc-b2f2-411c-8a8a-f15f452abdc4" />


| Component | Description |
|----------|-------------|
| Source | A data storage file such as a local file or an AWS S3 object that serves as the input for the connector. |
| Reader | Reads the specified Source file line by line and produces raw records. |
| Parser | Parses raw records into a domain object (`Log`). |
| Processor | Applies filtering and mapping operations to the `Log` objects. |
| Batcher | Collects processed `Log` objects from the pipeline (Source → Processor) into batches. |
| Producer | Publishes message batches obtained from the Batcher to Kafka topics. |



# Domain Concept: `FileKey`

All source data is identified by a unique identifier called `FileKey`.

A `FileKey` is defined using a URI format that represents both the storage type and the physical location of the data source.

### FileKey Examples

| Storage Type | Syntax | Example |
|-------------|--------|---------|
| Local File | `file:///{absolute-file-path}` | `file:///Users/path/to/file.json` |
| AWS S3 | `s3://{bucket}/{key}` | `s3://my-bucket/key-path/file.json` |

Why is `FileKey` defined in a URI format?

### (1) OS-Independent Representation

Local file system paths use different **path separators** depending on the operating system.

```text
- C:\\Users\path\to\file.txt   # Windows (`\`)
- /Users/path/to/file.txt     # macOS (`/`)
- /home/path/to/file.txt      # Linux (`/`)
```

By using a URI format, file paths can be expressed consistently regardless of the operating system.

```text
- file:///C:/Users/path/to/file.txt     # Windows
- file:///Users/path/to/file.txt        # macOS
- file:///home/path/to/file.txt         # Linux
```


### (2) Clear Identification of Data Storage Type

The URI scheme allows the data source type to be identified at a glance.

- `file:///...` → Local File System
- `s3://...` → AWS S3

This makes it easy for the system to route and process data based on its storage type.

### (3) Extensible Storage Abstraction

Defining FileKey as a URI enables easy extension to support additional storage systems in the future, without changing the overall format.

|Storage Type | Syntax | Example|
|------------ | --- | ----------|
|Local File System | file:///{path} | file:///Users/path/to/file.txt|
|AWS S3 | s3://{bucket}/{key} | s3://my-bucket/my-directory/file.txt|
|Google Cloud Storage | gs://{bucket}/{key} | gs://my-gcs-bucket/data/file.txt|
|Azure Blob Storage | azblob://{account}/{container}/{blob-path} | azblob://myaccount.blob.core.windows.net/path/file.txt|
