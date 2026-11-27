---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Explore and apply AWS AI services—Amazon Polly, Amazon Rekognition, and Amazon Lex—to add speech synthesis, computer vision, and conversational capabilities to cloud applications.
* Build event-driven visual recognition and serverless chatbot fulfillment workflows integrating Cognito, S3, API Gateway, Lambda, and DynamoDB.
* Understand distributed workflow orchestration with AWS Step Functions, including state machines, conditional branching, human-in-the-loop callbacks, error handling, and parallel execution.
* Practice defining, deploying, and automating serverless workflows as Infrastructure as Code using AWS SAM and Amazon States Language (ASL).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Topic 1: AWS AI Services (DevAx – Migrating the Monolith)** <br> - **Amazon Polly:** <br>&emsp; + Seed sample trip data into DynamoDB and explore text-to-speech synthesis, custom pronunciation via Lexicons, and SSML vocal controls <br>&emsp; + Generate speech and Speech Marks (word and viseme timing metadata) via AWS CLI, and integrate the Java SDK to synchronize text display with audio playback <br> - **Amazon Rekognition (Object & Facial Recognition):** <br>&emsp; + Provision Cognito Identity Pool, DynamoDB, S3 buckets, Rekognition face collection, and IAM policies <br>&emsp; + Host the web app on S3 to test real-time object detection (Object Scanner) and facial indexing/matching (Face Scanner) | 26/10/2026 | 26/10/2026 | <https://000056.awsfcaj.com/1-adding-speech-using-aws-polly/> <br> <https://000056.awsfcaj.com/2-adding-object-recognition-using-aws-rekognition/> |
| 3 | - **Topic 1 (cont.): People Finder & Amazon Lex Chatbot** <br> - **Event-Driven People Finder:** <br>&emsp; + Deploy a Java Lambda image processor triggered by S3 uploads (with CORS) to automatically analyze faces and emotions via Rekognition and update status in DynamoDB <br> - **Amazon Lex (TravelBuddy Chatbot):** <br>&emsp; + Deploy TravelBuddy microservices with CloudFormation/SAM, generate API Gateway JavaScript SDKs, and host the SPA frontend on S3 with Cognito <br>&emsp; + Design and enhance the flight-checking chatbot with intents, city/date slots, varied utterances, and voice testing <br>&emsp; + Connect a Node.js Lambda fulfillment handler querying DynamoDB, publish the production alias, and verify end-to-end chat on the web app | 27/10/2026 | 27/10/2026 | <https://000056.awsfcaj.com/2-adding-object-recognition-using-aws-rekognition/> <br> <https://000056.awsfcaj.com/3-adding-chat-bot-using-amazon-lex/> |
| 4 | - **Topic 2: Workflow Orchestration with AWS Step Functions** <br> - **Introduction & Architecture:** <br>&emsp; + Learn workflow orchestration concepts (centralized tracking, retries, error handling, parallel execution) through a banking account-application processing scenario <br> - **Environment & Sample Services Preparation:** <br>&emsp; + Build and deploy 6 Node.js Lambda functions (submission, flagging, search, approval, rejection, data checking) and a DynamoDB table via AWS SAM in CloudShell <br>&emsp; + Test individual microservices independently to validate name and address rules | 28/10/2026 | 28/10/2026 | <https://000047.awsfcaj.com/> <br> <https://000047.awsfcaj.com/2-preparation/> |
| 5 | - **Topic 2 (cont.): Orchestrating & Improving the Workflow** <br> - **Service Orchestration:** <br>&emsp; + Define a Standard State Machine in ASL via AWS SAM with IAM roles authorizing Lambda Task invocations <br>&emsp; + Preserve original application payloads with ResultPath and route flagged vs. valid applications using a Choice state <br> - **Workflow Improvements:** <br>&emsp; + Trigger state machine executions directly from the application submission Lambda <br>&emsp; + Implement the Callback pattern (waitForTaskToken) to pause for manual reviewer decisions and resume upon approval or rejection, connecting real Approve and Reject Lambda tasks | 29/10/2026 | 29/10/2026 | <https://000047.awsfcaj.com/3-orchestration/> <br> <https://000047.awsfcaj.com/4-improve-workflow/> |
| 6 | - **Topic 2 (cont.): Error Handling & Parallel Execution** <br> - **Resilient Error Handling:** <br>&emsp; + Configure Retry policies on Lambda tasks for transient service errors <br>&emsp; + Add Catch blocks for unprocessable data exceptions to capture error details and route gracefully to a flagging task instead of failing the workflow <br> - **Parallel Processing:** <br>&emsp; + Refactor sequential name and address validations into a Parallel state running concurrently and aggregating results for downstream Choice evaluation | 30/10/2026 | 30/10/2026 | <https://000047.awsfcaj.com/5-error-handling/> <br> <https://000047.awsfcaj.com/> |

### Week 7 Achievements:

* **AWS AI Services Integration**: Applied Amazon Polly (Lexicons, SSML, Speech Marks, Java SDK), Amazon Rekognition (object detection, facial recognition, event-driven emotion analysis), and Amazon Lex (intents, slots, Lambda fulfillment) to build intelligent cloud features.
* **Event-Driven & Serverless Apps**: Deployed end-to-end serverless applications combining S3, Cognito, API Gateway, Lambda, and DynamoDB for both real-time visual recognition (People Finder) and conversational flight search (TravelBuddy).
* **Step Functions Orchestration**: Built and deployed a Standard State Machine using AWS SAM and ASL to coordinate banking account-application microservices with proper IAM permissions, ResultPath data preservation, and Choice branching.
* **Human-in-the-Loop Workflows**: Implemented asynchronous pause-and-resume orchestration using the Step Functions Callback pattern (waitForTaskToken) integrated with DynamoDB for manual application review.
* **Fault Tolerance & Concurrency**: Strengthened workflow reliability and performance with Retry policies for transient errors, Catch blocks for application exceptions, and Parallel states for concurrent data validation.
