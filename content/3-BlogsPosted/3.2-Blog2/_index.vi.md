---
title: "Blog 2"
date: 2026-11-17
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# TERRAFORM LÀ GÌ? TẠI SAO AWS LẠI SỬ DỤNG TERRAFORM ĐỂ TRIỂN KHAI S3 FILES?

Xuất phát từ một bài viết trên **AWS Storage Blog** về việc triển khai **Amazon S3 Files bằng Terraform**, bài viết này giải đáp thắc mắc quen thuộc với người mới làm quen với Cloud: Terraform là gì và tại sao nên dùng công cụ này thay vì tạo từng tài nguyên thủ công trên AWS Management Console?

Các điểm chính cần nắm:

* **Terraform là gì?** Là một công cụ **Infrastructure as Code (IaC)** do HashiCorp phát triển, cho phép định nghĩa và khởi tạo hạ tầng đám mây bằng mã nguồn khai báo, dễ dàng quản lý phiên bản (version control), tái sử dụng và kiểm duyệt thay đổi.
* **Tại sao dùng Terraform cho Amazon S3 Files?** Kiến trúc thực tế của S3 Files kết hợp rất nhiều thành phần phụ thuộc lẫn nhau (mạng VPC, mount targets đa vùng, access points, mã hóa KMS, quyền IAM và giám sát). Dùng Terraform giúp tự động hóa đồng bộ toàn bộ hạ tầng, tránh sai sót thủ công và đảm bảo nhất quán giữa các môi trường dev/staging/prod.
* **Tính sẵn sàng cao (Multi-AZ) trong VPC:** Triển khai các S3 Files Mount Targets (giao thức NFS v4.1+ qua cổng TCP 2049) trên nhiều Private Subnets thuộc các Availability Zones khác nhau (AZ A và AZ B).
* **Tích hợp đa dạng dịch vụ Compute:** Cho phép gắn kết (mount) hệ thống tệp S3 Files trực tiếp từ **Amazon EC2** (direct mount) hoặc qua **S3 Files Access Point** (giới hạn thư mục `/app-data` kèm danh tính POSIX uid/gid cố định) cho **Amazon ECS (Fargate)** và **AWS Lambda**.
* **Bảo mật & Giám sát toàn diện:** Kết hợp mã hóa dữ liệu bằng **AWS KMS**, phân quyền tối thiểu bằng **AWS IAM Policies**, đồng bộ hai chiều với **Amazon S3 Bucket (General Purpose)** và theo dõi trạng thái vận hành qua **Amazon CloudWatch**.

Việc triển khai Amazon S3 Files bằng Terraform không chỉ tiết kiệm thời gian cấu hình mà còn đặt nền tảng vững chắc cho quy trình vận hành hạ tầng hiện đại, an toàn và có thể lặp lại.

![Blog 2 - Terraform và Amazon S3 Files](/images/3-BlogsPosted/blog2.jpg)

**Link bài đăng:** [AWS Study Group VN - Facebook Post](https://www.facebook.com/share/p/1DXd6NJGTb/)

**Hướng dẫn / Tài liệu tham khảo:**
* [AWS Storage Blog](https://aws.amazon.com/blogs/storage/)
* [HashiCorp Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
