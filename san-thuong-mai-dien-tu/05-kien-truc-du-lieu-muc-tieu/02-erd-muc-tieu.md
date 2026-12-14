# 05.2 — ERD mục tiêu

> **[Mục tiêu].** Tên bảng, cột là đề xuất để thiết kế. Phần đã làm dùng tên `mkt_*` khác, xem mục "Đối chiếu với bảng đang chạy" bên dưới. Chỉ liệt kê cột chính. Tên cuối cùng chốt khi viết migration.

## Danh tính và shop

```mermaid
erDiagram
  WORKSPACE ||--|| MARKETPLACE_SETTINGS : "co 1"
  WORKSPACE ||--o{ WEB_ACCOUNT : "co"
  WEB_ACCOUNT ||--o{ WEB_ACCOUNT_ROLE : "giu"
  WORKSPACE ||--o{ SHOP : "chua"
  WEB_ACCOUNT ||--o{ SHOP : "so huu"
  SHOP ||--o{ SHOP_MEMBER : "co"
  WEB_ACCOUNT ||--o{ SHOP_MEMBER : "la"
  SHOP ||--o{ SELLER_APPLICATION : "tu ho so"
  SHOP ||--o{ SHOP_DOCUMENT : "giay to"
  WEB_ACCOUNT_ROLE {
    uuid id
    uuid workspace_id
    uuid web_account_id
    text role "buyer seller affiliate partner"
    text status
  }
  SHOP {
    uuid id
    uuid workspace_id
    uuid owner_web_account_id
    text slug
    text tier "thuong yeu_thich yeu_thich_plus mall"
    text status "nhap da_gui da_duyet tam_khoa dong"
  }
  SHOP_MEMBER {
    uuid id
    uuid workspace_id
    uuid shop_id
    uuid web_account_id
    text level "quan_ly_tong quan_ly nhan_vien"
    text_array scopes "shop.orders.view ..."
    uuid created_by_member_id
    bool hide_cost
  }
```

## Sản phẩm, đơn, tiền

```mermaid
erDiagram
  SHOP ||--o{ PRODUCT : "ban"
  PRODUCT ||--o{ PRODUCT_VERSION : "phien ban duyet"
  PRODUCT ||--o{ SKU : "co"
  CATEGORY ||--o{ PRODUCT : "thuoc"
  WEB_ACCOUNT ||--o{ ORDER : "dat"
  ORDER ||--o{ SHOP_ORDER : "tach theo shop"
  SHOP ||--o{ SHOP_ORDER : "nhan"
  SHOP_ORDER ||--o{ ORDER_LINE : "gom"
  SKU ||--o{ ORDER_LINE : "mua"
  SHOP_ORDER ||--o{ SHIPMENT : "van chuyen"
  SHOP_ORDER ||--o{ RETURN_REQUEST : "doi tra"
  SHOP_ORDER ||--o{ LEDGER_ENTRY : "ghi so"
  SHOP ||--o{ PAYOUT : "rut"
  ORDER ||--o{ PAYMENT : "thanh toan"
  VOUCHER ||--o{ VOUCHER_REDEMPTION : "dung"
  ORDER ||--o{ VOUCHER_REDEMPTION : "ap"
  AFFILIATE_LINK ||--o{ ATTRIBUTION : "ghi nhan"
  ORDER ||--o{ ATTRIBUTION : "tu"
  ATTRIBUTION ||--o{ COMMISSION : "sinh"
```

## Bảng và vai trò dữ liệu

