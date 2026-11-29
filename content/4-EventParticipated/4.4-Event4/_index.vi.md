---
title: "Event 4"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Bài thu hoạch: "Cloud Mastery"

### Tổng quan sự kiện

**Cloud Mastery** do cộng đồng First Cloud AI Journey (FCAJ) tổ chức dành cho sinh viên đại học tại Thành phố Hồ Chí Minh. Tôi tham dự từ **9:00 đến 11:45 thứ Bảy, ngày 14/11/2026**, tại văn phòng AWS Việt Nam ở tầng 26, tòa nhà Bitexco Financial Tower, số 2 Hải Triều.

### Mục tiêu sự kiện

- Củng cố kiến thức nền tảng về Cloud và liên hệ với các kiến trúc AWS thực tế.
- Học hỏi từ mentor về yêu cầu của ngành, lộ trình nghề nghiệp, chứng chỉ và kỹ năng cần thiết trong Cloud, DevOps và AI/ML.
- Tìm hiểu việc ứng dụng AI và các thành phần cần thiết để xây dựng ứng dụng agent.
- Ôn lại kiến thức qua phiên hỏi đáp mở và trò đố vui, đồng thời gặp gỡ sinh viên và thành viên FCAJ.

### Diễn giả

- **Khang Duong** – Thành viên FCAJ.
- **Khuong Huynh** – FCAJ; diễn giả phiên giới thiệu nâng cao về Bedrock AgentCore.
- **Bao Nguyen** – FCAJ; diễn giả phần demo ứng dụng chatbot.

### Nội dung nổi bật

#### Chia sẻ kỹ thuật: Ứng dụng AI

- Những ví dụ về doanh nghiệp áp dụng AI cho thấy cách các nhóm đưa AI vào quy trình hiện có để cải thiện năng suất.
- Phần trao đổi khuyến khích người tham gia xác định công việc hữu ích, tìm hiểu con người và quy trình liên quan, rồi đánh giá kết quả AI hỗ trợ.
- Các ví dụ giúp liên hệ xu hướng AI với câu hỏi thực tế: một nhóm có thể dùng công cụ trong công việc hằng ngày như thế nào?

#### Giới thiệu nâng cao Amazon Bedrock AgentCore

Phiên chia sẻ giới thiệu bốn khía cạnh cần quan tâm khi vận hành AI agent:

- **Runtime:** Môi trường để agent chạy và xử lý yêu cầu.
- **Identity:** Xác thực và kiểm soát quyền truy cập vào tài nguyên, công cụ agent cần.
- **Memory:** Lưu ngữ cảnh hội thoại và thông tin hữu ích cho các lần tương tác tiếp theo.
- **Observability:** Quan sát hành vi và các tín hiệu vận hành để hiểu, xử lý vấn đề của agent.

Bài trình bày minh họa cơ chế phân quyền của AgentCore Identity và Gateway, đồng thời phân biệt sự kiện hội thoại ngắn hạn với thông tin được trích xuất vào bộ nhớ dài hạn.

#### Demo: Chatbot phù hợp cho sinh viên tìm hiểu

Bao Nguyen trình bày một chatbot đơn giản, dùng các thành phần AgentCore làm khung tham chiếu cho những khả năng cần có của ứng dụng agent. Ví dụ đề cập những tài nguyên sinh viên có thể tiếp cận và các lựa chọn free tier cùng các công cụ sau:

- **Strands Agents** để xây dựng agent và kết nối hành vi của agent với công cụ.
- **Tavily** cung cấp khả năng tìm kiếm trên web.
- **Langfuse** hỗ trợ quan sát và theo dõi hoạt động của ứng dụng.
- **Amazon DynamoDB** làm nơi lưu trữ thông tin của ứng dụng.

Slide kiến trúc cũng thể hiện hạ tầng AWS, bao gồm Amazon ECS trên Fargate, Application Load Balancer và NAT gateway. Ví dụ cho thấy một ứng dụng agent hữu ích cần nhiều hơn mô hình và prompt: quyền truy cập, lưu trữ, môi trường chạy và giám sát đều quan trọng. Điều kiện free tier và tổng chi phí phụ thuộc vào tài nguyên và mức sử dụng thực tế.

