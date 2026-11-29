---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: "FCAJ Meet Up"

Từ **9:00 đến 12:00 ngày 24/10/2026**, tôi tham dự First Cloud AI Journey (FCAJ) Meet Up tại tầng 26, tòa nhà Bitexco Financial Tower, Thành phố Hồ Chí Minh. Năm phiên kỹ thuật kết nối các khái niệm Cloud và AI với những thách thức trong dự án thực tế.

### Mục tiêu sự kiện

- Khám phá ứng dụng thực tế của Cloud computing, AI và AI agent.
- Tìm hiểu ứng dụng giọng nói, chia sẻ tài nguyên, bảo mật và các thành phần cần thiết để vận hành agent.
- Xem cách agent có thể hỗ trợ phát triển phần mềm, đánh giá mã, giám sát và tự động hóa quy trình.
- Trao đổi với kỹ sư, tech lead và cộng đồng Cloud và AI.

### Diễn giả

- **Kiet Tran**, Revve AI – “Hear, Think, Speak – Building a Vietnamese Voice-AI Contact Center on AWS”.
- **Long Huynh**, Styl Solution – “AWS Resource Access Manager”.
- **Thinh Nguyen**, Styl Solution – “AWS Pentest with AWS Continuum / Security Agent”.
- **Xuan An**, Leader của AWS Student Builder Group HCMUTE – “Amazon Bedrock AgentCore”.
- **Khoa Kieu**, Tech Lead tại ACB, và **Nghi Danh**, AWS Community Builder – “Kiro Crew”.

### Nội dung nổi bật

#### Voice AI tiếng Việt trên AWS

Kiet Tran trình bày kiến trúc tổng đài AI và minh họa một cuộc phỏng vấn sơ bộ vị trí Cloud Engineer bằng tiếng Việt qua điện thoại. Ví dụ kết nối hệ thống điện thoại và media với nhận dạng giọng nói, LLM và chuyển văn bản thành giọng nói.

- Một cuộc hội thoại tự nhiên phụ thuộc vào toàn bộ quy trình, bao gồm xác định khi người gọi nói xong và cho phép ngắt lời.
- Một slide minh họa thời gian chờ kết thúc lượt nói khoảng **0,3–1,8 giây**; đây là một phần của tương tác, không phải thời gian phản hồi toàn bộ.
- Kiến trúc cũng cho thấy vai trò của các dịch vụ AWS trong việc chạy ứng dụng, lưu trữ dữ liệu, giám sát và truy cập mô hình.

#### Chia sẻ tài nguyên với AWS Resource Access Manager

- **AWS RAM** cho phép chia sẻ các tài nguyên được hỗ trợ giữa các tài khoản AWS, bao gồm những tài khoản trong AWS Organization.
- Tập trung tài nguyên dùng chung có thể đơn giản hóa quản trị và tránh tạo hạ tầng trùng lặp không cần thiết.
- IAM policy và service control policy (SCP) giữ vai trò khác nhau trong quản lý truy cập. Phiên chia sẻ nhấn mạnh việc xác định ranh giới quyền và áp dụng nguyên tắc quyền tối thiểu.

#### Kiểm tra bảo mật sớm với AWS Continuum / Security Agent

- Phiên trình bày đề cập đánh giá mã hạ tầng như Terraform và đưa kiểm tra bảo mật vào quy trình pull request trên GitHub hoặc GitLab.
- Kiểm thử có AI hỗ trợ, bao gồm kiểm thử xâm nhập trên môi trường SIT/UAT phù hợp, có thể giúp nhóm phát hiện vấn đề trước khi triển khai production.
- Các bước kiểm tra sớm hỗ trợ quy trình bảo mật tổng thể; con người vẫn cần xem xét và quyết định cách xử lý phát hiện.

#### Xây dựng agent với Amazon Bedrock AgentCore

- AgentCore Runtime cung cấp môi trường để chạy agent; phiên chia sẻ đề cập microVM cách ly cùng những cân nhắc về triển khai và chi phí, bao gồm EC2 Spot.
- Bộ nhớ ngắn hạn lưu các sự kiện tương tác của phiên, còn bộ nhớ dài hạn có thể trích xuất và giữ thông tin hữu ích qua nhiều phiên. Việc trích xuất bộ nhớ dài hạn diễn ra bất đồng bộ.
- Một agent dùng trong thực tế cần nhiều hơn mô hình: công cụ, danh tính, bộ nhớ, bảo mật, giám sát và chi phí vận hành đều ảnh hưởng đến thiết kế.

