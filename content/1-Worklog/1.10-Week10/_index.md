---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Configure a custom domain and SSL/TLS encryption for the Serverless application using Amazon Route 53, AWS Certificate Manager (ACM) in us-east-1, and Amazon CloudFront.
* Automate ACM certificate, CloudFront distribution, and Route 53 record provisioning using AWS SAM.
* Build an asynchronous order-processing workflow for the Serverless Bookstore using Amazon SQS, Amazon SNS, Amazon DynamoDB, and AWS Lambda.
* Verify the end-to-end checkout, email notification, and order management lifecycle, then clean up all AWS resources.
* Configure Cognito authentication, Google OAuth account linking, Bedrock/OpenRouter credentials, Ownword deployment, and CloudFront + WAF for the Ownword Workshop.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Part 1: SSL Setup for Serverless Application – Preparation & Route 53** <br>&emsp; + Redeploy backend via AWS SAM (sam validate, sam build, sam deploy --guided in ap-southeast-1) with Cognito Client ID and Client Secret <br>&emsp; + Install dependencies, build the React front-end (FCAJ_Workshop-Serverless), and upload build/ to the S3 hosting bucket <br>&emsp; + Register a domain or create a Route 53 Public Hosted Zone, then update the 4 NS records at the domain registrar | 16/11/2026 | 16/11/2026 | <https://000082.awsfcaj.com/> <br> <https://000082.awsfcaj.com/1-preparation/> |
| 3 | - **Part 1 (cont.): ACM SSL Certificate, CloudFront Distribution & Cleanup** <br>&emsp; + Request an RSA 2048 Public Certificate in ACM (us-east-1) for the root and wildcard domains, validated via Route 53 DNS records <br>&emsp; + Create a CloudFront Distribution pointing to the S3 Website Endpoint with Alternate domain names (CNAMEs), ACM SSL certificate, and Route 53 Alias records (A, AAAA) <br>&emsp; + Verify HTTPS access via the custom domain and clean up CloudFront, ACM, Route 53 records, and S3 buckets | 17/11/2026 | 17/11/2026 | <https://000082.awsfcaj.com/> <br> <https://000082.awsfcaj.com/5-cleanup/> |
| 4 | - **Part 2: Order Processing with SQS and SNS – Setup & Messaging** <br>&emsp; + Deploy fcaj-book-shop.zip in us-east-1, retrieve Managed-CachingOptimized Policy ID and Route 53 Hosted Zone ID, and enable FCAJCertificate, FCAJCloudFrontDistribution, and FCAJRoute53RecordSet in the SAM template <br>&emsp; + Configure isAdmin, APP_API_URL, and DEFAULT_REGION in React, then build and upload to S3 <br>&emsp; + Create SQS Standard Queue checkout-queue (test send/receive/delete) and SNS Topic order-notice with an Email Subscription | 18/11/2026 | 18/11/2026 | <https://000083.awsfcaj.com/1-preparation/> <br> <https://000083.awsfcaj.com/2-create-sqs-and-sns/> |
| 5 | - **Part 2 (cont.): DynamoDB OrdersTable & Order Processing Lambdas** <br>&emsp; + Define DynamoDB OrdersTable (Partition key id, Sort key book_id, PAY_PER_REQUEST) in template.yaml <br>&emsp; + Build 4 Lambda functions and API Gateway endpoints with CORS (OPTIONS): checkout_order.py (POST /order to SQS and SNS), order_management.py (GET /order combining Unprocessed SQS orders and Processed DynamoDB orders) <br>&emsp; + Implement handle_order.py (POST /order/handle writing to OrdersTable and deleting the SQS message) and delete_order.py (DELETE /order removing queued orders) using safe deployment updates | 19/11/2026 | 19/11/2026 | <https://000083.awsfcaj.com/3-create-api-lambda-function/> |
| 6 | - **Part 2 (cont.): End-to-End Testing & Resource Cleanup** <br>&emsp; + Access the HTTPS site, create sample books (Java, Let's Go), add items to cart, and trigger Checkout <br>&emsp; + Verify the order message in SQS Console, email alert from SNS, and Unprocessed status on the Orders page <br>&emsp; + Test Handle (persisting to OrdersTable, status Processed) and Delete (removing queued SQS messages), then delete the CloudFormation stack, SQS, SNS, DynamoDB, and S3 resources <br> - **Ownword Workshop Progress – Sign-in, App Deployment & CloudFront:** <br>&emsp; + Configure Amazon Cognito User Pool, Google OAuth with Pre sign-up account-linking Lambda, Amazon Bedrock/OpenRouter credentials, deploy Ownword behind Caddy on Lightsail, and connect CloudFront HTTPS with AWS WAF in [5.5 Configure sign-in, deploy Ownword and connect CloudFront](../../5-workshop/5.5-auth/) | 20/11/2026 | 20/11/2026 | <https://000083.awsfcaj.com/> <br> <https://000083.awsfcaj.com/5-cleanup/> <br> [5.5 Auth, Deploy & CloudFront](../../5-workshop/5.5-auth/) |

### Week 10 Achievements:

* **HTTPS Security with ACM & CloudFront**: Provisioned an SSL certificate in us-east-1, served the S3 static site through CloudFront with Route 53 custom domains, and automated the setup in AWS SAM.
* **Asynchronous Order Processing**: Integrated Amazon SQS for buffering pending orders and Amazon SNS for real-time email notifications into the Serverless Bookstore checkout flow.
* **Order Management APIs**: Deployed 4 Lambda functions (checkout_order, order_management, handle_order, delete_order) alongside DynamoDB OrdersTable and CORS-enabled API Gateway routes.
* **Verification & Resource Cleanup**: Validated the complete order lifecycle on the live HTTPS web app and cleaned up all provisioned AWS resources.
* **Ownword Workshop Progress**: Completed [Configure sign-in, deploy Ownword and connect CloudFront](../../5-workshop/5.5-auth/), enabling password + Google OAuth sign-in, AI model routing, and CloudFront HTTPS protected by AWS WAF.
