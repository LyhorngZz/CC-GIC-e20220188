# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Hun Lyhorng
- **Student ID:** e20220188
- **Learner Lab user name:** HUN_LYHORNG
- **Bucket name:** my-bucket-672379760529
- **Date completed:** 25/12/2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions and Answers

### 1. Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.

1. **Amazon S3:** When I click Upload, the selected file is uploaded and stored in the S3 bucket.
2. **Amazon S3 Event Notification:** S3 detects the PUT event and sends an event notification to the configured Lambda function.
3. **AWS Lambda:** Lambda automatically invokes the function and passes the bucket name and object key through the event.
4. **Amazon S3:** The Lambda function uses `copy_object` to move the uploaded file into a folder named after its file type, then deletes the original object using `delete_object`.
5. **Amazon S3:** The function lists the objects in the bucket and counts the files in each type folder.
6. **Amazon CloudWatch Logs:** The function prints the file counts, and the output is automatically recorded in CloudWatch Logs.

### 2. Why was the trigger limited to PUT events? What would happen with All object create events?

The trigger was limited to **PUT events** because the function should execute when a new file is uploaded to the S3 bucket.

The function also copies files within the same bucket using `copy_object`, which generates a Copy event. If we selected **All object create events**, the copy operation would trigger the Lambda function again.

With the given code, the second execution would try to copy the object onto itself, which S3 refuses. The function would fail, and Lambda would retry the execution. If the code generated a new object key each time, it could create an endless loop.

Therefore, selecting only PUT prevents recursive invocation caused by the function's own copy operation.

### 3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

The `LabRole` needs two main permissions:

1. **Amazon S3 permissions:** Allow the Lambda function to list, copy, and delete objects in the S3 bucket.
2. **Amazon CloudWatch Logs permissions:** Allow the Lambda function to create log groups, create log streams, and write log events to CloudWatch.

These permissions allow the function to organize uploaded files and record the file counts in CloudWatch Logs.

### 4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

**AWS Lambda** runs the code automatically using AWS-managed infrastructure. I do not need to create, manage, start, or stop any server.

This is called **serverless computing**. I pay based on the number of function requests and the compute time used during execution, which depends on the allocated memory and execution duration.

Therefore, I only pay for the resources consumed when my Lambda function runs instead of maintaining a continuously running server.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.