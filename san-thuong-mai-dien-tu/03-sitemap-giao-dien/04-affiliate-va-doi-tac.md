# 03.4 — Affiliate và đối tác

> **Hiện trạng 2026-12-14:** tài khoản web đăng ký được vai trò affiliate và đối tác vận hành qua API (chờ duyệt, lưu ở `customer_account_roles`). Platform admin duyệt hoặc khóa đối tác ở `/admin/market` tab "Đối tác". Form đăng ký đối tác trên theme chưa có. Các cổng dưới đây là **[Mục tiêu]**.

## Cổng affiliate `/affiliate` **[Giai đoạn 3]**

| Trang | Nội dung |
| --- | --- |
| Đăng ký | Hồ sơ kênh (TikTok, YouTube, Facebook...), lĩnh vực, đồng ý điều khoản |
| Tổng quan | Lượt bấm, đơn, hoa hồng chờ, hoa hồng đã duyệt, đã rút |
| Sản phẩm chương trình | Danh sách sản phẩm có hoa hồng, tỷ lệ, shop, thời hạn cookie. Nút "Lấy link" |
| Link và mã | Link ngắn có tham số `ref`, mã giảm riêng, mã QR, link theo sản phẩm hoặc cửa hàng |
| Chiến dịch | Chiến dịch của sàn và của shop: mục tiêu, thưởng thêm |
| Livestream và video | Lên lịch live, gắn sản phẩm, xem số liệu. Gắn video ngắn vào trang sản phẩm khi được duyệt |
| Báo cáo | Theo ngày, sản phẩm, kênh. Tỷ lệ chuyển đổi. Đơn bị hủy và hoàn trừ hoa hồng |
| Thanh toán | Ví hoa hồng, tài khoản nhận, lịch sử rút |
| Hỗ trợ | Chính sách, câu hỏi thường gặp |

Wireframe tổng quan:

```text
[Thẻ số: Bấm hôm nay | Đơn | Doanh thu mang lại | Hoa hồng chờ | Hoa hồng có thể rút]
[Biểu đồ 30 ngày: bấm vs đơn]
[Top sản phẩm của tôi | Chiến dịch đang mở | Thông báo]
```

## Cổng đối tác `/doi-tac` **[Giai đoạn 4]**

### Đối tác kho (warehouse)

| Trang | Nội dung |
| --- | --- |
| Hàng nhập | Phiếu nhận hàng từ shop, đối chiếu số lượng, ảnh |
| Đơn cần soạn | Hàng đợi theo SLA. Quét mã để soạn |
| Đóng gói và bàn giao | In tem, quét bàn giao cho hãng, ghi cân thực tế |
| Tồn kho | Tồn theo shop, theo SKU. Kiểm kê |
| Đổi trả vào kho | Nhận hàng hoàn, kiểm tra, ảnh tình trạng |
| Đối soát phí | Phí lưu kho, xử lý |

### Đối tác dịch vụ

| Trang | Nội dung |
| --- | --- |
| Gói dịch vụ | Danh mục dịch vụ và giá (chụp ảnh, nhập SKU, CSKH hộ) |
| Việc được giao | Việc của shop gọi đến, hạn, tệp bàn giao |
| Bàn giao | Tải sản phẩm làm xong, shop nghiệm thu |
| Đối soát | Phí dịch vụ |

### Tài xế giao hàng (nếu sàn có đội riêng hoặc đối tác nội thành)

| Trang | Nội dung |
| --- | --- |
| Chuyến của tôi | Danh sách điểm giao theo thứ tự, địa chỉ, SĐT (mở khi nhận chuyến), thu hộ COD |
| Cập nhật | Đã lấy, đang giao, giao thành công kèm ảnh, giao thất bại kèm lý do |
| Thu hộ | Tiền COD đã thu, nộp về |
| Đối soát | Phí chuyến, phạt, thưởng |

Điện thoại là thiết bị chính của tài xế: giao diện chạm lớn, hoạt động trên mạng yếu, đồng bộ lại khi có mạng.

## Nguyên tắc

- Đối tác chỉ thấy **việc của họ**. Không thấy doanh thu, giá vốn, dữ liệu buyer ngoài điểm giao.
- Hãng vận chuyển bên ngoài (GHN, GHTK, Viettel Post, J&T, Ahamove) đi qua tích hợp hãng, không qua cổng đối tác này, trừ khi hãng ký làm đối tác kho.
