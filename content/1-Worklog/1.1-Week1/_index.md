---
title: "Week 1 Worklog"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Understand Amazon RDS relational database architecture (Multi-AZ, Read Replicas, automated backups) and connect it securely to a web application on Amazon EC2.
* Practice configuring a multi-AZ VPC, Security Groups, deploying a Node.js/PM2 web app, and performing DB Snapshot backup and restore.
* Learn High Availability and elastic scaling architecture with Elastic Load Balancing (ALB) and Amazon EC2 Auto Scaling Group.
* Test and evaluate scaling strategies including Manual, Scheduled, Dynamic, and Predictive Scaling, then clean up all resources.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Part 1: Getting Started with Amazon RDS – Overview & Networking** <br>&emsp; + Study Amazon RDS features (automated backups, patching, Multi-AZ, Read Replicas) and compare RDS with other AWS storage options <br>&emsp; + Configure a VPC, multi-AZ subnets, Security Groups for EC2 (ec2-sg) and RDS (rds-sg), and a DB Subnet Group | 14/09/2026 | 14/09/2026 | <https://000005.awsfcaj.com/1-introduce/> <br> <https://000005.awsfcaj.com/2-prerequiste/> |
| 3 | - **Part 1 (cont.): Deploying RDS, EC2, Web App & Backup** <br>&emsp; + Launch a Multi-AZ MySQL RDS instance (db.m5.large, 20 GiB gp3) in the DB Subnet Group with rds-sg and record its Endpoint and Port <br>&emsp; + Launch an Amazon Linux 2023 EC2 instance (t3.micro, kp-linux.pem, ec2-sg) in a Public Subnet, SSH via MobaXterm; install Git and MariaDB client, create database fcaj and table user, and run the Node.js/PM2 app on port 5000 <br>&emsp; + Practice creating a DB Snapshot, restoring a new database (fcaj-2), verifying connectivity, and cleaning up RDS, EC2, Security Groups, and VPC | 15/09/2026 | 15/09/2026 | <https://000005.awsfcaj.com/3-create-rds/> <br> <https://000005.awsfcaj.com/4-create-ec2/> <br> <https://000005.awsfcaj.com/5-deploy-app/> <br> <https://000005.awsfcaj.com/6-backup/> <br> <https://000005.awsfcaj.com/7-cleanup/> |
| 4 | - **Part 2: Auto Scaling Group – Overview & Infrastructure Prep** <br>&emsp; + Learn Amazon EC2 Auto Scaling, Elastic Load Balancing (ELB), Launch Templates, Target Groups, and scaling strategies (Manual, Dynamic, Scheduled, Predictive) <br>&emsp; + Set up tiered networking separating Web and Database layers; launch EC2 and RDS instances, seed data, deploy the Web server, and prepare metrics for Predictive Scaling | 16/09/2026 | 16/09/2026 | <https://000006.awsfcaj.com/1-introduction/> <br> <https://000006.awsfcaj.com/2-preparation/> |
| 5 | - **Part 2 (cont.): Launch Template, ALB & Auto Scaling Group** <br>&emsp; + Create an AMI (fcaj-ami) from the running EC2 instance and build a Launch Template (fcaj-template) for automated provisioning <br>&emsp; + Create a Target Group (fcaj-asg HTTP), configure an Application Load Balancer (ALB) across multiple AZs with Health checks, and test CRUD operations via the ALB DNS name <br>&emsp; + Create Auto Scaling Group (fcaj-asg, Desired: 1, Min: 1, Max: 3) across 3 public subnets attached to the Target Group, enable CloudWatch metrics, and set up SNS notifications (asg-topic) | 17/09/2026 | 17/09/2026 | <https://000006.awsfcaj.com/3-create-launch-template/> <br> <https://000006.awsfcaj.com/4-setup-load-balancer/> <br> <https://000006.awsfcaj.com/5-test/> <br> <https://000006.awsfcaj.com/6-create-auto-scaling-group/> |
| 6 | - **Part 2 (cont.): Testing Scaling Strategies & Cleanup** <br>&emsp; + Experiment with and evaluate scaling behavior across Manual, Scheduled, Dynamic (CPU/Request), and Predictive Scaling scenarios <br>&emsp; + Delete the Auto Scaling Group, Load Balancer, Launch Template, and terminate all EC2 and RDS instances | 18/09/2026 | 18/09/2026 | <https://000006.awsfcaj.com/7-test-solutions/> <br> <https://000006.awsfcaj.com/8-cleanup/> |

### Week 1 Achievements:

* **Amazon RDS Deployment & Administration**: Configured a multi-AZ VPC, deployed a Multi-AZ MySQL RDS instance secured with Security Groups, connected a Node.js/PM2 web app from EC2, and practiced DB Snapshot backup and restore.
* **High Availability & Auto Scaling Architecture**: Created an AMI, Launch Template, multi-AZ Application Load Balancer, and Auto Scaling Group integrated with CloudWatch Metrics and SNS alerts.
* **Scaling Strategies Mastery**: Tested and contrasted Manual, Scheduled, Dynamic, and Predictive Scaling behaviors, followed by complete resource cleanup.
