# Business Analyst

## 1. Vai trò ở GZV

Biến nhu cầu của từng ngành (F&B, spa, bán lẻ, sự kiện, giáo dục, lưu trú, sàn) thành đặc tả có thể kiểm thử. Giữ repo `Business_Analyst_gzv` và `docs/Business_Analyst/` khớp với mã thật.

## 2. Kiến thức phải nắm

- Thu thập yêu cầu. User story, tiêu chí chấp nhận (Given/When/Then). Definition of Ready và Definition of Done.
- Mô hình quy trình (BPMN đơn giản, sequence), ERD, ma trận phân quyền, ma trận truy vết.
- **Quy tắc nghiệp vụ cho tiền:** đơn vị, làm tròn, VAT, hoàn tiền, phí sàn, thu hộ.
- **Yêu cầu bảo mật là yêu cầu nghiệp vụ:**
  - Ai thấy gì.
  - Hành động nào cần 2 người.
  - Dữ liệu cá nhân nào thu và vì sao (Luật 91/2025).
- Pháp lý theo ngành ([Tầng 4](../02-lo-trinh-kien-thuc/04-theo-nganh.md)).
- Kỹ năng "chốt nhu cầu thật" trước khi build, theo skill `chot-nhu-cau` của đội bot.

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Bộ BA toàn nền tảng | `Business_Analyst/` trong repo này: 01 tầm nhìn … 15 truy vết, `flows/`, `diagrams/` |
| Bộ sàn TMĐT | `san-thuong-mai-dien-tu/` |
| Nguồn sự thật trong mã | `src/lib/workspace/modules.ts` (module theo ngành), `src/lib/rbac/permissions.ts` (key quyền), `src/modules/fnb/access.ts` |
| Luồng thanh toán | `Business_Analyst/flows/payments.md`, `docs/payments/ADR-007-payments-tax.md` |
| Mẫu khảo sát bán hàng | `Business_Analyst/sales-discovery-health-check-form.vi.md` |
| Quy tắc giữ tài liệu | `Business_Analyst/12-quy-tac-bao-tri-tai-lieu.md` |

## 4. Trách nhiệm bảo mật

- Mỗi story chạm tiền phải ghi: **đơn vị tiền**, có hoàn tiền không, điều kiện idempotent ("bấm 2 lần thì sao", "cổng gọi lại 2 lần thì sao").
- Mỗi story chạm dữ liệu cá nhân phải ghi: trường nào, mục đích, ai xem, giữ bao lâu, xóa thế nào.
- Ma trận quyền phải có cột "test trái quyền". Ví dụ: nhân viên shop xem giá vốn (R6 trong bộ sàn).
- Đánh dấu hành động cần 2 người duyệt: payout, đổi tài khoản nhận tiền, đổi quyền.

## 5. Lỗi thường gặp (nhìn từ góc BA)

- Đặc tả không nói đơn vị tiền, dẫn tới ×100 (#467, #460).
- Không đặc tả "cổng gọi lại 2 lần", dẫn tới fulfil 2 lần (#464).
- Hai nơi nhập cùng một thông tin (tài khoản ngân hàng ở editor và ở bảng cài đặt).
- Tài liệu ghi "đã xong" khi chưa deploy. Quy tắc cấm điều này.

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Đọc README của 2 bộ tài liệu, `flows/payments.md`, ADR-007.
  - Viết lại 3 story tiền với tiêu chí chấp nhận có số cụ thể.
- **60 ngày:**
  - Lập danh mục dữ liệu cá nhân theo module.
  - Cập nhật ma trận phân quyền có cột test trái quyền.
- **90 ngày:**
  - Bộ quy tắc nghiệp vụ tiền và thuế 1 nguồn (đơn vị, làm tròn, VAT).
  - Phối hợp làm DPIA cho storefront.

## 7. Tài liệu (đã kiểm link)

- https://www.iiba.org/
- https://scrumguides.org/scrum-guide.html
- https://www.atlassian.com/agile/scrum
- https://c4model.com/
- https://owasp.org/www-community/Threat_Modeling
- https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578.htm
- https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-356-2025-nd-cp-468371.htm
- https://thuvienphapluat.vn/
- https://roadmap.sh/product-manager
