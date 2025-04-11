Application failure can occur especially delivering large file messages to kafka. <br>
Offset management is required for supporting that application process from the specific offset of the file even though failure occurs.

# Offset Topic
S3 Source Connect uses the internal topic <br>
Why should we use internal topic in kafka? <br>
Because we can use kafka transactional producer from it.



## Transaction
Make a transaction including operation (1) and (2)
#### (1) Produce bath logs to log Topic
Produce log batch to log topic which are logs read from object

#### (2) Produce last offset to offset Topic
Produce last line number to offset topic


## Offset Record
Set record key and value as shown below.

#### key
Use the S3 object path as key
```json
{​
  "object_path": "s3://my-logs-bucket/2025/04/11/20/10_00.json"​
}
```

#### value
Use offset number as value
```txt
500
```




#### Topic config
```txt
cleanup.policy = compact
segment.bytes = 16777216 # 16MB
```
