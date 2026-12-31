---
title: "Event 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---



# BUỔI MEET UP ĐẦY NĂNG LƯỢNG: FIRST CLOUD AI JOURNEY (24/10/2026)

### Mục Đích Của Sự Kiện

Dựa trên nội dung bài recap bạn chia sẻ, mục đích chính của buổi meetup First Cloud AI Journey (24/10/2026) bao gồm:

- Cầu nối giữa lý thuyết và thực tiễn doanh nghiệp: Giúp các bạn sinh viên và thành viên trong cộng đồng tiếp cận với những bài toán, kiến trúc hệ thống (Voice AI, chia sẻ tài nguyên, bảo mật, AI Agent) đang được triển khai thực tế tại doanh nghiệp thông qua chia sẻ từ các Tech Lead, kỹ sư và đại diện cộng đồng.

- Cập nhật công nghệ chuyên sâu về Cloud & AI Agent trên AWS: Trang bị kiến thức từ tối ưu chi phí, quản trị phân quyền, bảo mật tự động (pentest/review code từ sớm) cho đến cách đưa AI Agent lên môi trường production và vận hành 24/7 một cách an toàn, hiệu quả (quản lý memory, context window, guardrails).

- Tạo sân chơi học hỏi và kết nối cộng đồng: Xây dựng một không gian giao lưu công nghệ cởi mở, nơi người tham gia có thể hỏi đáp kỹ thuật trực tiếp, mở rộng mạng lưới kết nối (networking) và có thêm động lực phát triển trên con đường học tập, làm việc với Cloud ("hành trình lên mây").


### Danh Sách Diễn Giả

Dù chỉ gói gọn trong 3 tiếng (9:00 - 12:00 AM) tại tầng 26, Bitexco Financial Tower, buổi meetup vẫn mang lại cực kỳ nhiều giá trị thực tiễn qua 5 phần chia sẻ đầy tâm huyết:

1. Session 1: Hear, Think, Speak - Building a Vietnamese voice-AI contact center on AWS (Anh Kiệt Trần - Revve AI)
Đi sâu vào kiến trúc Voice AI với bài toán tối ưu độ trễ xuống chỉ còn khoảng ~1.8 giây để đảm bảo cuộc hội thoại diễn ra trôi chảy. Màn live demo AI gọi điện phỏng vấn sơ tuyển vị trí Cloud Engineer bằng tiếng Việt thực sự mượt mà và gây ấn tượng mạnh.

2. Session 2: AWS Resource Access Manager (Anh Long Huỳnh - Styl Solution)
Chia sẻ phương pháp chia sẻ tài nguyên an toàn giữa các tài khoản trong AWS Organization. Cách làm này vừa tối ưu chi phí, tập trung hóa việc quản trị mạng, vừa phối hợp chặt chẽ giữa IAM policy và SCP để đảm bảo phân quyền luôn nằm trong giới hạn an toàn.

3. Session 3: AWS Pentest with AWS Continuum / Security Agent (Anh Thịnh Nguyễn - Styl Solution)
Giới thiệu quy trình kiểm tra bảo mật hạ tầng từ giai đoạn sớm (shift-left security): tích hợp công cụ review Terraform vào trực tiếp Pull Request trên GitLab/GitHub để phát hiện lỗi ngay, kết hợp dùng Security Agent mô phỏng người dùng thật nhằm tự động pentest trên môi trường SIT/UAT trước khi đưa lên production.

4. Session 4: Amazon Bedrock AgentCore (Anh Xuân An - Leader AWS Student Builder Group HCMUTE)
Mang đến góc nhìn tổng quan về hai trụ cột khi vận hành AI Agent ở môi trường thực tế: Agent Runtime (tối ưu chi phí bằng cách chạy MicroVM trên EC2 Spot) và hệ thống Memory (tách biệt rõ ràng giữa Short-term đồng bộ và Long-term bất đồng bộ để Agent nắm bắt ngữ cảnh người dùng sâu sắc hơn).

5. Session 5: Kiro Crew (Anh Khoa Kiều - Tech Lead ACB & Anh Nghi Danh - AWS Community Builder)
Đây là phần mình tâm đắc nhất, tập trung vào bài toán vận hành AI Agent 24/7 để tự động review code và giám sát hệ thống. Phần Q&A kỹ thuật cuối buổi thực sự cuốn hút với nhiều kiến thức thực chiến:
- Tạo Artifacts bằng Kiro Crew: Tự động thu thập dữ liệu tuyển dụng thực tế và trực quan hóa thành biểu đồ thống kê ngay trong khung chat.
- Kiểm soát Context Window: Ứng dụng cơ chế Auto Compact khi ngữ cảnh chạm mức 70-90%, đi kèm tính năng Break down context để theo dõi sát sao lượng token tiêu thụ của từng thành phần.
- Quản trị Memory & Guardrails: Giải pháp dọn dẹp bộ nhớ cũ nhằm tránh đội chi phí, đồng thời dựng các hàng rào bảo mật nghiêm ngặt để ngăn AI tự ý xóa hạ tầng hoặc làm rò rỉ secret/credential của máy chủ.

