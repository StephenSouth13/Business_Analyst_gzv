# 03.2 — Giao diện người mua

Wireframe chữ. Khối `[ ]` là phần tử, `( )` là ghi chú. Mọi khối là vùng sửa được trong bộ chỉnh sửa.

## Trang chủ `/`

```text
[Thanh thông báo: khuyến mãi, miễn phí vận chuyển]       (sửa được)
[Header: logo | ô tìm kiếm | Danh mục ▾ | Live | Gian hàng | Giỏ (n) | Tài khoản]
[Hero / banner xoay: 3-5 ảnh, mỗi ảnh có nút]            (nhà vận hành đặt)
[Lối tắt ngành hàng: 8-10 biểu tượng tròn]
[Flash sale: đồng hồ đếm ngược + hàng thẻ sản phẩm cuộn ngang]
[Voucher: thẻ "Nhận mã" trượt ngang]
[Livestream đang phát: 2-4 thẻ có nhãn LIVE]
[Gợi ý hôm nay: lưới sản phẩm, tải thêm]
[Gian hàng nổi bật / Mall: logo + 3 sản phẩm]
[Footer: chính sách, trợ giúp, mạng xã hội, thông tin pháp lý]
```

## Danh mục và tìm kiếm

```text
[Đường dẫn: Trang chủ > Mỹ phẩm > Chăm sóc da]
[Cột trái: bộ lọc: giá | đánh giá | nơi bán | hạng shop (Yêu thích, Mall) | vận chuyển | còn hàng]
[Thanh sắp xếp: Phổ biến | Mới | Bán chạy | Giá ↑ ↓]
[Lưới sản phẩm: ảnh, tên (2 dòng), giá, giá gạch, nhãn voucher, đã bán, đánh giá, nơi bán]
[Phân trang hoặc tải thêm]
[Trạng thái rỗng: "Chưa có sản phẩm" + gợi ý danh mục khác]
```

## Chi tiết sản phẩm `/san-pham/<slug>`

```text
[Trái: thư viện ảnh/video, hình nhỏ, phóng to]
[Phải: tên | đánh giá | đã bán | giá | giá gạch | % giảm]
[Chọn biến thể: màu, dung tích... → cập nhật giá, ảnh, tồn theo SKU]
[Số lượng | Thêm vào giỏ | Mua ngay]
[Voucher của shop: nhận mã]
[Vận chuyển: ước tính phí và ngày giao theo địa chỉ]
[Khối shop: logo, tên, huy hiệu Yêu thích/Mall, đánh giá, Chat ngay, Xem shop]
[Mô tả | Thông số | Chứng nhận (nếu có)]
[Đánh giá có ảnh: lọc theo sao]
[Hỏi đáp]
[Sản phẩm cùng shop | Sản phẩm tương tự]
[Thanh dính trên điện thoại: Chat | Thêm giỏ | Mua ngay]
```

## Giỏ hàng `/gio-hang` **[Hiện có]**

```text
[Nhóm theo shop: checkbox shop, danh sách dòng (ảnh, tên, biến thể, giá, số lượng ±, xóa)]
[Voucher của shop (mỗi nhóm) | Voucher của sàn (một ô chung)]
[Tóm tắt: tạm tính, giảm giá, phí vận chuyển (đang tính… cho đến khi có báo giá), tổng]
[Nút: Mua hàng (n)]
[Trạng thái rỗng: minh họa + "Tiếp tục mua sắm"]
```

## Thanh toán `/thanh-toan`

```text
Bước 1 Địa chỉ: chọn đã lưu hoặc nhập mới (tỉnh, huyện, xã, chi tiết, SĐT)
Bước 2 Vận chuyển theo từng shop: hãng, phí, ngày dự kiến
Bước 3 Voucher: mã sàn + mã shop, hiển thị số tiền giảm
Bước 4 Thanh toán: ( ) COD  ( ) VietQR (chuyển khoản, hiện QR sau khi đặt)
Bước 5 Xác nhận: danh sách, tổng, điều khoản, nút "Đặt hàng"
(Chặn đặt khi thiếu tồn: báo dòng nào hết hàng.)
```

## Đặt thành công và VietQR

```text
[Dấu tích | Mã đơn ngắn | MÃ TRA CỨU (UUID hoặc mã đủ dùng để tra)]
[Nếu VietQR: mã QR + số tiền + nội dung chuyển khoản + đếm ngược hết hạn + trạng thái "Đang chờ" tự làm mới]
[Nếu COD: "Chuẩn bị tiền mặt khi nhận"]
[Nút: Xem đơn | Tra cứu | Tiếp tục mua]
```

Lưu ý hiện trạng: trang thành công của store.gzv.one chỉ hiện **mã ngắn**, trong khi tra cứu cần mã đầy đủ. Đặc tả đích: mã hiển thị phải **dùng được để tra cứu**, hoặc tra cứu chấp nhận mã ngắn kèm SĐT.

## Tra cứu đơn `/tra-cuu-don`

```text
[Ô: mã đơn] [Ô: SĐT hoặc email đặt hàng] [Nút Tra cứu]
[Kết quả: dòng thời gian: Đã đặt → Xác nhận → Đóng gói → Đang giao → Đã giao]
[Chi tiết: sản phẩm, địa chỉ che một phần, thanh toán, mã vận đơn + link theo dõi]
[Hành động: Hủy đơn (khi còn "mới"), Yêu cầu đổi trả (khi đã giao), Liên hệ shop]
```

## Tài khoản `/profile`, `/tai-khoan`

| Mục | Nội dung |
| --- | --- |
| Hồ sơ | Tên, SĐT, email, đổi mật khẩu |
| Đơn mua | Tab: Tất cả, Chờ thanh toán, Đang xử lý, Đang giao, Đã giao, Đã hủy, Đổi trả. Chi tiết đơn |
| Sổ địa chỉ | Thêm, sửa, mặc định |
| Ví voucher | Mã đang có, sắp hết hạn |
| Theo dõi shop | Shop đã theo dõi |
| Yêu thích | Sản phẩm đã lưu |
| Đánh giá của tôi | Chờ đánh giá, đã đánh giá |
| Thông báo | Đơn, khuyến mãi, hệ thống |
| Trở thành người bán / affiliate | Lối vào đăng ký vai trò |
| Bảo mật | Thiết bị đăng nhập, xóa tài khoản |

## Trang shop `/gian-hang/<slug>`

```text
[Bìa + logo + tên + huy hiệu hạng + đánh giá + tỷ lệ phản hồi + Theo dõi + Chat]
[Tab: Trang chủ shop | Tất cả sản phẩm | Danh mục shop | Livestream | Đánh giá]
[Voucher của shop] [Banner shop] [Sản phẩm bán chạy]
```

## Trang lỗi và trạng thái

| Trang | Nội dung |
| --- | --- |
| 404 | Minh họa, ô tìm kiếm, lối về trang chủ và danh mục. Sửa được trong bộ chỉnh sửa |
| 500 / bảo trì | Thông báo, giờ dự kiến, liên hệ |
| Hết hàng | Giữ trang, nút "Báo khi có hàng" |
| Chưa đăng nhập | Chuyển tới `/login` rồi quay lại đúng trang |
