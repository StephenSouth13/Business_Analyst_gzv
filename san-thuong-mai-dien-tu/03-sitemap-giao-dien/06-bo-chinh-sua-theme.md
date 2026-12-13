# 03.6 — Bộ chỉnh sửa theme cho sàn

Theme sàn (`gzv-market`) sửa trong **bộ chỉnh sửa hiện có**: `webservice.gzv.one/workspace/<id>/theme-store/editor/<license>`. Pilot dùng license `0008497c-18a9-436a-80c7-de82c6461cb2`. Hai chế độ:

| Chế độ | Dành cho | Làm được |
| --- | --- | --- |
| **Dễ dùng** | Người vận hành không kỹ thuật | Sửa chữ, ảnh, màu, nút, ẩn hiện khối, đổi thứ tự khối |
| **Nâng cao** | Người dựng giao diện | Kéo chỉnh kích thước khung, ảnh, video trong khung, khoảng cách, bố cục, mã tùy chỉnh trong giới hạn an toàn |

## Yêu cầu cho sàn

1. Mọi phần tử hiển thị có `data-edit-id` ổn định. Thêm mới được. **Không đổi tên hoặc xóa** id đã phát hành vì dữ liệu tùy chỉnh đang gắn theo id.
2. Chỉnh được **mọi trang** ở [sitemap](./01-sitemap-tong.md), kể cả trang lỗi 404, trang trống, trang thành công.
3. Có bản **nháp** và **bản đã công bố**, có xem trước, có khôi phục.
4. Trên **điện thoại** cũng sửa được: khung chọn lớn, kéo giãn bằng tay chạm, không cần chuột. Đây là vấn đề đã báo ở bản Nâng cao hiện tại (khó chỉnh trên mobile) và là việc phải sửa.
5. Phần dữ liệu động của sàn là **khối có cấu hình** (số sản phẩm, cột, kiểu thẻ), không để nhà vận hành gõ HTML để lấy dữ liệu.
6. Mỗi lần công bố ghi vào nhật ký kiểm toán ([02.3](../02-vai-tro-phan-quyen/03-du-lieu-nhay-cam-va-kiem-toan.md)).

## Danh sách trang cần kiểm chứng trong bộ chỉnh sửa

Trang chủ, danh mục, tìm kiếm, chi tiết sản phẩm, trang shop, giỏ, thanh toán, thành công, tra cứu, đăng nhập, đăng ký, hồ sơ, đăng ký người bán, trang chính sách, 404. Với mỗi trang kiểm: mở được ở chế độ Dễ dùng, mở được ở Nâng cao, sửa chữ, thay ảnh, đổi khối, lưu nháp, xem trước, công bố, trang trực tiếp phản ánh đúng.

## Giới hạn cần ghi rõ cho người dùng

- Sửa theme không đổi **quy tắc nghiệp vụ** (giá, phí, quyền). Quy tắc ở cấu hình sàn.
- Theme không sao chép từ sàn khác. Nội dung, ảnh, thương hiệu là của nhà vận hành.
