# 02.2 — Ma trận phân quyền

Ký hiệu: **✔** đầy đủ · **◐** một phần (điều kiện ghi ở cột cuối) · **✖** không · **R** chỉ xem · **A** duyệt. Đây là ma trận **[Mục tiêu]**. Mã quyền thật sẽ đặt ở danh mục quyền của sàn (xem [05](../05-kien-truc-du-lieu-muc-tieu/02-erd-muc-tieu.md)).

## A. Nền tảng và workspace

| Khu vực | Platform admin | Chủ workspace | Vận hành sàn | Ngành hàng | Kiểm duyệt | Pháp chế | CSKH | Tài chính | Marketing | Logistics |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cấu hình sàn (hoa hồng, chính sách) | R | ✔ | ◐ đề xuất | ◐ đề xuất | ✖ | ◐ đề xuất | ✖ | ◐ đề xuất | ✖ | ✖ |
| Danh mục ngành hàng | R | ✔ | ◐ | ✔ | R | ✖ | ✖ | ✖ | R | ✖ |
| Duyệt người bán thường | R | ✔ | ✔ | ◐ | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ |
| Duyệt Mall | R | ✔ | ◐ | ◐ | ✖ | ✔ | ✖ | ✖ | ✖ | ✖ |
| Duyệt sản phẩm | R | ✔ | ◐ | ◐ | ✔ | ◐ khi nghi ngờ | ✖ | ✖ | ✖ | ✖ |
| Xem đơn mọi shop | R | ✔ | ✔ | R | R | R | ✔ | R | ✖ | ✔ |
| Khiếu nại, đổi trả | R | ✔ | ✔ | ✖ | R | ◐ | ✔ | ◐ hoàn tiền | ✖ | ◐ |
| Đối soát, duyệt rút tiền | R | ✔ | R | ✖ | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| Voucher, flash sale của sàn | R | ✔ | ✔ | ◐ | ✖ | ✖ | ✖ | ◐ ngân sách | ✔ | ✖ |
| Duyệt quảng cáo | R | ✔ | ◐ | ✖ | ✔ | ✖ | ✖ | R | ✔ | ✖ |
| Quản lý affiliate | R | ✔ | ✔ | ✖ | ✖ | ✖ | ✖ | ◐ chi hoa hồng | ✔ | ✖ |
| Đối tác vận hành | R | ✔ | ✔ | ✖ | ✖ | ◐ hợp đồng | ✖ | ◐ phí | ✖ | ✔ |
| Sửa theme (bộ chỉnh sửa) | ✖ chỉ khẩn cấp có nhật ký | ✔ | ◐ | ✖ | ✖ | ✖ | ✖ | ✖ | ✔ | ✖ |
| Nhật ký kiểm toán | ✔ toàn nền tảng | ✔ workspace mình | R | ✖ | ✖ | R | ✖ | R | ✖ | ✖ |
| Khóa khẩn cấp shop hoặc sàn | ✔ | ✔ | ◐ shop | ✖ | ◐ sản phẩm | ◐ shop | ✖ | ✖ | ✖ | ✖ |
| Mở rộng hạn mức, đổi gói | ✔ | ✖ gửi yêu cầu | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ |

Quy ước: "◐ đề xuất" nghĩa là tạo phiếu đề xuất, chủ workspace duyệt mới có hiệu lực.

## B. Tài khoản web: người mua, affiliate, đối tác

