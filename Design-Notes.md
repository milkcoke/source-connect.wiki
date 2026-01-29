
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



### Sequnce Diagram 1: Batcher collects logs according to the `batchSize`
Scenario 1 is Collect batch until batch size is meet \
Batcher collects message batch until the number of Log reached to the batchSize.

This shows the sequence.

![batchsize_full](https://github.com/user-attachments/assets/461986fc-9bec-4c28-8bd6-00a190477d19)

### Sequence Diagram 2: Pipeline is complete

Scenario 2 illustrates a case in which the Batcher returns a partially filled messageBatch to the Task after the pipeline has completed.

This occurs when the source file reaches EOF during a `nextBatch()` cycle before the messageBatch reaches the configured batch size. \
(`Reader.read()` returns `null` when EOF is encountered.)


![complete](https://github.com/user-attachments/assets/c975851f-a9d2-467b-ab4f-ddf9aee0f8eb)


> ✅ A task (client) may repeatedly call `nextBatch()` until the pipeline is complete.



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


# Exactly Once Semantics
Source Connect uses a Transactional Kafka Producer API.

It forces the producer to send a batch of messages, All or Nothing.

## Transaction Success
![Transaction Success Case](https://github.com/user-attachments/assets/fb0fe102-6527-429d-9730-9ea7f01e6290)

## Transaction Fail
![transaction_fail_diagram](https://github.com/user-attachments/assets/4230b764-6a0f-44e8-b06f-79d50312eeec)


# Domain Concept: Worker and Task

The connector adopts a Worker–Task model inspired by Kafka Connect to manage parallelism and orchestration in a scalable and fault-tolerant manner.

### Worker

A **Worker** is the top-level execution boundary of the connector.

Its primary responsibilities include:

- Managing the lifecycle of Tasks
- Coordinating task execution and state
- Handling configuration, initialization, and shutdown

### Task

A **Task** is the smallest unit of parallelism within a Worker.

Each Task:

- Executes data processing logic independently
- Processes one or more `FileKey`
- Runs concurrently with other Tasks within the same Worker

Tasks are designed to be lightweight and are executed as **threads** within a Worker.

### Execution modes

The Worker–Task model is implemented consistently across different execution environments.

#### Local Mode

In Local Mode, the connector runs as a single operating system process.

- **Worker**: A single JVM process
- **Tasks**: Multiple threads within the process


#### Kubernetes Mode

In Kubernetes Mode, the connector runs in a containerized and orchestrated environment.

- Worker: A Kubernetes Job (Pod)
- Tasks: Multiple threads running inside the Pod

Each Worker Pod operates independently and can be scaled horizontally by increasing the number of Jobs.

This mode enables:
- Horizontal scalability via multiple Worker Pods
- Failure isolation at the Pod level


### Coordination

Parallelism is configured explicitly by the user.

```yaml
connect:
  workerCount: 3
  taskCount: 8
```

- workerCount defines the total number of Workers
- taskCount defines the total number of Tasks distributed across all Workers


#### Worekr - Task Assignment
Tasks are distributed across Workers in a **deterministic and balanced** manner.

- `W`: Total number of Workers (`totalWorkerCount`)
- `T`: Total number of Tasks (`totalTaskCount`)
- `w`: Index of a specific Worker (`0, 1, ..., W-1`)

- `q`: Base number of Tasks assigned to each Worker (quotient) \
$floor(\frac{T}{W})$
- `r`: Number of Workers that receive one additional Task (remainder) \
$T\ mod\ W$


- `s_w`: Starting Task index assigned to Worker `w` \
$s_w: w * q + min(w,r)$
- `e_w`: Ending Task index assigned to Worker `w` \
$e_w: (w + 1) * q + min(w + 1, r)$

✅ Worker w's task set is ${i | s_w \leq i \leq e_w }$

This guarantees that all Tasks are distributed as evenly as possible across Workers.

> Workers with index 0 through r-1 are assigned q + 1 Tasks, \
while the remaining W - r Workers are assigned q Tasks.


<img width="960" height="540" alt="Worker-Task_Assignment" src="https://github.com/user-attachments/assets/51359e76-523b-43c1-b558-36cbe96afd7a" />

#### Task - File Assignment

- F: Total number of files (FileKey count)
- T: Total number of Tasks (totalTaskCount)
- t: Index of a specific Task (0, 1, ..., T-1)

- q: Base number of files assigned to each Task (quotient) \
$floor(\frac{F}{T})$
- r: Number of Tasks that receive one additional file (remainder) \
$F\ mod\ T$

- `s_t`: Starting index of the file list assigned to Task `t` \
$s_t : t * q + min(t,r)$
- `e_t` : Ending index of the file list assigned to Task `t` \
$e_t : (t + 1) * q + min(t + 1, r)  $

✅ Task t's File index set is ${i | s_t \leq i \leq e_t }$


> Tasks with index `0` through `r-1` are assigned `q + 1` files, \
while the remaining `T - r` Tasks are assigned `q` files.

<img width="960" height="540" alt="Slide35" src="https://github.com/user-attachments/assets/82dbe5ff-f105-49c6-8891-0c69a36e5af2" />
<img width="960" height="540" alt="Slide36" src="https://github.com/user-attachments/assets/3f66b945-0dd1-4293-b3b4-a9981de3926a" />

### Sequence Diagram: Worker and Task
This shows the sequence that source-connector's start to the finish

![worker_task_kafka_diagram](https://github.com/user-attachments/assets/929dbb4d-86ef-4844-8587-1d6dbc01aaf9)

1. Worker createTasks
2. Task assignor requests getting offsetMap to the OffsetService
3. OffsetService find LatestOffset from External Offset Storage (OffsetManager or Kafka Offset Topic)
4. TaskAssignor assign the offsetMap to the task
5. Worker create a ThreadPool 
6. Worker start the tasks in the ThreadPool
7. Every Task does job in parallel
8. All tasks done, shutdown gracefully


