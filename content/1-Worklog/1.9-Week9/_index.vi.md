---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Triển khai hoàn chỉnh ứng dụng Serverless Bookstore bằng AWS SAM (Infrastructure as Code), quản lý đồng bộ S3, DynamoDB, AWS Lambda và API Gateway trong template.yaml.
* Xây dựng các hàm Lambda xử lý CRUD (Python 3.13) và thu nhỏ ảnh tự động (Node.js 22.x với Sharp), cấu hình API Gateway hỗ trợ multipart/form-data và CORS.
* Tích hợp xác thực người dùng với Amazon Cognito User Pool, xây dựng các API đăng ký, xác minh email và đăng nhập trả về JWT tokens.
* Kiểm thử toàn trình bằng Postman và giao diện React trên S3, sau đó dọn dẹp tài nguyên AWS để tối ưu chi phí.
* Triển khai và viết hướng dẫn cấu hình Lightsail, VPC peering và Amazon RDS PostgreSQL riêng tư cho Workshop Ownword.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Phần 1: Triển khai ứng dụng Serverless với AWS SAM – Chuẩn bị & Front-end** <br>&emsp; + Cài đặt AWS SAM CLI, tạo IAM user sam-admin (AdministratorAccess), cấu hình aws configure và khởi tạo dự án fcaj-book-shop (Python 3.13) bằng sam init <br>&emsp; + Khai báo S3 Bucket (FCAJBookShop) bật Static website hosting và FCAJBookShopPolicy (s3:GetObject) trong template.yaml, triển khai bằng sam deploy --guided <br>&emsp; + Clone mã nguồn React (FCAJ_Workshop-Serverless), cài đặt thư viện (npm install --force), build (npm run build) và tải thư mục build/ lên S3 | 09/11/2026 | 09/11/2026 | <https://000080.awsfcaj.com/1-preparation/> <br> <https://000080.awsfcaj.com/4-config-static-web/> |
| 3 | - **Phần 1 (tiếp): Triển khai DynamoDB & Lambda Functions** <br>&emsp; + Khai báo bảng DynamoDB BooksTable (Partition key id, Sort key rv_id, LSI name-index, PAY_PER_REQUEST) trong template.yaml và nạp dữ liệu mẫu dynamoDB.json qua aws dynamodb batch-write-item <br>&emsp; + Viết hàm books_list.py (Scan qua name-index và Query bình luận) và book_delete.py (xóa mục DynamoDB kèm ảnh bìa trên S3) với quyền IAM tương ứng <br>&emsp; + Triển khai hàm resize_image (Node.js 22.x, function.zip) kích hoạt tự động theo sự kiện S3 từ BookImageShop, thu nhỏ ảnh 200x280px bằng Sharp sang BookImageResizeShop | 10/11/2026 | 10/11/2026 | <https://000080.awsfcaj.com/3-deploy-lambda-function/> |
| 4 | - **Phần 1 (tiếp): Cấu hình API Gateway & Kiểm thử toàn trình** <br>&emsp; + Khai báo REST API fcj-serverless-api hỗ trợ multipart/form-data cùng các nhánh /books và /books/{id}; gắn GET /books (books_list) và triển khai stage staging <br>&emsp; + Áp dụng quy trình triển khai 2 pha để bổ sung POST /books (book_create), DELETE /books/{id} (book_delete) và OPTIONS (MOCK) xử lý CORS preflight <br>&emsp; + Kiểm thử GET, POST form-data (kèm aws-logo.png) và DELETE trên Postman; cập nhật APP_API_URL, bật isAdmin trong React, build lại lên S3 và kiểm thử CRUD trên trình duyệt | 11/11/2026 | 11/11/2026 | <https://000080.awsfcaj.com/4-config-api-gw/> |
| 5 | - **Phần 2: Xác thực với Amazon Cognito – User Pool & Lambda Auth APIs** <br>&emsp; + Tải dự án SAM fcaj-book-shop.zip, triển khai backend bằng sam deploy --guided và đồng bộ front-end React lên S3 <br>&emsp; + Tạo Cognito User Pool cognito-fcaj-book-shop (đăng nhập Email), lưu Client ID/Client secret và bật luồng ALLOW_USER_PASSWORD_AUTH <br>&emsp; + Khai báo tham số Cognito vào template.yaml, xây dựng 3 hàm Lambda và API Gateway: register.py (tính HMAC-SHA256 SECRET_HASH, sign_up), confirm_user.py (confirm_sign_up), login.py (initiate_auth trả IdToken, AccessToken, RefreshToken) và deploy đủ 6 phương thức API | 12/11/2026 | 12/11/2026 | <https://000081.awsfcaj.com/1-preparation/> <br> <https://000081.awsfcaj.com/2-create-user-pool/> <br> <https://000081.awsfcaj.com/3-create-api-and-lambda-function/> |
| 6 | - **Phần 2 (tiếp): Kiểm thử xác thực Front-end & Dọn dẹp tài nguyên** <br>&emsp; + Cập nhật Invoke URL mới của API Gateway vào src/config.js, biên dịch lại ứng dụng React (npm run build) và đồng bộ lên S3 <br>&emsp; + Kiểm thử trên trình duyệt: đăng ký tài khoản mới bằng Email, nhập mã xác minh 6 chữ số tại Verify Email và đăng nhập để hiển thị quyền quản trị (Create new book, Management, Orders) <br>&emsp; + Dọn dẹp toàn bộ CloudFormation stack, S3 buckets và Cognito User Pool để tránh phát sinh chi phí AWS <br> - **Hoàn thiện Workshop Ownword – Chuẩn bị Lightsail & RDS riêng tư:** <br>&emsp; + Khởi tạo máy Lightsail Ubuntu 24.04 tại Singapore kèm IP tĩnh và firewall, bật Lightsail VPC peering, triển khai RDS PostgreSQL 16 riêng tư (`db.t4g.micro`, mã hóa gp3, TLS `verify-full`) và hoàn thiện hướng dẫn tại [5.4 Chuẩn bị Lightsail và RDS riêng tư](../../5-workshop/5.4-deploy/) | 13/11/2026 | 13/11/2026 | <https://000081.awsfcaj.com/4-test-front-end/> <br> <https://000081.awsfcaj.com/5-cleanup/> <br> [5.4 Chuẩn bị Lightsail và RDS riêng tư](../../5-workshop/5.4-deploy/) |

