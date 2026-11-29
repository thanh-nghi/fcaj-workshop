---
title: "Tự đánh giá"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b>6.</b> "
---

Trong kỳ thực tập First Cloud AI Journey (14/09/2026 – 13/12/2026), mình cùng nhóm phát triển **Ownword** — ứng dụng web giúp người học tiếng Anh chuyển hóa vốn từ vựng thụ động thành từ có thể chủ động nhớ và sử dụng. Là sinh viên ngành Trí tuệ nhân tạo tại Đại học FPT, vai trò chính của mình trong dự án là **phát triển Frontend** và **thiết kế AI prompt**, song song với việc tìm hiểu cách ứng dụng được triển khai và vận hành trên AWS như đã trình bày ở phần [Workshop Ownword](../5-workshop/).

Nhìn lại ba tháng vừa qua, nhịp độ thực tập khá áp lực nhưng lại giúp mình học nhanh và trưởng thành rõ rệt. Đồng thời, quá trình làm dự án thật cũng chỉ ra rất rõ những điểm mình còn yếu, đặc biệt là kỹ năng đọc — viết tài liệu kỹ thuật và cách phối hợp làm việc nhóm.

## Bảng tự đánh giá

| STT | Tiêu chí | Nội dung tự đánh giá | Tốt | Khá | Trung bình |
| ---: | --- | --- | :---: | :---: | :---: |
| 1 | Tinh thần làm việc | Giữ sự tập trung, bền bỉ và sẵn sàng bám sát các đầu việc khó | ✅ | ⬜ | ⬜ |
| 2 | Tính chủ động | Tự chủ nhận việc, chủ động thử nghiệm prompt và phát hiện sớm lỗi giao diện | ✅ | ⬜ | ⬜ |
| 3 | Phát triển Frontend | Xây dựng giao diện và các luồng tương tác cho người học trên Ownword | ✅ | ⬜ | ⬜ |
| 4 | Thiết kế AI prompt | Tinh chỉnh prompt để kết quả tra cứu và luyện tập từ vựng hữu ích, dễ hiển thị | ✅ | ⬜ | ⬜ |
| 5 | Giải quyết sự cố dưới áp lực | Nhanh chóng khoanh vùng và xử lý lỗi phát sinh trong lúc kiểm thử, demo | ✅ | ⬜ | ⬜ |
| 6 | Tiếp thu góp ý | Lắng nghe nhận xét từ mentor, đồng đội và chuyển thành chỉnh sửa cụ thể | ✅ | ⬜ | ⬜ |
| 7 | Đáp ứng thời hạn | Hoàn thành các phần cập nhật giao diện và prompt đúng mốc tiến độ | ✅ | ⬜ | ⬜ |
| 8 | Kiến thức AWS nền tảng | Nắm được cách các dịch vụ AWS hỗ trợ ứng dụng web và luồng gọi AI | ⬜ | ✅ | ⬜ |
| 9 | Đọc tài liệu kỹ thuật | Đọc hiểu tài liệu AWS và thư viện chính xác, không bỏ sót chi tiết | ⬜ | ✅ | ⬜ |
| 10 | Viết tài liệu kỹ thuật | Ghi chép rõ ràng thay đổi giao diện, phiên bản prompt và hướng dẫn cho nhóm | ⬜ | ⬜ | ✅ |
| 11 | Làm việc nhóm (Teamwork) | Trao đổi sớm với đồng đội, chia sẻ ngữ cảnh và đồng bộ giao diện/API nhịp nhàng | ⬜ | ⬜ | ✅ |
| 12 | Kiểm thử đầu-cuối trước bàn giao | Rà soát kỹ các trạng thái biên trên giao diện trước khi ghép vào hệ thống | ⬜ | ✅ | ⬜ |

## Đóng góp chính của mình cho Ownword

- **Xây dựng giao diện (Frontend):** Mình trực tiếp phát triển và hoàn thiện các màn hình tương tác của Ownword để người học có thể mô tả ý tưởng, xem gợi ý từ, lưu vào WordBoard và thực hành ôn tập mượt mà. Làm trực tiếp với giao diện giúp mình nhận ra chỉ một lỗi nhỏ về trạng thái hiển thị cũng có thể làm gián đoạn trải nghiệm học.
- **Thiết kế và tinh chỉnh AI prompt:** Mình phụ trách viết và thử nghiệm các prompt cho tính năng AI của Ownword nhằm đảm bảo kết quả trả về đúng trọng tâm, đúng định dạng để Frontend dễ xử lý. Việc tinh chỉnh prompt đòi hỏi phải thử đi thử lại trên nhiều tình huống nhập liệu thực tế của người học thay vì chỉ dựa trên vài ví dụ mẫu.
- **Xử lý lỗi nghẽn request ban đầu và hết quota người dùng:** Một trong những bài toán khó nhất mình trực tiếp xử lý là tình trạng request ban đầu bị nghẽn và nhanh chóng làm cạn quota người dùng. Quá trình rà soát lại cách Frontend gửi yêu cầu kết hợp với cách tối ưu luồng gọi AI đã giúp giảm các request dư thừa, xử lý trạng thái tải và báo lỗi rõ ràng hơn, tránh tình trạng người dùng bị chạm giới hạn quota ngoài ý muốn.

## Những điểm mình cần cải thiện

- **Kỹ năng đọc và viết tài liệu:** Khi tiếp cận dịch vụ AWS hoặc thư viện mới, đôi lúc mình đọc lướt quá nhanh rồi lao vào thử sai ngay, dẫn đến tốn thời gian cho những chi tiết vốn đã được ghi rõ trong tài liệu. Ở chiều ngược lại, mình cũng cần rèn thói quen viết tài liệu kỹ hơn cho các thay đổi ở Frontend và prompt để đồng đội dễ theo dõi mà không phải hỏi lại nhiều lần.
- **Kỹ năng làm việc nhóm (Teamwork):** Dù mình khá chủ động và sẵn sàng dồn sức cho phần việc cá nhân, kỳ thực tập này cho mình thấy làm nhanh một mình là chưa đủ trong một dự án nhóm. Đã có những lúc mình nên trao đổi sớm hơn với các bạn làm Backend và hạ tầng trước khi chốt cách xử lý trên Frontend hoặc prompt. Thời gian tới, mình muốn chủ động cập nhật tiến độ, thống nhất giao diện dữ liệu và chia sẻ vướng mắc sớm hơn để cả nhóm phối hợp ăn ý hơn.
- **Củng cố thêm kiến thức hạ tầng cloud song song với AI:** Vì tập trung nhiều vào Frontend và AI prompt, mình muốn tiếp tục đào sâu kiến thức thực hành AWS để phối hợp hiệu quả hơn với các thành viên hạ tầng khi gỡ lỗi toàn hệ thống.
