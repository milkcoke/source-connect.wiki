
## Motivation

#### File offset management
When a job processes a file, it must resume from the **last processed offset**. \
If not, data duplication would occur.

So, when the job starting, job should initialize offset of the `FileKey`  \
Each offset of FileKey Should be stored in the kafka offset topic.

The Offset topic's partition size grows. \
This is the cause of offset initialization step.


## What it resolves

#### Instant lookup of the latest file offset
The OffsetManager continuously consumes the offset topic in the background and maintains Map of the file object key - latest offset.

This allows jobs to :
- Query the latest offset instantly wihtout scanning the offset topic.
- Start processing a file from the correct offset immediately.
- Reduce startup latency.

## How to use

Current version supports two modes
1. INETRNAL MODE 
2. HTTP MODE

### Internal mode
Internal mode does not uses OffsetManager application. \
Each job scans the offset topic partition for getting latest offset of `FileKey` assigned.

<img width="960" height="540" alt="Slide18" src="https://github.com/user-attachments/assets/b2d08d50-aa62-42cf-87c6-7df9105b05aa" />

Suppose you defined 3 workers and 8 tasks. The number of Filekey is 5. \
Job-0 has `FileKey-1`, `FileKey-4`.

<img width="960" height="540" alt="Slide19" src="https://github.com/user-attachments/assets/a031852e-f574-450c-b4fb-0b0d73dd52bf" />

Job-0 scans the 0, 1 partitions where FileKey-1, FileKey-4 are located.

Job-0 Completes offset initialization. \
Job-0 Resumes the FileKey-1 from the 600 line offset, and does FileKey-4 from 200 line offset.

This process prevents from occurding data dupcliation.


### Http mode

Every job can get the latest FileKey - Offset map from the OffsetManager.
None of job needs scanning the offset topic partition directly.

This mode, you should start the OffsetManager for caching Latest Offset Map 

<img width="960" height="540" alt="Slide23" src="https://github.com/user-attachments/assets/e1482f03-cf67-4a27-a419-2bedb191a17a" />

OffsetManager scans all the offset topic partitions.


<img width="960" height="540" alt="Slide24" src="https://github.com/user-attachments/assets/74b03d29-6129-48af-99d4-404e4f387b01" />

OffsetManager completes Latest Offset Map.

<img width="960" height="540" alt="Slide28" src="https://github.com/user-attachments/assets/b184d984-3805-48a7-8ed8-b6c7557f9f22" />

Every job can get the latest offset according to the `FileKey` from the OffsetManager using HTTP(S) protocol.

<img width="960" height="540" alt="Slide29" src="https://github.com/user-attachments/assets/b7bb5d95-1754-4fbe-97dd-1e94cfe20a6f" />

Each job starts processing from the latest offset.

