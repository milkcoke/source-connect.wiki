
Single Process - Single File - Single Transactional Producer.

## Why?
It's hard to separate job units in a single file.
So, the job unit is the file.

Easy to track which file failure occurring than multiple files in a single job.
If handling multiple files in a single process, It's hard to track which file is failure point.
Even knowing that by logging. 

transactional.id is different according to job unit.

## k8s job
Kubernetes job is appropriate for this use case
1. Resource is retrieved after the job completion
2. Easy to track status of the job
3. Adjust failure and restart policy