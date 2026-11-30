---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Deploy the Serverless Bookstore application end-to-end using AWS SAM (Infrastructure as Code), managing S3, DynamoDB, AWS Lambda, and API Gateway in template.yaml.
* Build CRUD Lambda functions (Python 3.13) and an automated image-resizing Lambda (Node.js 22.x with Sharp), and configure API Gateway with multipart/form-data and CORS support.
* Integrate user authentication using Amazon Cognito User Pool, implementing registration, email verification, and login APIs returning JWT tokens.
* Perform end-to-end testing via Postman and the S3-hosted React front-end, then clean up all AWS resources to prevent ongoing charges.
* Build and document the Lightsail host, VPC peering, and private Amazon RDS PostgreSQL setup for the Ownword Workshop.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Part 1: Serverless Deployment with AWS SAM – Setup & Front-end** <br>&emsp; + Install AWS SAM CLI, create IAM user sam-admin (AdministratorAccess), run aws configure, and initialize project fcaj-book-shop (Python 3.13) via sam init <br>&emsp; + Define S3 Bucket (FCAJBookShop) with Static website hosting and FCAJBookShopPolicy (s3:GetObject) in template.yaml, then deploy with sam deploy --guided <br>&emsp; + Clone the React front-end (FCAJ_Workshop-Serverless), install dependencies (npm install --force), build (npm run build), and upload build/ to S3 | 09/11/2026 | 09/11/2026 | <https://000080.awsfcaj.com/1-preparation/> <br> <https://000080.awsfcaj.com/4-config-static-web/> |
| 3 | - **Part 1 (cont.): Deploying DynamoDB & Lambda Functions** <br>&emsp; + Declare DynamoDB BooksTable (Partition key id, Sort key rv_id, LSI name-index, PAY_PER_REQUEST) in template.yaml and seed dynamoDB.json via aws dynamodb batch-write-item <br>&emsp; + Implement books_list.py (Scan via name-index and Query comments) and book_delete.py (delete DynamoDB items and cover images in S3) with least-privilege IAM policies <br>&emsp; + Deploy resize_image (Node.js 22.x, function.zip) triggered by S3 events on BookImageShop to resize images to 200x280px with Sharp and save to BookImageResizeShop | 10/11/2026 | 10/11/2026 | <https://000080.awsfcaj.com/3-deploy-lambda-function/> |
| 4 | - **Part 1 (cont.): API Gateway Configuration & End-to-End Testing** <br>&emsp; + Define REST API fcj-serverless-api supporting multipart/form-data with /books and /books/{id} resources; attach GET /books (books_list) and deploy to staging <br>&emsp; + Apply the 2-phase deployment workflow to add POST /books (book_create), DELETE /books/{id} (book_delete), and OPTIONS (MOCK) for CORS preflight handling <br>&emsp; + Test GET, multipart POST (with aws-logo.png), and DELETE in Postman; update APP_API_URL and isAdmin in React, rebuild to S3, and verify CRUD flows in the browser | 11/11/2026 | 11/11/2026 | <https://000080.awsfcaj.com/4-config-api-gw/> |
| 5 | - **Part 2: Authentication with Amazon Cognito – User Pool & Auth APIs** <br>&emsp; + Download SAM project fcaj-book-shop.zip, deploy backend infrastructure with sam deploy --guided, and upload the React front-end to S3 <br>&emsp; + Create Cognito User Pool cognito-fcaj-book-shop (Email sign-in), record Client ID/Client secret, and enable ALLOW_USER_PASSWORD_AUTH <br>&emsp; + Add Cognito parameters to template.yaml, build 3 auth Lambdas and API endpoints: register.py (HMAC-SHA256 SECRET_HASH, sign_up), confirm_user.py (confirm_sign_up), login.py (initiate_auth returning IdToken, AccessToken, RefreshToken), and deploy all 6 API methods | 12/11/2026 | 12/11/2026 | <https://000081.awsfcaj.com/1-preparation/> <br> <https://000081.awsfcaj.com/2-create-user-pool/> <br> <https://000081.awsfcaj.com/3-create-api-and-lambda-function/> |
| 6 | - **Part 2 (cont.): Front-end Auth Testing & Resource Cleanup** <br>&emsp; + Update the new API Gateway Invoke URL in src/config.js, rebuild the React app (npm run build), and sync to the S3 hosting bucket <br>&emsp; + Test the full auth lifecycle in the browser: register with Email, verify via the 6-digit email code on Verify Email, and sign in to unlock admin menus (Create new book, Management, Orders) <br>&emsp; + Delete the CloudFormation stack, S3 buckets, and Cognito User Pool to avoid ongoing AWS charges <br> - **Ownword Workshop Progress – Lightsail & Private RDS Setup:** <br>&emsp; + Provision the Singapore Lightsail Ubuntu 24.04 instance with static IPv4 and firewall rules, enable Lightsail VPC peering, deploy private RDS PostgreSQL 16 (`db.t4g.micro`, encrypted gp3, `verify-full` TLS), and document the full bootstrap steps in [5.4 Prepare Lightsail and private RDS](../../5-workshop/5.4-deploy/) | 13/11/2026 | 13/11/2026 | <https://000081.awsfcaj.com/4-test-front-end/> <br> <https://000081.awsfcaj.com/5-cleanup/> <br> [5.4 Prepare Lightsail and private RDS](../../5-workshop/5.4-deploy/) |

### Week 9 Achievements:

* **AWS SAM (IaC) Mastery**: Automated packaging and deployment of the complete Serverless stack (S3, DynamoDB, Lambda, API Gateway) via template.yaml and sam deploy, including 2-phase deployments to prevent CloudFormation conflicts.
* **Event-Driven APIs & Processing**: Implemented Python 3.13 CRUD Lambdas (books_list, book_delete, book_create) and Node.js 22.x image resizing (Sharp), integrated with API Gateway supporting multipart/form-data and CORS.
* **Amazon Cognito Security Integration**: Built complete registration (HMAC-SHA256 SECRET_HASH), email confirmation, and JWT-based login flows integrated seamlessly with the React front-end.
* **Verification & Cost Management**: Validated all CRUD and authentication workflows via Postman and the live browser UI, then cleaned up all provisioned AWS resources.
* **Ownword Workshop Progress**: Completed and tested [Prepare Lightsail and private RDS](../../5-workshop/5.4-deploy/), verifying Lightsail VPC peering and TLS-protected connectivity to private RDS PostgreSQL.
