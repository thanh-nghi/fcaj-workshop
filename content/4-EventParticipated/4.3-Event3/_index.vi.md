---
title: "Fireside Chat với Tiến sĩ Werner Vogels"
date: 2026-11-13
weight: 3
chapter: false
pre: " <b>4.3.</b> "
---

| Thông tin | Chi tiết |
|---|---|
| Chủ đề | Navigating the Future of Cloud & AI in Vietnam |
| Ngày | Thứ Sáu, 02/10/2026 |
| Địa điểm | TP. Hồ Chí Minh |
| Khách mời | Tiến sĩ Werner Vogels, Giám đốc Công nghệ (CTO) của Amazon |
| Vai trò | Người tham dự |

## Tổng quan sự kiện

Trong buổi Fireside Chat thuộc khuôn khổ First Cloud AI Journey, Tiến sĩ Werner Vogels chia sẻ về những sự cố cơ sở dữ liệu từng xảy ra tại Amazon, cách giữ dịch vụ sẵn sàng ở quy mô lớn, tư duy chi phí theo mức sử dụng thực tế và trách nhiệm của người kỹ sư trong kỷ nguyên AI. Điều đọng lại sâu sắc nhất với mình là cách ông luôn bắt đầu từ trải nghiệm thực tế của người dùng hoặc đội ngũ vận hành trước khi bàn đến lựa chọn công nghệ.

{{< event-photo file="fireside_1.jpg" alt="Slide mở đầu của First Cloud AI Journey ghi chủ đề và ngày 02/10/2026" caption="Slide mở đầu buổi Fireside Chat ngày 02/10/2026." >}}

## Những điểm rút ra đáng chú ý

### Để mẫu truy cập dữ liệu dẫn dắt lựa chọn cơ sở dữ liệu

Sau một sự cố lớn vào mùa mua sắm cao điểm, Amazon phân tích lại các truy vấn thực tế gửi xuống cơ sở dữ liệu và nhận ra phần lớn chỉ là thao tác tìm kiếm theo khóa (như lấy giỏ hàng theo ID) chứ không cần join phức tạp. Quan sát này đã thúc đẩy sự ra đời của Dynamo—hệ thống lưu trữ khóa-giá trị phân tán tiền thân của Amazon DynamoDB—ưu tiên tính sẵn sàng và dùng phiên bản đối tượng để xử lý xung đột ghi. Bài học mình rút ra là luôn liệt kê rõ các luồng đọc/ghi phổ biến trước khi chọn database, đồng thời thiết kế sẵn cách ứng dụng xử lý khi dữ liệu đọc bị trễ hoặc thao tác ghi được thử lại.

### Đo độ trễ ở nhóm chậm nhất và diễn tập sự cố bằng GameDay

Hai thói quen vận hành rất đáng áp dụng mà mình ghi nhận được:
- **Theo dõi tail latency thay vì chỉ nhìn trung bình:** Nếu P99.9 ở mức 2 giây, nghĩa là 99,9% yêu cầu xong trong 2 giây nhưng vẫn có nhóm người dùng cuối chịu độ trễ lớn hơn nhiều—điều mà chỉ số trung vị đẹp đẽ dễ che khuất.
- **Tổ chức GameDay:** Chủ động tạo lỗi có kiểm soát để kiểm tra đồng bộ khả năng phát hiện cảnh báo, chuyển sang dự phòng và khôi phục dữ liệu. Việc ghi lại thời điểm cảnh báo nổ, ai xử lý và tính năng nào hồi phục trước giúp đội ngũ phản ứng bình tĩnh khi sự cố thật xảy ra.

### Gắn đầu tư độ tin cậy với luồng sử dụng cốt lõi

Bàn về mô hình trả phí theo mức dùng trên cloud, Tiến sĩ Vogels nhấn mạnh việc cân nhắc xem mỗi khoản đầu tư hạ tầng mang lại giá trị gì cho người dùng. Tăng dự phòng chỉ thực sự đáng giá khi bảo vệ được những thao tác quan trọng; với một bản thử nghiệm quy mô nhỏ, việc ước lượng chi phí hằng tháng và chạy thử quy trình sao lưu—khôi phục quan trọng hơn nhiều so với tối ưu quá sớm.

{{< event-photo file="fireside_2.jpg" alt="Tiến sĩ Werner Vogels trao đổi cùng người dẫn chương trình" caption="Tiến sĩ Werner Vogels chia sẻ tại buổi tọa đàm." >}}

### Giữ vững quyền làm chủ kỹ thuật khi lập trình cùng AI

Khái niệm "Renaissance developer" mà ông nhắc đến là sự kết hợp giữa nền tảng kỹ thuật vững chắc, tính tò mò, tư duy hệ thống và khả năng giao tiếp mạch lạc. Dù AI có thể hỗ trợ viết nhanh một phần luồng đăng nhập, người kỹ sư vẫn phải nắm rõ vòng đời phiên làm việc, kiểm tra chặt chẽ quyền truy cập và tự kiểm thử cả trường hợp thành công lẫn thất bại.

## Liên hệ với Ownword

Trên Ownword, người học sẽ cảm nhận ngay nếu quá trình đăng nhập, tra cứu theo ngữ cảnh hoặc tải lại WordBoard bị chậm. Mình muốn đo tách bạch thời gian của từng bước để không bị con số trung bình đánh lừa. Với kịch bản kiểm thử khôi phục, mình sẽ thử ngắt kết nối tra cứu trên tài khoản test để đảm bảo ứng dụng báo lỗi rõ ràng, cho phép thử lại và vẫn giữ nguyên toàn bộ từ vựng đã lưu trên WordBoard.

{{< event-photo file="fireside_3.jpg" alt="Ảnh nhóm cùng người tham dự sự kiện First Cloud AI Journey" caption="Chụp ảnh kỷ niệm cùng các bạn trong nhóm tại sự kiện." >}}

## Tài liệu tham khảo

- [Bài tổng kết trên AWS Builder Center](https://builder.aws.com/content/3KBSLeKsdkk6uMUPq7d9Xxa5jbS/the-invariable-lessons-of-tech-and-humanity-key-takeaways-from-amazon-cto-werner-vogels)
- [Bài báo Dynamo của Amazon](https://www.amazon.science/publications/dynamo-amazons-highly-available-key-value-store)
- [Bài viết của Werner Vogels về Renaissance developer](https://www.allthingsdistributed.com/2025/11/tech-predictions-for-2026-and-beyond.html)
