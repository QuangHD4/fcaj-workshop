---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tiếp tục phát triển TINA cục bộ song song với việc học.
* Tìm hiểu data lake, Glue, Athena, QuickSight, OpenSearch và quy trình agentic.

### Các công việc cần triển khai trong tuần này:

Các mục TINA ghi hoạt động trong repo theo tên người đóng góp. Mục ngày 09/11 và 13/11 dẫn đến các commit trước đó; lịch sử hiện có không ghi nhận commit vào hai ngày này và mức độ tham gia của từng cá nhân cần được xác nhận.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - (Dự án TINA) Xem backend và giao diện cuộc họp của discussion-review được bổ sung ngày 06/11.<br>- Làm quen data lake trên S3 và phân biệt dữ liệu thô với dữ liệu đã xử lý.<br>- Làm quen AWS Glue crawler, catalog và ETL. | 2026-11-09 | 2026-11-09 | [Lab data lake](https://000035.awsfcaj.com/)<br>[Lab Glue và Athena](https://000040.awsfcaj.com/)<br>[TINA review backend](https://github.com/poor-frog/TINA/commit/b2ca5692e76f5279826df6d7d7bad86131d3d8f6)<br>[meeting views](https://github.com/poor-frog/TINA/commit/1d1c8d963df8c87ea88164c0e066185f6b2ed022) |
| Thứ 3 | - Xem các bước phù hợp trong lab data lake và cách tổ chức dữ liệu.<br>- Xem ví dụ Glue catalog/ETL trong lab phân tích dữ liệu. | 2026-11-10 | 2026-11-10 | [Lab data lake](https://000035.awsfcaj.com/)<br>[Lab Glue và Athena](https://000040.awsfcaj.com/)<br>[TINA voice runtime commit](https://github.com/poor-frog/TINA/commit/1487215b0ee6d03e779d74fc823b34e483634474) |
| Thứ 4 | - (Dự án TINA) Benchmark các hướng discussion-review, bổ sung worker pipeline cho live-assist và giao diện cuộc họp.<br>- Làm quen cách query dữ liệu S3 bằng Amazon Athena.<br>- Làm quen dataset và dashboard trong QuickSight. | 2026-11-11 | 2026-11-11 | [Lab Athena](https://000106.awsfcaj.com/)<br>[Lab QuickSight (workshop data lake)](https://000070.awsfcaj.com/)<br>[TINA Knowledge UI commit](https://github.com/poor-frog/TINA/commit/51ae42dd762a4ac66f5b2ddeb2d523498d9edda9) |
| Thứ 5 | - Xem các bước phù hợp trong lab Athena và một query đơn giản.<br>- Xem các bước phù hợp trong lab QuickSight để tạo biểu đồ cơ bản. | 2026-11-12 | 2026-11-12 | [Lab Athena](https://000106.awsfcaj.com/)<br>[Lab QuickSight (workshop data lake)](https://000070.awsfcaj.com/)<br>[TINA voice assistant commit](https://github.com/poor-frog/TINA/commit/92aba695cff4b39232a39e13f222ccf0982d9886) |
| Thứ 6 | - (Dự án TINA) Xem các model wake-word đã được huấn luyện và bổ sung cho TINA ngày 12/11.<br>- Làm quen Amazon OpenSearch Service và các khái niệm tìm kiếm, index.<br>- Ôn workflow agentic, bao gồm quyết định của model và tool call. | 2026-11-13 | 2026-11-13 | [Tài liệu OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/)<br>[Tổng quan Agentic AI](https://aws.amazon.com/what-is/agentic-ai/)<br>[TINA wake-word commit](https://github.com/poor-frog/TINA/commit/23d26fd5520707ab91b61d179d9bb384f1990c20) |

### Kết quả đạt được tuần 9:

* Xem các thành phần discussion-review và wake-word của TINA; benchmark discussion-review và phát triển live-assist cùng giao diện cuộc họp.
* Mô tả luồng data lake trên S3 qua Glue catalog/ETL, truy vấn Athena và trực quan hóa QuickSight.
* Làm quen tìm kiếm và index trong OpenSearch, đồng thời ôn quyết định của model và tool call trong workflow agentic.
