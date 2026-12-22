# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Hun Lyhorng
- **Student ID:** e20220188
- **Learner Lab user name:** HUN_LYHORNG
- **Date completed:** 10/12/2026
---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Your `clab-imagestore-…` bucket with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that the application started.

![Application started in the terminal](images/07-app-start.png)

The application running in your browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources you created: EC2 instance, security group, RDS and Aurora databases, DynamoDB table and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The signup or login page and a sample post you created.

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting (optional)

Screenshots of any error messages you met, and what you did about them.

---

## Questions and Answers

### 1. Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?

Since the Aurora cluster has no Aurora Replica, the reader endpoint directs read requests to the available writer instance. Therefore, the same instance handles both write and read operations. The application still works because the writer instance can process both types of database operations.

### 2. A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?

The `user_post` table in RDS stores the post ID and username, which identifies who created each post. The `posts` table in DynamoDB stores the post details, including the title, content, and optional media URL.

The `/get_posts` endpoint first retrieves the post IDs and usernames from the RDS `user_post` table. It then uses each post ID as the partition key to retrieve the corresponding post details from DynamoDB. Finally, it combines the username with the post details and returns the complete posts to the application.

### 3. The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?

If the same user publishes two posts within the same second, both posts will generate the same ID. Since the `id` column in RDS is a primary key, the second insertion will fail because of a duplicate primary key.

If the user publishes posts on two different days at the same time, the generated IDs will also be identical because the format only includes hours, minutes, and seconds, not the date. This can cause the same primary key conflict and prevent the second post from being stored correctly.

### 4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?

According to the lab's database design, DynamoDB is used because post data can vary from one post to another. Some posts may contain media files, while others may not. DynamoDB is a NoSQL database that supports flexible data structures, allowing items to have different attributes without requiring a fixed table structure.

### 5. The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.

- **Plain-text passwords:** If the database is compromised, attackers can read users' actual passwords and potentially use them to access other accounts where users have reused the same passwords.
- **Public S3 bucket:** Anyone who knows or obtains an object's URL can access and download the stored media files, which could expose private or sensitive information.
## Clean up

- [x] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [x] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [x] S3 bucket emptied and deleted.
- [x] DynamoDB table `posts` deleted.