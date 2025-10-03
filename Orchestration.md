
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
  jobCount: 1 # should be greater than or equal to the 1
  offsetManagerBaseUrl: localhost://8080 # OffsetMangaer base url

  storageType: local # local, s3, azure
  filePaths:
    - C://Users/milkcoke/Downloads/logs
    - C://Users/milkcoke/Downloads/logs2
```

