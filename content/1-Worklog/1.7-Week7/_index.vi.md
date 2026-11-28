---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Tìm hiểu và ứng dụng bộ dịch vụ AWS AI gồm Amazon Polly, Amazon Rekognition và Amazon Lex để tích hợp tổng hợp giọng nói, thị giác máy tính và chatbot vào ứng dụng đám mây.
* Xây dựng các luồng nhận diện hình ảnh hướng sự kiện và chatbot serverless kết hợp Cognito, S3, API Gateway, Lambda và DynamoDB.
* Nắm vững tư duy điều phối quy trình phân tán (Workflow Orchestration) với AWS Step Functions: thiết kế State Machine, rẽ nhánh điều kiện, tạm dừng chờ duyệt thủ công, xử lý lỗi và chạy song song.
* Thực hành định nghĩa, triển khai và tự động hóa quy trình bằng Infrastructure as Code thông qua AWS SAM và Amazon States Language (ASL).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Chuyên đề 1: Trải nghiệm các dịch vụ AWS AI (DevAx – Migrating the Monolith)** <br> - **Amazon Polly:** <br>&emsp; + Nạp dữ liệu hành trình mẫu vào DynamoDB; thử nghiệm tổng hợp giọng nói, tùy chỉnh phát âm qua Lexicon và điều khiển ngữ điệu bằng SSML <br>&emsp; + Tạo âm thanh và siêu dữ liệu Speech Marks (mốc thời gian từ và khẩu hình) qua AWS CLI; tích hợp Java SDK đồng bộ hiển thị văn bản theo tiến trình phát âm <br> - **Amazon Rekognition (Nhận diện vật thể & khuôn mặt):** <br>&emsp; + Khởi tạo Cognito Identity Pool, DynamoDB, S3 bucket, bộ sưu tập khuôn mặt Rekognition và phân quyền IAM <br>&emsp; + Triển khai giao diện web lên S3 để thử nghiệm nhận diện vật thể (Object Scanner) và nạp/so khớp khuôn mặt thời gian thực (Face Scanner) | 26/10/2026 | 26/10/2026 | <https://000056.awsfcaj.com/1-adding-speech-using-aws-polly/> <br> <https://000056.awsfcaj.com/2-adding-object-recognition-using-aws-rekognition/> |
| 3 | - **Chuyên đề 1 (tiếp): People Finder & Chatbot Amazon Lex** <br> - **Ứng dụng People Finder hướng sự kiện:** <br>&emsp; + Triển khai hàm Lambda Java xử lý ảnh kích hoạt qua S3 Trigger (kèm CORS) để tự động phân tích khuôn mặt, cảm xúc bằng Rekognition và cập nhật DynamoDB <br> - **Amazon Lex (Chatbot TravelBuddy):** <br>&emsp; + Triển khai microservices TravelBuddy qua CloudFormation/SAM, xuất JavaScript SDK từ API Gateway và host giao diện SPA trên S3 kết hợp Cognito <br>&emsp; + Thiết kế và nâng cấp chatbot tra cứu chuyến bay với intent, slot thành phố đi/đến và ngày bay, câu thoại mẫu đa dạng cùng thử nghiệm giọng nói <br>&emsp; + Tích hợp hàm Lambda Node.js làm fulfillment truy vấn trực tiếp DynamoDB, xuất bản alias production và kiểm thử hội thoại trên web | 27/10/2026 | 27/10/2026 | <https://000056.awsfcaj.com/2-adding-object-recognition-using-aws-rekognition/> <br> <https://000056.awsfcaj.com/3-adding-chat-bot-using-amazon-lex/> |
| 4 | - **Chuyên đề 2: Điều phối quy trình với AWS Step Functions** <br> - **Giới thiệu & Bài toán nghiệp vụ:** <br>&emsp; + Tìm hiểu khái niệm Orchestration (theo dõi luồng tập trung, cơ chế retry, xử lý lỗi và thực thi song song) qua bối cảnh xét duyệt đơn mở tài khoản ngân hàng <br> - **Chuẩn bị môi trường & dịch vụ mẫu:** <br>&emsp; + Xây dựng và triển khai 6 hàm Lambda Node.js (gửi đơn, gắn cờ, tìm kiếm, duyệt, từ chối, kiểm tra dữ liệu) cùng bảng DynamoDB bằng AWS SAM trên CloudShell <br>&emsp; + Kiểm thử độc lập từng microservice nhằm xác thực quy tắc kiểm tra tên và địa chỉ | 28/10/2026 | 28/10/2026 | <https://000047.awsfcaj.com/> <br> <https://000047.awsfcaj.com/2-preparation/> |
| 5 | - **Chuyên đề 2 (tiếp): Điều phối & Cải tiến quy trình** <br> - **Điều phối các dịch vụ:** <br>&emsp; + Định nghĩa Standard State Machine bằng ASL qua AWS SAM kèm phân quyền IAM để gọi các Task Lambda <br>&emsp; + Bảo toàn dữ liệu đầu vào giữa các bước bằng ResultPath và rẽ nhánh xử lý bằng Choice state <br> - **Cải tiến luồng nghiệp vụ:** <br>&emsp; + Khởi chạy State Machine tự động ngay từ hàm nộp đơn đăng ký <br>&emsp; + Áp dụng mô hình Callback (waitForTaskToken) để tạm dừng quy trình chờ thẩm định viên duyệt/từ chối và tiếp tục thực thi, đồng thời kết nối các hàm Lambda duyệt và từ chối thực tế | 29/10/2026 | 29/10/2026 | <https://000047.awsfcaj.com/3-orchestration/> <br> <https://000047.awsfcaj.com/4-improve-workflow/> |
| 6 | - **Chuyên đề 2 (tiếp): Xử lý lỗi & Chạy song song** <br> - **Xử lý sự cố và ngoại lệ:** <br>&emsp; + Bổ sung khối Retry cho các lỗi dịch vụ tạm thời của Lambda <br>&emsp; + Cấu hình khối Catch bắt lỗi dữ liệu không thể xử lý, lưu thông tin lỗi và điều hướng sang bước gắn cờ thay vì làm gián đoạn toàn bộ quy trình <br> - **Thực thi song song:** <br>&emsp; + Chuyển hai bước kiểm tra tên và địa chỉ sang trạng thái Parallel chạy đồng thời và tổng hợp kết quả để phục vụ đánh giá rẽ nhánh ở bước tiếp theo | 30/10/2026 | 30/10/2026 | <https://000047.awsfcaj.com/5-error-handling/> <br> <https://000047.awsfcaj.com/> |

