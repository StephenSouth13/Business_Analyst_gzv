# 05.1 — Nguyên tắc dữ liệu: sàn theo workspace

> **[Mục tiêu]**, không phải mô tả hệ thống hiện tại. Hiện trạng ở [05.3](./03-lo-trinh-chuyen-doi.md).

## Mô hình mục tiêu

```mermaid
flowchart TB
  subgraph PLAT ["Nen tang"]
    TEN["tenants / workspace"]
    ADM["platform admin + audit"]
  end
  subgraph WS ["Mot workspace so huu theme san"]
    MS["marketplace_settings: 1 dong moi workspace"]
    WA["web_accounts: tai khoan web cua workspace"]
    ROLE["web_account_roles: buyer, seller, affiliate, partner"]
    SHOP["shops: thuoc workspace, do tai khoan web so huu"]
    MEM["shop_members: tai khoan web + cap + pham vi quyen"]
    PROD["products, product_versions, skus"]
    ORD["orders (don me), shop_orders (don con), order_lines"]
    FIN["ledger, payouts, settlements"]
    MKT["vouchers, ad_orders, affiliate_links, commissions"]
  end
  TEN --> MS
  WA --> ROLE
  WA --> SHOP
  SHOP --> MEM
  SHOP --> PROD
  WA --> ORD
  ORD --> ORDS["shop_orders"]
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
