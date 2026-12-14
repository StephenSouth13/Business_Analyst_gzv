# Product / Project Manager

## 1. Vai trò ở GZV

Quyết làm gì trước, cắt phạm vi, giữ nhịp. Điều phối người và cả đội bot, do BOSS bot điều phối thay anh Long.

Bảo đảm mỗi tính năng đi theo quy trình: **cờ ẩn → beta 1–2 tenant → mọi người**.

## 2. Kiến thức phải nắm

- Scrum và Kanban, backlog, Definition of Ready và Definition of Done, ưu tiên theo rủi ro và giá trị.
- **Quản lý rủi ro:** P0/P1/P2, ma trận rủi ro, error budget làm "ngân sách rủi ro".
- **Phát hành an toàn:** cờ tính năng, canary, rollback, ghi chú phát hành cho khách.
- **Quản trị AI agent:** giao việc có tiêu chí xong đo được, đòi báo cáo có số, không để agent tự quyết việc không đảo ngược.
- Pháp lý sản phẩm: Luật 91/2025 (đồng ý, xóa dữ liệu), Luật TMĐT 122/2025, BVQLNTD 2023.
- Giao task trên gzver theo quy tắc của anh Long: nội dung ghi vào **các section có sẵn** (Mô tả công việc, Subtasks, Checklist, Embed links, Tệp đính kèm, Dự án, Người thực hiện, Hạn chót). **Bình luận chỉ dùng để feedback.**

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Cờ tính năng | `/admin/features`, `src/lib/features/catalog.ts` (mặc định `hidden`; nấc hidden → admin_only → beta → everyone) |
| Tiến độ | `docs/roadmap/PROGRESS.md` (trạng thái, không phải luật) |
| Backlog và lộ trình | `Business_Analyst/07-product-backlog.md`, `08-lo-trinh-phat-hanh.md`, `san-thuong-mai-dien-tu/06-to-chuc-quy-trinh/` |
| Luật làm việc | `AGENTS.md` (PR, deploy, Definition of done) |
| Quyết định | `docs/decisions/` |
| Quy trình deploy | `scripts/deploy/gzv-deploy.ps1`. Chỉ deploy `main` |

## 4. Trách nhiệm bảo mật

- Đặt việc P0 bảo mật và độ ổn định lên trước tính năng mới khi có xung đột.
- Không duyệt "xong" khi chưa có báo cáo test thật và kiểm live.
- Mọi việc cần anh Long (billing, collaborator, token, sở hữu tài khoản, migration, bí mật) phải gom lại, hỏi một lần, có lựa chọn mặc định.
- Theo dõi rủi ro pháp lý: thu hộ, dữ liệu cá nhân.

## 5. Lỗi quy trình thường gặp

- Nhiều bot làm chồng nhau: #457 và #461 có hai thiết kế chế độ thu tiền.
- Merge nhiều PR rồi deploy gộp mà thiếu thứ tự rõ: cần danh sách thứ tự và conflict trước.
- Phụ thuộc billing một nhà cung cấp (GitHub) mà không có phương án dự phòng.
- Tính năng bật cho mọi người trước khi qua beta.

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Đọc `AGENTS.md`, `docs/ARCHITECTURE.md` và danh sách sửa P0/P1/P2.
  - Lập bảng theo dõi P0 hằng tuần.
- **60 ngày:**
  - Đưa SLO và error budget vào lập kế hoạch sprint.
  - Chuẩn hóa mẫu task gzver cho từng vai trò (xem `gzver-tasks`).
- **90 ngày:**
  - Quy trình phát hành có ghi chú cho khách.
  - Rà soát agent 30 ngày.
  - Báo cáo rủi ro cho anh Long hằng tháng.

## 7. Tài liệu (đã kiểm link)

- https://scrumguides.org/scrum-guide.html
- https://www.atlassian.com/agile/scrum
- https://sre.google/workbook/implementing-slos/
- https://www.nist.gov/itl/ai-risk-management-framework
- https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/
- https://vanban.chinhphu.vn/?docid=216503&pageid=27160
- https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578.htm
- https://roadmap.sh/product-manager
