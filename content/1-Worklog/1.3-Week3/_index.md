---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

During Week 3 (28 September–3 October 2026), I studied monitoring, DNS, CLI operations, NoSQL, caching, content delivery, and got started with AWS Lambda. Study days run Monday to Saturday.

### Week 3 Objectives

- Explore monitoring, DNS, CLI operations, NoSQL databases, caching, and content delivery.
- Get familiar with AWS Lambda and advanced monitoring — architectural building blocks that will be reused in the AskFirst project.
- Practice and consolidate basic monitoring & serverless knowledge.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Study CloudWatch (Metrics, Logs, Alarms, Dashboard), Route 53, and AWS CLI. | 28 September 2026 | 28 September 2026 | [Amazon CloudWatch](https://000008.awsstudygroup.com/)<br>[Amazon Route 53](https://000010.awsstudygroup.com/)<br>[AWS CLI](https://000011.awsstudygroup.com/) |
| Tuesday | Learn Amazon DynamoDB (table, key design, capacity, secondary index). | 29 September 2026 | 29 September 2026 | [Amazon DynamoDB](https://000060.awsstudygroup.com/) |
| Wednesday | Explore ElastiCache and CloudFront (distribution, origin, cache behavior). | 30 September 2026 | 30 September 2026 | [Amazon ElastiCache](https://000061.awsstudygroup.com/)<br>[Amazon CloudFront](https://000094.awsstudygroup.com/) |
| Thursday | Study networking on AWS and CloudFront + Lambda@Edge. | 1 October 2026 | 1 October 2026 | [Networking on AWS Workshop](https://000092.awsstudygroup.com/)<br>[CloudFront and Lambda@Edge](https://000130.awsstudygroup.com/) |
| Friday | Get started with AWS Lambda (event-driven, configuration, permissions, logs) and advanced CloudWatch. | 2 October 2026 | 2 October 2026 | [AWS Lambda](https://000022.awsstudygroup.com/)<br>[CloudWatch and Grafana](https://000029.awsstudygroup.com/)<br>[CloudWatch Advanced Workshop](https://000036.awsstudygroup.com/) |
| Saturday | Review and practice: simple Lambda + DynamoDB + CloudWatch alarm. | 3 October 2026 | 3 October 2026 | — |

### Achievements

- Explored CloudWatch Metrics, Logs, Alarms, and Dashboards for monitoring resources and applications.
- Reviewed DNS on Route 53, including hosted zones, records, and how DNS routes users to application endpoints.
- Understood the AWS CLI as a scriptable interface for querying and managing resources; commands use the credentials and Region of the active profile.
- Linked operational flow: use CLI to inspect resources, CloudWatch to observe activity, and DNS to route users to endpoints.
- Reviewed DynamoDB tables, primary keys, query patterns, read/write capacity modes, and secondary indexes; key design must follow access patterns.
- Understood ElastiCache for in-memory data to reduce repeated queries and latency, along with appropriate cache invalidation strategies.
- Learned CloudFront distributions, origins, cache behaviors, and edge delivery to reduce latency and load on the origin.
- Distinguished the roles of durable databases, temporary data caches, and content-delivery caches.
- Reviewed how VPC components and routing rules work together for secure workload connectivity.
- Explored CloudFront and Lambda@Edge: edge functions can process logic closer to users at supported request/response phases.
- Understood Lambda’s event-driven execution model: functions run on invoke or event without managing server clusters.
- Reviewed function configuration, permissions, logging, error handling, and the importance of observability for event processing.
- Explored CloudWatch/Grafana dashboards for metrics and trend monitoring.

### Lessons Learned

- Metrics and logs need to be in place before an incident, not after.
- Lambda removes server management, but timeout, memory, and permissions still require careful design.

### Next Steps

Move on to operations, IaC, and resource optimization in Week 4.
