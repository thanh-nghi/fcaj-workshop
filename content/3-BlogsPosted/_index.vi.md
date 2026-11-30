---
title: "Các bài blogs đã đăng"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tại đây liệt kê và tóm tắt các bài blog kỹ thuật mình đã đăng trên cộng đồng [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) trong quá trình thực tập First Cloud AI Journey.

### Blog 1 - AMPLIFY, COGNITO, LAMBDA, S3: CHÚNG KẾT NỐI VỚI NHAU RA SAO?
Bài viết giải thích luồng đi của dữ liệu trong một ứng dụng web AI serverless trên AWS: từ việc phân phối giao diện bằng AWS Amplify và xác thực người dùng với Amazon Cognito, đến định tuyến yêu cầu qua Amazon API Gateway và AWS Lambda, gọi Amazon Bedrock để tạo nội dung bằng AI, cũng như lưu trữ tệp và trạng thái trên Amazon S3 và Amazon DynamoDB. [Xem chi tiết](3.1-blog1/)

### Blog 2 - TERRAFORM LÀ GÌ? TẠI SAO AWS LẠI SỬ DỤNG TERRAFORM ĐỂ TRIỂN KHAI S3 FILES?
Bài viết tổng hợp kiến thức từ AWS Storage Blog về triển khai Amazon S3 Files bằng Terraform, giải thích khái niệm Infrastructure as Code (IaC) và lý do nên tự động hóa kiến trúc multi-AZ mount targets, tích hợp compute (EC2, ECS Fargate, Lambda), mã hóa AWS KMS, phân quyền IAM và giám sát CloudWatch bằng Terraform thay vì thao tác thủ công trên Console. [Xem chi tiết](3.2-blog2/)

### Blog 3 - TÌM HIỂU AMAZON BEDROCK TRUSTED ACCESS API: KHI DOANH NGHIỆP VỪA MUỐN DÙNG AI MẠNH NHẤT, VỪA MUỐN TỰ GIỮ DỮ LIỆU
Bài viết tóm tắt thông tin từ AWS Machine Learning Blog về Amazon Bedrock Trusted Access API (kết hợp cùng Anthropic), phân tích cách doanh nghiệp có thể sử dụng các frontier models mới nhất như Claude Fable, Claude Mythos hay Claude Opus 5.5 / Sonnet 5.5 mà vẫn giữ toàn quyền kiểm soát dữ liệu thông qua AWS KMS key, Amazon S3 bucket và nhật ký AWS CloudTrail trong chính tài khoản của mình. [Xem chi tiết](3.3-blog3/)