#### Kiro Crew và phát triển có AI hỗ trợ

- Các diễn giả trình bày cách agent hỗ trợ những việc lặp lại như đánh giá mã và kiểm tra hệ thống.
- Phiên này cũng giới thiệu cách tạo artifact từ thông tin thu thập được, bao gồm trực quan hóa ngay trong giao diện chat.
- Có thể xem mức sử dụng ngữ cảnh để hiểu lượng token tiêu thụ. Diễn giả đề cập tự động rút gọn ở khoảng **70–90%** ngữ cảnh như một cách cấu hình, cùng với việc loại bỏ thông tin cũ khỏi bộ nhớ.
- Guardrail và quyền phù hợp rất quan trọng khi agent có thể sử dụng công cụ hoặc tương tác với hạ tầng và thông tin xác thực.

### Bài học rút ra

#### Thiết kế cho toàn bộ tương tác

Bản demo giọng nói giúp tôi hình dung rõ độ trễ: ngay cả mô hình tốt cũng cần hệ thống xung quanh phản hồi nhanh. Xử lý tiếng nói, xác định lượt nói và hạ tầng kết nối các bước đều ảnh hưởng đến trải nghiệm.

#### Xem truy cập và bảo mật là một phần của kiến trúc

Chia sẻ tài nguyên chỉ hữu ích khi quyền truy cập được hiểu rõ. IAM, SCP, kiểm tra mã từ sớm và kiểm thử bảo mật đóng góp những lớp kiểm soát khác nhau.

#### Quan tâm toàn bộ vòng đời của agent

Runtime, công cụ, bộ nhớ và khả năng quan sát cũng quan trọng với ứng dụng agent như mô hình. Ngữ cảnh và bộ nhớ cần được duy trì để thông tin còn phù hợp và kiểm soát lượng token; các hành động với hệ thống thực tế cũng cần ranh giới rõ ràng và sự giám sát của con người.

### Ứng dụng vào công việc

- Tìm hiểu AI hỗ trợ đánh giá mã, điều tra vấn đề và kiểm tra lặp lại, đồng thời giữ bước xem xét của con người.
- Nghiên cứu chia sẻ tài nguyên giữa các tài khoản và áp dụng quyền tối thiểu khi thiết kế truy cập AWS.
- Tìm hiểu cách kiểm tra bảo mật trong pull request và kiểm thử ở môi trường phù hợp trước production.
- So sánh runtime và phương án bộ nhớ khi thiết kế tính năng AI hướng đến sử dụng thực tế.
- Đo độ trễ, độ tin cậy, bảo mật và chi phí; thiết lập quyền và guardrail phù hợp trước khi kết nối agent với công cụ.

### Trải nghiệm sự kiện

Buổi meet up tập hợp nhiều góc nhìn về hệ thống Cloud và AI thực tế. Bản demo giọng nói trực tiếp giúp tôi dễ theo dõi kiến trúc phức tạp, trong khi các phiên chia sẻ tài nguyên và bảo mật cho thấy hệ thống đáng tin cậy cần kiểm soát truy cập cẩn thận.

Các phần AgentCore và Kiro Crew đặc biệt hữu ích để hiểu những gì diễn ra xung quanh mô hình: agent chạy, ghi nhớ, dùng công cụ và được theo dõi như thế nào. Những ví dụ từ kỹ sư và diễn giả cộng đồng khuyến khích tôi đặt câu hỏi tốt hơn và tiếp tục học cùng mọi người.

### Một số hình ảnh sự kiện

![Những người tham gia FCAJ Meet Up ngày 24/10](/images/4-Event/3-meetup-24-10-1.jpg)

*Những người tham gia FCAJ Meet Up ngày 24/10.*

![Phần trình bày về phân nhánh AgentCore Memory](/images/4-Event/3-meetup-24-10-2.jpg)

*Ví dụ về phân nhánh AgentCore Memory.*

![Kiến trúc Voice AI của Revve trên AWS](/images/4-Event/3-meetup-24-10-3.jpg)

*Kiến trúc Voice AI của Revve trên AWS.*

![Slide trình bày các giai đoạn của cuộc gọi](/images/4-Event/3-meetup-24-10-4.jpg)

*Các giai đoạn của cuộc gọi Voice AI, từ đầu vào giọng nói đến phản hồi bằng lời.*

> Buổi meet up giúp tôi kết nối từng khái niệm AWS và AI với công việc thực tế để xây dựng, bảo vệ và vận hành một hệ thống hoàn chỉnh.
