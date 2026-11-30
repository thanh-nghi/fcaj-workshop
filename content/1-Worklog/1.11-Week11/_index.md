---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Build automated CI/CD pipelines for both Backend (AWS SAM) and Front-end (React on S3) using AWS CodePipeline, CodeBuild, and GitLab.
* Monitor and troubleshoot Serverless applications using Amazon CloudWatch Logs, Custom Metrics, and automated CloudWatch Alarms integrated with SNS.
* Implement distributed tracing with AWS X-Ray SDK to measure and analyze latency across downstream services.
* Implement and document automated RDS backups to private S3, isolated restore drills, and CloudWatch + KMS-encrypted SNS alerting for the Ownword Workshop.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Part 1: CI/CD with AWS CodePipeline – Setup & Backend Pipeline** <br>&emsp; + Download SAM backend source (fcj-book-store-sam-ws7.zip) and clone front-end (FCJ-Serverless-Workshop); create GitLab repo fcaj-book-store and push backend code to main <br>&emsp; + Create 2 IAM roles (FCAJCodePipelineDeployStageRole, FCAJCodeBuildRole) with AdministratorAccess <br>&emsp; + Configure FCAJBookStorePipeline in CodePipeline: GitLab Source (FCAJBookStoreGitlabConnection), CodeBuild (FCAJBookStoreBuildProject, buildspec.yml), CloudFormation Deploy (packaged.yaml), and record the API Gateway Invoke URL | 23/11/2026 | 23/11/2026 | <https://000084.awsfcaj.com/1-preparation/> <br> <https://000084.awsfcaj.com/2-build-sam-pipeline/> |
| 3 | - **Part 1 (cont.): Front-end Pipeline, Testing & Cleanup** <br>&emsp; + Create GitLab repo fcaj-book-store-frontend, update APP_API_URL in src/config.js, add buildspec.yml (Node.js, yarn install, yarn build), and push to master <br>&emsp; + Set up FCAJBookStoreFEPipeline connecting GitLab, CodeBuild, and S3 Hosting Bucket deployment (Extract file before deploy) <br>&emsp; + Update Cognito Client ID/Secret in template.yaml to trigger the SAM pipeline; test registration, email verification, login, and book CRUD (PythonCoding.jpeg) on S3, then clean up resources | 24/11/2026 | 24/11/2026 | <https://000084.awsfcaj.com/3-build-frontend-pipeline/> <br> <https://000084.awsfcaj.com/5-cleanup/> |
| 4 | - **Part 2: Monitoring with CloudWatch & X-Ray – Setup & CloudWatch Logs** <br>&emsp; + Deploy backend fcaj-book-shop-000085.zip with sam build and sam deploy --guided in us-east-1; seed dynamoDB.json via aws dynamodb batch-write-item <br>&emsp; + Call GET API in Postman to verify normal logs, then intentionally misconfigure the table name from Books to Book in books_list to trigger a 500 Internal server error <br>&emsp; + Inspect CloudWatch Logs (/aws/lambda/books_list) to diagnose the AccessDeniedException | 25/11/2026 | 25/11/2026 | <https://000085.awsfcaj.com/1-preparation/> <br> <https://000085.awsfcaj.com/2-cloudwatch-monitor/> |
| 5 | - **Part 2 (cont.): Custom Metrics & CloudWatch Alarms** <br>&emsp; + Add boto3.client('cloudwatch') in the except block of books_list to publish custom metric FailedConnectToDynamoDB (namespace BooksList_Lambda) via put_metric_data <br>&emsp; + Grant cloudwatch:PutMetricData to the Lambda IAM execution role and visualize the metric in CloudWatch Metrics <br>&emsp; + Create a CloudWatch Alarm on FailedConnectToDynamoDB (threshold >= 2) notifying SNS Topic fcj_cloudwatch_alarm_topic via email; send 2 failing requests from Postman to verify In alarm state and email delivery | 26/11/2026 | 26/11/2026 | <https://000085.awsfcaj.com/2-cloudwatch-monitor/> |
| 6 | - **Part 2 (cont.): Distributed Tracing with AWS X-Ray & Cleanup** <br>&emsp; + Enable Active Tracing on book_delete in the AWS Console and test book deletion in Postman to inspect basic traces <br>&emsp; + Add aws_xray_sdk to requirements.txt and instrument book_delete.py with patch_all() to trace downstream SDK calls <br>&emsp; + Redeploy via SAM, run DELETE in Postman to analyze segment latencies (Initialization, DynamoDB, S3, Overhead), and clean up the CloudFormation stack, Alarm, SNS topic, and Log Groups <br> - **Ownword Workshop Progress – RDS Backups & Monitoring:** <br>&emsp; + Grant read-only privileges to `ownword_backup`, automate daily `pg_dump` uploads to private versioned S3 with SHA-256 checks, run an isolated PostgreSQL container restore drill, and configure `BackupFresh` CloudWatch Alarms with KMS-encrypted SNS email alerts in [5.6 Back up RDS and configure monitoring](../../5-workshop/5.6-operations/) | 27/11/2026 | 27/11/2026 | <https://000085.awsfcaj.com/> <br> [5.6 Back up RDS and configure monitoring](../../5-workshop/5.6-operations/) |

### Week 11 Achievements:

* **Full CI/CD Automation**: Operated two independent pipelines (FCAJBookStorePipeline for SAM Backend and FCAJBookStoreFEPipeline for React S3 Hosting) triggered automatically on GitLab commits.
* **Serverless Observability**: Diagnosed Lambda errors via CloudWatch Logs, emitted custom DynamoDB failure metrics, and automated email alerting through CloudWatch Alarms and SNS.
* **Performance Profiling with AWS X-Ray**: Instrumented Lambda with aws_xray_sdk (patch_all) to break down execution latency across Initialization, DynamoDB, and S3 calls.
* **Ownword Workshop Progress**: Completed [Back up RDS and configure monitoring](../../5-workshop/5.6-operations/), validating S3 backup integrity, isolated container recovery, and KMS-encrypted SNS backup alerts.
