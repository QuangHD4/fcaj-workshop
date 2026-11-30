---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tiếp tục phát triển TINA cục bộ trong tuần.
* Ôn Kiro, tính sẵn sàng và tìm hiểu CI/CD, IaC, ECS, ECR.

### Các công việc cần triển khai trong tuần này:

Các mục TINA ghi hoạt động trong repo theo tên người đóng góp. Commit không xác nhận mức độ tham gia của từng cá nhân.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Tiếp tục tìm hiểu Kiro và cách đánh giá các gợi ý của công cụ.<br>- Ôn tính sẵn sàng Multi-AZ, cô lập lỗi và phục hồi. | 2026-11-02 | 2026-11-02 | [Tài liệu Kiro](https://kiro.dev/docs/)<br>[Khung Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)<br>[TINA setup commit](https://github.com/poor-frog/TINA/commit/5c5c930375659499cd79253623856139c990bc7d) |
| Thứ 3 | - Làm quen các giai đoạn CI/CD và mục đích của tự động hóa phát hành.<br>- Làm quen Infrastructure as Code (IaC) và template CloudFormation. | 2026-11-03 | 2026-11-03 | [Lab CI/CD](https://000017.awsfcaj.com/)<br>[Lab CloudFormation](https://000037.awsfcaj.com/)<br>[TINA Knowledge commit](https://github.com/poor-frog/TINA/commit/2c6affab1bd8f3eaae54ef1a19c84ef5b047c15c) |
| Thứ 4 | - Xem các bước lab pipeline và xác định giai đoạn mã nguồn, build và triển khai.<br>- Xem một template CloudFormation đơn giản và các bước lab phù hợp. | 2026-11-04 | 2026-11-04 | [Lab CI/CD](https://000017.awsfcaj.com/)<br>[Lab CloudFormation](https://000037.awsfcaj.com/)<br>[TINA transcript commit](https://github.com/poor-frog/TINA/commit/e3e919ef12b7e35735b04c971b911cf28eba66d8) |
| Thứ 5 | - (Dự án TINA) Kiểm thử tính năng live transcript do các thành viên khác trong nhóm thực hiện trên bản deployment local, kiểm tra nơi lưu transcript và lập kế hoạch cho tính năng discussion-review.<br>- Làm quen ECS cluster, task definition và service.<br>- Làm quen ECR như nơi lưu trữ container image. | 2026-11-05 | 2026-11-05 | [Lab ECS và ECR](https://000016.awsfcaj.com/)<br>[TINA ASR commit](https://github.com/poor-frog/TINA/commit/0c7efb1b03d364c9681626538093e6e578dcb645) |
| Thứ 6 | - (Dự án TINA) Bổ sung backend cho discussion-review và giao diện cuộc họp, cùng smoke test local có sử dụng model.<br>- Xem các phần phù hợp trong lab triển khai ECS.<br>- Xem bước đưa image lên ECR và mối liên hệ với ECS. | 2026-11-06 | 2026-11-06 | [Lab ECS và ECR](https://000016.awsfcaj.com/)<br>[TINA review backend](https://github.com/poor-frog/TINA/commit/b2ca5692e76f5279826df6d7d7bad86131d3d8f6)<br>[meeting views](https://github.com/poor-frog/TINA/commit/1d1c8d963df8c87ea88164c0e066185f6b2ed022)<br>[local smoke test](https://github.com/poor-frog/TINA/commit/d1a8006ba3da4f34f9e56c1bcf9136c43440e34a) |

### Kết quả đạt được tuần 8:

* Kiểm thử live transcript TINA cục bộ, lập kế hoạch discussion-review và bổ sung backend, giao diện cùng smoke test.
* Mô tả pipeline CI/CD và vai trò của IaC, CloudFormation, ECS và ECR trong triển khai container.
* Ôn sử dụng Kiro và các khái niệm Multi-AZ, cô lập lỗi và phục hồi.
