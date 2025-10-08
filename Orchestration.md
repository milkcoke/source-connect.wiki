
Single Process - Single File - Single Transactional Producer.

## Why?
It's hard to separate job units in a single file. <br>
So, the job unit is the file.

Easy to track which file failure occurring than multiple files in a single job. <br>
If handling multiple files in a single process, It's hard to track which file is failure point. <br>
Even knowing that by logging. 


## Local Mode
Single process handles files in the local. \
You can start the local mode when you have to handle a few files AWS S3, Azure Blob, Local file thoguh.


## Kubernetes Mode

Kubernetes indexed job is appropriate for this use case
1. The resource is retrieved after the job completion
2. Easy to track the status of the job
3. Adjust failure and restart policy
4. Many jobs are separated by the job index.


## Configuration

```yaml
app:
  workerCount: 3 # should be greater than or equal to the 1
  taskCount: 8 # task count should be greater than or equal to the workerCount
  offsetManagerBaseUrl: localhost://8080 # OffsetMangaer base url

  storageType: local # local, s3, azure
  filePaths:
    - C://Users/milkcoke/Downloads/logs
    - C://Users/milkcoke/Downloads/logs2
```

## Worker
The worker is process and where the tasks are executed.

> In Local mode, Worker is to be 1 < No, Support multiple worker in local mode.  \
For supporting multiple worker on local, only worker numbering is required.


## Task
Task is a job unit of the pipeline. It resides in the worker. \
The task receives the file list from the TaskAssignor.

<img width="960" height="540" alt="worker-task" src="https://github.com/user-attachments/assets/fba4a689-ed6f-4474-a5f6-5c1d84f2d83e" />


## Task assignment of worker

- W: Total Worker Count
- T: Total Task Count
- q: $floor(\frac{W}{T})$
- r: $T\ mod\ W$
- t: $Worker_{index} \ (w=0,1, ... W - 1) $
- $s_t : w * q + min(w,r)$
- $e_t : (w + 1) * q + min(w + 1, r) -1 $

Worker w's task set is ${i | s_w \leq i \leq e_w }$

Suppose the number of worker is 3 and task is 8

- Worker 0: Task-0, Task-1, Task-2
- Worker 1: Task-3, Task-4, Task-5
- Worker 2: Task-6, Task-7

<img width="960" height="540" alt="worker-task-assignment" src="https://github.com/user-attachments/assets/b70d941a-653c-4fbb-a3ff-5d1f06b3ecb4" />


## File assignment of task

- N: Total File Count
- T: Total Task Count
- q: $floor(\frac{N}{T})$
- r: $N\ mod\ T$
- t: $Task_{index} \ (t=0,1, ... T - 1) $
- $s_t : t * q + min(t,r)$
- $e_t : (t + 1) * q + min(t + 1, r) -1 $


Task t's File index set is ${i | s_t \leq i \leq e_t }$


<img width="960" height="540" alt="TaskAssignment" src="https://github.com/user-attachments/assets/18305823-14a4-4938-964d-c756a169f4a7" />




