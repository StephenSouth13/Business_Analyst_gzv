# 06 — Dữ liệu và phân quyền

Đây là ma trận nghiệp vụ để viết story. Danh sách key đầy đủ nằm ở `src/lib/rbac/permissions.ts` và được gộp trong `src/features/auth/permissions/role-permissions.ts`. Sau khi sửa grant phải chạy ma trận test rồi `npm run rbac:sync`. Bảng dưới không thay thế file đó.

RLS là cửa cuối. Một nút bị ẩn mà policy vẫn mở thì story chưa xong. Ngược lại, preset F&B có thể tắt mục dù role vẫn có quyền `fnb.read`.

## Dữ liệu chính và ai được ghi

| Dữ liệu | Chủ | Quản lý | Marketing | Thu ngân | Bếp hoặc bar | Kế toán | Khách |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hồ sơ tenant, vai trò | Ghi | Xem, không vào mục tài khoản F&B | Không | Không | Không | Không | Không |
| Khách CRM | Ghi | Ghi | Ghi trong giới hạn CRM | Xem ở quầy nếu có quyền lịch | Không doanh thu | Xem phục vụ đối soát | Chỉ hồ sơ của mình trên cổng công khai |
| Đơn POS | Ghi | Ghi | Không doanh thu | Ghi | Không thu tiền | Xem | Tạo qua QR khi có link |
| Phiếu bếp | Xem | Xem | Không | Xem | Đổi trạng thái | Không | Không |
| Ca và két | Ghi | Xem | Không | Ghi | Không | Xem doanh thu | Không |
| Thực đơn | Ghi | Ghi | Không sửa giá | Xem | Xem | Không | Xem món đang bán |
| Kho bán lẻ | Ghi | Ghi nếu có quyền inventory | Không, trừ khi được cấp thêm | Không, trừ khi được cấp | Không | Xem nếu có quyền tài chính kho | Không |
| Lịch hẹn | Ghi | Ghi | Không mặc định | Ghi ở F&B | Không | Không | Tạo và sửa lịch của mình bằng token |
| Học vụ | Ghi nếu là quản lý học vụ | Tuỳ grant | Không | Không | Không | Học phí nếu được cấp | Học viên thấy bài của mình |
| Hoá đơn và HĐĐT | Ghi | Ghi ở F&B | Không | Xem và in ở quầy | Không | Ghi | Không thấy sổ |
| Khóa đối tác | Ghi | Không ở preset F&B | Không | Không | Không | Không | Không |
| Website và theme | Ghi | Ghi | Ghi | Không | Không | Không | Chỉ bản đã xuất bản |
| Market của shop | Chủ shop trong tenant | Tuỳ quyền market | Không mặc định | Không | Không | Đối soát nếu được cấp | Mua hàng |

Ô “Không” nghĩa là preset hoặc grant mặc định không mở. Chủ có thể cấp vai tuỳ chỉnh. Story phải nói rõ đang nói grant mặc định hay một vai custom.

## Preset F&B và mục màn hình

Đúng `PRESET_SECTIONS` và `LOCKED_OFF` trong `src/modules/fnb/access.ts`. Mục bị khóa thì không bật lại bằng công tắc.

| Mục | Chủ | Quản lý | Marketing | Thu ngân | Phục vụ | Bếp | Bar | Lễ tân | Kế toán |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nhân sự | Có | Có | Không | Không | Không | Không | Không | Không | Không |
| Chấm công | Có | Có | Không | Không | Không | Không | Không | Không | Không |
| Lương | Có | Có | Khóa | Khóa | Khóa | Khóa | Khóa | Khóa | Có |
| Doanh thu | Có | Có | Khóa | Không | Khóa | Khóa | Khóa | Khóa | Có |
| Tài chính | Có | Có | Khóa | Khóa | Khóa | Khóa | Khóa | Khóa | Có |
| Thực đơn | Có | Có | Không | Có | Có | Có | Có | Có | Không |
| Sơ đồ bàn | Có | Có | Có | Có | Có | Có | Có | Có | Có |
| Bếp | Có | Có | Không | Không | Có | Có | Có | Không | Khóa |
| Quầy | Có | Có | Không | Có | Khóa | Không | Không | Không | Không |
| Đặt bàn | Có | Có | Không | Có | Có | Không | Không | Có | Không |
| CRM | Có | Có | Không | Không | Không | Không | Không | Có | Không |
| Tích hợp | Có | Có | Khóa | Khóa | Khóa | Khóa | Khóa | Khóa | Khóa |
| Hoá đơn | Có | Có | Khóa | Có | Khóa | Khóa | Khóa | Khóa | Có |
| Tài khoản | Có | Khóa | Khóa | Khóa | Khóa | Khóa | Khóa | Khóa | Khóa |
| Website, marketing | Có | Không trong preset quản lý | Có | Khóa website | Khóa | Khóa | Khóa | Khóa | Khóa |

Preset quản lý không có website và marketing trong danh sách mục. Marketing không có CRM trong danh sách mục F&B. Đó là việc nhà hàng. CRM workspace vẫn theo grant `CRM_PERMISSIONS` của role `marketing`. Hai lớp có thể lệch. Khi viết story “marketing xem doanh thu nhà hàng”, câu trả lời mặc định là không.

POS cần `fnb.orders.create`. KDS cần `fnb.kitchen.update` hoặc `fnb.orders.create`. Role `customer` không vào hai màn này (`FnbScreenGate`).

## Dữ liệu nhạy cảm

| Dữ liệu | Quy tắc trong bộ tài liệu và trong mã |
| --- | --- |
| Khóa API, mật khẩu HĐĐT, token ngân hàng | Chỉ ở kho mã hoá phía server. Không ghi vào docs, commit, hay cấu hình công khai của connector |
| Số tài khoản | Màn hình vận hành có thể cần đủ số để in VietQR. Tài liệu BA không chép số. Nếu phải ví dụ, chỉ bốn số cuối |
| CCCD người bán Market | Ảnh lưu riêng, UI che số (`src/features/market/components/SellerTrust.tsx`). Docs không ghi số |
| Mã học viên | Không đưa vào tài liệu |

## Platform admin

`platform_admin` đi xuyên tenant để vận hành nền tảng (gói, theme, cờ livestream). Không dùng tài khoản này làm thu ngân của một quán. Story hỗ trợ khách phải nói admin đang xem hộ tenant nào và hành động có ghi audit hay không. Bề mặt audit: `docs/architecture/audit-architecture.md`.

## Không rõ

- Từng key education và hospitality có khớp hết nút trên UI hay không: không rà từng màn trong đợt này. Khi story đụng một nút, đối chiếu `permissions.ts` và policy SQL của bảng đó.
- Vai custom do chủ tự tạo: ma trận trên không liệt kê. Coi như lớp phủ thêm (`member-access.ts`).
