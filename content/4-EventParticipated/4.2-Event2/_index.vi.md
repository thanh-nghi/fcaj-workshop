---
title: "Buildrathon Kickoff: Code the Future with CMC Global"
date: 2026-11-13
weight: 2
chapter: false
pre: " <b>4.2.</b> "
---

| Thông tin | Chi tiết |
|---|---|
| Ngày | Thứ Bảy, 26/09/2026 |
| Địa điểm | Bitexco Financial Tower, số 2 Hải Triều, TP. Hồ Chí Minh |
| Vai trò | Người tham dự |

## Nội dung chương trình

Buổi khởi động Buildrathon mở đầu bằng phần giới thiệu mục tiêu cuộc thi, tiêu chí chấm điểm và tổng quan về AI tạo sinh trên AWS, tiếp nối bằng tọa đàm định hướng nghề nghiệp và bài thực hành nhanh về xây dựng AI agent.

| Giờ địa phương | Nội dung |
|---|---|
| 09:00–09:30 | Giới thiệu thử thách, tiêu chí chấm điểm, AWS và AI tạo sinh |
| 09:30–09:45 | Giao lưu và kết nối cùng các thí sinh tham dự |
| 09:45–10:30 | Tọa đàm nghề nghiệp Cloud & AI cùng các anh chị trong ngành |
| 10:30–10:45 | Hỏi đáp về AWS, AI tạo sinh, chứng chỉ và thể lệ thử thách |
| 10:45–11:15 | Thực hành AI agent: thiết kế prompt, kho tri thức và truy xuất tài liệu |
| 11:15–11:20 | Tổng kết và chia sẻ nguồn tài liệu học tập |

{{< event-photo file="cmc.jpg" alt="Ảnh nhóm cạnh bảng tên CMC Global và First Cloud AI Journey" caption="Ảnh kỷ niệm tại buổi khởi động Buildrathon ở Bitexco Financial Tower." >}}

## Những điểm rút ra đáng chú ý

### Chọn bài toán đủ gọn để kiểm chứng và chấm điểm rõ ràng

Khi nghe về tiêu chí đánh giá, mình nhận ra trong một buổi demo ngắn, một agent làm tốt một nhiệm vụ cụ thể luôn thuyết phục hơn một trợ lý đa năng nhưng khó kiểm chứng. Chẳng hạn, với bài toán hỏi đáp từ bộ tài liệu cố định, chỉ cần trình bày một câu hỏi có đáp án kèm đoạn trích dẫn, sau đó thử một câu hỏi ngoài phạm vi tài liệu để cho thấy cách agent xử lý khi không có đủ dữ liệu.

### Tách bạch vai trò của prompt, truy xuất và công cụ

Phần thực hành giúp mình hệ thống hóa lại ba thành phần cốt lõi trong một agent:
- **Prompt** định nghĩa nhiệm vụ, giọng điệu và cấu trúc đầu ra.
- **Kho tri thức (RAG)** cung cấp ngữ cảnh kiểm chứng được từ tài liệu.
- **Công cụ (Tools)** cho phép agent thực hiện hành động khi được cấp quyền.

Việc tách rõ ba lớp này rất quan trọng về mặt an toàn: câu hỏi tra cứu chính sách chỉ cần truy xuất tài liệu, còn thao tác thay đổi dữ liệu bắt buộc phải đi qua bước kiểm tra quyền hạn trước khi thực thi.

### Chủ động kiểm thử các tình huống thiếu căn cứ

Khi đánh giá một AI agent, mình sẽ kiểm tra theo ba mức: một câu hỏi rõ ràng có sẵn trong tài liệu, một câu hỏi mơ hồ cần hỏi lại, và một câu hỏi ngoài phạm vi để xem agent có tự bịa câu trả lời hay không. Nếu agent có quyền ghi dữ liệu, cần kiểm tra thêm để đảm bảo các yêu cầu chỉ đọc không vô tình làm thay đổi bản ghi.

### Trình bày quyết định kỹ thuật từ bài toán người dùng

Phần tọa đàm nghề nghiệp cho mình một cách kể chuyện mạch lạc khi demo hoặc phỏng vấn: bắt đầu từ vướng mắc thực tế của người dùng, giải thích vì sao chọn hướng thiết kế đó, rồi chứng minh bằng kết quả hoặc kịch bản kiểm thử mà người nghe có thể tự kiểm tra lại.

## Liên hệ với Ownword

Khi demo Ownword, mình sẽ đi từ luồng chính—tra cứu theo ý, lưu từ và mở lại trên WordBoard—đến các tình huống biên như tra từ không ra kết quả hoặc lưu trùng cùng một từ. Nếu sau này mở rộng thêm tính năng hỏi đáp trên tài liệu học chọn lọc, mình sẽ đo xem khi nào mô hình dẫn được nguồn đúng và khi nào chỉ đoán, trước khi quyết định có cần bổ sung lớp truy xuất hay không.

## Tài liệu tham khảo

- [Lịch trình từ ban tổ chức](https://luma.com/8fe9vvps)
- [Thông tin sự kiện](https://allai.events/event/buildrathon-kickoff-code-the-future-with-cmc-global)
- [Cách hoạt động của Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html)
