---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Triển khai hạ tầng và xây dựng hệ thống Serverless Microservices tích hợp ứng dụng Single Page Application (SPA) trên Amazon S3.
* Áp dụng quản lý lưu lượng API (Throttling), xác thực phân quyền bằng Amazon Cognito và giám sát hiệu năng với AWS X-Ray.
* So sánh các mô hình truyền thông điệp trên AWS gồm SQS (Standard & FIFO), SNS (Fan-out), Kinesis Data Streams kết hợp Lambda và MQTT trên AWS IoT Core.
* Xây dựng luồng xử lý dữ liệu thời gian thực với Kinesis Data Streams, Amazon Elasticsearch Service và trực quan hóa trên Kibana.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Phần 1: DevAx Microservices-SPA – Hạ tầng & Microservices** <br>&emsp; + Tạo Key Pair EC2, triển khai CloudFormation stack DevAx-06, kết nối RDP vào máy chủ Windows và cấu hình AWS CLI profile devaxacademy <br>&emsp; + Nạp dữ liệu mẫu vào DynamoDB TravelBuddyTripSectors; triển khai thủ công TripSearch API (Java Maven, Lambda, API Gateway, CORS, stage prod) <br>&emsp; + Triển khai HotelSpecials API tự động bằng SAM/CloudFormation (Lambda kết nối RDS MySQL trong VPC, Stage Variables) và FlightSpecials API theo mô hình CI/CD với CodeStar và CodeCommit | 19/10/2026 | 19/10/2026 | <https://000055.awsfcaj.com/2-prepare/> <br> <https://000055.awsfcaj.com/3-create-single-page-app/> |
| 3 | - **Phần 1 (tiếp): S3 SPA, Throttling, Cognito AAA & AWS X-Ray** <br>&emsp; + Xuất JavaScript SDK từ API Gateway tích hợp vào frontend AngularJS và triển khai website tĩnh trên S3 <br>&emsp; + Định nghĩa model dữ liệu, sinh Java SDK, thiết lập Usage Plan và API Key để giới hạn lưu lượng (trả mã lỗi 429 khi vượt ngưỡng) <br>&emsp; + Tạo Cognito User Pool, Identity Pool và Authorizer bảo vệ API kèm CORS cho lỗi 401; bật Active Tracing và phân tích độ trễ trên AWS X-Ray Service Map | 20/10/2026 | 20/10/2026 | <https://000055.awsfcaj.com/2-spa/> <br> <https://000055.awsfcaj.com/3-aaa/> <br> <https://000055.awsfcaj.com/4-configure-aaa/> |
| 4 | - **Phần 2: DevAx Messaging & Eventing – Chuẩn bị & SQS / SNS** <br>&emsp; + Thiết lập môi trường phát triển từ xa (Eclipse IDE hoặc Cloud9), cài đặt AWS CLI, Java Amazon Corretto 8, Maven và AWS SAM CLI <br>&emsp; + Vận hành ứng dụng vẽ trên S3 kết hợp Cognito ẩn danh để kiểm thử SQS Standard (thứ tự best-effort, competing consumers), SQS FIFO (thứ tự nghiêm ngặt) và Fan-out từ SNS Topic tới nhiều hàng đợi SQS | 21/10/2026 | 21/10/2026 | <https://000054.awsfcaj.com/1-prerequisites/2-remote-env-config-cli/> <br> <https://000054.awsfcaj.com/2-messaging-options/> <br> <https://000054.awsfcaj.com/2-messaging-options/4-sqs-pub-subs/> |
| 5 | - **Phần 2 (tiếp): Kinesis, AWS IoT Core & Luồng dữ liệu Streaming** <br>&emsp; + Đẩy tọa độ vẽ vào Kinesis Data Streams, dùng Lambda xử lý theo lô để chuyển đổi dữ liệu rồi gửi sang SQS; thử nghiệm MQTT Pub/Sub độ trễ thấp trên AWS IoT Core <br>&emsp; + Chạy ứng dụng Producer trên EC2 đọc dữ liệu giao dịch từ SalesData.csv đẩy vào Kinesis Data Streams và Consumer ghi bản ghi vào Amazon Elasticsearch Service | 22/10/2026 | 22/10/2026 | <https://000054.awsfcaj.com/3-messaging-options/> <br> <https://000054.awsfcaj.com/3-message-streaming/> <br> <https://000054.awsfcaj.com/3-message-streaming/2-kinesis-producer/> |
| 6 | - **Phần 2 (tiếp): Elasticsearch Mapping & Trực quan hóa Kibana** <br>&emsp; + Gửi REST API cấu hình mapping trên Elasticsearch để định nghĩa trường timestamp theo kiểu date thay vì số nguyên long <br>&emsp; + Cấu hình Access Policy cho phép IP truy cập Kibana, tạo index pattern và dựng biểu đồ phân tích giao dịch 5 năm theo loại sản phẩm và loại nhà bán lẻ | 23/10/2026 | 23/10/2026 | <https://000054.awsfcaj.com/4-message-streaming/> <br> <https://checkip.amazonaws.com/> |

### Kết quả đạt được tuần 6:

* **Hoàn thiện kiến trúc Serverless Microservices & SPA**: Triển khai đầy đủ 3 microservice (TripSearch, HotelSpecials, FlightSpecials) kết hợp DynamoDB, RDS, SAM và CodeStar, tích hợp JavaScript SDK vào ứng dụng SPA trên S3.
* **Quản trị API, bảo mật và giám sát**: Thiết lập thành công Throttling bằng Usage Plan và API Key, xác thực phân quyền qua Amazon Cognito Authorizer và theo dõi điểm nghẽn hiệu năng qua AWS X-Ray Service Map.
* **Nắm vững các mô hình Messaging trên AWS**: Phân biệt rõ SQS Standard, SQS FIFO, Fan-out SNS–SQS, xử lý luồng Kinesis kết hợp Lambda và MQTT Pub/Sub trên AWS IoT Core.
* **Xây dựng và trực quan hóa dữ liệu thời gian thực**: Vận hành hoàn chỉnh pipeline Kinesis Producer/Consumer ghi dữ liệu vào Amazon Elasticsearch Service, cấu hình chuẩn date mapping và xây dựng biểu đồ phân tích trên Kibana.
