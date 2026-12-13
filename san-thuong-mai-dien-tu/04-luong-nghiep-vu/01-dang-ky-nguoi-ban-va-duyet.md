# 04.1 — Đăng ký người bán và duyệt

## Luồng

```mermaid
sequenceDiagram
  actor U as Nguoi dung
  participant W as dev-store
  participant S as He thong
  participant O as Nhan su van hanh
  U->>W: Dang ky tai khoan web (buyer)
  U->>W: Nop ho so nguoi ban
  W->>S: Tao seller_application (da gui)
  S->>S: Kiem tra tu dong: trung CCCD, SDT, ngan hang, blacklist
  S->>O: Dua vao hang doi duyet kem SLA
  O->>S: Duyet / Yeu cau bo sung / Tu choi
  S->>U: Thong bao ket qua
  S->>S: Duyet: tao shop, gan vai tro Quan ly tong, ghi nhat ky
```

## Trạng thái hồ sơ

```mermaid
stateDiagram-v2
  [*] --> Nhap
  Nhap --> DaGui
  DaGui --> CanBoSung
  CanBoSung --> DaGui
  DaGui --> DaDuyet
  DaGui --> TuChoi
  DaDuyet --> TamKhoa
  TamKhoa --> DaDuyet
  DaDuyet --> Dong
  TuChoi --> [*]
  Dong --> [*]
```

## Quy tắc

| Mục | Quy tắc |
| --- | --- |
| Ai nộp | Tài khoản web đã xác minh email hoặc SĐT. **Không tạo tenant mới**. Shop thuộc workspace của sàn |
| Giấy tờ | Cá nhân: giấy tờ tùy thân. Hộ kinh doanh và doanh nghiệp: giấy phép. Mall: thêm ủy quyền thương hiệu, nhãn hiệu. Lưu riêng, che số |
| Tài khoản nhận tiền | Tên chủ tài khoản phải khớp người đại diện hoặc pháp nhân. Đổi sau này cần OTP và giữ rút tiền 24 giờ [Đề xuất] |
| SLA duyệt | 2 ngày làm việc cho shop thường, 5 ngày cho Mall [Đề xuất] |
| Từ chối | Bắt buộc lý do chọn từ danh mục. Được nộp lại sau khi sửa |
| Một người nhiều shop | Có giới hạn theo gói. Cùng giấy tờ thì phải cùng pháp nhân |
| Shop thử | Trạng thái "Đã duyệt giới hạn": đăng tối đa số SKU nhỏ, chưa rút tiền cho đến khi có đơn giao thành công đầu tiên [Đề xuất] |
| Hạng | Mặc định Shop thường. Lên Yêu thích hoặc Yêu thích+ theo điểm. Mall duyệt riêng |

## Hạng shop

| Hạng | Điều kiện [Đề xuất] | Quyền lợi |
| --- | --- | --- |
| Thường | Sau duyệt | Mặc định |
| Yêu thích | ≥ 30 đơn/90 ngày, giao đúng hạn ≥ 95 %, hủy do shop ≤ 3 %, phản hồi chat ≥ 85 %, đánh giá ≥ 4,5 | Huy hiệu, ưu tiên hiển thị, phí hoa hồng giảm |
| Yêu thích+ | Yêu thích và đơn, tỷ lệ cao hơn, ít khiếu nại | Thêm: tham gia chiến dịch lớn |
| Mall | Hồ sơ thương hiệu hoặc phân phối chính hãng, pháp chế duyệt | Huy hiệu Mall, gian hàng chính hãng, cam kết hoàn tiền gấp bội nếu giả |

Hạng tính lại hàng tuần, hạ hạng có cảnh báo trước 7 ngày.
