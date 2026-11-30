---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Dành thời gian cho công việc luồng ứng dụng TINA.
* Tiếp tục DynamoDB và tìm hiểu Route 53, CloudFront, Lambda.

### Các công việc cần triển khai trong tuần này:

Tài liệu TINA dưới đây sử dụng snapshot đầu tiên của repo ngày 31/10/2026 và không xác nhận công việc đã thực hiện vào các ngày trước đó.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Xác định trợ lý cuộc họp tự vận hành có thể tham gia cuộc họp và phiên âm.<br>- Thực hành các bước lab DynamoDB về table và item. | 2026-10-19 | 2026-10-19 | [Lab DynamoDB](https://000060.awsfcaj.com/)<br>[TINA initial README](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/README.md) |
| Thứ 3 | - Phác thảo luồng yêu cầu từ Terminal qua gateway đến API cuộc họp.<br>- Làm quen DNS với Route 53 và phân phối nội dung qua CloudFront. | 2026-10-20 | 2026-10-20 | [Lab Route 53](https://000010.awsfcaj.com/)<br>[Lab CloudFront](https://000094.awsfcaj.com/)<br>[TINA initial architecture](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/docs/views/containers.mmd) |
| Thứ 4 | - Phác thảo bot cuộc họp, dịch vụ phiên âm và nơi lưu các đoạn transcript.<br>- Xem các bước phù hợp của lab Route 53, CloudFront và luồng xử lý yêu cầu. | 2026-10-21 | 2026-10-21 | [Lab Route 53](https://000010.awsfcaj.com/)<br>[Lab CloudFront](https://000094.awsfcaj.com/)<br>[TINA initial architecture](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/docs/views/containers.mmd) |
| Thứ 5 | - Xác định các kết nối PostgreSQL, object storage và Redis của API cuộc họp.<br>- Tìm hiểu serverless, Lambda function, trigger và các tình huống sử dụng. | 2026-10-22 | 2026-10-22 | [Lab Lambda](https://000022.awsfcaj.com/)<br>[TINA initial architecture](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/docs/views/containers.mmd) |
| Thứ 6 | - Theo dõi cách gateway kết nối Terminal với API agent và API cuộc họp.<br>- Thực hành các phần phù hợp của lab Lambda và ôn luồng sự kiện của function. | 2026-10-23 | 2026-10-23 | [Lab Lambda](https://000022.awsfcaj.com/)<br>[TINA initial architecture](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/docs/views/containers.mmd) |

### Kết quả đạt được tuần 6:

* Phác thảo luồng TINA từ Terminal qua gateway đến API, bot cuộc họp, phiên âm và các thành phần lưu trữ.
* Thực hành table và item DynamoDB; giải thích vai trò của Route 53 và CloudFront trong DNS và phân phối nội dung.
* Mô tả mô hình serverless, Lambda function, trigger và luồng xử lý sự kiện cơ bản.