| Khu vực | Buyer | Affiliate | Đối tác kho | Đối tác dịch vụ | Tài xế |
| --- | --- | --- | --- | --- | --- |
| Duyệt sản phẩm, giỏ, đặt hàng | ✔ | ✔ (với tư cách buyer) | ✖ | ✖ | ✖ |
| Đơn của tôi, tra cứu | ✔ đơn của mình | ✔ | ✖ | ✖ | ✖ |
| Đánh giá, hỏi đáp | ✔ đơn đã nhận | ✔ | ✖ | ✖ | ✖ |
| Đổi trả, khiếu nại | ✔ đơn của mình | ✔ | ✖ | ✖ | ✖ |
| Ví voucher | ✔ | ✔ | ✖ | ✖ | ✖ |
| Link, mã giới thiệu | ✖ | ✔ | ✖ | ✖ | ✖ |
| Báo cáo chuyển đổi, hoa hồng của mình | ✖ | ✔ | ✖ | ✖ | ✖ |
| Livestream gắn sản phẩm | ✖ | ✔ khi được duyệt | ✖ | ✖ | ✖ |
| Hàng đợi kiện hàng được giao | ✖ | ✖ | ✔ kho của mình | ✖ | ✔ chuyến của mình |
| Cập nhật trạng thái giao | ✖ | ✖ | ✔ | ✖ | ✔ |
| Nhận việc dịch vụ | ✖ | ✖ | ✖ | ✔ | ✖ |
| Đối soát phí của mình | ✖ | ✔ hoa hồng | ✔ | ✔ | ✔ |
| Thông tin cá nhân buyer | ✔ của mình | ✖ | ◐ chỉ tên, địa chỉ, SĐT để giao | ✖ | ◐ như kho |

## C. Kênh người bán (theo cấp trong shop)

Cột "Nhân viên" là **mặc định** khi Quản lý tổng cấp mục; có thể bật hoặc tắt từng mục.

| Mục trong kênh người bán | Quản lý tổng | Quản lý | Nhân viên |
| --- | --- | --- | --- |
| Tổng quan, doanh thu | ✔ | ◐ nếu được cấp | ✖ |
| Sản phẩm: xem, sửa, đăng | ✔ | ◐ | ◐ nếu được cấp mục Sản phẩm |
| **Giá vốn, lợi nhuận** | ✔ | ◐ cấp riêng | ✖ **ẩn mặc định** |
| Kho, tồn | ✔ | ◐ | ◐ |
| Đơn hàng: xem, xử lý, in phiếu | ✔ | ◐ | ◐ nếu được cấp mục Đơn hàng |
| **Số điện thoại, địa chỉ đầy đủ** của buyer | ✔ | ◐ | ◐ che một phần, mở khi cần giao |
| Vận chuyển: tạo vận đơn | ✔ | ◐ | ◐ |
| Đổi trả, hoàn tiền | ✔ | ◐ | ◐ chỉ xử lý bước kỹ thuật |
| CSKH: chat, đánh giá, khiếu nại | ✔ | ◐ | ◐ nếu được cấp mục CSKH |
| Quảng cáo: tạo, nạp số dư | ✔ | ◐ | ◐ tạo, không nạp tiền |
| Voucher và khuyến mãi shop | ✔ | ◐ | ✖ mặc định |
| Livestream của shop | ✔ | ◐ | ◐ |
| Affiliate của shop: đặt hoa hồng riêng | ✔ | ◐ | ✖ |
| Ví, đối soát, rút tiền | ✔ | ◐ cấp riêng | ✖ |
| Tài khoản ngân hàng nhận tiền | ✔ | ✖ | ✖ |
| Hồ sơ shop, giấy phép, hạng shop | ✔ | R | ✖ |
| Thành viên: tạo, sửa, xóa | ✔ tạo Quản lý và Nhân viên | ◐ tạo Nhân viên trong quyền của mình | ✖ |
| Google Sheet, API, tích hợp | ✔ | ◐ | ✖ |
| Nhật ký hoạt động của shop | ✔ | R phần liên quan | ✖ |

## D. Cách triển khai kỹ thuật (mục tiêu)

- Quyền là tập **khóa chuỗi** như `shop.orders.view`, `shop.orders.fulfill`, `shop.products.edit`, `shop.products.cost.view`, `shop.finance.withdraw`, `shop.members.manage`. Vai trò là **bộ quyền mẫu**, nhưng thành viên có thể bị bật hay tắt từng khóa.
- Kiểm tra quyền **ở máy chủ** theo (tài khoản web, shop, khóa). Ẩn nút trên giao diện chỉ là phụ.
- Trường nhạy cảm (giá vốn, SĐT đầy đủ, ngân hàng) trả về **đã lọc** nếu thiếu khóa quyền. Không gửi xuống trình duyệt rồi ẩn.
- Mỗi lần kiểm tra thất bại trong thao tác ghi: log và đếm để phát hiện lạm dụng.
