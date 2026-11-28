---
title: "Worklog Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Nắm vững kiến trúc cơ sở dữ liệu quan hệ Amazon RDS (Multi-AZ, Read Replicas, sao lưu tự động) và kết nối an toàn với ứng dụng web chạy trên Amazon EC2.
* Thực hành thiết lập hạ tầng mạng VPC đa Availability Zone, Security Groups, triển khai ứng dụng Node.js/PM2 và thực hiện sao lưu, khôi phục DB Snapshot.
* Tìm hiểu kiến trúc High Availability và tự động co giãn với Elastic Load Balancing (ALB) và Amazon EC2 Auto Scaling Group.
* Thực nghiệm và đánh giá các chiến lược scaling gồm Manual, Scheduled, Dynamic và Predictive Scaling, sau đó dọn dẹp tài nguyên.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Phần 1: Bắt đầu với Amazon RDS – Tổng quan & Hạ tầng mạng** <br>&emsp; + Tìm hiểu tổng quan Amazon RDS (tự động sao lưu, vá lỗi, Multi-AZ, Read Replicas) và so sánh với các giải pháp lưu trữ khác trên AWS <br>&emsp; + Cấu hình VPC, Subnet trên nhiều Availability Zone, tạo Security Group cho EC2 (ec2-sg) và RDS (rds-sg) cùng DB Subnet Group | 14/09/2026 | 14/09/2026 | <https://000005.awsfcaj.com/1-introduce/> <br> <https://000005.awsfcaj.com/2-prerequiste/> |
| 3 | - **Phần 1 (tiếp): Triển khai RDS, EC2, Ứng dụng Web & Backup** <br>&emsp; + Khởi tạo RDS MySQL Multi-AZ (db.m5.large, gp3 20 GiB) trong DB Subnet Group với rds-sg và lấy Endpoint/Port <br>&emsp; + Tạo EC2 Amazon Linux 2023 (t3.micro, kp-linux.pem, ec2-sg) trong Public Subnet, SSH qua MobaXterm; cài Git, MariaDB client, tạo DB fcaj, bảng user và chạy ứng dụng Node.js/PM2 cổng 5000 <br>&emsp; + Thực hành tạo DB Snapshot, khôi phục DB mới (fcaj-2), kiểm tra kết nối và dọn dẹp tài nguyên RDS, EC2, Security Group, VPC | 15/09/2026 | 15/09/2026 | <https://000005.awsfcaj.com/3-create-rds/> <br> <https://000005.awsfcaj.com/4-create-ec2/> <br> <https://000005.awsfcaj.com/5-deploy-app/> <br> <https://000005.awsfcaj.com/6-backup/> <br> <https://000005.awsfcaj.com/7-cleanup/> |
| 4 | - **Phần 2: Auto Scaling Group – Tổng quan & Chuẩn bị hạ tầng** <br>&emsp; + Tìm hiểu Amazon EC2 Auto Scaling, Elastic Load Balancing (ELB), Launch Templates, Target Groups và các chiến lược scaling (Manual, Dynamic, Scheduled, Predictive) <br>&emsp; + Cấu hình mạng phân tầng tách riêng Web và Database; tạo EC2, RDS, nạp dữ liệu, triển khai Web server và chuẩn bị metrics cho Predictive Scaling | 16/09/2026 | 16/09/2026 | <https://000006.awsfcaj.com/1-introduction/> <br> <https://000006.awsfcaj.com/2-preparation/> |
| 5 | - **Phần 2 (tiếp): Launch Template, ALB & Auto Scaling Group** <br>&emsp; + Tạo AMI (fcaj-ami) từ EC2 đang chạy và khởi tạo Launch Template (fcaj-template) phục vụ nhân bản tự động <br>&emsp; + Tạo Target Group (fcaj-asg HTTP), thiết lập Application Load Balancer (ALB) phân phối tải đa AZ kèm Health checks và kiểm thử CRUD qua DNS của ALB <br>&emsp; + Tạo Auto Scaling Group (fcaj-asg, Desired: 1, Min: 1, Max: 3) trên 3 public subnets gắn vào Target Group, bật CloudWatch metrics và thông báo SNS (asg-topic) | 17/09/2026 | 17/09/2026 | <https://000006.awsfcaj.com/3-create-launch-template/> <br> <https://000006.awsfcaj.com/4-setup-load-balancer/> <br> <https://000006.awsfcaj.com/5-test/> <br> <https://000006.awsfcaj.com/6-create-auto-scaling-group/> |
| 6 | - **Phần 2 (tiếp): Kiểm thử chiến lược Scaling & Dọn dẹp tài nguyên** <br>&emsp; + Thực nghiệm và đánh giá hành vi co giãn của hệ thống theo các kịch bản Manual, Scheduled, Dynamic (CPU/Request) và Predictive Scaling <br>&emsp; + Hủy Auto Scaling Group, xóa Load Balancer, Launch Template và chấm dứt toàn bộ EC2, RDS để giải phóng tài nguyên | 18/09/2026 | 18/09/2026 | <https://000006.awsfcaj.com/7-test-solutions/> <br> <https://000006.awsfcaj.com/8-cleanup/> |

### Kết quả đạt được tuần 1:

* **Triển khai và quản trị Amazon RDS**: Thiết lập thành công hạ tầng VPC đa AZ, khởi tạo RDS MySQL Multi-AZ bảo mật qua Security Group, kết nối ứng dụng Node.js/PM2 từ EC2 và thực hành sao lưu, khôi phục từ DB Snapshot.
* **Xây dựng hệ thống High Availability & Auto Scaling**: Tạo thành công AMI, Launch Template, Application Load Balancer phân tải đa AZ và Auto Scaling Group tích hợp CloudWatch Metrics cùng thông báo SNS.
* **Làm chủ các chiến lược co giãn**: Kiểm thử và phân biệt rõ cơ chế hoạt động của Manual, Scheduled, Dynamic và Predictive Scaling, đồng thời dọn dẹp sạch tài nguyên sau thực hành.
