# Website builder và tên miền

Workspace: `/workspace/$tenantId/website`, booking builder, DIY editor, tạo theme. Nối miền: `connectDomainToLicense` gọi `connectDomainCore`.

## Hành trình chủ

1. Chọn theme đã mua hoặc tạo site DIY.
2. Sửa nội dung, SEO, blog.
3. Nhập tên miền. Hệ thống tạo zone Cloudflare trên tài khoản còn chỗ.
4. Chủ trỏ nameserver ở nhà đăng ký.
5. Cron hoặc nút làm mới thấy zone `active` thì gắn Workers Custom Domain.
6. `theme_store_deployments.status` thành `ready`. Lỗi gắn được ghi vào cột `error`, không nuốt.

## Swimlane

```mermaid
flowchart TB
  subgraph chu [Chu]
    chon["Chon theme"]
    ns["Tro nameserver"]
  end
  subgraph gzv [GZV]
    zone["Tao zone"]
    attach["Gan Worker"]
    serve["serve-site theo host"]
  end
  subgraph khach [Khach]
    mo["Mo ten mien"]
  end
  chon --> zone --> ns --> attach --> serve --> mo
```

Đường ngắn trên tên miền đã sống: `/book` và `/hoc-tap` và `/tai-khoan` được gắn tenant id rồi vào app. Chi tiết sequence: [nối tên miền](../diagrams/sequences.md).

## Wireframe — cần đăng nhập

```text
wireframe — cần đăng nhập
+--------------------------------------------------+
| Website    License dang chon                     |
| Mien: shop.example          [Ket noi] [Kiem tra] |
| Trang thai: pending — cho nameserver             |
| Nameserver: ada.ns.cloudflare.com ...            |
+--------------------------------------------------+
```
