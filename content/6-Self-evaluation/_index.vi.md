---
title: "Tự đánh giá"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b>6.</b> "
---

Trong kỳ thực tập First Cloud AI Journey (14/09/2026 – 13/12/2026), mình cùng nhóm đã phát triển **Ownword**—ứng dụng hỗ trợ người học tiếng Anh chuyển hóa vốn từ vựng thụ động (nhận ra khi đọc nhưng ít dùng khi viết) thành vốn từ chủ động. Người học có thể mô tả ý tưởng để tìm từ phù hợp, lưu vào WordBoard và ôn tập lại theo ngữ cảnh. Xuất phát từ chuyên ngành Trí tuệ nhân tạo tại Đại học FPT, mình tập trung định hình trải nghiệm từ vựng và luyện tập, đồng thời trực tiếp tham gia triển khai, kiểm thử hệ thống thử nghiệm trên AWS.

Phần [Workshop Ownword](../5-workshop/) ghi lại kiến trúc nhóm đã triển khai với ứng dụng chạy trên Amazon Lightsail và dữ liệu người học nằm trong cơ sở dữ liệu Amazon RDS riêng tư. Ở mảng AWS, mình phụ trách cấu hình đăng nhập Google qua Amazon Cognito và kiểm tra luồng gửi email cảnh báo sao lưu. Mỗi khi kết quả thực tế khác với tài liệu lab, cả nhóm cùng kiểm tra lại cơ chế hoạt động của dịch vụ để tự tìm hướng xử lý.

## Bảng tự đánh giá

| STT | Tiêu chí | Nội dung tự đánh giá | Tốt | Khá | Trung bình |
| ---: | --- | --- | :---: | :---: | :---: |
| 1 | Khối lượng đóng góp | Mức độ đảm nhận và hoàn thành trọn vẹn phần việc được giao | ✅ | ⬜ | ⬜ |
| 2 | Kết quả đóng góp | Giá trị thực tế mang lại cho sản phẩm Ownword và tiến độ chung | ✅ | ⬜ | ⬜ |
| 3 | Tính chủ động | Tự phát hiện điểm chưa hợp lý, đề xuất cải tiến và nhận thêm việc | ⬜ | ✅ | ⬜ |
| 4 | Làm việc nhóm | Cập nhật tiến độ minh bạch, lắng nghe và hỗ trợ các thành viên khác | ✅ | ⬜ | ⬜ |
| 5 | Hiệu quả học tập | Quản lý thời gian khi gặp vướng mắc và biết lúc nào cần hỏi | ⬜ | ✅ | ⬜ |
| 6 | Tiếp thu góp ý | Chuyển hóa nhận xét từ mentor và đồng đội thành chỉnh sửa cụ thể | ✅ | ⬜ | ⬜ |
| 7 | Kiến thức AWS cơ bản | Giải thích được vai trò từng dịch vụ đã học và ngữ cảnh áp dụng | ✅ | ⬜ | ⬜ |
| 8 | Áp dụng AWS vào Ownword | Mức độ phù hợp giữa dịch vụ lựa chọn với bài toán thực tế của dự án | ⬜ | ✅ | ⬜ |
| 9 | Đáp ứng thời hạn | Hoàn thành đúng mốc thời gian và chủ động báo sớm khi có trở ngại | ✅ | ⬜ | ⬜ |
| 10 | Sắp xếp ưu tiên | Tập trung xử lý những đầu việc quan trọng giúp cả nhóm đi tiếp | ✅ | ⬜ | ⬜ |
| 11 | Duy trì tiến độ | Giữ nhịp độ làm việc ổn định và cập nhật worklog hằng tuần đầy đủ | ✅ | ⬜ | ⬜ |
| 12 | Chất lượng công việc | Độ chỉn chu trước khi bàn giao để hạn chế phát sinh sửa lỗi cho nhóm | ⬜ | ✅ | ⬜ |

## Đóng góp chính cho dự án Ownword

Trong quá trình làm việc cùng nhóm, mình tham gia chuyển hóa nhu cầu người học thành luồng tính năng cụ thể, dùng Codex để hỗ trợ lập trình—chỉnh sửa, đồng thời trực tiếp cấu hình và kiểm thử bản thử nghiệm trên AWS:

- **Trải nghiệm từ vựng & WordBoard:** Mình phát hiện các từ thêm thủ công bị trống phần định nghĩa trên WordBoard và thẻ ôn tập, nên đề xuất cho phép lưu từ ngay lập tức rồi tự động bổ sung định nghĩa ở chế độ nền. Mình cũng đề xuất hiển thị thêm nghĩa tiếng Việt ngay trong danh sách gợi ý đầu tiên và thu gọn nút phát âm để thẻ WordBoard cân đối hơn.
- **Tính năng luyện tập & Flashcard:** Mình thiết kế bộ phím tắt bàn phím cùng thao tác chạm lật thẻ trên di động cho chế độ Quick Review, đồng thời phát hiện lỗi gợi ý chữ cái đầu tự hiện trước khi người học bấm xem. Với bài tập đặt câu, để người học tự do viết theo bất kỳ chủ đề nào miễn đúng ngữ cảnh, mình đề xuất bỏ trường chủ đề cố định khỏi dữ liệu gửi lên mô hình chấm điểm.
- **Cấu hình định danh & sao lưu trên AWS:** Mình thiết lập Google làm nhà cung cấp danh tính trong Amazon Cognito, chạy triển khai liên kết tài khoản qua AWS CloudShell và kiểm tra xác nhận người dùng đăng nhập bằng Google vẫn mở đúng dữ liệu WordBoard sẵn có. Ngoài ra, mình thực hiện thiết lập sao lưu lên Amazon S3, áp dụng bản sửa quyền KMS cho kênh cảnh báo vận hành và kiểm tra email cảnh báo thử gửi về hộp thư thành công.

## Những điểm cần cải thiện

- **Chú ý bài toán chi phí ngay từ khâu thiết kế:** Mình từng bỏ sót một số cách tối ưu chi phí AWS khá rõ ràng, may mắn được các bạn trong nhóm phát hiện kịp thời. Thời gian tới, mình cần tập thói quen ước lượng và so sánh chi phí dịch vụ ngay khi phương án kiến trúc còn dễ điều chỉnh.
- **Ghi chép có hệ thống khi gỡ lỗi hạ tầng:** Giai đoạn đầu thực tập, mình mất khá nhiều thời gian tìm nguyên nhân cho các lỗi như thiếu quyền IAM. Dù hiện tại đã khoanh vùng nhanh hơn, mình vẫn cần ghi lại rõ các giả thuyết đã kiểm tra để tránh lặp lại cùng một bước thử.
- **Đánh giá kỹ trước khi đưa dịch vụ mới vào dự án:** Mỗi khi học được một dịch vụ AWS mới, mình thường muốn áp dụng ngay vào Ownword; một vài lựa chọn ban đầu chưa thật sự vừa vặn với quy mô dự án nên phải thay thế lại. Lần sau mình sẽ đối chiếu kỹ nhu cầu thực tế trước khi tích hợp.
- **Kiểm tra kỹ hơn trước khi bàn giao code:** Dù luôn cố gắng giữ lịch sử Git sạch sẽ và code dễ đọc, một số thay đổi của mình vẫn vô tình gây lỗi khiến đồng đội phải mất thời gian xử lý lại. Trước khi gửi pull request hoặc bàn giao, mình cần tự rà soát kỹ hơn và ghi chú rõ những thay đổi ảnh hưởng đến cách chạy hoặc kiểm thử.
