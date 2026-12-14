# 03.3 — Kênh người bán (Seller Centre) `/kenh-nguoi-ban`

Hiển thị theo quyền ([02.2 phần C](../02-vai-tro-phan-quyen/02-ma-tran-phan-quyen.md)). Mục nào thành viên không có quyền thì **ẩn hẳn khỏi menu** và máy chủ từ chối nếu gọi thẳng. Giao diện kênh người bán là phần **app của workspace** (có điều kiện đăng nhập), nhưng khung, màu, chữ thương hiệu theo cấu hình theme.

> **Hiện trạng 2026-12-14:** API `/api/public/market/seller/manage` đã có (mở shop chờ duyệt, gửi sản phẩm và SKU chờ kiểm duyệt, quản lý nhân viên theo `mkt_shop_members`). Người bán là tài khoản web của workspace chủ sàn. Trên theme mới có form "Mở shop" ở `/seller`. Trang sản phẩm và trang nhân viên đang làm. Menu dưới đây là **[Mục tiêu]**.

## Menu

```text
Tổng quan
Đơn hàng      › Tất cả | Chờ xác nhận | Chờ lấy hàng | Đang giao | Đã giao | Hủy | Trả hàng / Hoàn tiền
Vận chuyển    › Tạo vận đơn hàng loạt | Cài đặt hãng | Đối tác kho
Sản phẩm      › Danh sách | Thêm mới | Nhập từ Google Sheet / Excel | Chờ duyệt | Vi phạm
Kho           › Tồn kho | Nhập xuất | Cảnh báo sắp hết
Marketing     › Voucher shop | Flash sale | Combo | Quảng cáo | Affiliate của shop | Livestream
Chăm sóc khách hàng › Chat | Đánh giá | Hỏi đáp | Khiếu nại
Tài chính     › Doanh thu | Đối soát | Ví | Rút tiền | Hóa đơn phí
Dữ liệu       › Phân tích bán hàng | Phân tích sản phẩm | Khách hàng
Shop          › Hồ sơ | Hạng shop | Giấy tờ | Trang trí shop | Thành viên | Tích hợp | Nhật ký
```

## Màn hình chính

### Tổng quan

```text
[Việc cần làm: chờ xác nhận (n) | chờ lấy (n) | sắp hết hàng (n) | khiếu nại (n) | phản hồi chat (n)]
[Doanh thu hôm nay, 7 ngày, 30 ngày | Biểu đồ đường] (ẩn với Nhân viên)
[Phễu: lượt xem → thêm giỏ → đặt → giao thành công]
[Điểm hạng shop: giao đúng hạn, tỷ lệ hủy, phản hồi chat, đánh giá | Mục tiêu lên Yêu thích]
[Thông báo từ sàn: chính sách mới, chiến dịch mời tham gia]
```

### Đơn hàng

```text
[Thanh lọc: trạng thái, ngày, thanh toán (COD/VietQR), hãng, tìm mã/SĐT]
[Bảng: mã | sản phẩm | khách (che một phần) | tổng | thanh toán | hạn xử lý | trạng thái | thao tác]
[Chọn nhiều: Xác nhận | In phiếu | Tạo vận đơn]
[Chi tiết đơn: dòng thời gian, sản phẩm, địa chỉ, ghi chú, lịch sử trạng thái, chat với khách]
(Đơn VietQR chưa thanh toán hiển thị "Chờ tiền", chưa cho đóng gói.)
```

### Sản phẩm

```text
[Danh sách: ảnh | tên | SKU | giá | tồn | trạng thái duyệt | bật/tắt hiển thị]
[Form thêm: thông tin cơ bản (tên, danh mục, thương hiệu) → mô tả, ảnh, video →
  biến thể và SKU (bảng giá, tồn, mã) → vận chuyển (cân nặng, kích thước) → chứng nhận → Lưu nháp / Gửi duyệt]
[Giá vốn: chỉ hiện khi có quyền shop.products.cost.view]
[Trạng thái: Nháp → Chờ duyệt → Đã duyệt → (Bị từ chối kèm lý do | Bị khóa)]
```

### Tài chính

```text
[Số dư: Chờ đối soát | Có thể rút | Đang rút | Bị giữ (khiếu nại, phạt)]
[Sao kê: mỗi dòng = đơn, tiền hàng, hoa hồng, phí, hoàn, ròng]
[Rút tiền: chọn tài khoản đã xác minh, số tiền, OTP]
[Hóa đơn phí sàn theo kỳ, tải về]
```

### Thành viên (Quản lý tổng)

```text
[Danh sách: tên | cấp | các mục được cấp | trạng thái | lần đăng nhập cuối]
[Thêm thành viên: email hoặc SĐT của tài khoản web → chọn cấp (Quản lý / Nhân viên) → tích mục được cấp
   → tùy chọn: ẩn giá vốn (mặc định bật), che SĐT khách → Gửi lời mời]
[Khóa, thu hồi, đổi quyền: ghi nhật ký]
```

### Tích hợp

```text
[Google Sheet: tạo mã kết nối riêng của shop → dán vào Apps Script → đồng bộ sản phẩm, tồn, đơn theo cột]
[Khóa hãng vận chuyển của shop, nếu hãng cho phép]
[Webhook / n8n-style (gói cao)]
```

## Đăng ký người bán `/dang-ky-nguoi-ban`

```text
Bước 1 Loại: Cá nhân | Hộ kinh doanh | Doanh nghiệp | Mall (thương hiệu)
Bước 2 Thông tin shop: tên, slug, ngành hàng, mô tả, logo
Bước 3 Người đại diện và liên hệ
Bước 4 Giấy tờ (tải lên, lưu riêng, che số)
Bước 5 Tài khoản nhận tiền (xác minh tên chủ tài khoản trùng người đại diện)
Bước 6 Địa chỉ lấy hàng và kho
Bước 7 Đồng ý điều khoản người bán
Kết quả: "Đã gửi, chờ duyệt" kèm theo dõi trạng thái; bị từ chối thì thấy lý do và sửa lại
```
