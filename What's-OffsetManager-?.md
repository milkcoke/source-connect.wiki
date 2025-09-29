
## Motivation


#### File offset management
When a job processes a file, it must resume from the **last processed offset**. \
In kafka, this offset is stored in the offset topic.

Wihtout an OffsetManager, each job must scan the entire offset topic partitoin to find latest offset for its file object key. \
As the offset topic grows over time, **this scan becomes slower.**

## What it resolves

#### Instant lookup of the latest file offset
The OffsetManager continuously consumes the offset topic in the background and maintains Map of the file object key - latest offset.

This allows jobs to :
- Query the latest offset instantly wihtout scanning the offset topic.
- Start processing a file from the correct offset immediately.
- Reduce startup latency.
