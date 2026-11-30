---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Hiểu vai trò và cách kết nối các dịch vụ AWS trong luồng tạo bài tập từ tệp văn bản.
* Nắm được luồng xác thực, tạo công việc, tải tệp trực tiếp lên S3 và xử lý theo sự kiện.
* Tìm hiểu cách theo dõi trạng thái, kiểm tra quyền sở hữu công việc và truy xuất kết quả.
* Xác định lộ trình thực hành: hoàn thiện luồng tải tệp, ghi trạng thái và xem kết quả trước khi tích hợp AI.
* Tự động hóa khởi tạo môi trường máy ảo phát triển qua CloudFormation (IaC), kết nối Remote Desktop trong VPC và xử lý sự cố môi trường dòng lệnh.
* So sánh các dịch vụ PaaS (Elastic Beanstalk vs. App Runner), nắm vững quy trình tự động hóa CI/CD với AWS CodePipeline và tìm hiểu mô hình IaC hiện đại với AWS CDK.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc ứng dụng tạo bài tập trên AWS: <br>&emsp; + Vai trò của Amplify Hosting trong việc phục vụ giao diện cho trình duyệt <br>&emsp; + Luồng đăng nhập qua Amazon Cognito và nhận token <br>&emsp; + Cách trình duyệt đính kèm token khi gọi API <br>&emsp; + Vai trò của JWT authorizer trên API Gateway trong việc kiểm tra token trước khi chuyển yêu cầu đến Lambda API | 05/10/2026 | 05/10/2026 | Nội dung tự tổng hợp về luồng ứng dụng |
| 3 | - Phân tích luồng tạo công việc và tải tài liệu: <br>&emsp; + Trình duyệt gửi tên tệp và yêu cầu tạo công việc qua API Gateway đến Lambda API <br>&emsp; + Lambda API tạo mã công việc, ghi người tạo, vị trí tệp và trạng thái “chờ tải lên” vào DynamoDB <br>&emsp; + Tạo và trả URL tải lên S3 có thời hạn (presigned URL) <br>&emsp; + Trình duyệt tải nội dung tệp trực tiếp lên S3 bằng URL được cấp | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html> |
| 4 | - Tìm hiểu xử lý tài liệu theo sự kiện và truy xuất kết quả: <br>&emsp; + S3 thông báo tệp mới để kích hoạt Lambda xử lý khi đã cấu hình sự kiện và quyền cần thiết <br>&emsp; + Lambda đọc tệp, cập nhật trạng thái “đang xử lý”, gọi Amazon Bedrock để tạo câu hỏi, lưu kết quả vào bucket S3 đầu ra riêng và cập nhật “hoàn tất” trong DynamoDB <br>&emsp; + Giao diện định kỳ gọi API để kiểm tra trạng thái; Lambda API kiểm tra quyền sở hữu trước khi trả URL xem kết quả có thời hạn <br>&emsp; + Lên kế hoạch lab theo thứ tự: tải tệp → ghi trạng thái → xem kết quả → tích hợp AI | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html> |
| 5 | - Chuẩn bị môi trường máy ảo & Tự động hóa hạ tầng với CloudFormation: <br>&emsp; + Tạo EC2 Key Pair bảo mật để quản lý quyền truy cập và giải mã mật khẩu Windows Administrator <br>&emsp; + Tự động hóa hạ tầng bằng CloudFormation (IaC): khởi tạo Stack từ template YAML, tự động thực thi script UserData khi máy ảo khởi động để cài đặt Java JDK, Eclipse IDE tích hợp AWS Toolkit và AWS CLI <br>&emsp; + Kết nối Remote Desktop (.rdp) tới máy ảo EC2 Windows (DevAxWindowsHost); phân định môi trường thao tác: thực hiện quản trị trên AWS Console (cấp quyền IAM cho awsstudent, lấy RDS Endpoint) ở máy thật, trong khi toàn bộ lệnh CMD (`aws configure`, `mysql -u root`...) bắt buộc chạy trong máy ảo Remote Desktop do thuộc mạng nội bộ VPC có kết nối tới RDS và đầy đủ công cụ <br>&emsp; + Khắc phục sự cố môi trường dòng lệnh: xử lý lỗi `'mysql' is not recognized` bằng lệnh `dir C:\mysql.exe /s /b` để định vị đường dẫn thực thi và gọi trực tiếp binary hoặc bổ sung vào biến môi trường PATH của Windows | 08/10/2026 | 08/10/2026 | <https://000050.awsfcaj.com/2-prepare/2.1-createkeypair/> <br> <https://000050.awsfcaj.com/2-prepare/2.2-createstack/> <br> <https://000050.awsfcaj.com/2-prepare/2.3-connectvirtualmachine/> |
| 6 | - Nền tảng triển khai ứng dụng (PaaS), Tự động hóa CI/CD & AWS CDK: <br>&emsp; + So sánh dịch vụ PaaS trên AWS: AWS Elastic Beanstalk (triển khai trên EC2, tùy biến sâu OS/runtime, phù hợp ứng dụng Monolith lớn) vs. AWS App Runner (nền tảng Container Serverless, build tự động từ GitHub/Docker, scale theo giây, tối ưu cho Microservices và API hiện đại) <br>&emsp; + Xây dựng quy trình CI/CD tự động với AWS CodePipeline: luồng pipeline khép kín gồm Source (kết nối repo GitHub) $\rightarrow$ Build (AWS CodeBuild kiểm thử và đóng gói theo `buildspec.yml`) $\rightarrow$ Deploy (tự động đẩy bản phát hành lên Elastic Beanstalk hoặc EC2) <br>&emsp; + Tìm hiểu AWS Cloud Development Kit (CDK): công cụ IaC thế hệ mới cho phép định nghĩa hạ tầng đám mây bằng ngôn ngữ lập trình bậc cao (TypeScript, Python, Java...), tự động biên dịch thành CloudFormation template để triển khai | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html> <br> <https://docs.aws.amazon.com/apprunner/> <br> <https://docs.aws.amazon.com/codepipeline/> <br> <https://docs.aws.amazon.com/cdk/> |

