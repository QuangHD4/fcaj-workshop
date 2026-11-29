---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch: "AWS Cloud & AI Day 2026: HCMC Watch Party"

Từ **8:30 đến 17:00 ngày 29/09/2026**, tôi tham dự buổi xem chung tại Thành phố Hồ Chí Minh của AWS Cloud and AI Day Hanoi, tại văn phòng AWS Việt Nam ở tầng 26, tòa nhà Bitexco Financial Tower, số 2 Hải Triều. Chương trình kết hợp góc nhìn của AWS với những câu chuyện từ khách hàng về Cloud, AI và vòng đời phát triển phần mềm. [Trang chính thức của sự kiện](https://aws.amazon.com/events/cloud-day-hanoi/) cung cấp chương trình và thông tin về phiên keynote.

### Mục tiêu sự kiện

- Tìm hiểu những phát triển về nền tảng dữ liệu, hiện đại hóa Cloud và AWS Local Zones.
- Khám phá các xu hướng Cloud, AI và AI agent thông qua những ứng dụng trong doanh nghiệp.
- Hiểu cách AI hỗ trợ lập trình, bảo mật, triển khai và xử lý sự cố trong vòng đời phát triển phần mềm (SDLC).

### Diễn giả phiên keynote

- **Jennifer Wicks** – Đại sứ Hoa Kỳ tại Việt Nam.
- **Werner Vogels** – Giám đốc Công nghệ, Amazon.com.
- **Eric Yeo** – Country General Manager phụ trách Malaysia, Việt Nam và Đông Dương, AWS.
- **Jens Lottner** – Tổng Giám đốc, Techcombank.
- **Mai Le** – Director of Product Management, Katalon.

### Nội dung nổi bật

#### Keynote: Biến ý tưởng thành hiện thực

- Werner Vogels chia sẻ về văn hóa kỹ thuật đằng sau AWS: làm việc trong những giới hạn, đặt lại câu hỏi về các giả định và đầu tư vào phần nền tảng để những ý tưởng mới trở nên khả thi.
- Eric Yeo giới thiệu cách AWS cung cấp công cụ và nguồn lực cho các nhóm phát triển, bao gồm AI agent hỗ trợ phát triển phần mềm, hiện đại hóa hệ thống và bảo mật.
- Phiên keynote kết nối hạ tầng Cloud và nền tảng dữ liệu với hành trình ứng dụng AI trong doanh nghiệp.
- Mai Le và Jens Lottner mang đến góc nhìn từ Katalon và Techcombank về việc xây dựng, vận hành trên AWS.

#### From Sprints to AI-Native Delivery: TCBS' Transformation of SDLC

- Techcom Securities (TCBS) chia sẻ cách áp dụng **Kiro** và phương pháp **AI Development Lifecycle (AI-DLC)** trong phát triển phần mềm.
- Phiên trình bày mô tả sự chuyển đổi từ cách bàn giao tập trung vào sprint sang thực hành kỹ thuật có AI hỗ trợ trong toàn bộ SDLC.
- TCBS cho biết thời gian phát triển đã giảm **26%** và trình bày cách nhóm mở rộng từ thử nghiệm ban đầu sang áp dụng rộng hơn.
- Trường hợp này cho thấy đưa công cụ AI vào công việc cũng đòi hỏi thay đổi thói quen kỹ thuật, văn hóa nhóm và cách đánh giá kết quả.

#### AWS Security Agent: Proactive AppSec from Design to Deployment

- Phiên chia sẻ tìm hiểu cách đánh giá bảo mật có AI hỗ trợ có thể dựa trên yêu cầu của tổ chức và giúp phát hiện vấn đề sớm hơn.
- AWS Security Agent, hiện thuộc **AWS Continuum**, được giới thiệu cùng các khả năng như đánh giá thiết kế, mã nguồn và kiểm thử xâm nhập ứng dụng theo yêu cầu.
- Các hoạt động đánh giá và kiểm thử hỗ trợ đội bảo mật ở nhiều giai đoạn bàn giao, nhưng con người vẫn cần xem xét và xử lý những phát hiện.
- Buổi chia sẻ đề cập các lựa chọn miễn phí và trả phí. Theo tài liệu AWS hiện tại, một số chức năng đánh giá không tính phí trong thời gian preview, còn kiểm thử xâm nhập theo yêu cầu được tính theo thời gian làm việc của agent; xem [tài liệu giá và thanh toán của AWS](https://docs.aws.amazon.com/securityagent/latest/userguide/pricing.html) để biết điều kiện hiện hành.

#### Tackling Anti-patterns with AI-Driven Development Lifecycle (AI-DLC)

- Phiên này nhấn mạnh rằng tạo mã chỉ là một phần của phát triển: ra quyết định, kiểm chứng và giám sát vẫn rất quan trọng, nhất là với hệ thống cũ và yêu cầu thay đổi.
- Lập trình viên vẫn cần hiểu luồng xử lý từ đầu đến cuối và có khả năng debug mã do agent tạo ra.
- Nên chia công việc phức tạp thành các phần nhỏ, cung cấp ngữ cảnh phù hợp về hàm, tệp và trách nhiệm của từng phần. Chuẩn bị unit test hữu ích từ sớm để agent có thể kiểm tra kết quả.
- Tránh đưa quá nhiều thông tin không liên quan vào ngữ cảnh hoặc giao cho agent phạm vi quá rộng.
- Những câu hỏi còn mở gồm tần suất họp khi năng suất thay đổi, cách phân tích và chia nhỏ codebase hiện có để cung cấp ngữ cảnh cho agent, khi nào nên duy trì hoặc viết lại, và những thước đo nào có ý nghĩa hơn số dòng mã.

#### From Symptom to Source: AI-Driven Root Cause Analysis in Minutes

- GoTyme trình bày quy trình điều tra sự cố dùng **AWS DevOps Agent** để theo dõi vấn đề qua nhiều dịch vụ và tài khoản.
- Ví dụ kết hợp trace hiệu năng ứng dụng, metric từ Datadog và tín hiệu hạ tầng để liên hệ triệu chứng với nguyên nhân có thể xảy ra.
- Phiên này cho thấy điều tra tự động có thể giúp giảm thời gian thu thập bằng chứng khi có sự cố, còn kỹ sư sử dụng kết quả để quyết định bước tiếp theo.

### Bài học rút ra

#### Phát triển có AI hỗ trợ vẫn cần định hướng của con người

Phạm vi công việc rõ ràng, ngữ cảnh phù hợp, các bài kiểm thử và hiểu biết về toàn hệ thống giúp việc dùng AI hiệu quả hơn. Lập trình viên vẫn chịu trách nhiệm đánh giá mã được tạo và xác định mã có đáp ứng yêu cầu thực tế hay không.

#### Bảo mật và vận hành cần được xem xét xuyên suốt

Đánh giá thiết kế, kiểm tra mã, kiểm thử xâm nhập và điều tra sự cố phục vụ những giai đoạn khác nhau của vòng đời phần mềm. Tích hợp chúng vào quy trình giúp nhóm nhìn thấy rủi ro và vấn đề vận hành sớm hơn.

#### Áp dụng AI là thay đổi của cả nhóm

Ví dụ từ TCBS cho thấy chỉ có công cụ AI không tự tạo ra một quy trình mới. Nhóm còn cần cùng học, điều chỉnh cách làm việc và chọn phương pháp đo lường kết quả phù hợp.

### Ứng dụng vào công việc

- Chia công việc phát triển thành các bước nhỏ, dễ xem xét và chỉ cung cấp ngữ cảnh liên quan cho AI ở từng bước.
- Viết hoặc cập nhật các bài kiểm thử có ý nghĩa và kiểm tra thay đổi do AI tạo ra trước khi chấp nhận.
- Tìm hiểu cách đưa đánh giá bảo mật và kiểm thử với phạm vi phù hợp vào sớm hơn trong quá trình bàn giao.
- Kết hợp log, metric và trace khi xử lý sự cố; đánh giá khả năng dùng agent để hỗ trợ thu thập bằng chứng.
- Theo dõi kết quả như thời gian tiết kiệm và chất lượng đầu ra thay vì dựa vào lượng mã được tạo.

### Trải nghiệm sự kiện

Buổi xem chung giúp tôi có cái nhìn rộng hơn về cách các tổ chức áp dụng Cloud và AI vào công việc kỹ thuật. Những câu chuyện từ khách hàng đặc biệt hữu ích vì chúng liên hệ công cụ mới với cách làm việc của nhóm và các thách thức vận hành.

#### Học từ ví dụ thực tế

- Phiên TCBS cho thấy nỗ lực của cả tổ chức khi đưa AI vào quá trình phát triển.
- Các phiên về bảo mật và GoTyme gắn việc dùng AI với hai nhu cầu cụ thể: tìm lỗ hổng và điều tra sự cố.

#### Trao đổi và suy ngẫm

- Sự kiện tạo cơ hội học cùng những người quan tâm đến Cloud và AI và suy ngẫm về các câu hỏi được đặt ra trong chương trình.
- Tôi hiểu rõ hơn vai trò của lập trình viên trong việc cung cấp ngữ cảnh, kiểm chứng đầu ra và hiểu hệ thống đang được thay đổi.

### Một số hình ảnh sự kiện

![Bảng giới thiệu AWS Cloud and AI Day](/images/4-Event/2-cloud-ai-day.jpg)

*Bảng giới thiệu AWS Cloud and AI Day tại buổi xem chung.*

![Lịch trình AWS Cloud and AI Day tại buổi xem chung](/images/4-Event/2-cloud-ai-day-2.jpg)

*Lịch trình AWS Cloud and AI Day tại buổi xem chung.*

![Những người tham gia buổi xem chung AWS Cloud and AI Day](/images/4-Event/2-cloud-ai-day-3.jpg)

*Những người tham gia buổi xem chung AWS Cloud and AI Day.*

> Sự kiện giúp tôi nhìn việc phát triển có AI hỗ trợ như một thực hành kỹ thuật toàn diện, kết nối con người, ngữ cảnh, kiểm thử, bảo mật và vận hành.