### Kết quả đạt được tuần 7:

* **Ứng dụng các dịch vụ AWS AI**: Thực hành thành công Amazon Polly (Lexicon, SSML, Speech Marks, Java SDK), Amazon Rekognition (nhận diện vật thể, khuôn mặt, phân tích cảm xúc hướng sự kiện) và Amazon Lex (intent, slot, Lambda fulfillment).
* **Triển khai ứng dụng Serverless hoàn chỉnh**: Kết hợp S3, Cognito, API Gateway, Lambda và DynamoDB để vận hành các ứng dụng thực tế gồm People Finder và chatbot tra cứu chuyến bay TravelBuddy.
* **Điều phối quy trình với AWS Step Functions**: Thiết kế và triển khai Standard State Machine bằng AWS SAM và ASL để điều phối cụm microservice ngân hàng với phân quyền IAM chuẩn, bảo toàn payload bằng ResultPath và rẽ nhánh bằng Choice state.
* **Quy trình kết hợp duyệt thủ công (Human-in-the-Loop)**: Áp dụng thành công mô hình Callback (waitForTaskToken) lưu trạng thái trong DynamoDB giúp tạm dừng và tiếp tục luồng xử lý sau khi có quyết định từ người thẩm định.
* **Tăng độ tin cậy và hiệu năng**: Hoàn thiện cơ chế chịu lỗi (Retry cho lỗi tạm thời, Catch cho ngoại lệ nghiệp vụ) và tối ưu tốc độ xử lý bằng trạng thái Parallel chạy song song các bước kiểm tra dữ liệu.
