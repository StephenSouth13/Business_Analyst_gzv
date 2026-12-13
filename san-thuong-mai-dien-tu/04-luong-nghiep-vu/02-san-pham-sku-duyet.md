# 04.2 — Sản phẩm, SKU và duyệt

## Cấu trúc

- **Sản phẩm** (nội dung hiển thị): tên, danh mục, thương hiệu, mô tả, ảnh, video.
- **Biến thể**: màu, dung tích, kích thước. Tổ hợp biến thể = **SKU**.
- **SKU**: mã, giá, giá gạch, tồn, cân nặng, mã vạch, giá vốn (nội bộ shop).
- **Phiên bản duyệt**: mỗi lần sửa nội dung công khai tạo bản mới chờ duyệt, bản đã duyệt vẫn hiện đến khi bản mới được duyệt (tránh sản phẩm biến mất).

## Luồng

```mermaid
flowchart TB
  A["Shop tao hoac nhap san pham"] --> B["Luu nhap"]
  B --> C["Gui duyet"]
  C --> D{"Kiem tra tu dong"}
  D -- "Cam / vi pham tu khoa" --> X["Tu choi tu dong kem ly do"]
  D -- "Dat" --> E["Hang doi kiem duyet"]
  E --> F{"Kiem duyet vien"}
  F -- "Duyet" --> G["Dang ban tren san"]
  F -- "Can sua" --> B
  F -- "Tu choi" --> X
  G --> H["Sua noi dung cong khai"]
  H --> C
  G --> I["Bao cao vi pham tu nguoi dung"]
  I --> E
```

## Kiểm tra tự động

| Kiểm | Hành động |
| --- | --- |
| Từ khóa hàng cấm, tuyên bố y tế không có giấy phép (mỹ phẩm, thực phẩm chức năng) | Từ chối hoặc đưa pháp chế |
| Ảnh trùng sản phẩm đã đăng bởi shop khác | Cảnh báo, kiểm duyệt viên xem |
| Giá bất thường (quá thấp hoặc cao) | Gắn cờ |
| Thiếu thuộc tính bắt buộc của ngành hàng | Không cho gửi |
| Ngành hàng cần chứng nhận (mỹ phẩm: công bố sản phẩm, hạn dùng; thực phẩm: ATTP) | Bắt buộc tải chứng nhận |

## Quy tắc

| Mục | Quy tắc |
| --- | --- |
| Ai đăng | Quản lý tổng, hoặc thành viên có `shop.products.edit` |
| Ai duyệt | Kiểm duyệt viên. Ngành hàng nhạy cảm cần pháp chế |
| SLA | Trong 1 ngày làm việc [Đề xuất]. Shop Yêu thích/Mall duyệt nhanh |
| Giá vốn | Không bao giờ hiển thị công khai. Ẩn với Nhân viên mặc định |
| Tồn | Không bán âm. Đặt hàng giữ chỗ (reservation) đến khi thanh toán hoặc hết hạn |
| Nhập hàng loạt | Google Sheet hoặc Excel. Hệ thống kiểm trước, báo từng dòng lỗi, chỉ nhập dòng hợp lệ khi người dùng đồng ý |
| Google Sheet theo shop | Mỗi shop có **mã kết nối riêng**, chỉ ghi vào dữ liệu shop đó. Thu hồi được |
| Xóa | Shop **ẩn** sản phẩm. Xóa hẳn chỉ khi chưa từng có đơn. Sản phẩm đã có đơn giữ lại để đối soát |
| Vi phạm | Ba mức: nhắc, ẩn sản phẩm, khóa shop. Điểm vi phạm trừ vào hạng |

## Google Sheet cho vận hành sàn

Workspace có thể bật đồng bộ Google Sheet cho: kho hàng, khách hàng, sản phẩm. Mỗi người bán có thể được phép dùng API Sheet riêng để quản lý hàng của mình. Đặc tả đích: bảng liên kết theo (workspace, shop), token do chủ shop tạo trong giao diện, nền tảng không tự tạo thay.
