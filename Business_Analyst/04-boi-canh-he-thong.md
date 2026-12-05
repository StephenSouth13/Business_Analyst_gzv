# 04 — Bối cảnh hệ thống và bản đồ module

## Bối cảnh

```mermaid
flowchart LR
  khach["Khach cuoi"] --> web["Website theme tren R2"]
  khach --> book["Dat cho cong khai"]
  khach --> market["GZV Market"]
  khach --> hoc["Cong hoc tap"]
  nhanVien["Nhan vien tenant"] --> ws["Workspace"]
  ws --> db["Supabase Postgres va RLS"]
  web --> db
  book --> db
  market --> db
  hoc --> db
  ws --> r2["Cloudflare R2 tep"]
  admin["Platform admin"] --> ws
  ws --> doiTac["Doi tac khi co key"]
  doiTac --> nganHang["SePay Casso VNPay MoMo"]
  doiTac --> vanChuyen["GHN GHTK Viettel Post J va T Ahamove"]
  doiTac --> hd["Viettel S-Invoice"]
  doiTac --> mang["Content Studio va Zalo"]
```

Tệp không ghi Supabase Storage. Worker phục vụ site. Khi Supabase lỗi, site công khai có bản R2 gần nhất (`src/lib/theme-store/site-fallback.server.ts`). Sao lưu đêm: workflow `db-backup.yml`. Chi tiết kỹ thuật nằm ở `docs/architecture/`, file này chỉ đủ để viết story.

## Module mọi loại hình đều có thể thấy

Lấy từ `WORKSPACE_MODULE_REGISTRY`. Một số chỉ hiện khi đã bật hoặc đã nối (`showWhenUsed`): Market, cơ sở dữ liệu ngoài, nghiên cứu dữ liệu.

| Nhóm | Module |
| --- | --- |
| Vận hành | Tổng quan, và các module ngành bên dưới |
| Khách | CRM, chăm sóc, form, đối tác |
| Website | Website, media, Theme Store, app builder |
| Tăng trưởng | Marketing, portfolio, hộp thư, Market, AI, phân tích |
| Cấu hình | Chi nhánh khi ngành có, billing, ví, cài đặt |
| Trợ giúp | Hướng dẫn trong app |

## Module theo ngành

Đúng `VERTICAL_MODULE_PROFILES`. `generic` và `real-estate` không thêm module ngành (bất động sản chỉ còn lõi).

| Ngành trong mã | Module ngành |
| --- | --- |
| beauty, salon, wellness, clinic | Chi nhánh, nhân sự, dịch vụ, lịch, kho, thành viên |
| fitness | Như dịch vụ, thêm thành viên và tài sản |
| service | Chi nhánh, nhân sự, dịch vụ, lịch, kho |
| automotive | Như service, thêm tài sản |
| cafe | Chi nhánh, nhân sự, lịch, kho, thành viên, nhà hàng |
| restaurant | Như cafe, thêm tài sản |
| hospitality | Chi nhánh, nhân sự, dịch vụ, lịch, kho, tài sản, thành viên, nhà hàng |
| retail | Chi nhánh, kho, thành viên |
| education | Chi nhánh, nhân sự, giáo dục |
| instructor | Chi nhánh, nhân sự, dịch vụ, lịch, giáo dục, thành viên, portfolio |
| events | Chi nhánh, nhân sự, lịch, kho, tài sản, thành viên, portfolio |
| travel | Chi nhánh, nhân sự, dịch vụ, lịch, tài sản |
| professional-services | Portfolio |

Ẩn module còn chặn URL. Ngoại lệ là cờ từng tenant, không phải dữ liệu demo sót lại.

## Ba sản phẩm dễ bị gọi nhầm là một

| Tên trên giao diện | Thực chất | Không phải |
| --- | --- | --- |
| Livestream Market | Video, ghim món, giỏ | Đêm nhạc F&B, lịch book host portfolio |
| POS | Màn `PosScreen` của nhà hàng | CukCuk hay KiotViet. Hai thứ chỉ đồng bộ đơn |
| Content Studio TikTok | Đăng video | TikTok Shop, không đồng bộ đơn và tồn |

## Khung nối bên thứ ba

Không có một bus tên “connector framework” cho mọi hãng. Có vài kho:

| Kho | Việc | File |
| --- | --- | --- |
| Khóa tenant | VNPay, MoMo, Sheets, livestream, ngân hàng, insight mạng xã hội | `src/lib/tenant-keys/providers.ts` |
| Tích hợp F&B | POS đối tác, HĐĐT, ZNS, SMS, Grab | `src/modules/fnb/integrations.server.ts` |
| Catalog connector | Nhãn và trạng thái needs_key, không tự gọi | `src/modules/fnb/connectors.ts` |
| Kênh OAuth | Đăng bài, hộp thư, Zalo OA theo giấy phép theme | `tenant_channel_connections`, Content Studio |
| Form | Đẩy dòng sang Sheet hoặc webhook | `src/lib/forms/integrations.server.ts` |
| Database riêng của tenant | SQL đọc, chuỗi kết nối mã hoá | `src/features/integrations/services/` |
| Vận chuyển Market | Khóa shop, báo giá, tạo đơn, webhook | `src/features/market/p5/shipping/` |
| Thanh toán nền tảng | VNPay, MoMo, ZaloPay, Stripe cho billing hoặc Market | `src/lib/payments/`, `src/features/billing/` |

Story mới nên nói rõ đơn hàng rơi vào kho nào. Trộn webhook F&B với webhook Market sẽ ghi nhầm sổ.
