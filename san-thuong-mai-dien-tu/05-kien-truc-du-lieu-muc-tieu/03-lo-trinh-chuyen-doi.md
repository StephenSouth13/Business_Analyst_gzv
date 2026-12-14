# 05.3 — Hiện trạng và lộ trình chuyển đổi từ `mkt_*`

Cập nhật **2026-12-14** sau các PR đã merge và deploy lên production: #428, #441, #444, #449, #450, #455, #462 (repo `gzv-suite`). Kiểm chứng bằng E2E qua HTTP và DB, **chưa kiểm bằng trình duyệt thật**.

## Hướng đã chọn

Không dựng bộ bảng mới song song như bản nháp đầu của [05.2](./02-erd-muc-tieu.md). Thay vào đó **nâng cấp tại chỗ** các bảng `mkt_*` (chỉ thêm cột, bảng, khóa) để mọi dữ liệu sàn gắn theo workspace chủ sàn. Bảng đối chiếu tên ở [05.2](./02-erd-muc-tieu.md), mục "Đối chiếu với bảng đang chạy".

## Hiện trạng trên production

| Điểm | Trước (đến 13/12) | Bây giờ (14/12) | PR |
| --- | --- | --- | --- |
| Sàn thuộc ai | Một sàn chung cả nền tảng, `mkt_settings` singleton, `operator_tenant_id` trống | Bảng `mkt_marketplaces`, khóa chính `owner_tenant_id`: mỗi workspace chủ sàn một dòng, bật tắt riêng từng sàn, có nhật ký | #444, #462 |
| Dữ liệu sàn gắn workspace | Không | Cột `owner_tenant_id` trên sellers, products, orders, seller_orders, vouchers | #444 |
| Shop = tenant? | Có, `mkt_sellers` khóa chính `tenant_id` | **Không.** `mkt_sellers.id` là khóa riêng. `tenant_id` chỉ còn là cột cũ, cho phép trống, duy nhất. 29 bảng con có `seller_id`, 18 hàm SQL tính theo `seller_id` | #449 |
| Vai trò tài khoản web | Không có | `customer_account_roles` (buyer, seller, affiliate, đối tác) theo workspace | #444 |
| Nhân sự shop | Không có | `mkt_shop_members`: `owner` = Quản lý tổng, `manager` = Quản lý, `staff` = Nhân viên, kèm `permissions[]` và `can_view_cost` | #450 |
| Tab Tài khoản web › Người bán trong CRM | Hiện shop của mọi nơi | Chỉ shop của workspace đang mở. Danh sách toàn nền tảng chỉ còn ở `/admin/market` | #444 |
| Shop mẫu, shop test (5 shop) | Lẫn vào sàn | **Đã xóa hẳn**, có sao lưu. Script E2E (#441) giờ dọn dữ liệu test trong giao dịch | #441 |
| Shop demo của pilot | Không | 3 shop Phin & Lá, Mộc Lụa, Da Sơn thuộc GZV Dev Market (`35518afb…`) | #450 |
| Đọc dữ liệu theo tên miền | Không | API công khai tra `mkt_marketplaces` theo hostname. API mới `/api/public/market/storefront` và `/api/public/market/checkout` | #455 |
| Tiền VietQR | Về cấu hình chung | Người nhận là **workspace chủ sàn** | #455 |
| Phiên người bán | Thành viên tenant | **Tài khoản web của workspace chủ sàn** | #455 |
| Theme `gzv-market` | Một chế độ | Tự nhận **chế độ sàn** (dev-store) hoặc **một shop** (store.gzv.one, giữ nguyên luồng cũ). Không đổi `data-edit-id` | #455 |
| Người bán tự phục vụ | Kênh cũ trên mô hình tenant, đang tắt | `/api/public/market/seller/manage`: mở shop (chờ duyệt), gửi sản phẩm và SKU (chờ kiểm duyệt), quản lý nhân viên, đăng ký affiliate hoặc đối tác vận hành (chờ duyệt). Form "Mở shop" trên `dev-store.gzv.one/seller` | #462 |
| Quản trị nền tảng | `/admin/market` duyệt theo tenant | Duyệt theo **mã shop**. Thêm tab "Các sàn" (bật tắt từng sàn, có nhật ký) và "Đối tác" (duyệt, khóa đối tác) | #462 |
| Cờ tính năng | | `market.theme-sellers` chỉ bật cho workspace `35518afb…` | #462 |
| `dev-store.gzv.one/portal` | 404 | Đường dẫn được chuyển cho app xử lý, hết 404 | #428 |
| `store.gzv.one` | Một kho, `/api/public/storefront` | Không đổi. Kiểm hồi quy đơn COD đạt | |

## Kết quả kiểm tra

- E2E trên dev-store qua HTTP và DB: **39/39 đạt**.
- store.gzv.one: hồi quy đặt COD đạt.
- **Chưa kiểm bằng trình duyệt thật.** Các trang giao diện mới cần mở và thao tác tay trước khi ghi là đã nghiệm thu.

## Còn thiếu

| Việc | Trạng thái |
| --- | --- |
| Form đăng ký đối tác trên theme | API có, giao diện chưa có |
| Trang sản phẩm của người bán (đăng, sửa sản phẩm và SKU) trên theme | API có, giao diện đang làm |
| Trang nhân viên shop trên theme | API có, giao diện đang làm |
| Kiểm bằng trình duyệt thật cho dev-store | Chưa làm |
| Sổ cái, đối soát, rút tiền, đổi trả, affiliate có hoa hồng, quảng cáo | Chưa làm, theo [06.4](../06-to-chuc-quy-trinh/04-lo-trinh-giai-doan.md) |
| Bộ chỉnh sửa trên điện thoại, trang 404 của theme sửa được | Chưa xong (SAN-12) |
| Dashboard `dev-store.gzv.one/admin` | Hoãn |

## Các bước

```mermaid
flowchart TB
  P0["P0 Chot mo hinh va tai lieu: XONG"] --> P1["P1 Gan du lieu san theo workspace, mkt_marketplaces: XONG"]
  P1 --> P2["P2 Shop co ma rieng, vai tro tai khoan web, nhan su shop: XONG"]
  P2 --> P3["P3 Doc theo ten mien, seller la tai khoan web, API moi: XONG"]
  P3 --> P4["P4 Giao dien theme cho seller va doi tac: DANG LAM"]
  P4 --> P5["P5 Tien va sau ban: so cai, doi soat, rut tien, doi tra: CHUA"]
```

| Bước | Việc | Trạng thái |
| --- | --- | --- |
| P0 | Chốt tài liệu | Xong |
| P1 | Thêm `mkt_marketplaces`, `owner_tenant_id`, phạm vi tab CRM | Xong (#444) |
| P2 | Khóa riêng cho shop, `seller_id` trên bảng con, `customer_account_roles`, `mkt_shop_members`, gán 3 shop demo | Xong (#449, #450) |
| P3 | Đọc theo tên miền, VietQR về workspace chủ, phiên người bán mới, theme tự nhận chế độ, API seller tự phục vụ, tab admin | Xong (#455, #462) |
| P4 | Giao diện theme cho đăng ký đối tác, sản phẩm người bán, nhân viên shop. Kiểm bằng trình duyệt | Đang làm |
| P5 | Sổ cái, đối soát, rút tiền, đổi trả | Chưa làm |

## Dọn shop mẫu và shop test

Quyết định của chủ sở hữu ngày 14/12/2026: **xóa hẳn**. Đã thực hiện cùng ngày, có sao lưu trước khi xóa. Script E2E (#441) dọn dữ liệu test trong giao dịch để không còn để lại shop rác. Không xóa tenant của khách.

## Nguyên tắc vẫn giữ

1. Migration chỉ thêm. Mỗi lần áp có sao lưu và script quay lại đã chạy thử.
2. Không làm hỏng `store.gzv.one` và các tenant khách.
3. Mọi thay đổi qua PR, kiểm thử cục bộ, có kế hoạch quay lui.
4. Cột cũ như `mkt_sellers.tenant_id` giữ lại đến khi chắc chắn không còn mã nào dùng, sau đó mới gỡ bằng PR riêng.
