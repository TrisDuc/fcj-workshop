---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

During Week 2 (21–26 September 2026), I explored compute, object storage, managed databases, and compared hosting and scaling options. Study days run Monday to Saturday.

### Week 2 Objectives

- Understand compute (EC2, IAM Role for EC2), object storage (S3), and managed relational databases (RDS).
- Compare simple hosting services, container deployment, and auto scaling.
- Practice and consolidate compute & storage knowledge.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Learn EC2 basics (instance, AMI, type, key pair, EBS) and IAM Role for EC2. | 21 September 2026 | 21 September 2026 | [Amazon EC2](https://000004.awsstudygroup.com/)<br>[IAM Roles for EC2](https://000048.awsstudygroup.com/) |
| Tuesday | Explore Amazon S3 (bucket, object, access control, file/static use cases). | 22 September 2026 | 22 September 2026 | [Amazon S3](https://000057.awsstudygroup.com/) |
| Wednesday | Learn Amazon RDS (managed relational DB, backup, high availability). | 23 September 2026 | 23 September 2026 | [Amazon RDS](https://000005.awsstudygroup.com/) |
| Thursday | Compare Lightsail (simple hosting) and Lightsail Containers. | 24 September 2026 | 24 September 2026 | [Amazon Lightsail](https://000045.awsstudygroup.com/)<br>[Lightsail Containers](https://000046.awsstudygroup.com/) |
| Friday | Study EC2 Auto Scaling and Cloud9 (cloud development environment). | 25 September 2026 | 25 September 2026 | [EC2 Auto Scaling](https://000006.awsstudygroup.com/)<br>[AWS Cloud9](https://000049.awsstudygroup.com/) |
| Saturday | Review and practice: simple EC2 + S3 + RDS setup, check costs and clean up. | 26 September 2026 | 26 September 2026 | — |

### Achievements

- Reviewed EC2 instances, AMIs, instance types, key pairs, EBS, IP addresses, and common connection methods.
- Understood how security groups and subnet routing affect instance reachability.
- Learned why instance profiles/IAM Roles are preferred over storing long-term access keys on the server.
- Remembered to choose right-sized resources and terminate unused instances for cost control.
- Grasped S3 bucket/object concepts and use cases for files or static assets; access must be intentionally configured.
- Compared managed Amazon RDS with self-managed database servers, including backup, maintenance, and high-availability options.
- Linked service choices to application needs: S3 for objects/files, RDS for relational data, compute for application code.
- Compared Lightsail’s simple deployment model with manually configuring individual AWS infrastructure components.
- Explored container deployment on Lightsail and the benefits of packaging applications with runtime dependencies.
- Understood the purpose of EC2 Auto Scaling Groups: maintain desired capacity and adjust based on policies or health checks.
- Summarized the foundation from the first weeks: account & cost, permissions, networking, compute, and storage.

### Lessons Learned

- Roles attached to instances are safer than storing credentials on the server.
- Prefer the simplest service that meets the requirements before moving to more flexible options.

### Next Steps

Move on to monitoring, DNS, NoSQL, and an introduction to Lambda in Week 3.
