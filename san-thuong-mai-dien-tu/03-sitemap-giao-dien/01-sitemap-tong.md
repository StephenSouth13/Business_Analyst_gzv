# 03.1 — Sitemap tổng

Domain pilot: `dev-store.gzv.one`. Đường dẫn dưới đây là **[Mục tiêu]**, trừ những trang đánh dấu **[Hiện có]** (theme `gzv-market` đã có và chạy ở pilot: `/`, `/gio-hang`, `/login`, `/profile`, và các trang `san-pham`, `chi-tiet-san-pham`, `gian-hang`, `tai-khoan` trong file theme). Cập nhật 2026-12-14: dev-store chạy **chế độ sàn** (dữ liệu nhiều shop qua `/api/public/market/storefront`, đặt hàng qua `/api/public/market/checkout`), store.gzv.one vẫn chế độ một shop. Tên đường dẫn có thể đổi khi đụng quy ước routing của gzv-suite, nhưng **cấu trúc** giữ nguyên.

```mermaid
flowchart LR
  HOME["Trang chu /"] --> DM["Danh muc /danh-muc/slug"]
  HOME --> TK["Tim kiem /tim-kiem"]
  HOME --> FS["Flash sale /flash-sale"]
  HOME --> LIVE["Livestream /live"]
  HOME --> SHOPS["Gian hang /gian-hang"]
  DM --> SP["Chi tiet san pham /san-pham/slug"]
  TK --> SP
  FS --> SP
  LIVE --> SP
  SHOPS --> SH["Trang shop /gian-hang/slug"]
  SH --> SP
  SP --> GIO["Gio hang /gio-hang"]
  GIO --> CO["Thanh toan /thanh-toan"]
  CO --> OK["Dat thanh cong /dat-hang-thanh-cong"]
  OK --> TRA["Tra cuu don /tra-cuu-don"]
  HOME --> ACC["Tai khoan /tai-khoan"]
  HOME --> SL["Mo shop /seller: da co"]
  SL --> KNB["Kenh nguoi ban /kenh-nguoi-ban"]
  HOME --> AFF["Affiliate /affiliate"]
  HOME --> DT["Doi tac /doi-tac"]
```

## Bảng trang

| Khu | Đường dẫn | Mục đích | Trạng thái |
| --- | --- | --- | --- |
| Công khai | `/` | Trang chủ sàn | **[Hiện có]** (cần nội dung sàn) |
| | `/danh-muc/<slug>` | Danh sách theo ngành hàng, bộ lọc | [Giai đoạn 1] |
| | `/tim-kiem` | Kết quả tìm kiếm | [Giai đoạn 1] |
| | `/san-pham/<slug>` | Chi tiết sản phẩm | **[Hiện có]** (tệp theme `chi-tiet-san-pham`) |
| | `/gian-hang` | Danh sách shop | **[Hiện có]** (tệp theme) |
| | `/gian-hang/<slug>` | Trang shop | [Giai đoạn 1] |
| | `/flash-sale`, `/voucher` | Khuyến mãi | [Giai đoạn 2] |
| | `/live`, `/live/<id>` | Livestream | [Giai đoạn 3] |
| | `/thuong-hieu-mall` | Gian hàng chính hãng | [Giai đoạn 3] |
| | `/chinh-sach/*`, `/tro-giup` | Chính sách, trợ giúp | [Giai đoạn 1] |
| | `/404` | Trang không tìm thấy, **sửa được trong bộ chỉnh sửa** | [Giai đoạn 1] |
| Mua hàng | `/gio-hang` | Giỏ nhiều shop | **[Hiện có]** |
| | `/thanh-toan` | Địa chỉ, giao hàng, thanh toán | [Giai đoạn 1] |
| | `/dat-hang-thanh-cong` | Mã đơn, mã tra cứu, hướng dẫn VietQR | [Giai đoạn 1] |
| | `/tra-cuu-don` | Tra cứu bằng mã và SĐT | [Giai đoạn 1] |
| Tài khoản | `/login`, `/dang-ky`, `/quen-mat-khau` | Vào và tạo tài khoản web | **[Hiện có]** `/login` |
| | `/profile`, `/tai-khoan/*` | Hồ sơ, đơn, địa chỉ, voucher | **[Hiện có]** `/profile` |
| Người bán | `/dang-ky-nguoi-ban` | Nộp hồ sơ mở shop | [Giai đoạn 1] |
| | `/seller` | Form "Mở shop" (chờ duyệt), lối vào người bán trên theme | **[Hiện có]** từ 14/12 (#462), chưa kiểm bằng trình duyệt |
| | `/kenh-nguoi-ban/*` | Kênh người bán đầy đủ. Trang sản phẩm và nhân viên đang làm (API đã có) | [Giai đoạn 1 đến 3] |
| Affiliate | `/affiliate/*` | Cổng affiliate | [Giai đoạn 3] |
| Đối tác | `/doi-tac/*` | Cổng kho, dịch vụ, tài xế. Đăng ký đối tác đã có API (duyệt ở `/admin/market` tab Đối tác), form trên theme chưa có | [Giai đoạn 4] |
| Cổng nội bộ | `/portal` | Lối vào cho nhân sự nội bộ và đưa về `webservice.gzv.one/workspace` | **[Hiện có]** hết 404 từ 14/12 (#428) |
| Quản trị | `/admin/*` | Dashboard quản trị kinh doanh theo domain | **[Hoãn]** |

## Nguyên tắc giao diện

1. Mọi trang là file theme có `data-edit-id` trên tiêu đề, văn bản, ảnh, nút, khối. Thêm id mới được, **không đổi tên, không xóa** id đã dùng.
2. Phần **động** (giỏ, danh sách, đơn) do khối dữ liệu của theme tải theo hostname qua API công khai. Người vận hành sửa được hình thức, không sửa được dữ liệu từ đây.
3. Responsive trước: điện thoại là thiết bị chính của người mua và người bán.
4. Đa ngôn ngữ: tiếng Việt mặc định, khung sẵn cho tiếng Anh.
5. Các trạng thái **rỗng, đang tải, lỗi** phải có thiết kế, vì pilot đang có catalog trống.
6. Trang 404 và các trang lỗi chuẩn của sàn là trang theme sửa được, không phải trang trắng của máy chủ.
7. Tránh tiền mẫu cứng, hãng vận chuyển giả, đánh giá giả. Dữ liệu demo chỉ hiện khi có cờ "chế độ demo" và gắn nhãn rõ.
