---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Chuyển đổi ứng dụng Java nguyên khối (Monolith) lên AWS Elastic Beanstalk với quy trình CI/CD tự động và triển khai Windows Service bằng AWS CodeDeploy.
* Xây dựng, kiểm thử và tự động hóa triển khai các Serverless Microservices dựa trên AWS Lambda, S3 Trigger, AWS SAM và AWS CodeStar.
* Áp dụng mô hình Polyglot Persistence để tách dữ liệu sang NoSQL Amazon DynamoDB và xuất bản API truy vấn qua Amazon API Gateway.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Phần 1: Migrating the Monolith – Hạ tầng & CI/CD TravelBuddy** <br>&emsp; + Triển khai hạ tầng VPC, RDS MySQL và máy ảo Windows bằng CloudFormation (Module2.template.yaml) cùng khóa KPforDevAxInstances.PEM <br>&emsp; + Tạo dự án AWS CodeStar (Java Spring trên Elastic Beanstalk), cấp Git Credentials cho CodeCommit và clone mã nguồn về Eclipse qua AWS Toolkit <br>&emsp; + Chuyển nhánh new-implementation, thay mã nguồn TravelBuddy, cập nhật kết nối RDS, Security Group và S3 cache cho CodeBuild để tự động build và deploy lên Elastic Beanstalk | 12/10/2026 | 12/10/2026 | <https://000051.awsfcaj.com/1-prerequisites/> <br> <https://000051.awsfcaj.com/2-configure-release-automation/> <br> <https://000051.awsfcaj.com/3-automate-application-deployment/> |
| 3 | - **Phần 1 (tiếp): Triển khai & Giám sát Windows Service với CodeDeploy** <br>&emsp; + Khởi tạo 2 máy ảo Windows Server EC2 cài sẵn CodeDeploy Agent thông qua User Data PowerShell script <br>&emsp; + Tạo ứng dụng, Deployment Group HeartbeatInstances, S3 bucket lưu artifact, cấu hình appspec.yml và dùng AWS CLI đẩy gói dịch vụ Heartbeat để triển khai đồng loạt <br>&emsp; + Theo dõi quá trình phát hành tuần tự OneAtATime và các sự kiện vòng đời (Lifecycle Events) trên CodeDeploy Console | 13/10/2026 | 13/10/2026 | <https://000051.awsfcaj.com/4-deploy-windows-service/> <br> <https://000051.awsfcaj.com/5-monitor-service/> |
| 4 | - **Phần 2: Create A Microservice – Môi trường & Lambda S3 Trigger** <br>&emsp; + Triển khai CloudFormation (Module3.template.yaml), kết nối RDP, cấu hình AWS CLI profile aws-lab-env, Eclipse IDE và tạo 2 S3 bucket lưu mã nguồn cùng ảnh tải lên <br>&emsp; + Khởi tạo hàm Lambda Java TestLambda qua AWS Toolkit, viết kiểm thử đơn vị JUnit, triển khai lên AWS Lambda, gắn S3 Trigger cho tiền tố uploads/ và kiểm tra CloudWatch Logs | 14/10/2026 | 14/10/2026 | <https://000052.awsfcaj.com/1-prerequisites/> <br> <https://000052.awsfcaj.com/2-create-serverless-microservices/> |
| 5 | - **Phần 2 (tiếp): Mở rộng Microservice với SAM & Điều phối CodeStar** <br>&emsp; + Nâng cấp ImageManager kiểm tra content-type, xóa tệp không hợp lệ và tạo thumbnail 100x100 vào thư mục processed/ cho ảnh JPEG <br>&emsp; + Tự động hóa đóng gói và triển khai bằng AWS SAM (template.yaml), Maven, CloudFormation package/deploy và cấp quyền S3 trigger qua AWS CLI <br>&emsp; + Tạo dự án CodeStar dev-flight-svc (Lambda + Java Spring), tích hợp mã nguồn FlightSpecials, bổ sung IAM kết nối VPC, cập nhật swagger.yml và push lên CodeCommit để triển khai lên API Gateway | 15/10/2026 | 15/10/2026 | <https://000052.awsfcaj.com/3-extending-serverless-microservices/> <br> <https://000052.awsfcaj.com/4-use-codestar-orchestration/> |
| 6 | - **Phần 3: Refactor Your Data & Workflows – DynamoDB & API Truy vấn** <br>&emsp; + Tìm hiểu tách dữ liệu từ RDS MySQL sang NoSQL DynamoDB theo nguyên lý Polyglot Persistence và tổng quan AWS Step Functions <br>&emsp; + Tạo bảng DynamoDB TravelBuddyTripSectors (Partition Key date, Sort Key originCity), tạo GSI theo originCity và nạp dữ liệu mẫu bằng populate_tripsector.sh <br>&emsp; + Tạo dự án CodeStar dev-tripsearch (TripSearchFromCity), thiết lập biến môi trường bảng DynamoDB, kiểm thử JUnit, cập nhật swagger.yml, gắn IAM policy và triển khai API truy vấn /trips và /tripsfromcity/{originCity} qua API Gateway | 16/10/2026 | 16/10/2026 | <https://000053.awsfcaj.com/3-create-scan-query-microservice/> <br> <https://000053.awsfcaj.com/4-automate-microservice/> <br> <https://000053.awsfcaj.com/5-create-microservice-api/> |

### Kết quả đạt được tuần 5:

* **Chuyển đổi ứng dụng Monolith & Tự động hóa triển khai**: Đưa thành công ứng dụng TravelBuddy lên AWS Elastic Beanstalk qua pipeline CodeStar/CodeCommit/CodeBuild và triển khai Windows Service đồng loạt bằng AWS CodeDeploy theo cơ chế OneAtATime.
* **Xây dựng Serverless Microservices hướng sự kiện**: Phát triển và kiểm thử các hàm Lambda Java (TestLambda, ImageManager xử lý ảnh thumbnail), tự động hóa hạ tầng qua AWS SAM và điều phối CI/CD bằng CodeStar tích hợp API Gateway.
* **Tách dữ liệu sang NoSQL DynamoDB**: Thiết kế bảng TravelBuddyTripSectors kèm Global Secondary Index (GSI), nạp dữ liệu mẫu và xuất bản thành công API microservice truy vấn dữ liệu chuyến bay qua API Gateway.
