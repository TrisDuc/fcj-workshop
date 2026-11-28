---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

During Week 6 (19–24 October 2026), I completed the picture with Docker/ECS, CI/CD, serverless patterns (Lambda + DynamoDB + API Gateway + SAM), tracing, EKS, and a consolidation of the learning path. Study days run Monday to Saturday.

### Week 6 Objectives

- Understand Docker, ECS (including Fargate), and deployment with CDK.
- Learn CI/CD (CodePipeline), long-term cost options, and serverless CRUD patterns.
- Get familiar with API Gateway, SAM, X-Ray, EKS, and summarize the 6-week learning path before the project phase.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Study Docker, Amazon ECS, and ECS infrastructure with CDK. | 19 October 2026 | 19 October 2026 | [Docker](https://000015.awsstudygroup.com/)<br>[Amazon ECS](https://000016.awsstudygroup.com/)<br>[ECS with CDK](https://000118.awsstudygroup.com/) |
| Tuesday | Explore ECS/Fargate, CI/CD for ECS, and Savings Plans / Reserved Instances. | 20 October 2026 | 20 October 2026 | [ECS and AWS Fargate](https://000067.awsstudygroup.com/)<br>[CI/CD for ECS Applications](https://000152.awsstudygroup.com/)<br>[Savings Plans and Reserved Instances](https://000042.awsstudygroup.com/) |
| Wednesday | Study CodePipeline, Cost Visualization, Glue & Athena. | 21 October 2026 | 21 October 2026 | [CodePipeline CI/CD](https://000017.awsstudygroup.com/)<br>[Cost Visualization and Analytics](https://000034.awsstudygroup.com/)<br>[AWS Glue and Amazon Athena](https://000040.awsstudygroup.com/) |
| Thursday | Build a serverless CRUD foundation with Lambda + DynamoDB, API Gateway, and AWS SAM. | 22 October 2026 | 22 October 2026 | [Serverless CRUD with Lambda and DynamoDB](https://000133.awsstudygroup.com/)<br>[API Gateway Integration](https://000135.awsstudygroup.com/)<br>[AWS SAM Deployment](https://000136.awsstudygroup.com/) |
| Friday | Explore X-Ray/tracing, advanced CloudFront, search, and Amazon EKS. | 23 October 2026 | 23 October 2026 | [X-Ray and CloudWatch tracing](https://000140.awsstudygroup.com/)<br>[CloudFront content delivery](https://000137.awsstudygroup.com/)<br>[Amazon EKS](https://000126.awsstudygroup.com/) |
| Saturday | Consolidate the 6-week learning path, review architecture, clean up resources, and prepare for the project phase. | 24 October 2026 | 24 October 2026 | — |

### Achievements

- Reviewed container images, Dockerfiles, registries, and the benefits of consistent packaging across environments.
- Understood core ECS concepts: cluster, task definition, task, service, and their relationship to images.
- Compared manual ECS infrastructure with CDK definitions; understood Fargate as running containers without managing underlying EC2.
- Understood the purpose of a CI/CD pipeline: automate source → build → test → deploy.
- Learned Savings Plans and Reserved Instances as commitment-based pricing options that need evaluation against workload stability.
- Reviewed cost visualization and the role of Glue/Athena for cataloging and querying data on S3.
- Reviewed serverless CRUD architecture: mapping operations to Lambda handlers + DynamoDB, validation, permissions, and error responses.
- Understood API Gateway and AWS SAM for consistently defining, packaging, and deploying serverless applications.
- Explored distributed tracing with X-Ray to follow requests across multiple components.
- Reviewed Amazon EKS as a managed Kubernetes control plane service and how it differs from ECS.
- Summarized the six-week learning path: foundational AWS services, operations, security, reliability, cost management, serverless, observability, and containers.
- Identified follow-up practice: re-do labs, document architectures, review IAM permissions, and clean up billable resources.

### Lessons Learned

- Distributed tracing is essential when a request crosses multiple services.
- The choice between Lambda and containers depends on workload shape and operational effort.
- IaC + CI/CD + observability form the foundation for safe, repeatable deployments.

### Next Steps

Start the AskFirst project from Week 7 (detailed content to be added later).
