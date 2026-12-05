# Theme Store, editor, scanner

Sản phẩm theme là `theme_store_products` (`draft`, `published`, `archived`). Khách mua nhận `theme_store_licenses`. Sửa bài trên giấy phép bằng Theme Editor. Scanner là `ThemeScanner` ở admin Theme Store.

## Hành trình người mua theme

1. Mở `/store`, lọc danh mục.
2. Xem sản phẩm đã published và ảnh bìa.
3. Thanh toán (Stripe trên đơn theme store, trạng thái `pending`, `paid`, `failed`, `refunded`, `canceled`).
4. Có license. Gắn tên miền ở website workspace. Xem [website](./website.md).

## Hành trình người sửa theme

1. Mở editor theo license.
2. Sửa chữ, ảnh, link, menu, chân trang, SEO trên đúng biên editor.
3. Xuất bản override. Khách trên tên miền thấy bản đã publish, không thấy bản nháp.
4. Scanner chạy lúc tạo hoặc sửa sản phẩm. Lỗi chặn thì không đưa lên store.

## Swimlane

```mermaid
flowchart TB
  subgraph admin [Platform admin]
    nap["Nap goi theme"]
    scan["Chay scanner"]
    pub["Chuyen published"]
  end
  subgraph chu [Chu cua hang]
    mua["Mua license"]
    sua["Sua trong editor"]
  end
  subgraph khach [Khach cuoi]
    xem["Mo ten mien"]
  end
  nap --> scan --> pub --> mua --> sua --> xem
```

## Wireframe — cần đăng nhập

```text
wireframe — cần đăng nhập
+--------------------------------------------------+
| Theme Editor          [Xem] [Luu] [Xuat ban]     |
+------------------+-------------------------------+
| Cay trang        | Khung xem theme               |
| - Trang chu      |  [anh]  tieu de dang chon     |
| - Thuc don       |  data-edit-id dang active     |
+------------------+-------------------------------+
| Scanner: 0 loi chan | 2 can doc                  |
+--------------------------------------------------+
```
