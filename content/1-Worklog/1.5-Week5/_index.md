---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Migrate a Java monolithic application to AWS Elastic Beanstalk with automated CI/CD and deploy Windows Services using AWS CodeDeploy.
* Build, test, and automate Serverless Microservices using AWS Lambda, S3 Triggers, AWS SAM, and AWS CodeStar.
* Apply Polyglot Persistence to refactor data into NoSQL Amazon DynamoDB and expose query APIs via Amazon API Gateway.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Part 1: Migrating the Monolith – Infrastructure & TravelBuddy CI/CD** <br>&emsp; + Provision VPC, RDS MySQL, and a Windows dev VM via CloudFormation (Module2.template.yaml) with KPforDevAxInstances.PEM <br>&emsp; + Create an AWS CodeStar project (Java Spring on Elastic Beanstalk), configure CodeCommit Git Credentials, and clone the repository in Eclipse via AWS Toolkit <br>&emsp; + Switch to branch new-implementation, replace with TravelBuddy source code, update RDS settings, Security Groups, and CodeBuild S3 cache to automate builds and Elastic Beanstalk deployments | 12/10/2026 | 12/10/2026 | <https://000051.awsfcaj.com/1-prerequisites/> <br> <https://000051.awsfcaj.com/2-configure-release-automation/> <br> <https://000051.awsfcaj.com/3-automate-application-deployment/> |
| 3 | - **Part 1 (cont.): Deploying & Monitoring Windows Service with CodeDeploy** <br>&emsp; + Launch 2 Windows Server EC2 instances pre-installed with CodeDeploy Agent via a User Data PowerShell script <br>&emsp; + Create a CodeDeploy application, Deployment Group HeartbeatInstances, an artifact S3 bucket, configure appspec.yml, and push the Heartbeat package using AWS CLI <br>&emsp; + Monitor sequential OneAtATime rollouts and application Lifecycle Events on the CodeDeploy Console | 13/10/2026 | 13/10/2026 | <https://000051.awsfcaj.com/4-deploy-windows-service/> <br> <https://000051.awsfcaj.com/5-monitor-service/> |
| 4 | - **Part 2: Create A Microservice – Environment & Lambda S3 Trigger** <br>&emsp; + Deploy CloudFormation (Module3.template.yaml), connect via RDP, configure AWS CLI profile aws-lab-env and Eclipse IDE, and create 2 S3 buckets for Lambda artifacts and image uploads <br>&emsp; + Create the Java Lambda project TestLambda using AWS Toolkit, write JUnit unit tests, deploy to AWS Lambda, attach an S3 Trigger for prefix uploads/, and verify CloudWatch Logs | 14/10/2026 | 14/10/2026 | <https://000052.awsfcaj.com/1-prerequisites/> <br> <https://000052.awsfcaj.com/2-create-serverless-microservices/> |
| 5 | - **Part 2 (cont.): Extending Microservices with SAM & CodeStar Orchestration** <br>&emsp; + Enhance ImageManager to validate content-type, delete non-image files, and generate 100x100 thumbnails in processed/ for JPEG images <br>&emsp; + Automate packaging and deployment using AWS SAM (template.yaml), Maven, CloudFormation package/deploy, and grant S3 invoke permissions via AWS CLI <br>&emsp; + Create CodeStar project dev-flight-svc (Lambda + Java Spring), integrate FlightSpecials source, add VPC IAM permissions, update swagger.yml, and push to CodeCommit to deploy APIs on API Gateway | 15/10/2026 | 15/10/2026 | <https://000052.awsfcaj.com/3-extending-serverless-microservices/> <br> <https://000052.awsfcaj.com/4-use-codestar-orchestration/> |
| 6 | - **Part 3: Refactor Your Data & Workflows – DynamoDB & Query API** <br>&emsp; + Study Polyglot Persistence for refactoring RDS MySQL data to NoSQL DynamoDB and review AWS Step Functions workflows <br>&emsp; + Create DynamoDB table TravelBuddyTripSectors (Partition Key date, Sort Key originCity) with a GSI on originCity, and seed sample data via populate_tripsector.sh <br>&emsp; + Create CodeStar project dev-tripsearch (TripSearchFromCity), configure the DynamoDB table environment variable, run JUnit tests, update swagger.yml, attach IAM policies, and deploy /trips and /tripsfromcity/{originCity} endpoints on API Gateway | 16/10/2026 | 16/10/2026 | <https://000053.awsfcaj.com/3-create-scan-query-microservice/> <br> <https://000053.awsfcaj.com/4-automate-microservice/> <br> <https://000053.awsfcaj.com/5-create-microservice-api/> |

### Week 5 Achievements:

* **Monolith Migration & Automated Deployment**: Migrated TravelBuddy to AWS Elastic Beanstalk via a CodeStar/CodeCommit/CodeBuild CI/CD pipeline and automated Windows Service rollouts with AWS CodeDeploy OneAtATime.
* **Event-Driven Serverless Microservices**: Built and tested Java Lambda functions (TestLambda and thumbnail-generating ImageManager), automated serverless deployments with AWS SAM, and orchestrated API microservices via CodeStar and API Gateway.
* **NoSQL Data Refactoring with DynamoDB**: Designed the TravelBuddyTripSectors table with a Global Secondary Index (GSI), populated sample records, and published flight query APIs through API Gateway.