| Nhóm | Bảng (đề xuất) | Ghi chú |
| --- | --- | --- |
| Cấu hình | `marketplace_settings` | Một dòng mỗi workspace: hoa hồng mặc định, chu kỳ đối soát, hạn đổi trả, phương thức |
| Danh tính | `web_accounts`, `web_account_roles` | Tái sử dụng tài khoản web hiện có của workspace; thêm bảng vai trò |
| Shop | `shops`, `shop_members`, `seller_applications`, `shop_documents`, `shop_bank_accounts` | Giấy tờ và ngân hàng tách riêng, truy cập chặt |
| Danh mục | `categories`, `category_attributes`, `category_commission_rates` | Cây ngành hàng và phí theo ngành, có hiệu lực theo ngày |
| Sản phẩm | `products`, `product_versions`, `skus`, `product_media`, `product_certificates` | Duyệt theo phiên bản |
| Kho | `stock_levels`, `stock_reservations`, `stock_movements` | Giữ chỗ khi đặt, nhả khi hủy hoặc hết hạn |
| Đơn | `orders`, `shop_orders`, `order_lines`, `order_events` | Đơn mẹ, đơn con, lịch sử trạng thái |
| Thanh toán | `payments`, `unmatched_transfers` | VietQR khớp qua webhook, COD thu hộ |
| Vận chuyển | `shipments`, `shipment_events`, `carrier_credentials` | Khóa hãng mã hóa |
| Tiền | `ledger_accounts`, `ledger_entries`, `settlements`, `payouts` | Sổ cái kép |
| Sau bán | `return_requests`, `disputes`, `dispute_evidence`, `reviews` | |
| Khuyến mãi | `vouchers`, `voucher_redemptions`, `campaigns`, `flash_sales` | |
| Quảng cáo | `ad_orders`, `ad_placements`, `ad_wallet_entries` | |
| Affiliate | `affiliates`, `affiliate_links`, `attributions`, `commissions` | |
| Đối tác | `partners`, `partner_jobs`, `warehouse_receipts` | |
| Tích hợp | `sheet_links` (theo workspace và shop), `webhooks`, `automation_flows` | |
| Kiểm toán | `audit_log` (dùng chung nền tảng) | Chỉ thêm |

## Đối chiếu với bảng đang chạy

Từ 2026-12-14 sàn đi theo hướng **nâng cấp bảng `mkt_*` tại chỗ** thay vì tạo bảng mới cùng tên đề xuất. Ánh xạ:

| Tên đề xuất ở trên | Bảng hoặc cột đang chạy | Trạng thái | PR |
| --- | --- | --- | --- |
| `marketplace_settings` | `mkt_marketplaces` (khóa `owner_tenant_id`, bật tắt từng sàn) | Có | #444, #462 |
| `workspace_id` trên bảng sàn | `owner_tenant_id` trên sellers, products, orders, seller_orders, vouchers | Có | #444 |
| `web_account_roles` | `customer_account_roles` | Có | #444 |
| `shops` | `mkt_sellers` với khóa `id` riêng, `tenant_id` cũ cho phép trống | Có | #449 |
| `shop_id` trên bảng con | `seller_id` trên 29 bảng con | Có | #449 |
| `shop_members` | `mkt_shop_members` (owner, manager, staff, `permissions[]`, `can_view_cost`) | Có | #450 |
| `products`, `product_versions`, `skus` | `mkt_products`, `mkt_product_versions`, `mkt_skus` | Có từ trước, nay gắn `seller_id` | #449 |
| `orders`, `shop_orders`, `order_lines` | `mkt_orders`, `mkt_seller_orders`, `mkt_order_lines` | Có từ trước, nay gắn workspace | #444, #449 |
| `vouchers` | bảng voucher của sàn, có `owner_tenant_id` | Có | #444 |
| `partners` | Vai trò đối tác trong `customer_account_roles`, duyệt ở `/admin/market` | Có một phần | #462 |
| `ledger_*`, `settlements`, `payouts`, `return_requests`, `disputes`, `commissions`, `ad_*` | Chưa có | Mục tiêu | |

## Hợp đồng đọc cho `/admin`

Mỗi nhóm bảng có **view tổng hợp** theo `workspace_id` (số shop, đơn, GMV, chờ duyệt, số dư giữ hộ) để `/admin` đọc mà không phải biết chi tiết từng bảng. Bảng mới không có view tương ứng thì **không đạt DoD**.

## Chỉ mục và hiệu năng

- Chỉ mục (`workspace_id`, `shop_id`, `status`, `created_at`) cho danh sách đơn, sản phẩm.
- Tìm kiếm sản phẩm: giai đoạn đầu dùng tìm kiếm văn bản của cơ sở dữ liệu. Chuyển sang dịch vụ tìm kiếm riêng khi vượt ngưỡng (xem [rủi ro](../07-kpi-rui-ro/02-rui-ro.md)).
- Ảnh và video qua kho đối tượng, có phiên bản thu nhỏ.