#### Hỏi đáp mở và đố vui tương tác

- Phiên hỏi đáp kéo dài tạo không gian để sinh viên nêu câu hỏi kỹ thuật và trao đổi với mentor về lộ trình học, chuẩn bị nghề nghiệp.
- Lắng nghe câu hỏi từ sinh viên nhiều trường giúp tôi nhận ra những khó khăn và mục tiêu chung.
- Trò đố vui cuối buổi giúp người tham gia ôn lại nội dung buổi sáng và kiến thức AWS tổng quát.
- Ban tổ chức cũng giới thiệu sự kiện AWS Student Community Day Vietnam 2026 sắp diễn ra.

### Bài học rút ra

#### Dùng các khả năng của agent làm khung thiết kế

Runtime, identity, memory và observability là những khía cạnh hữu ích khi suy nghĩ về hệ thống agent. Một dự án có thể chọn công cụ phù hợp với từng nhu cầu thay vì mặc định một framework phải cung cấp mọi thứ.

#### Kết hợp học tập với phản hồi thực tế

Ví dụ doanh nghiệp, bản demo kiến trúc, phiên hỏi đáp và trò đố vui giúp tôi dễ liên hệ nội dung với công việc. Xây dựng một ứng dụng nhỏ và nhờ người khác nhận xét có thể làm lộ ra những câu hỏi mà chỉ học lý thuyết khó thấy được.

### Ứng dụng vào công việc

- Phác thảo nhu cầu về môi trường chạy, truy cập, bộ nhớ và khả năng quan sát của tính năng AI trước khi chọn thành phần.
- Thử nghiệm một agent nhỏ có sử dụng công cụ như tìm kiếm web, đồng thời kiểm soát quyền và thông tin nhạy cảm.
- Bổ sung trace hoặc log để hiểu lỗi và xem lại hoạt động của ứng dụng.
- Kiểm tra điều kiện free tier và ước tính chi phí của từng tài nguyên trước khi triển khai dự án sinh viên.
- Dùng phản hồi từ mentor, tài liệu và thực hành để điều chỉnh lộ trình học Cloud.

### Trải nghiệm sự kiện

Cloud Mastery kết nối các ví dụ AI thực tế với câu hỏi của sinh viên về việc xây dựng sự nghiệp trong lĩnh vực công nghệ. Phần giới thiệu AgentCore và bản demo chatbot giúp tôi nhìn thấy cách các dịch vụ và công cụ kết hợp trong một ứng dụng lớn hơn.

#### Học qua trao đổi cởi mở

- Phiên hỏi đáp kéo dài biến sự kiện thành cuộc trao đổi tương tác dựa trên câu hỏi của sinh viên.
- Lắng nghe các bạn từ nhiều trường mở rộng góc nhìn của tôi về những trở ngại kỹ thuật thường gặp và cách chuẩn bị nghề nghiệp.
- Trò đố vui và phần giới thiệu AWS Student Community Day tiếp thêm động lực để tôi tiếp tục xây dựng và tham gia cộng đồng FCAJ.

### Một số hình ảnh sự kiện

![Những người tham gia Cloud Mastery ngày 14/11](/images/4-Event/4-meetup-14-11-1.jpg)

*Những người tham gia Cloud Mastery ngày 14/11.*

![Phần trình bày về phân quyền trong AgentCore Gateway](/images/4-Event/4-meetup-14-11-2.jpg)

*Phần trình bày về phân quyền với AgentCore Gateway và Identity.*

![Phần trình bày về bộ nhớ ngắn hạn và dài hạn của AgentCore](/images/4-Event/4-meetup-14-11-3.jpg)

*Tổng quan về AgentCore Memory.*

![Kiến trúc ứng dụng chatbot trên AWS](/images/4-Event/4-meetup-14-11-4.jpg)

*Kiến trúc AWS được trình bày cho ứng dụng chatbot.*

> Cloud Mastery cho tôi một cách thực tế để suy nghĩ về kiến trúc AI agent và nhấn mạnh giá trị của việc xây dựng, đặt câu hỏi và học cùng cộng đồng.
