---
title: "Blog 1"
date: 2026-11-18
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AMPLIFY, COGNITO, LAMBDA, S3: CHÚNG KẾT NỐI VỚI NHAU RA SAO?

Khi bắt đầu học AWS, việc hiểu rõ đường đi của dữ liệu giữa các dịch vụ trong một ứng dụng thực tế là bước nền tảng rất quan trọng. Bài viết này minh họa qua một bài lab gần gũi: giáo viên tải lên một tệp văn bản ngắn, hệ thống sử dụng AI để tạo câu hỏi rồi trả kết quả về giao diện, qua đó làm rõ cách AWS Amplify, Amazon Cognito, Amazon API Gateway, AWS Lambda, Amazon S3, Amazon DynamoDB và Amazon Bedrock liên kết với nhau.

Các điểm chính cần nắm:

* **AWS Amplify (Phân phối giao diện):** Khi người dùng mở website trên trình duyệt, Amplify Hosting phục vụ các tệp giao diện như trang đăng nhập, nút tải tệp và khu vực hiển thị kết quả.
* **Amazon Cognito User Pool (Xác thực người dùng):** Đảm nhiệm quá trình đăng nhập, xác thực danh tính và cấp token để trình duyệt có thể gửi yêu cầu an toàn tới hệ thống backend.
* **Amazon API Gateway (Định tuyến & Kiểm tra quyền):** Tiếp nhận yêu cầu từ trình duyệt, xác thực token với Cognito và chuyển tiếp yêu cầu qua cơ chế Proxy Integration tới tầng xử lý phía sau.
* **AWS Lambda & Amazon Bedrock (Xử lý logic & AI):** AWS Lambda chạy mã xử lý nghiệp vụ và kết nối với Amazon Bedrock (cùng Amazon Bedrock AgentCore Runtime) để phân tích nội dung tệp và tạo câu hỏi bằng AI.
* **Amazon S3 & Amazon DynamoDB (Lưu trữ tệp & Trạng thái):** Amazon S3 đóng vai trò lưu trữ tệp tài liệu, trong khi Amazon DynamoDB lưu trạng thái thực thi (agent execution state) và dữ liệu cấu trúc trước khi trả kết quả hiển thị lại cho người dùng.

Nắm vững luồng kết nối xuyên suốt này giúp người học AWS dễ dàng thiết kế, kiểm thử và khắc phục sự cố cho các ứng dụng web AI serverless thay vì chỉ học rời rạc từng dịch vụ đơn lẻ.

![Blog 1 - Amplify, Cognito, Lambda, S3](/images/3-BlogsPosted/blog1.jpg)

**Link bài đăng:** [AWS Study Group VN - Facebook Post](https://www.facebook.com/share/p/1Cdgwg4tB9/)

**Hướng dẫn / Tài liệu tham khảo:**
* [AWS Amplify Documentation](https://docs.aws.amazon.com/amplify/)
* [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/)
* [Amazon Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
