# 02.3 — Dữ liệu nhạy cảm và kiểm toán

## Phân loại dữ liệu

| Loại | Ví dụ | Ai thấy đầy đủ | Quy tắc |
| --- | --- | --- | --- |
| Công khai | Sản phẩm, giá bán, đánh giá, tên shop | Mọi người | |
| Nội bộ shop | Giá vốn, tồn, doanh thu, nhà cung cấp | Quản lý tổng, thành viên được cấp | Không bao giờ trả về cho buyer |
| Cá nhân buyer | Tên, SĐT, địa chỉ | Buyer, và shop **chỉ trong đơn của mình** | Che một phần với nhân viên. Hết đơn hoàn tất 90 ngày thì che [Đề xuất] |
| Giấy tờ người bán | CCCD, giấy phép, ảnh giấy tờ | Pháp chế, chủ workspace | Lưu riêng, UI che số, docs không ghi số |
| Tài chính | Ngân hàng, ví, đối soát | Quản lý tổng, tài chính workspace | OTP khi đổi. Không ghi số tài khoản đầy đủ vào log |
| Khóa tích hợp | Token Google Sheet, API hãng vận chuyển | Chủ khóa | Lưu mã hóa, chỉ hiển thị bốn ký tự cuối |

## Nhật ký kiểm toán (audit)

Mọi hành động sau **phải** ghi: ai (tài khoản web hoặc thành viên workspace), shop, workspace, làm gì, đối tượng, trước và sau, thời điểm, IP, thiết bị.

| Nhóm | Hành động ghi |
| --- | --- |
| Quyền | Tạo, sửa, xóa thành viên shop, đổi bộ quyền, đăng nhập thất bại nhiều lần |
| Tiền | Tạo, duyệt, từ chối rút tiền, đổi ngân hàng, hoàn tiền, điều chỉnh sổ cái |
| Duyệt | Duyệt hoặc từ chối người bán, sản phẩm, Mall, quảng cáo |
| Dữ liệu | Xóa, khóa shop, khóa sản phẩm, xuất dữ liệu hàng loạt |
| Theme | Công bố, khôi phục bản theme |
| Nền tảng | Mọi thao tác của platform admin trong workspace khách |

Yêu cầu:

- Nhật ký **chỉ thêm**, không sửa, không xóa bằng giao diện.
- `/admin` đọc được nhật ký mọi workspace. Chủ workspace đọc được nhật ký workspace mình.
- Giữ tối thiểu 12 tháng [Đề xuất].
- Cảnh báo tự động: thay đổi ngân hàng rồi rút tiền trong 24 giờ, nhiều lần cấp quyền, xuất hàng loạt.

## Quyền của platform admin trên sàn

Platform admin kiểm soát được: danh sách workspace có theme sàn, trạng thái, hạn mức gói, khóa khẩn cấp, đọc nhật ký, đọc số liệu tổng hợp. Truy cập dữ liệu cá nhân của buyer trong workspace khách chỉ khi có phiếu hỗ trợ được chủ workspace đồng ý hoặc sự cố an ninh, và việc truy cập **tự ghi** vào nhật ký mà chủ workspace thấy.
