---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Xây dựng quy trình CI/CD tự động hóa triển khai cả Backend (AWS SAM) và Front-end (React trên S3) bằng AWS CodePipeline, CodeBuild và GitLab.
* Giám sát, gỡ lỗi ứng dụng Serverless bằng Amazon CloudWatch Logs, Custom Metrics và thiết lập cảnh báo tự động qua CloudWatch Alarm kết hợp SNS.
* Triển khai truy vết phân tán (Distributed Tracing) với AWS X-Ray SDK để đo lường và phân tích độ trễ từng dịch vụ hạ nguồn.
* Triển khai và viết hướng dẫn sao lưu RDS tự động lên S3 riêng tư, diễn tập khôi phục trong container cô lập và cảnh báo CloudWatch qua SNS mã hóa KMS cho Workshop Ownword.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Phần 1: CI/CD với AWS CodePipeline – Chuẩn bị & Backend Pipeline** <br>&emsp; + Tải mã nguồn SAM (fcj-book-store-sam-ws7.zip) và clone front-end (FCJ-Serverless-Workshop); tạo GitLab repo fcaj-book-store và đẩy mã nguồn backend lên nhánh main <br>&emsp; + Tạo 2 IAM role (FCAJCodePipelineDeployStageRole, FCAJCodeBuildRole) với quyền AdministratorAccess <br>&emsp; + Thiết lập FCAJBookStorePipeline trên CodePipeline: Source từ GitLab (FCAJBookStoreGitlabConnection), Build bằng CodeBuild (FCAJBookStoreBuildProject, buildspec.yml), Deploy qua CloudFormation (packaged.yaml) và lấy API Gateway Invoke URL | 23/11/2026 | 23/11/2026 | <https://000084.awsfcaj.com/1-preparation/> <br> <https://000084.awsfcaj.com/2-build-sam-pipeline/> |
| 3 | - **Phần 1 (tiếp): Front-end Pipeline, Kiểm thử & Dọn dẹp** <br>&emsp; + Tạo GitLab repo fcaj-book-store-frontend, cập nhật APP_API_URL trong src/config.js, thêm buildspec.yml (Node.js, yarn install, yarn build) và đẩy lên nhánh master <br>&emsp; + Tạo FCAJBookStoreFEPipeline kết nối GitLab, build bằng CodeBuild và deploy thư mục build/ lên S3 Hosting Bucket (Extract file before deploy) <br>&emsp; + Cập nhật Cognito Client ID/Secret vào template.yaml kích hoạt lại pipeline SAM; kiểm thử đăng ký, xác thực email, đăng nhập và CRUD sách (PythonCoding.jpeg) rồi dọn dẹp tài nguyên | 24/11/2026 | 24/11/2026 | <https://000084.awsfcaj.com/3-build-frontend-pipeline/> <br> <https://000084.awsfcaj.com/5-cleanup/> |
| 4 | - **Phần 2: Giám sát với CloudWatch & X-Ray – Chuẩn bị & CloudWatch Logs** <br>&emsp; + Triển khai backend fcaj-book-shop-000085.zip bằng sam build và sam deploy --guided tại us-east-1; nạp dữ liệu mẫu dynamoDB.json qua aws dynamodb batch-write-item <br>&emsp; + Gọi GET API trên Postman ghi nhận log thành công, sau đó cố tình sửa tên bảng từ Books thành Book trong books_list gây lỗi 500 Internal server error <br>&emsp; + Kiểm tra CloudWatch Logs (/aws/lambda/books_list) để phân tích ngoại lệ AccessDeniedException | 25/11/2026 | 25/11/2026 | <https://000085.awsfcaj.com/1-preparation/> <br> <https://000085.awsfcaj.com/2-cloudwatch-monitor/> |
| 5 | - **Phần 2 (tiếp): Custom Metric & CloudWatch Alarm** <br>&emsp; + Bổ sung boto3.client('cloudwatch') vào khối except của books_list để đẩy custom metric FailedConnectToDynamoDB (namespace BooksList_Lambda) qua put_metric_data <br>&emsp; + Cấp quyền cloudwatch:PutMetricData cho IAM execution role của Lambda và trực quan hóa chỉ số trên đồ thị CloudWatch Metrics <br>&emsp; + Tạo CloudWatch Alarm theo dõi FailedConnectToDynamoDB (ngưỡng >= 2) gửi thông báo qua SNS Topic fcj_cloudwatch_alarm_topic tới email; gửi 2 request lỗi từ Postman để kiểm chứng trạng thái In alarm | 26/11/2026 | 26/11/2026 | <https://000085.awsfcaj.com/2-cloudwatch-monitor/> |
| 6 | - **Phần 2 (tiếp): Truy vết phân tán với AWS X-Ray & Dọn dẹp** <br>&emsp; + Bật Active Tracing cho hàm book_delete trên AWS Console và kiểm thử xóa sách qua Postman để quan sát trace cơ bản <br>&emsp; + Cài đặt aws_xray_sdk trong requirements.txt và tích hợp patch_all() vào book_delete.py để đo lường các cuộc gọi SDK hạ nguồn <br>&emsp; + Deploy lại SAM, gọi DELETE trên Postman để phân tích độ trễ từng phân đoạn (Initialization, DynamoDB, S3, Overhead) và dọn dẹp CloudFormation stack, Alarm, SNS, Log Groups <br> - **Hoàn thiện Workshop Ownword – Sao lưu RDS & Giám sát:** <br>&emsp; + Cấp quyền chỉ đọc cho `ownword_backup`, tự động sao lưu `pg_dump` hằng ngày lên S3 riêng tư có versioning và kiểm tra SHA-256, diễn tập khôi phục vào container PostgreSQL cô lập và cấu hình CloudWatch Alarm (`BackupFresh`) gửi email qua SNS mã hóa KMS tại [5.6 Sao lưu RDS và cấu hình giám sát](../../5-workshop/5.6-operations/) | 27/11/2026 | 27/11/2026 | <https://000085.awsfcaj.com/> <br> [5.6 Sao lưu RDS và cấu hình giám sát](../../5-workshop/5.6-operations/) |

### Kết quả đạt được tuần 11:

* **Tự động hóa CI/CD hoàn chỉnh**: Vận hành thành công 2 pipeline độc lập (FCAJBookStorePipeline cho Backend SAM và FCAJBookStoreFEPipeline cho React S3 Hosting) tự động build và deploy khi có commit mới trên GitLab.
* **Nâng cao khả năng quan sát hệ thống (Observability)**: Sử dụng thành thạo CloudWatch Logs để truy vết lỗi Lambda, tạo Custom Metric theo dõi lỗi kết nối DynamoDB và thiết lập cảnh báo tự động qua SNS Email.
* **Phân tích hiệu năng với AWS X-Ray**: Áp dụng aws_xray_sdk (patch_all) để bóc tách và đánh giá thời gian xử lý chi tiết giữa Lambda, DynamoDB và S3.
* **Tiến độ Workshop Ownword**: Hoàn thiện chương [Sao lưu RDS và cấu hình giám sát](../../5-workshop/5.6-operations/), xác thực toàn vẹn bản sao lưu trên S3, khôi phục thử trong container cô lập và kiểm tra cảnh báo SNS mã hóa KMS.
