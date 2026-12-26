# AWS decision guides

The preferred source for an AWS decision that the skill does not settle. AWS maintains one guide per choice between services; this file only routes to them, because their content changes.

## How to use them

1. Find the decision in the table and open its guide. Read the guide itself on every decision, since recommendations and covered services change.
2. Choose using the criteria in the guide, applied to the project at hand.
3. Cite the guide next to the decision (ADR, PR, code comment, or answer): its title, its public URL, and the "Last updated" date at its top.
4. When the guide does not reach the detail you need (quotas, prices, configuration), continue in the official documentation of the service, and cite that page too.

The guides compare services. How to write the CDK, model a table, or package a runtime stays with the skill. Where a skill departs from a guide on purpose, it writes the reason next to the choice, and the skill wins.

## Which guide to open

| Area | What you have to decide | Guide |
|------|-------------------------|-------|
| Compute | Where code runs: Lambda, containers, EC2, or a managed platform | [Choose a compute service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-compute-service.md) |
| Compute | Lambda or Fargate for one workload | [AWS Fargate or AWS Lambda?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/fargate-or-lambda.md) |
| Compute | Which container service: ECS, EKS, or Fargate | [Choose a container service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-container-service.md) |
| Compute | Lightsail, Elastic Beanstalk, or EC2 | [Lightsail, Elastic Beanstalk, or EC2?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/lightsail-elastic-beanstalk-ec2.md) |
| Compute | EC2 purchasing: On-Demand, Savings Plans, Spot | [EC2 purchasing options](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/ec2-purchasing-options-aws-how-to-choose.md) |
| Compute | Serverless or containers as the strategy for a whole application | [Choose a modern app strategy](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/modern-apps-strategy-on-aws-how-to-choose.md) |
| Serverless and integration | Which serverless service covers a need | [Choose a serverless service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-serverless-service.md) |
| Serverless and integration | How services talk: queues, topics, buses, workflows, APIs | [Choose an integration service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/application-integration-on-aws-how-to-choose.md) |
| Serverless and integration | SQS, SNS, or EventBridge | [SQS, SNS, or EventBridge?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/sns-or-sqs-or-eventbridge.md) |
| Data | Which database: relational, key-value, document, graph, in-memory | [Choose a database service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/databases-on-aws-how-to-choose.md) |
| Data | Vector search and embeddings store | [Choose a vector database](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/vector-database-guide.md) |
| Data | Object, block, or file storage | [Choose a storage service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-storage-service.md) |
| Data | Analytics, streaming, data lakes, BI | [Analytics](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/analytics-on-aws-how-to-choose.md) |
| AI | Generative AI service: models, agents, AgentCore, assistants | [Choose a generative AI service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.md) |
| AI | Bedrock or SageMaker AI | [Amazon Bedrock or SageMaker AI?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/bedrock-or-sagemaker.md) |
| AI | Other machine learning services | [Choose a machine learning service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/ml-guide.md) |
| Front end and network | Hosting and backends for web and mobile apps | [Front-End Web & Mobile](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/front-end-mobile.md) |
| Front end and network | Load balancing, CDN, DNS, VPC connectivity | [Networking and content delivery](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-networking-and-content-delivery-service.md) |
| Identity and security | Workforce, customer, or workload identity | [Choose an identity service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/identity-on-aws-how-to-choose.md) |
| Identity and security | Which security services to turn on | [Choose security services](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-security-services.md) |
| Identity and security | WAF or Shield | [WAF or Shield?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/waf-or-shield.md) |
| Identity and security | Encryption keys, certificates, and secrets | [Choose a cryptography service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/guide.md) |
| Operations | Metrics, logs, traces, alarms | [Choose a monitoring service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/monitoring-on-aws-how-to-choose.md) |
| Operations | CloudTrail or CloudWatch | [CloudTrail or CloudWatch?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/cloudtrail-or-cloudwatch.md) |
| Operations | Governance across accounts | [Choose a governance service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/cloud-governance-on-aws-how-to-choose.md) |
| Operations | Budgets, cost visibility, and savings | [Choose a cost management strategy](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/cost-management-on-aws-how-to-choose.md) |
| Migration and IoT | Moving workloads or data to AWS | [Choose migration services](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/migration-on-aws-how-to-choose.md) |
| Migration and IoT | IoT services | [Choose an IoT service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/iot.md) |

## Reading them from a program

- The links end in `.md`, the plain Markdown version of each page. The public page for people is the same URL ending in `.html`; cite that one.
- The landing page returns only its title to a program. The full index is <https://docs.aws.amazon.com/decision-guides/latest/decision-guides/toc-contents.json>; its `href` values are relative to that folder. Use it when a link here fails or the decision is not in the table.
- The cryptography guide really is named `guide`.
