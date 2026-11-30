---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Understand the roles and connections of AWS services in a workflow that generates exercises from a text file.
* Learn the authentication, job creation, direct S3 upload, and event-driven processing flows.
* Understand how to track job status, verify job ownership, and retrieve results.
* Define a practice plan: complete file upload, status tracking, and result retrieval before integrating AI.
* Automate development host setup via CloudFormation (IaC), establish secure RDP access within VPC, and troubleshoot Windows execution environments.
* Compare AWS PaaS platforms (Elastic Beanstalk vs. App Runner), master CI/CD automation with AWS CodePipeline, and understand modern programmatic IaC with AWS CDK.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study the architecture of an exercise-generation application on AWS: <br>&emsp; + The role of Amplify Hosting in serving frontend files to the browser <br>&emsp; + Signing in through Amazon Cognito and receiving tokens <br>&emsp; + How the browser attaches a token to API requests <br>&emsp; + The role of an API Gateway JWT authorizer in validating tokens before forwarding requests to the API Lambda function | 05/10/2026 | 05/10/2026 | Personal notes summarizing the application flow |
| 3 | - Analyze the job creation and document upload flow: <br>&emsp; + The browser sends a filename and job creation request through API Gateway to the API Lambda function <br>&emsp; + The API Lambda function generates a job ID and records the creator, file location, and “awaiting upload” status in DynamoDB <br>&emsp; + Generate and return a time-limited S3 upload URL (presigned URL) <br>&emsp; + The browser uploads the file contents directly to S3 using the provided URL | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html> |
| 4 | - Study event-driven document processing and result retrieval: <br>&emsp; + S3 notifies the processing Lambda function of a new file once the required event configuration and permissions are in place <br>&emsp; + Lambda reads the file, sets the status to “processing”, calls Amazon Bedrock to generate questions, saves results to a separate output S3 bucket, and updates DynamoDB to “completed” <br>&emsp; + The frontend polls the API for job status; the API Lambda function checks ownership before returning a time-limited result URL <br>&emsp; + Plan the lab sequence: file upload → status tracking → result retrieval → AI integration | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html> |
| 5 | - Development Environment Preparation & Infrastructure Automation with CloudFormation: <br>&emsp; + Create an EC2 Key Pair for instance authentication and Windows Administrator password decryption <br>&emsp; + Automate infrastructure provisioning using AWS CloudFormation (IaC): launch stack from a YAML template, automatically executing UserData bootstrap scripts to pre-install Java JDK, Eclipse IDE with AWS Toolkit, and AWS CLI <br>&emsp; + Connect via Remote Desktop (.rdp) to EC2 Windows VM (DevAxWindowsHost); distinguish execution boundaries: execute web console tasks (IAM permissions for awsstudent, RDS Endpoint retrieval) on the local host, while CMD operations (`aws configure`, `mysql -u root`...) are performed inside the Remote Desktop VM to utilize VPC internal connectivity to RDS and pre-configured developer tools <br>&emsp; + Troubleshoot Windows environment variables: resolve `'mysql' is not recognized` by locating the binary via `dir C:\mysql.exe /s /b` and calling `mysql.exe` directly or appending its directory to the system PATH | 08/10/2026 | 08/10/2026 | <https://000050.awsfcaj.com/2-prepare/2.1-createkeypair/> <br> <https://000050.awsfcaj.com/2-prepare/2.2-createstack/> <br> <https://000050.awsfcaj.com/2-prepare/2.3-connectvirtualmachine/> |
| 6 | - Application Deployment Platforms (PaaS), CI/CD Automation & AWS CDK: <br>&emsp; + Compare AWS PaaS deployment solutions: AWS Elastic Beanstalk (runs on EC2 instances, deep OS/runtime customization, suited for large Monolithic architectures) vs. AWS App Runner (fully managed Serverless Container platform, auto-build from GitHub/Docker, sub-second scaling, optimized for microservices and modern APIs) <br>&emsp; + Continuous Integration & Continuous Delivery (CI/CD) with AWS CodePipeline: automate end-to-end release workflows spanning Source (automated code pull from GitHub) $\rightarrow$ Build (AWS CodeBuild executes tests and packages artifacts based on `buildspec.yml`) $\rightarrow$ Deploy (automated deployment to Elastic Beanstalk or EC2) <br>&emsp; + Modern Infrastructure as Code with AWS CDK (Cloud Development Kit): leverage imperative programming languages (TypeScript, Python, Java...) to define cloud infrastructure, automatically synthesizing code into CloudFormation templates for standardized deployment | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html> <br> <https://docs.aws.amazon.com/apprunner/> <br> <https://docs.aws.amazon.com/codepipeline/> <br> <https://docs.aws.amazon.com/cdk/> |

### Week 4 Achievements:

* Understood the roles of Amplify Hosting, Cognito, API Gateway, Lambda, S3, DynamoDB, and Bedrock in the exercise-generation application model.
* Described the authentication and API request flow: the browser receives a token from Cognito, sends it to API Gateway, and valid requests reach the API Lambda function.
* Distinguished job creation requests through the API from direct browser-to-S3 file uploads using presigned URLs.
* Understood the separation between the API and processing Lambda functions and the job lifecycle in DynamoDB: awaiting upload → processing → completed.
* Learned how S3 events trigger processing, how Bedrock fits into question generation, and how results are stored in a separate output bucket.
* Understood frontend polling, job ownership checks in the API Lambda function, and result retrieval through time-limited URLs.
* Defined the initial lab scope and practice sequence before adding AI calls.
* Automated development environment provisioning using CloudFormation YAML templates and UserData bootstrap scripts (pre-installing Java JDK, Eclipse IDE with AWS Toolkit, and AWS CLI).
* Mastered remote environment execution: identified when to utilize local AWS Console (IAM permissions, RDS endpoint retrieval) versus the in-VPC Remote Desktop Windows instance (for private RDS connectivity and pre-configured CLI tools).
* Resolved Windows path and command execution issues by troubleshooting `'mysql' is not recognized` using `dir C:\mysql.exe /s /b` to locate binary paths.
* Analyzed the technical trade-offs between AWS Elastic Beanstalk (EC2-backed PaaS for customizable monoliths) and AWS App Runner (Serverless Container PaaS for microservices and modern APIs).
* Designed end-to-end CI/CD pipelines using AWS CodePipeline integrating GitHub, AWS CodeBuild (`buildspec.yml`), and deployment stages.
* Understood the paradigm shift of AWS CDK (Cloud Development Kit), writing infrastructure using standard programming languages (Python, TypeScript, Java) and synthesizing to CloudFormation templates.
