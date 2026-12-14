# UI/UX Design

## 1. Vai trò ở GZV

Thiết kế cho 3 nhóm người dùng rất khác nhau:

- **Chủ shop và nhân viên** trong `/workspace`: thao tác nhiều, cần nhanh, dùng trên điện thoại.
- **Khách cuối** trên storefront hoặc website của tenant: cần tin tưởng, thanh toán dễ.
- **Admin nền tảng** ở `/admin`.

Thêm một nhóm đặc biệt: **người sửa theme** trong GZV Studio, ở chế độ Dễ dùng và Nâng cao.

## 2. Kiến thức phải nắm

- Design system và token: màu, chữ, khoảng cách, bo góc. Component có trạng thái: rỗng, đang tải, lỗi, không có quyền.
- Truy cập (WCAG 2.2 mức AA): tương phản, focus, nhãn form, không chỉ dùng màu để báo lỗi.
- 10 nguyên tắc dễ dùng của Nielsen. Laws of UX.
- Thiết kế cho đa tenant: thương hiệu tenant thay đổi được bằng token, bố cục giữ ổn định.
- **UX bảo mật:** xác nhận hành động nguy hiểm, hiển thị rõ số tiền và đơn vị, cảnh báo phishing, không lộ dữ liệu nhạy cảm trên màn hình chung.
- Core Web Vitals, vì thiết kế ảnh hưởng hiệu năng: ảnh nặng, font.
- Figma: auto layout, variables, component, Dev Mode để bàn giao cho frontend.

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Định danh thương hiệu, token màu và chữ của GZV Market | `DESIGN.md` (front-matter có `colors`, `typography`) |
| Thư viện component (shadcn/Radix, 49 file) | `src/components/ui/`, cấu hình `components.json` |
| Theme và bộ chỉnh sửa | `src/features/theme-store/components/studio/`, schema `src/lib/theme-store/gzv-studio-schema.ts` (GZV Page JSON v1) |
| Thuộc tính để editor nhận diện phần sửa được | `data-edit-id`, `data-bos-kind`, `data-beautyos-section` (`AGENTS.md`, mục Themes & editor) |
| Mô tả theme, review theme | `docs/theme/`, `docs/theme-review/` |
| Đa ngôn ngữ | `src/lib/i18n.tsx`, `src/lib/i18n-dict-vi.ts`, `src/lib/i18n-dict-en.ts` |
| Màn hình BA | `Business_Analyst/ui/man-hinh.md` (repo này) |
| Quy tắc "không dead-end": tính năng đóng thì ẩn lối vào hoặc chuyển hướng | `AGENTS.md`, mục Roles & features |

Quy trình đề xuất:

1. Figma: một component trong Figma tương ứng một component trong `src/components/ui`, cùng tên.
2. Đặt tên variable trong Figma trùng tên token của Tailwind.
3. Bàn giao qua Dev Mode kèm danh sách trạng thái.
4. Với theme: mọi chữ, ảnh, link và section phải có chỗ cho `data-edit-id`.

## 4. Trách nhiệm bảo mật

- Thiết kế **màn xác nhận** cho hành động không đảo ngược: hoàn tiền, xóa, đổi tài khoản nhận tiền, đổi chế độ thu tiền (ADR-007 §3.9).
- Hiển thị **số tiền đầy đủ, có đơn vị "₫"**, ở cả bước cuối trước khi chuyển sang cổng. Đây là lớp phát hiện lỗi ×100 bằng mắt.
- Không thiết kế màn hình hiện lại mật khẩu, khóa API hay bí mật. Thay bằng "đặt lại" hoặc "đã lưu, kết thúc bằng …1234".
- Form nhập khóa cổng thanh toán: tách riêng, nhãn "cần key", có nút Test (theo `AGENTS.md` Non-negotiables).
- Che dữ liệu cá nhân trên màn hình dùng chung (POS, bếp): chỉ 4 số cuối điện thoại.
- Màn đồng ý thu thập dữ liệu và chính sách bảo mật cho storefront, theo Luật 91/2025.

## 5. Lỗi thường gặp trong mã của ta

- Theme dạng mockup HTML đóng băng, không sửa được. Đã xóa khoảng 50 theme Reeni vì lý do này.
- Dữ liệu mẫu giả (giá cứng, đánh giá giả) lọt lên live. Xem rủi ro R14 trong `san-thuong-mai-dien-tu/07-kpi-rui-ro/02-rui-ro.md`.
- Trang cứng gắn mã tenant vào URL. Quy tắc: dùng `store.gzv.one/login`, không dùng `/tai-khoan/{tenantId}`.
- Màn hình tính năng đã tắt vẫn hiện, dẫn vào ngõ cụt.
- Thư viện nặng (three, model-viewer) dùng cho hiệu ứng nhỏ làm phình bundle.

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Đọc `DESIGN.md`, xem hết `src/components/ui`.
  - Học WCAG 2.2 cơ bản, 10 heuristics.
  - Dựng thư viện Figma khớp tên component.
- **60 ngày:**
  - Thiết kế lại một luồng tiền (checkout và trang cài đặt thanh toán `/workspace/<id>/settings/payments`) với trạng thái lỗi và xác nhận.
  - Kiểm truy cập bằng bàn phím.
- **90 ngày:**
  - Chuẩn hóa token cho theme tenant.
  - Viết hướng dẫn UX bảo mật 1 trang.
  - Đo Core Web Vitals của 3 theme bán chạy.

## 7. Tài liệu (đã kiểm link 14/12/2026)

- https://help.figma.com/hc/en-us
- https://www.w3.org/WAI/standards-guidelines/wcag/
- https://web.dev/learn/accessibility
- https://www.nngroup.com/articles/ten-usability-heuristics/
- https://lawsofux.com/
- https://m3.material.io/
- https://web.dev/articles/vitals
- https://ui.shadcn.com/docs
- https://www.radix-ui.com/primitives/docs/overview/introduction
- https://tailwindcss.com/docs
- https://grapesjs.com/docs/
- https://roadmap.sh/ux-design