### Kết quả đạt được tuần 9:

* **Làm chủ AWS SAM (IaC)**: Tự động hóa đóng gói và triển khai trọn bộ ứng dụng Serverless (S3, DynamoDB, Lambda, API Gateway) thông qua template.yaml và sam deploy, xử lý tốt quy trình 2 pha tránh xung đột CloudFormation.
* **Hoàn thiện API & Xử lý sự kiện**: Triển khai thành công các hàm Lambda Python 3.13 (books_list, book_delete, book_create) và Node.js 22.x (resize_image dùng Sharp), kết nối API Gateway hỗ trợ multipart/form-data và CORS.
* **Tích hợp bảo mật với Amazon Cognito**: Xây dựng đầy đủ luồng đăng ký (HMAC-SHA256 SECRET_HASH), xác minh tài khoản qua email và đăng nhập cấp JWT tokens kết nối mượt mà với giao diện React.
* **Kiểm thử & Quản trị chi phí**: Xác thực toàn bộ tính năng CRUD và xác thực người dùng trên Postman lẫn trình duyệt thực tế, đồng thời dọn dẹp sạch tài nguyên sau khi hoàn thành workshop.
* **Tiến độ Workshop Ownword**: Hoàn thiện và kiểm chứng chương [Chuẩn bị Lightsail và RDS riêng tư](../../5-workshop/5.4-deploy/), đảm bảo kết nối VPC peering và xác thực TLS tới RDS PostgreSQL riêng tư.