### Nội Dung Nổi Bật

#### Voice-AI Contact Center trên AWS (Hear, Think, Speak)

- Xây dựng tổng đài AI hỗ trợ tiếng Việt với độ trễ thấp để tương tác tự nhiên như người thật:
- Tối ưu độ trễ: Giảm thời gian phản hồi xuống mức ~1.8 giây → đảm bảo cuộc hội thoại mượt mà, không bị ngắt quãng.
- Live demo thực tế: AI thực hiện cuộc gọi phỏng vấn sơ tuyển vị trí Cloud Engineer hoàn toàn bằng tiếng Việt.

#### Quản trị tài nguyên an toàn với AWS Resource Access Manager

Giải pháp chia sẻ tài nguyên xuyên suốt các tài khoản trong cùng một tổ chức AWS Organization:

- Hiệu quả vận hành: Tiết kiệm chi phí hạ tầng và gom cụm quản trị mạng tập trung.
- Kiểm soát phân quyền: Kết hợp chặt chẽ giữa IAM policy và SCP (Service Control Policies) → đảm bảo không ai vượt quá trần quyền hạn cho phép.

#### Bảo mật hạ tầng chủ động (AWS Continuum / Security Agent)

Áp dụng quy trình đánh giá an toàn hạ tầng từ sớm trước khi đưa hệ thống lên môi trường production:
- Review code tự động: Kiểm tra mã nguồn Terraform, tích hợp trực tiếp vào GitLab/GitHub Pull Request để phát hiện và bắt lỗi sớm.
- Pentest tự động: Cho Security Agent đóng vai người dùng thực tế để kiểm thử xâm nhập trên môi trường SIT/UAT trước khi triển khai thật.

#### Đưa AI Agent lên Production với Amazon Bedrock AgentCore

Cái nhìn toàn diện về hai nền tảng cốt lõi giúp vận hành AI Agent thực tế:
- Agent Runtime: Chạy các MicroVM trên nền tảng EC2 Spot → tối ưu chi phí vận hành.
- Hệ thống Memory: Phân tầng rõ ràng giữa Short-term (đồng bộ) và Long-term (bất đồng bộ) → giúp Agent hiểu sâu ngữ cảnh của người dùng.

#### Vận hành AI Agent 24/7 với Kiro Crew

Ứng dụng AI Agent hoạt động liên tục để hỗ trợ review code và kiểm tra hệ thống kèm các kỹ thuật tối ưu thực chiến:
- Tạo Artifacts tự động: Tự động thu thập dữ liệu việc làm thực tế và dựng biểu đồ thống kê trực quan ngay trong khung chat.
- Quản trị Context Window: Kích hoạt cơ chế Auto Compact khi ngữ cảnh chạm ngưỡng 70–90% và dùng Break down context để theo dõi chi tiết lượng token tiêu thụ của từng thành phần.
- Quản lý Memory & Guardrails: Dọn dẹp các memory cũ nhằm tránh phình chi phí, đồng thời thiết lập lớp chặn bảo mật ngăn AI tự ý xóa hạ tầng hoặc làm lộ secret/credential của máy chủ.

### Những Gì Học Được

#### Tư Duy Thiết Kế & vận hành AI

- Latency-first mindset (Tư duy ưu tiên độ trễ): Hiểu tầm quan trọng của việc tối ưu độ trễ (xuống mức ~1.8 giây) để xây dựng trải nghiệm Voice AI tương tác tự nhiên như con người.
- Production-ready AI Agent: Cách chuyển dịch từ bản thử nghiệm sang hệ thống thực tế thông qua việc tối ưu chi phí hạ tầng (chạy MicroVM trên EC2 Spot) và thiết kế bộ nhớ phân tầng hợp lý (Short-term đồng bộ và Long-term bất đồng bộ).
- Tự động hóa 24/7 có kiểm soát: Khai thác AI Agent cho các tác vụ vận hành liên tục (review code, giám sát hệ thống, tạo báo cáo trực quan) đi kèm cơ chế kiểm soát tài nguyên rõ ràng.

#### Kiến Trúc Kỹ Thuật & Quản Trị 

