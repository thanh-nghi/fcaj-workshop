---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Provision cloud infrastructure and build Serverless Microservices integrated with a Single Page Application (SPA) hosted on Amazon S3.
* Implement API throttling, authentication and authorization with Amazon Cognito, and distributed performance tracing with AWS X-Ray.
* Compare AWS messaging patterns including SQS (Standard & FIFO), SNS (Fan-out), Kinesis Data Streams with Lambda, and MQTT on AWS IoT Core.
* Build a real-time streaming pipeline with Kinesis Data Streams and Amazon Elasticsearch Service, and visualize analytics in Kibana.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Part 1: DevAx Microservices-SPA – Infrastructure & Microservices** <br>&emsp; + Create EC2 Key Pair, deploy CloudFormation stack DevAx-06, RDP into the Windows server, and configure AWS CLI profile devaxacademy <br>&emsp; + Seed sample data into DynamoDB TravelBuddyTripSectors; manually deploy TripSearch API (Java Maven, Lambda, API Gateway, CORS, prod stage) <br>&emsp; + Deploy HotelSpecials API via SAM/CloudFormation (Lambda connected to RDS MySQL in VPC, Stage Variables) and FlightSpecials API with CodeStar and CodeCommit CI/CD | 19/10/2026 | 19/10/2026 | <https://000055.awsfcaj.com/2-prepare/> <br> <https://000055.awsfcaj.com/3-create-single-page-app/> |
| 3 | - **Part 1 (cont.): S3 SPA, Throttling, Cognito AAA & AWS X-Ray** <br>&emsp; + Generate JavaScript SDKs from API Gateway, integrate them into the AngularJS frontend, and deploy the static website to S3 <br>&emsp; + Define API data models, generate the Java SDK, and configure Usage Plans and API Keys to enforce throttling (returning 429 on limit exceeded) <br>&emsp; + Set up Cognito User Pool, Identity Pool, and Authorizer with CORS on 401 responses; enable Active Tracing and inspect latency on AWS X-Ray Service Map | 20/10/2026 | 20/10/2026 | <https://000055.awsfcaj.com/2-spa/> <br> <https://000055.awsfcaj.com/3-aaa/> <br> <https://000055.awsfcaj.com/4-configure-aaa/> |
| 4 | - **Part 2: DevAx Messaging & Eventing – Prerequisites & SQS / SNS** <br>&emsp; + Set up the remote environment (Eclipse IDE or Cloud9) and install AWS CLI, Java Amazon Corretto 8, Maven, and AWS SAM CLI <br>&emsp; + Run the S3 drawing app with unauthenticated Cognito access to test SQS Standard (best-effort ordering, competing consumers), SQS FIFO (strict ordering), and SNS-to-SQS Fan-out | 21/10/2026 | 21/10/2026 | <https://000054.awsfcaj.com/1-prerequisites/2-remote-env-config-cli/> <br> <https://000054.awsfcaj.com/2-messaging-options/> <br> <https://000054.awsfcaj.com/2-messaging-options/4-sqs-pub-subs/> |
| 5 | - **Part 2 (cont.): Kinesis, AWS IoT Core & Real-Time Streaming** <br>&emsp; + Stream drawing coordinates to Kinesis Data Streams, transform batches with Lambda before forwarding to SQS, and test low-latency MQTT Pub/Sub on AWS IoT Core <br>&emsp; + Run the EC2 Producer streaming SalesData.csv records into Kinesis Data Streams and the Consumer indexing records into Amazon Elasticsearch Service | 22/10/2026 | 22/10/2026 | <https://000054.awsfcaj.com/3-messaging-options/> <br> <https://000054.awsfcaj.com/3-message-streaming/> <br> <https://000054.awsfcaj.com/3-message-streaming/2-kinesis-producer/> |
| 6 | - **Part 2 (cont.): Elasticsearch Mapping & Kibana Visualization** <br>&emsp; + Configure Elasticsearch index mapping via REST API so timestamp is parsed as date instead of long <br>&emsp; + Update the Elasticsearch Access Policy for Kibana IP access, create an index pattern, and build 5-year sales visualizations by product type and retailer type | 23/10/2026 | 23/10/2026 | <https://000054.awsfcaj.com/4-message-streaming/> <br> <https://checkip.amazonaws.com/> |

### Week 6 Achievements:

* **End-to-End Serverless Microservices & SPA**: Deployed 3 microservices (TripSearch, HotelSpecials, FlightSpecials) across DynamoDB, RDS, SAM, and CodeStar, integrated with an S3-hosted SPA via generated JavaScript SDKs.
* **API Governance, Security & Tracing**: Enforced API throttling with Usage Plans and API Keys, secured endpoints using Amazon Cognito Authorizers, and analyzed service latency through AWS X-Ray Service Map.
* **AWS Messaging Patterns Mastery**: Contrasted SQS Standard, SQS FIFO, SNS-to-SQS Fan-out, Kinesis + Lambda stream processing, and low-latency MQTT Pub/Sub on AWS IoT Core.
* **Real-Time Streaming & Analytics**: Built a Kinesis Producer/Consumer pipeline feeding Amazon Elasticsearch Service, configured date mappings, and created Kibana analytical charts.
