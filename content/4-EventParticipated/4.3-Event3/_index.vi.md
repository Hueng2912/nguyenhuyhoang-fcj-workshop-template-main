---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---



# FROM CODING AGENTS TOWARDS THE SOFTWARE FACTORY

### Mục Đích Của Sự Kiện

- Khám phá câu hỏi cốt lõi khi AI viết gần hết code: *Kỹ sư còn lại gì để làm?*
- Làm rõ sự chuyển dịch trong phát triển phần mềm từ việc sử dụng Coding Agent sang mô hình **Software Factory**.
- Trang bị tư duy hệ thống, phán đoán kỹ thuật và các năng lực cần thiết cho thế hệ kỹ sư tiếp theo trong kỷ nguyên AI.

### Danh Sách Diễn Giả

- Mr. Anurag (Anu) — CEO, DurrowJones
- Mr. Nguyễn Hoài Nhân — AI Engineering Lead

### Nội Dung Nổi Bật

#### Phần 1: Agent viết code, nút thắt là kiểm chứng

- Nút thắt đã dịch chuyển từ hạ tầng (trước 2001) sang con người (2001–2022), và nay là **niềm tin và quản trị**, vì AI sinh code nhanh hơn người review kịp.
- Kỹ sư làm việc ở *outer harness* quanh agent: `CLAUDE.md`, Skills, MCP, Hooks, Governance (hai lớp trong là model và Claude Code do Anthropic xây).
- Thiết kế vòng lặp (**Goal → Act → Observe → Adjust → Stop**) với mục tiêu cụ thể và cấp đúng context vào đúng lúc thay vì viết từng prompt rời rạc; đồng thời lựa chọn model chuẩn xác khi dùng AI Agent.
- Nhận diện các rủi ro: *speed gap, security gap, compliance gap, cost gap, comprehension debt, intent debt*, và lớn nhất là **"cognitive surrender"** (ngừng suy nghĩ, tin mọi thứ AI nói).

#### Phần 2: Năm sự đánh đổi

Không có đáp án chung, phải chọn mức cân bằng theo bối cảnh dự án:
- **Tốc độ vs Chất lượng:** Code nhanh mà khó bảo trì thì chưa chắc nhanh thật.
- **Tự chủ vs Kiểm soát:** AI càng tự chủ, người càng ít thấy; ranh giới do ai quyết định?
- **Sinh code vs Kiểm chứng:** Sinh code rẻ, kiểm chứng đắt; bên viết không nên là bên duy nhất kiểm tra.
- **Sức mạnh vs An toàn:** PostHog từng xây 44 công cụ cố định, rồi chuyển sang cho agent tự viết code trong sandbox.
- **Năng suất vs Học hỏi:** Nếu AI làm hết việc cấp đầu thì junior học phán đoán bằng cách nào?

#### Phần 3: Software Factory

- Factory chuyển phần lớn bước thủ công sang hạ tầng an toàn: việc đến từ hàng đợi, mỗi agent có môi trường cô lập, verification chạy trước khi người review.
- Lợi thế cạnh tranh dịch từ *đoạn code đã viết* sang *nhà máy sản xuất code* (ý của Guillermo Rauch, Vercel).
- **StrongDM:** Người viết specs và scenarios, agent lặp đến khi chạy được theo hai luật *"không người viết code, không người review code"*. **DurrowJones** thêm Luật 3: *business phải phê duyệt*.
- **Factory của DurrowJones** (đã ra mắt cho một số khách hàng châu Âu): interview → triage → plan → test-driven → build → review → UAT → release → production, với 5 cổng do người duyệt (product owner, architect, developer, product owner, release manager).
- **Mức tự chủ tùy dự án:** Ứng dụng tùy biến, nhiều quy tắc, rủi ro cao giữ nhiều cổng; ứng dụng chuẩn, rủi ro thấp cho tự chủ hơn. Bắt đầu nhiều cổng, chỉ bỏ khi đã tin kết quả.

#### Phần 4: Thế hệ kỹ sư tiếp theo

