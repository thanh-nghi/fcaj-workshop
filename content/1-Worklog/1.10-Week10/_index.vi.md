---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Triển khai tên miền tùy chỉnh và chứng chỉ SSL/TLS cho ứng dụng Serverless bằng Amazon Route 53, AWS Certificate Manager (ACM) tại us-east-1 và Amazon CloudFront.
* Tự động hóa khai báo hạ tầng ACM, CloudFront và bản ghi Route 53 bằng AWS SAM.
* Xây dựng luồng xử lý đơn hàng bất đồng bộ cho ứng dụng Serverless Bookstore sử dụng Amazon SQS, Amazon SNS, Amazon DynamoDB và AWS Lambda.
* Kiểm thử toàn trình quy trình đặt hàng, thông báo email, xử lý đơn hàng và dọn dẹp tài nguyên AWS sau khi hoàn thành.
* Cấu hình xác thực Cognito, liên kết Google OAuth, thông tin xác thực Bedrock/OpenRouter, triển khai ứng dụng Ownword và kết nối CloudFront + WAF cho Workshop Ownword.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Phần 1: Thiết lập SSL cho ứng dụng Serverless – Chuẩn bị & Route 53** <br>&emsp; + Triển khai lại backend bằng AWS SAM (sam validate, sam build, sam deploy --guided tại ap-southeast-1) với Cognito Client ID và Client Secret <br>&emsp; + Cài đặt, build React front-end (FCAJ_Workshop-Serverless) và tải thư mục build/ lên S3 bucket hosting <br>&emsp; + Đăng ký tên miền hoặc tạo Public Hosted Zone trên Route 53, cập nhật 4 bản ghi NS về nhà đăng ký tên miền | 16/11/2026 | 16/11/2026 | <https://000082.awsfcaj.com/> <br> <https://000082.awsfcaj.com/1-preparation/> |
| 3 | - **Phần 1 (tiếp): Chứng chỉ SSL ACM, CloudFront Distribution & Dọn dẹp** <br>&emsp; + Yêu cầu Public Certificate (RSA 2048) trên ACM tại us-east-1 cho tên miền gốc và wildcard, xác thực DNS tự động qua Route 53 <br>&emsp; + Tạo CloudFront Distribution trỏ về S3 Website Endpoint, gắn Alternate domain names (CNAMEs) và chứng chỉ ACM, cấu hình Route 53 Alias (A, AAAA) <br>&emsp; + Kiểm tra truy cập HTTPS qua tên miền tùy chỉnh và dọn dẹp CloudFront, ACM, Route 53, S3 bucket | 17/11/2026 | 17/11/2026 | <https://000082.awsfcaj.com/> <br> <https://000082.awsfcaj.com/5-cleanup/> |
| 4 | - **Phần 2: Xử lý đơn hàng với SQS và SNS – Chuẩn bị & Hàng đợi** <br>&emsp; + Triển khai fcaj-book-shop.zip tại us-east-1, lấy Managed-CachingOptimized Policy ID và Hosted Zone ID để mở cấu hình FCAJCertificate, FCAJCloudFrontDistribution, FCAJRoute53RecordSet trong SAM template <br>&emsp; + Cấu hình isAdmin, APP_API_URL, DEFAULT_REGION trong React, build và đồng bộ lên S3 <br>&emsp; + Tạo SQS Standard Queue checkout-queue (kiểm thử gửi/nhận/xóa tin nhắn) và SNS Topic order-notice kèm Email Subscription | 18/11/2026 | 18/11/2026 | <https://000083.awsfcaj.com/1-preparation/> <br> <https://000083.awsfcaj.com/2-create-sqs-and-sns/> |
| 5 | - **Phần 2 (tiếp): DynamoDB OrdersTable & Cụm Lambda xử lý đơn hàng** <br>&emsp; + Khai báo bảng DynamoDB OrdersTable (Partition key id, Sort key book_id, PAY_PER_REQUEST) trong template.yaml <br>&emsp; + Xây dựng 4 hàm Lambda và API Gateway kèm CORS (OPTIONS): checkout_order.py (POST /order đẩy SQS và gửi SNS), order_management.py (GET /order tổng hợp đơn Unprocessed từ SQS và Processed từ DynamoDB) <br>&emsp; + Triển khai handle_order.py (POST /order/handle ghi OrdersTable và xóa message SQS) và delete_order.py (DELETE /order hủy đơn trên SQS) theo quy trình deployment tránh xung đột CloudFormation | 19/11/2026 | 19/11/2026 | <https://000083.awsfcaj.com/3-create-api-lambda-function/> |
| 6 | - **Phần 2 (tiếp): Kiểm thử vận hành hệ thống & Dọn dẹp tài nguyên** <br>&emsp; + Truy cập website qua HTTPS, tạo sách mẫu (Java, Let's Go), thêm vào giỏ hàng và thực hiện Checkout <br>&emsp; + Xác nhận tin nhắn đơn hàng trong SQS Console, email thông báo từ SNS và trạng thái Unprocessed tại trang Orders <br>&emsp; + Kiểm thử Handle (lưu vào DynamoDB OrdersTable, chuyển Processed), Delete (xóa đơn chưa xử lý khỏi SQS) và xóa toàn bộ tài nguyên CloudFormation, SQS, SNS, DynamoDB, S3 <br> - **Hoàn thiện Workshop Ownword – Đăng nhập, Triển khai ứng dụng & CloudFront:** <br>&emsp; + Cấu hình Amazon Cognito User Pool, Google OAuth kèm Pre sign-up Lambda liên kết tài khoản, quyền truy cập Amazon Bedrock/OpenRouter, triển khai Ownword sau Caddy trên Lightsail và kết nối CloudFront HTTPS kèm AWS WAF tại [5.5 Cấu hình đăng nhập, triển khai Ownword và kết nối CloudFront](../../5-workshop/5.5-auth/) | 20/11/2026 | 20/11/2026 | <https://000083.awsfcaj.com/> <br> <https://000083.awsfcaj.com/5-cleanup/> <br> [5.5 Đăng nhập, triển khai & CloudFront](../../5-workshop/5.5-auth/) |

### Kết quả đạt được tuần 10:

* **Bảo mật HTTPS với ACM & CloudFront**: Cấu hình thành công chứng chỉ SSL tại us-east-1, phân phối website tĩnh S3 qua CloudFront với tên miền tùy chỉnh trên Route 53 và tự động hóa toàn bộ qua AWS SAM.
* **Kiến trúc xử lý đơn hàng bất đồng bộ**: Kết hợp hiệu quả Amazon SQS (lưu trữ đơn chờ xử lý) và Amazon SNS (gửi email thông báo tức thời) vào luồng Checkout của ứng dụng Serverless Bookstore.
* **Hoàn thiện API quản lý đơn hàng**: Triển khai trọn bộ 4 hàm Lambda (checkout_order, order_management, handle_order, delete_order) cùng bảng DynamoDB OrdersTable và cấu hình CORS trên API Gateway.
* **Kiểm thử & Dọn dẹp tài nguyên**: Xác thực thành công toàn bộ vòng đời đơn hàng trên giao diện HTTPS thực tế và dọn dẹp sạch tài nguyên sau khi hoàn tất workshop.
* **Tiến độ Workshop Ownword**: Hoàn thiện chương [Cấu hình đăng nhập, triển khai Ownword và kết nối CloudFront](../../5-workshop/5.5-auth/), vận hành đầy đủ đăng nhập mật khẩu/Google OAuth, định tuyến mô hình AI và CloudFront HTTPS có AWS WAF bảo vệ.