- Multi-account resource sharing: Cách chia sẻ tài nguyên an toàn và gom cụm quản trị mạng tập trung trong AWS Organization bằng AWS Resource Access Manager.
- Context Window Management: Kỹ thuật quản lý ngữ cảnh cho AI như cơ chế Auto Compact (khi chạm ngưỡng 70–90%) và Break down context để theo dõi sát lượng token tiêu thụ, tránh đội chi phí.
- Memory lifecycle: Biết cách dọn dẹp các bộ nhớ cũ không còn cần thiết để giữ hệ thống AI gọn nhẹ và tối ưu chi phí lâu dài.

#### Bảo Mật & Kiểm Thử Chủ Động

- Defense-in-depth (Phòng thủ theo chiều sâu): Kết hợp chặt chẽ giữa IAM policy và SCP để thiết lập trần quyền hạn, đảm bảo không có tài khoản hay dịch vụ nào vượt quyền cho phép.
- Shift-left Security: Đưa khâu đánh giá an toàn hạ tầng lên sớm bằng cách review mã nguồn Terraform ngay trong GitLab/GitHub Pull Request và cho Security Agent tự động pentest trên môi trường SIT/UAT trước khi deploy thật.
- AI Guardrails: Thiết lập các lớp chặn bảo mật bắt buộc nhằm ngăn AI Agent tự ý xóa hạ tầng hoặc làm lộ secret/credential của máy chủ.

### Ứng Dụng Vào Công Việc

- Xây dựng & Tối ưu AI: Phân tầng bộ nhớ (Short-term/Long-term), áp dụng Auto Compact và dọn dẹp memory cũ để kiểm soát chi phí token; ưu tiên giảm độ trễ cho các tính năng tương tác thời gian thực.
- Tự động hóa quy trình (DevSecOps): Tích hợp kiểm tra bảo mật tự động (review code/Terraform) ngay vào Pull Request trên GitLab/GitHub và tận dụng AI Agent để hỗ trợ review code, giám sát hệ thống.
- Quản trị & Bảo mật hạ tầng: Kết hợp chặt chẽ IAM policy, SCP và thiết lập Guardrails để ngăn AI tự ý xóa tài nguyên hoặc lộ secret; tận dụng chia sẻ tài nguyên tập trung (AWS RAM) và EC2 Spot cho môi trường thử nghiệm để tiết kiệm chi phí.

### Trải nghiệm trong event

Tham gia workshop **“GenAI-powered App-DB Modernization”** là một trải nghiệm rất bổ ích, giúp em có cái nhìn toàn diện về cách hiện đại hóa ứng dụng và cơ sở dữ liệu bằng các phương pháp và công cụ hiện đại. Một số trải nghiệm nổi bật:

#### Học hỏi từ các diễn giả có chuyên môn cao
Được lắng nghe chia sẻ thực tế từ các Tech Lead, kỹ sư doanh nghiệp (Revve AI, Styl Solution, ACB) và đại diện cộng đồng AWS (HCMUTE, AWS Community Builder) về những bài toán Cloud và AI đang triển khai ngoài thực tiễn.

#### Trải nghiệm kỹ thuật thực tế
Chứng kiến màn live demo ấn tượng Voice AI gọi điện phỏng vấn sơ tuyển Cloud Engineer bằng tiếng Việt mượt mà với độ trễ chỉ ~1.8s, cùng các tình huống xử lý thực chiến khi đưa AI Agent lên production.

#### Ứng dụng công cụ hiện đại
Tiếp cận trực tiếp loạt công cụ và giải pháp mới như AWS Resource Access Manager, AWS Continuum / Security Agent (pentest tự động), Amazon Bedrock AgentCore và Kiro Crew (tạo Artifacts, quản lý Context Window/Memory).

#### Kết nối và trao đổi
Tham gia phần hỏi đáp (Q&A) kỹ thuật sôi nổi về tối ưu token, dọn dẹp memory và guardrails bảo mật; có cơ hội giao lưu, mở rộng mạng lưới kết nối với cộng đồng công nghệ và các anh chị đi trước.

#### Bài học rút ra
Nhận thấy tầm quan trọng của việc không chỉ giỏi kỹ thuật mà còn phải chủ động giao lưu, tự tin đặt câu hỏi và liên tục cập nhật kiến thức mới—đặc biệt là tư duy tối ưu chi phí và bảo mật ngay từ sớm—để vững vàng hơn trên "hành trình lên mây".

#### Một số hình ảnh khi tham gia sự kiện

![Event Photo 1](/nguyenhuyhoang-fcj-workshop-template-main/images/24-10.jpg)

