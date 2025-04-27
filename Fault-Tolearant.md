Application failure can occur especially delivering large file messages to kafka. <br>
Offset management is required for supporting that application process from the specific offset of the file even though failure occurs.

# Offset Topic
S3 Source Connect uses the internal topic <br>
Why should we use internal topic in kafka? <br>
Because we can use kafka transactional producer from it.

Set record key and value as shown below.

### Record key
Use the S3 object path as key
```json
{​
  "object_path": "s3://my-logs-bucket/2025/04/11/20/10_00.json"​
}
```

### Record value
Use offset number as value
```txt
500
```

### Topic config
```txt
cleanup.policy = compact
segment.bytes = 16777216 # 16MB
```


## Initialization
#### (1) Get the partition by Record Key (file name)

#### (2) SCAN the partition forard
poll() from beginning offset ~ end offset
Update the offset using seek(offset) API until last offset <= end offset

> Q. endOffset is Current Offset that partition? or real record is saved offset?
-> Next Offset that partition not yet saved

while (currentOffset < endOffset) {
}
1. seek(begninning offset)
2. poll()
3. Update current offset as last offset number + 1 got poll()
4. Update LastOffsetRecord if there's a matched record key having max offset value
5. Iterate 2 ~ 4 until currentOffset < endOffset

> It's not possible to get empty list from poll() since fetch response return records <br></br> 
even though the offset is already compacted (seeked by) 


## Transaction
Make a transaction including operation (1) and (2)
#### (1) Produce bath logs to log Topic
Produce log batch to log topic which are logs read from object

#### (2) Produce last offset to offset Topic
Produce last line number to offset topic

