---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# TÌM HIỂU AMAZON BEDROCK TRUSTED ACCESS API: KHI DOANH NGHIỆP VỪA MUỐN DÙNG AI MẠNH NHẤT, VỪA MUỐN TỰ GIỮ DỮ LIỆU

Tóm tắt bài viết mới trên **AWS Machine Learning Blog** về **Amazon Bedrock Trusted Access API** (kết hợp cùng Anthropic), bài viết này phân tích cách AWS giải quyết một bài toán thực tế rất lớn: làm sao để doanh nghiệp vừa tiếp cận được các mô hình AI thế hệ mới mạnh nhất, vừa giữ toàn quyền kiểm soát dữ liệu và tuân thủ bảo mật ngay trong tài khoản AWS của mình.

Các điểm chính cần nắm:

* **Bối cảnh vấn đề:** Các model thế hệ mới (**Frontier models**) như **Claude Fable, Claude Mythos** hay **Claude Opus 5.5 / Sonnet 5.5** (thông qua chương trình CVP) đòi hỏi các cơ chế giám sát an toàn (safety monitoring) chặt chẽ, nhưng doanh nghiệp vẫn cần tự nắm quyền sở hữu dữ liệu, khóa mã hóa và khả năng kiểm toán.
* **Mặt phẳng điều khiển tập trung:** Amazon Bedrock Trusted Access API cung cấp giao diện thống nhất để khám phá, kiểm tra điều kiện (`eligible`, `requestable`, `blocked`) và đăng ký các chương trình bảo vệ của nhà cung cấp model, đồng thời quản trị tập trung bằng **AWS IAM** và **SCPs**.
* **Hai tùy chọn đầu tiên cùng Anthropic (EFS & EDC):**
  * **Enterprise Frontier Safeguards (EFS):** Dữ liệu được mã hóa bằng **AWS KMS key** do doanh nghiệp tự quản lý và lưu trực tiếp trong **Amazon S3 bucket** thuộc tài khoản AWS của khách hàng; prompt và completion không bị Anthropic hay Bedrock lưu giữ.
  * **Enterprise Data Controls (EDC):** Sử dụng hạ tầng lưu trữ và khóa do AWS quản lý giúp triển khai đơn giản hơn mà vẫn đảm bảo nhà cung cấp model không lưu trữ dữ liệu.
* **Luồng kiến trúc hoạt động (6 bước):**
  1. Ứng dụng gửi yêu cầu suy luận (**Model request**) tới Amazon Bedrock inference.
  2. Bedrock chuyển dữ liệu qua **Retention and key services** (`bedrock.amazonaws.com`).
  3. Dữ liệu được mã hóa bằng **AWS KMS key** nằm trong tài khoản AWS của khách hàng.
  4. Dữ liệu sau mã hóa được ghi trực tiếp vào **Amazon S3 bucket** của khách hàng.
  5. Hệ thống **Automated safety monitoring** (vận hành tự động trên tài khoản của AWS) đọc dữ liệu để phát hiện rủi ro an toàn mà không có sự can thiệp xem thủ công từ nhân sự bên ngoài.
  6. Khi phát sinh cảnh báo, hệ thống tạo **Case for review** để chính đội ngũ bảo mật của doanh nghiệp xem xét và phản hồi; đồng thời **AWS CloudTrail** ghi nhận đầy đủ mọi lần truy cập KMS key và S3 bucket.

Kiến trúc này giúp dung hòa giữa nhu cầu ứng dụng AI tiên tiến nhất và yêu cầu bảo mật nghiêm ngặt của doanh nghiệp, mang lại sự minh bạch hoàn toàn thông qua KMS, S3 và CloudTrail.

![Blog 3 - Amazon Bedrock Trusted Access API](/images/3-BlogsPosted/blog3.jpg)

**Link bài đăng:** [AWS Study Group VN - Facebook Post](https://www.facebook.com/share/p/19Rm9k8a7p/)

**Hướng dẫn / Tài liệu tham khảo:**
* [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/)
* [Amazon Bedrock Security and Compliance](https://docs.aws.amazon.com/bedrock/latest/userguide/security.html)