Ba năng lực quan trọng (minh họa bằng tính năng hoàn tiền một món $20 trong đơn $60):
- **Tư duy hệ thống:** Thấy hoàn tiền chạm tới thanh toán, kho, sổ cái, thông báo; ghi quyết định thành ADR (*"hoàn tiền là bản ghi mới, không sửa bản cũ"*).
- **Phán đoán kỹ thuật:** 12 test xanh vẫn chưa xong; validation cho thấy mới chứng minh 2/4 AC (đơn giảm 10% bị hoàn $20 thay vì $18). Bên kiểm tra không được là agent đã viết code.
- **Làm chủ hệ thống:** Để lại *as-built note*, *decision log*, *runbook* để sự cố lúc 2 giờ sáng không cần gọi tác giả.

### Những Gì Học Được

#### Tư Duy Hệ Thống & Quản Trị AI
- Nút thắt hiện nay nằm ở niềm tin và quản trị; kỹ sư cần chủ động tránh *"cognitive surrender"* bằng cách luôn đặt câu hỏi và kiểm chứng đầu ra của AI.
- Mức độ tự chủ của AI phải đi đôi với bối cảnh rủi ro của dự án: bắt đầu chặt chẽ với nhiều cổng duyệt, chỉ nới lỏng khi đã có đủ độ tin cậy.

#### Kiến Trúc & Vận Hành Software Factory
- Tập trung xây dựng *outer harness* (`CLAUDE.md`, Skills, MCP, Hooks, Governance) và vòng lặp tác nhân rõ ràng thay vì chỉ tối ưu từng prompt đơn lẻ.
- Hiểu rõ 5 sự đánh đổi cốt lõi để cân bằng hợp lý giữa tốc độ, chất lượng, bảo mật, khả năng học hỏi và chi phí kiểm chứng.

#### Năng Lực Kỹ Sư Tương Lai
- Chuyển trọng tâm từ việc viết code trực tiếp sang thiết kế hệ thống (ADR), đánh giá phán đoán kỹ thuật độc lập (validation theo AC) và làm chủ vận hành (runbook, decision log).

### Ứng Dụng Vào Công Việc

- **Thiết lập quy trình với AI Agent:** Chuẩn hóa *outer harness* (`CLAUDE.md`, Skills, Hooks, MCP) và áp dụng vòng lặp có mục tiêu rõ ràng thay vì chỉ prompt thủ công; chọn đúng model cho từng tác vụ.
- **Kiểm chứng độc lập:** Không để chính agent viết code là bên duy nhất kiểm tra; luôn đối chiếu test với đầy đủ Acceptance Criteria (AC) và quy tắc nghiệp vụ.
- **Ghi chép và làm chủ hệ thống:** Duy trì thói quen viết ADR, decision log, as-built note và runbook để đảm bảo hệ thống dễ bảo trì và xử lý sự cố nhanh chóng.

### Trải Nghiệm Trong Event

- **Học hỏi từ diễn giả chuyên môn cao:** Tiếp cận góc nhìn thực chiến từ Mr. Anurag (CEO, DurrowJones) và Mr. Nguyễn Hoài Nhân (AI Engineering Lead) về mô hình Software Factory đang được triển khai cho khách hàng thực tế.
- **Trải nghiệm tư duy & bài toán thực tế:** Cùng tranh luận hai câu hỏi mở gây suy nghĩ (*code có nên không do con người viết?* và *có nên không do con người review?*) cùng ví dụ thực tế về tính năng hoàn tiền.
- **Ứng dụng công cụ hiện đại:** Hiểu rõ cách kết hợp các thành phần hiện đại quanh Coding Agent như `CLAUDE.md`, Skills, MCP, Hooks, Governance và môi trường sandbox cô lập.
- **Kết nối và trao đổi:** Giao lưu, thảo luận với cộng đồng kỹ sư về sự dịch chuyển vai trò của developer trong kỷ nguyên AI.
- **Bài học rút ra:** Kỹ sư ngày mai có thể viết ít code hơn, nhưng phải quyết định nhiều hơn cái gì cần xây, chỉ đạo cách xây và chịu trách nhiệm hoàn toàn về kết quả giao ra.

#### Một số hình ảnh khi tham gia sự kiện

![Event Photo 3](/nguyenhuyhoang-fcj-workshop-template-main/images/19-12.jpg)

