---
title: "Blog 1"
date: 2026-11-18
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AMPLIFY, COGNITO, LAMBDA, S3: HOW DO THEY CONNECT?

When learning AWS, one of the most important foundations is understanding how data actually flows between services in a real-world application. This blog walks through a practical serverless AI scenario, such as a teacher uploading a short text document so the system can generate questions with AI and display the results, to break down how AWS Amplify, Amazon Cognito, Amazon API Gateway, AWS Lambda, Amazon S3, Amazon DynamoDB, and Amazon Bedrock work together end to end.

Key points to know:

* **AWS Amplify (Frontend Hosting):** When a user opens the website in their browser, Amplify Hosting serves the frontend assets (login page, file upload button, and result display UI) directly to the client.
* **Amazon Cognito User Pool (Authentication):** Handles user sign-in and identity verification, issuing authentication tokens so only authorized users can call protected backend APIs.
* **Amazon API Gateway (API Routing & Authorization):** Acts as the entry point for browser requests, validating Cognito tokens and forwarding traffic via Proxy Integration to the backend compute layer.
* **AWS Lambda & Amazon Bedrock (AI Processing):** Lambda executes the backend business logic and connects to Amazon Bedrock (including Amazon Bedrock AgentCore Runtime) to process uploaded content and generate AI-driven outputs.
* **Amazon S3 & Amazon DynamoDB (Storage & State):** Amazon S3 stores uploaded documents and architecture artifacts, while Amazon DynamoDB persists structured metadata and agent execution state before results are returned to the browser.

Understanding this end-to-end request lifecycle makes it much easier to design, debug, and secure full-stack serverless AI applications on AWS without treating each service in isolation.

![Blog 1 - Amplify, Cognito, Lambda, S3](/images/3-BlogsPosted/blog1.jpg)

**Link:** [AWS Study Group VN - Facebook Post](https://www.facebook.com/share/p/1Cdgwg4tB9/)

**Guide / Reference:**
* [AWS Amplify Documentation](https://docs.aws.amazon.com/amplify/)
* [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/)
* [Amazon Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
