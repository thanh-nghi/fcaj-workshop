---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Tìm hiểu kiến trúc AWS AppSync và mô hình GraphQL API được quản lý toàn diện hỗ trợ kết nối đa nguồn dữ liệu và cập nhật thời gian thực.
* Xây dựng các Unit Resolver bằng Velocity Template Language (VTL) kết nối trực tiếp Amazon DynamoDB cho đầy đủ thao tác CRUD, phân trang và truy vấn qua chỉ mục.
* Áp dụng cơ chế Optimistic Concurrency Control (expectedVersion) và thao tác với cấu trúc dữ liệu phức tạp (String Set, List of Maps) trong DynamoDB thông qua GraphQL.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Phần 3: AWS AppSync & GraphQL – Tổng quan & Chuẩn bị** <br>&emsp; + Tìm hiểu kiến trúc AWS AppSync kết nối đa nguồn dữ liệu (DynamoDB, Lambda, HTTP endpoints), tối ưu truy vấn và real-time subscriptions <br>&emsp; + Khởi tạo bảng DynamoDB AppSyncTutorial-Post qua CloudFormation template có sẵn <br>&emsp; + Tạo GraphQL API AWSAppSyncTutorial (Design from scratch), định nghĩa schema ban đầu và kết nối Data Source PostDynamoDBTable qua IAM role | 30/11/2026 | 30/11/2026 | <https://000086.awsfcaj.com/> <br> <https://000086.awsfcaj.com/2-tutorial-dynamodb-resolvers/> |
| 3 | - **Phần 3 (tiếp): DynamoDB Resolvers – PutItem & GetItem** <br>&emsp; + Gắn Unit Resolver viết bằng Velocity Template Language (VTL) vào mutation addPost với request mapping template PutItem và kiểm thử thêm bài viết vào bảng <br>&emsp; + Gắn VTL resolver vào query getPost truyền tham số id ánh xạ thao tác GetItem để truy xuất chi tiết bài viết từ DynamoDB | 01/12/2026 | 01/12/2026 | <https://000086.awsfcaj.com/2-tutorial-dynamodb-resolvers/> |
| 4 | - **Phần 3 (tiếp): UpdateItem, Quản lý xung đột & DeleteItem** <br>&emsp; + Viết VTL resolver cho updatePost dùng Update Expression; nâng cấp hỗ trợ cập nhật từng trường và tích hợp Optimistic Concurrency Control qua điều kiện expectedVersion <br>&emsp; + Bổ sung 2 mutation upvotePost và downvotePost sử dụng biểu thức số học ADD để tăng/giảm lượt bình chọn <br>&emsp; + Gắn resolver cho deletePost kèm điều kiện expectedVersion nhằm đảm bảo chỉ xóa bản ghi khi phiên bản dữ liệu trùng khớp | 02/12/2026 | 02/12/2026 | <https://000086.awsfcaj.com/2-tutorial-dynamodb-resolvers/> |
| 5 | - **Phần 3 (tiếp): Scan phân trang & Query qua Index** <br>&emsp; + Định nghĩa kiểu dữ liệu PaginatedPosts và query allPost(count, nextToken); viết VTL mapping template hỗ trợ giới hạn số lượng và phân trang theo token <br>&emsp; + Bổ sung query allPostsByAuthor(author, count, nextToken) trỏ tới chỉ mục author-index trong DynamoDB để lọc danh sách bài viết theo tác giả | 03/12/2026 | 03/12/2026 | <https://000086.awsfcaj.com/2-tutorial-dynamodb-resolvers/> |
| 6 | - **Phần 3 (tiếp): Cấu trúc dữ liệu phức tạp & Dọn dẹp tài nguyên** <br>&emsp; + Thao tác dạng Set: thêm thuộc tính tags: [String!], xây dựng query allPostsByTag (contains) và mutation addTag/removeTag (toán tử ADD/DELETE trên String Set) <br>&emsp; + Thao tác List of Maps: khai báo kiểu Comment (author, comment) và mảng comments: [Comment!], tạo mutation addComment dùng list_append chèn bình luận trực tiếp <br>&emsp; + Dọn dẹp toàn bộ AppSync GraphQL API, CloudFormation Stack bảng DynamoDB và IAM Roles liên quan | 04/12/2026 | 04/12/2026 | <https://000086.awsfcaj.com/> |

### Kết quả đạt được tuần 12:

* **Làm chủ AWS AppSync & VTL**: Thiết kế thành công GraphQL schema và viết trực tiếp VTL mapping template kết nối AWS AppSync với DynamoDB mà không cần qua tầng Lambda trung gian.
* **Xử lý truy vấn & Kiểm soát đồng thời**: Triển khai đầy đủ CRUD, phân trang theo nextToken, truy vấn qua Secondary Index (author-index) và chống xung đột ghi đè bằng expectedVersion.
* **Thao tác cấu trúc dữ liệu nâng cao**: Xử lý hiệu quả các kiểu dữ liệu lồng nhau như String Set (tags) và List of Maps (comments với list_append) trực tiếp ở tầng resolver, đồng thời dọn dẹp sạch tài nguyên sau thực hành.