### Kết quả đạt được tuần 4:

* Hiểu vai trò của Amplify Hosting, Cognito, API Gateway, Lambda, S3, DynamoDB và Bedrock trong mô hình ứng dụng tạo bài tập.
* Mô tả được luồng xác thực và gọi API: trình duyệt nhận token từ Cognito, gửi token đến API Gateway và yêu cầu hợp lệ được chuyển đến Lambda API.
* Phân biệt được luồng yêu cầu tạo công việc qua API với luồng tải nội dung tệp trực tiếp từ trình duyệt lên S3 bằng presigned URL.
* Hiểu cách tách Lambda API và Lambda xử lý, cùng vòng đời công việc trong DynamoDB: chờ tải lên → đang xử lý → hoàn tất.
* Nắm được cơ chế S3 kích hoạt xử lý theo sự kiện, vai trò của Bedrock trong bước tạo câu hỏi và cách lưu kết quả vào bucket đầu ra riêng.
* Hiểu cách giao diện hỏi tiến độ định kỳ, kiểm tra quyền sở hữu công việc tại Lambda API và lấy kết quả qua URL có thời hạn.
* Xác định được phạm vi lab ban đầu và thứ tự thực hành trước khi bổ sung bước gọi AI.
* Tự động hóa triển khai môi trường máy ảo phát triển thông qua CloudFormation YAML và script UserData (tự động cài đặt Java JDK, Eclipse IDE tích hợp AWS Toolkit và AWS CLI).
* Phân định chính xác môi trường thực thi: sử dụng AWS Console trên máy thật cho các thao tác quản trị (phân quyền IAM cho awsstudent, tra cứu RDS Endpoint), kết hợp máy ảo Remote Desktop trong mạng nội bộ VPC để chạy lệnh dòng lệnh với kết nối bảo mật tới RDS.
* Khắc phục hiệu quả lỗi biến môi trường `'mysql' is not recognized` trên Windows bằng kỹ thuật truy tìm file thực thi `dir C:\mysql.exe /s /b` và cấu hình PATH.
* Đánh giá chi tiết ưu nhược điểm của AWS Elastic Beanstalk (PaaS chạy trên EC2 tùy biến sâu cho Monolith) và AWS App Runner (PaaS Container Serverless co giãn nhanh cho Microservices).
* Nắm vững kiến trúc triển khai liên tục CI/CD với AWS CodePipeline qua các giai đoạn Source (GitHub), Build (CodeBuild với `buildspec.yml`) và Deploy tự động.
* Tiếp cận phương pháp luận IaC hiện đại với AWS CDK, sử dụng ngôn ngữ lập trình bậc cao (Python, TypeScript, Java) để kiến tạo hạ tầng AWS được biên dịch tự động ra CloudFormation.
