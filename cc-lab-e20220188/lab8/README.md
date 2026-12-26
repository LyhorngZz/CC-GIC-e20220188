# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** Hun Lyhorng
- **Student ID:** e20220188
- **Date completed:** 26/12/2026
- **Public estimate link:** https://calculator.aws/#/estimate?id=b4eb2af6db5369067f0248d5a66fa2abc47012b8
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | | |
| Amazon EC2 | | |
| Amazon RDS for MySQL | | |
| **Total** | | |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---


## Questions and Answers

### 1. Which service costs the most in your estimate? Give one reason from its configuration.

Amazon RDS for MySQL is expected to be the most expensive service in this estimate. One reason is that it uses a `db.m6g.large` database instance with Multi-AZ deployment. Multi-AZ maintains an additional standby database instance in another Availability Zone, increasing the overall cost.

### 2. Change the RDS deployment from Multi-AZ to Single-AZ (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

The RDS cost decreases when changing from Multi-AZ to Single-AZ because Single-AZ uses only one database instance instead of maintaining an additional standby instance.

However, Single-AZ provides less availability and fault tolerance. If the database instance or its Availability Zone fails, the database may become unavailable until it is recovered. Multi-AZ provides automatic failover to a standby instance, helping reduce downtime.

### 3. The EC2 workload uses Daily spike traffic (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

Daily spike traffic is cheaper because it normally runs only one EC2 instance and increases to two instances during peak periods. This means we pay for additional computing capacity only when it is needed.

Running two instances all the time would result in higher costs because we would continuously pay for both instances, even during periods of low traffic.

### 4. Why is it useful to estimate the cost of an architecture before deploying it?

Estimating the cost before deployment helps us understand the expected AWS expenses and plan our budget. It also allows us to compare different configurations, choose cost-effective services, and avoid unnecessary spending.

Additionally, cost estimation helps identify expensive components and optimize the architecture before using real AWS resources.