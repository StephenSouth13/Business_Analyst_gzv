# 05.1 — Nguyên tắc dữ liệu: sàn theo workspace

> Đây là **nguyên tắc đích**. Từ 2026-12-14 phần lớn nguyên tắc 1 đến 5 đã có trên production bằng cách nâng cấp các bảng `mkt_*` tại chỗ (`mkt_marketplaces`, `owner_tenant_id`, `mkt_sellers.id`, `customer_account_roles`, `mkt_shop_members`). Nguyên tắc 6 (sổ cái) chưa làm. Chi tiết ở [05.3](./03-lo-trinh-chuyen-doi.md).

## Mô hình mục tiêu

```mermaid
flowchart TB
  subgraph PLAT ["Nen tang"]
    TEN["tenants / workspace"]
    ADM["platform admin + audit"]
  end
  subgraph WS ["Mot workspace so huu theme san"]
    MS["mkt_marketplaces: 1 dong moi workspace, da co"]
    WA["customer_accounts: tai khoan web cua workspace"]
    ROLE["customer_account_roles: buyer, seller, affiliate, partner, da co"]
    SHOP["mkt_sellers: id rieng, thuoc workspace, da co"]
    MEM["mkt_shop_members: cap + permissions, da co"]
    PROD["mkt_products, mkt_product_versions, mkt_skus"]
    ORD["mkt_orders don me, mkt_seller_orders don con, mkt_order_lines"]
    FIN["ledger, payouts, settlements: chua co"]
    MKT["vouchers da co owner_tenant_id; ads, affiliate links, commissions chua co"]
  end
  TEN --> MS
  WA --> ROLE
  WA --> SHOP
  SHOP --> MEM
  SHOP --> PROD
  WA --> ORD
  ORD --> ORDS["mkt_seller_orders"]
  SHOP --> ORDS
  ORDS --> FIN
  ADM -. "doc moi bang qua service role, ghi audit" .-> WS
```

## Nguyên tắc

1. **Mọi bảng sàn có `workspace_id`** (tenant sở hữu theme). Mọi truy vấn lọc theo cột này. Khóa chính và khóa phụ gồm `workspace_id` khi cần.
2. **Không còn "operator toàn cục".** Thông số sàn (hoa hồng, chu kỳ, chính sách) là **một dòng cho mỗi workspace**, không phải singleton của nền tảng.
3. **Shop không phải tenant.** Shop là dòng của bảng `shops`, thuộc `workspace_id`, do một **tài khoản web** sở hữu. Không tạo workspace hay tenant cho shop.
4. **Danh tính** = tài khoản web (customer account của workspace) cộng bảng vai trò. Không dùng một danh tính toàn nền tảng để mua ở sàn này rồi vào sàn khác. (Nếu sau này cần đăng nhập một lần cho nhiều sàn thì làm lớp liên kết riêng, không chia sẻ dữ liệu.)
5. **Quyền shop** lưu trong `shop_members` (cấp và tập khóa quyền), kiểm ở máy chủ.
6. **Tiền** qua sổ cái. Không có cột "số dư" tự sửa.
7. **RLS:** bảng không cho đọc trực tiếp từ trình duyệt. Truy cập qua hàm máy chủ có service role, kiểm tra `workspace_id` và quyền. Bảng nào mở cho khách phải có chính sách RLS theo tài khoản web.
8. **Kiểm toán:** nhật ký audit chung của nền tảng, trường `workspace_id`, `actor`, `action`, `object`, `before`, `after`. `/admin` đọc được.
9. **Chỉ thêm.** Migration thêm bảng và cột. Không xóa cột đang dùng. Xóa dữ liệu chỉ theo quy trình có sao lưu.
10. **Dữ liệu cá nhân** (giấy tờ, ngân hàng) lưu bảng riêng, mã hóa hoặc kho tệp riêng, truy cập có ghi nhật ký.

## Ranh giới trách nhiệm

| Dữ liệu | Chủ sở hữu | Ai đọc |
| --- | --- | --- |
| Tenant, gói, theme, domain | Nền tảng | Platform admin, chủ workspace |
| Cấu hình sàn, shop, đơn, sổ cái | Workspace | Nhân sự workspace theo quyền, platform admin kiểm toán |
| Dữ liệu shop (sản phẩm, giá vốn, kho) | Shop | Thành viên shop theo quyền. Nhà vận hành không xem giá vốn trừ khi shop đồng ý hoặc điều tra |
| Đơn | Buyer và shop | Buyer, shop con liên quan, nhân sự vận hành |
