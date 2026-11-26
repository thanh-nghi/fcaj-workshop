---
title: "AWS Cloud and AI Day Hanoi 2026"
date: 2026-11-13
weight: 1
chapter: false
pre: " <b>4.1.</b> "
---

| Thông tin | Chi tiết |
|---|---|
| Ngày | Thứ Ba, 29/09/2026 |
| Hội nghị chính | Khách sạn JW Marriott Hà Nội |
| Vai trò | Người tham dự tại điểm cầu theo dõi trực tiếp TP. Hồ Chí Minh |

## Tổng quan sự kiện

AWS Cloud and AI Day Hanoi 2026 quy tụ hơn 30 phiên chia sẻ chuyên môn cùng khu vực triển lãm và giới thiệu startup. Chương trình tại Hà Nội mở cửa từ 07:30, bắt đầu phiên keynote lúc 09:00 với sự góp mặt của Tiến sĩ Werner Vogels (CTO Amazon), chị Mai Le (Katalon) và ông Jens Lottner (CEO Techcombank), trước khi bước vào các phiên kỹ thuật từ 11:00 đến 17:00. Theo dõi từ điểm cầu TP. Hồ Chí Minh, mình ấn tượng với các bài chia sẻ thực tế về nền tảng phát triển nội bộ trên Amazon EKS của VPBank và hành trình đưa agentic AI từ bản demo ra môi trường vận hành thật.

{{< event-photo file="cloud_day_1.jpg" alt="Ảnh nhóm tại điểm cầu với màn hình đang chiếu chương trình hội nghị" caption="Tham dự điểm cầu TP. Hồ Chí Minh cùng các bạn trong chương trình." >}}

## Những điểm rút ra đáng chú ý

### Lần theo dấu vết sự cố từ gateway xuống cơ sở dữ liệu

Phần trình bày về sự cố đăng nhập của GoTymeX cho mình một góc nhìn rất thực tế về gỡ lỗi hệ thống phân tán. Triệu chứng ban đầu chỉ là lỗi HTTP 5xx tăng vọt ở tầng gateway, nhưng khi đối chiếu đồng thời metric, log, trace và các thay đổi gần nhất, đội ngũ phát hiện nguyên nhân gốc nằm ở một truy vấn bị treo do khóa metadata trên Aurora MySQL reader—làm nghẽn dây chuyền các dịch vụ phía trước.

Điểm mình đánh giá cao là ranh giới an toàn khi dùng AI hỗ trợ vận hành: AWS DevOps Agent chỉ được cấp quyền đọc để tổng hợp manh mối, còn quyết định can thiệp như dừng truy vấn vẫn do kỹ sư phê duyệt. Sau sáu tháng áp dụng, thời gian trung vị từ lúc phát cảnh báo đến khi khoanh vùng được nguyên nhân khả dĩ đầu tiên của GoTymeX giảm từ 34,5 phút xuống còn 10 phút.

{{< event-photo file="cloud_day_2.jpg" alt="Slide chẩn đoán sự cố của GoTyme trên màn hình tại điểm cầu" caption="Phần trình diễn của GoTymeX truy vết lỗi từ tầng gateway xuống tận khóa dữ liệu trên Aurora MySQL." >}}

### Xác minh đúng định danh mà workload đang sử dụng

Từ bài tổng kết của anh Kha Van về Amazon EKS Pod Identity, mình rút ra một lưu ý quan trọng khi xử lý lỗi phân quyền: việc gắn IAM role vào Kubernetes service account chưa chắc đồng nghĩa ứng dụng đang dùng đúng role đó, nếu trong biến môi trường hoặc chuỗi tìm thông tin xác thực của AWS SDK tồn tại một nguồn khác ưu tiên cao hơn. Kiểm tra caller identity trực tiếp từ bên trong workload giúp phân biệt ngay lỗi thiếu quyền với lỗi nhận nhầm role.

### Thiết kế cho chặng đường vận hành sau bản demo

Một thông điệp xuyên suốt hội nghị là bản demo chạy được mới chỉ là điểm khởi đầu. Để đưa AI agent vào thực tế, nhóm phát triển cần xác định rõ ai chịu trách nhiệm vận hành, giới hạn quyền của agent tới đâu và nhật ký hành động được lưu ở đâu. Tương tự, các lựa chọn hạ tầng như AWS Direct Connect tại Hà Nội hay Hanoi Local Zone cũng cần xuất phát từ yêu cầu độ trễ thực tế, quy định lưu trữ dữ liệu và năng lực vận hành của đội ngũ.

## Liên hệ với Ownword

Là sinh viên ngành AI, mình thường dễ tập trung vào độ chính xác của mô hình mà xem nhẹ phần theo dõi vận hành. Với Ownword, nếu người học gặp lỗi khi đăng nhập hay lưu từ vào WordBoard, hệ thống log cần ghi nhận rõ bước xảy ra lỗi, thời điểm và thành phần trả về lỗi nhưng tuyệt đối không lưu thông tin xác thực hay nội dung cá nhân. Nhờ vậy, nhóm có thể xác định nhanh vấn đề nằm ở Cognito, tầng API hay cơ sở dữ liệu RDS.

{{< event-photo file="cloud_day_3.jpg" alt="Thẻ tham dự ghi tên Lê Phan Thanh Nghi và FPT University" caption="Thẻ tham dự của mình tại AWS Cloud and AI Day Hanoi 2026." >}}

## Tài liệu tham khảo

- [Tổng quan hội nghị](https://aws.amazon.com/events/cloud-day-hanoi/)
- [Lịch chương trình](https://aws.amazon.com/events/cloud-day-hanoi/agenda/)
- [Bài viết kỹ thuật của GoTymeX](https://www.linkedin.com/pulse/gotymexs-aiops-agent-diagnoses-incidents-35x-faster-aws-drkkc)
- [Bài tổng kết hội nghị](https://builder.aws.com/content/3KMpKxUhRFeSlclpmwu5ZxBQBYL/aws-cloud-and-ai-day-hanoi-2026-building-for-the-next-phase-of-cloud-and-ai)
- [Tài liệu Amazon EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
