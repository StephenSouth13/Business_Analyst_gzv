# 06.3 — Backlog epic của sàn

Mã epic `SAN-xx` để tránh trùng E1, E4 của [07 — Product backlog](../../Business_Analyst/07-product-backlog.md). Ưu tiên MoSCoW: **M** Must, **S** Should, **C** Could, **W** Won't (lần này). Giai đoạn xem [06.4](./04-lo-trinh-giai-doan.md).

| Epic | Tên | Nội dung chính | Ưu tiên | GĐ |
| --- | --- | --- | --- | --- |
| **SAN-00** | Sửa nền móng | Sửa mô hình dữ liệu theo workspace ([05.3](../05-kien-truc-du-lieu-muc-tieu/03-lo-trinh-chuyen-doi.md)). Sửa 404 `/portal`. Dọn shop mẫu và test. Làm lại kênh người bán cũ. **Phần lớn xong 14/12** (#428, #441, #444, #449, #450, #455, #462); còn giao diện theme và kiểm bằng trình duyệt | M | 0 |
| **SAN-01** | Danh tính và vai trò | Vai trò trên tài khoản web, đăng ký, đăng nhập, đặt lại mật khẩu, khóa | M | 1 |
| **SAN-02** | Đăng ký và duyệt người bán | Hồ sơ, giấy tờ, kiểm tra tự động, hàng đợi duyệt, hạng shop. **Một phần 14/12** (#462): mở shop chờ duyệt, duyệt theo mã shop ở `/admin/market`. Chưa có giấy tờ, kiểm tra tự động, hạng shop | M | 1 |
| **SAN-03** | Thành viên shop | Quản lý tổng, Quản lý, Nhân viên, khóa quyền, ẩn giá vốn, nhật ký. **Dữ liệu và API có 14/12** (#450, #462), giao diện theme đang làm | M | 1 |
| **SAN-04** | Catalog | Danh mục, thuộc tính, sản phẩm, SKU, phiên bản, duyệt, nhập Sheet và Excel | M | 1 |
| **SAN-05** | Gian hàng và giao diện mua | Trang chủ, danh mục, tìm kiếm, chi tiết, trang shop, giỏ, trang lỗi. Chỉnh bằng bộ chỉnh sửa | M | 1 |
| **SAN-06** | Đặt hàng và thanh toán | Đơn mẹ và con, giữ tồn, COD, VietQR, tra cứu, hủy | M | 1–2 |
| **SAN-07** | Vận chuyển | Báo giá, vận đơn, đồng bộ trạng thái, SLA | M | 2 |
| **SAN-08** | Tài chính | Sổ cái, đối soát, rút tiền, hoàn tiền, hóa đơn phí | M | 2 |
| **SAN-09** | Sau bán | Đổi trả, khiếu nại, đánh giá, hỏi đáp, chat | M | 2 |
| **SAN-10** | Khuyến mãi | Voucher shop và sàn, flash sale, combo, ngân sách | S | 2 |
| **SAN-11** | Kiểm toán và `/admin` | Nhật ký, view tổng hợp, khóa khẩn cấp, sức khỏe | M | xuyên suốt |
| **SAN-12** | Bộ chỉnh sửa cho sàn | Mobile, kéo giãn khung, ảnh, video, trang sàn đủ `data-edit-id`, trạng thái lỗi | M | 1–2 |
| **SAN-13** | Affiliate và livestream | Cổng affiliate, link, hoa hồng, live gắn sản phẩm | S | 3 |
| **SAN-14** | Quảng cáo | Số dư, vị trí, đấu thầu, báo cáo | S | 3 |
| **SAN-15** | Mall | Hồ sơ thương hiệu, cam kết, gian hàng chính hãng | S | 3 |
| **SAN-16** | Đối tác vận hành | Cổng kho, dịch vụ, tài xế | C | 4 |
| **SAN-17** | Tích hợp | Google Sheet theo shop, webhook, tự động hóa kiểu n8n (gói cao) | S | 3–4 |
| **SAN-18** | Phân tích | Báo cáo theo theme: shop, sản phẩm, phễu, doanh thu | S | 3 |
| **SAN-19** | Dashboard theo domain | `dev-store.gzv.one/admin` cho quản trị kinh doanh | W (hoãn) | 5 |
| **SAN-20** | Tìm kiếm và gợi ý nâng cao | Dịch vụ tìm kiếm riêng, gợi ý, chống spam | C | 5 |

## Story mẫu cho các epic đầu

### SAN-00 — Sửa nền móng

- **SAN-00-S1** **[Xong 14/12, #444]** Là chủ sản phẩm, tôi muốn tab Tài khoản web chỉ thấy tài khoản của workspace đang mở.
  - Given hai workspace, When mở tab ở workspace A, Then không thấy shop hoặc tài khoản của B.
- **SAN-00-S2** **[Xong 14/12, #428]** Là người vận hành, tôi muốn `/portal` không còn 404.
  - Given dev-store, When mở `/portal`, Then chuyển tới `webservice.gzv.one/workspace` hoặc hiện trang hướng dẫn sửa được.
- **SAN-00-S3** **[Xong 14/12, có sao lưu; #441 dọn test trong giao dịch]** Là chủ sản phẩm, tôi muốn xóa shop mẫu và test sau khi sao lưu.
  - Given danh sách xác nhận, When chạy dọn, Then số dòng bị xóa khớp danh sách và nhật ký ghi lại.

### SAN-02 — Duyệt người bán

- **SAN-02-S1** Là buyer, tôi nộp hồ sơ mở shop và theo dõi trạng thái.
  - Given tài khoản đã xác minh, When nộp đủ giấy tờ, Then trạng thái "Đã gửi" và có mã hồ sơ.
- **SAN-02-S2** Là nhân sự vận hành, tôi duyệt hoặc từ chối kèm lý do.
  - Given hồ sơ đã gửi, When duyệt, Then shop được tạo, tài khoản có vai trò Quản lý tổng, nhật ký ghi.

### SAN-03 — Thành viên shop

- **SAN-03-S1** Là Quản lý tổng, tôi tạo Quản lý và chọn mục được cấp.
- **SAN-03-S2** Là Quản lý, tôi tạo Nhân viên nhưng không cấp quyền tôi không có.
  - Given Quản lý không có quyền Tài chính, When cấp quyền Tài chính cho nhân viên, Then bị từ chối.
- **SAN-03-S3** Là Nhân viên, tôi thấy đơn nhưng không thấy giá vốn.
  - Given nhân viên mặc định, When mở đơn hoặc sản phẩm, Then giá vốn không có trong dữ liệu trả về.

### SAN-06 — Đặt hàng

- **SAN-06-S1** Là buyer, tôi đặt hàng nhiều shop trong một lần thanh toán.
- **SAN-06-S2** Là buyer, tôi trả VietQR và thấy trạng thái cập nhật khi tiền về.
- **SAN-06-S3** Là khách, tôi tra cứu đơn bằng mã hiển thị ở trang thành công.

## Tiêu chí nghiệm thu chung

Mọi story phải qua **DoD sàn** trong [06.2](./02-agile-scrum.md). Story chạm tiền cần thêm kịch bản lỗi: trùng webhook, hủy giữa chừng, lệch số tiền.

## Ghi chú trạng thái

Backlog này mới ở mức epic và story mẫu. Người giữ backlog chi tiết là chủ sản phẩm. Mỗi lần đóng story, cập nhật bảng ở đây và nhãn trong các file khác.
