# 06.4 — Lộ trình theo giai đoạn

Không hẹn ngày cố định (theo quy ước của [08 — Lộ trình phát hành](../../Business_Analyst/08-lo-trinh-phat-hanh.md)). Mỗi giai đoạn có **cửa ra** là kiểm chứng thật trên dev-store. Thời lượng bên dưới là **ước lượng tham khảo** cho đội pilot.

```mermaid
gantt
  title Lo trinh san (uoc luong tuong doi, khong cam ket ngay)
  dateFormat  YYYY-MM-DD
  axisFormat  %m/%Y
  section GD0 Nen mong
  Sua mo hinh du lieu, 404, don dep    :done, a0, 2026-12-14, 1d
  section GD1 San toi thieu
  Vai tro, nguoi ban, catalog, mua COD   :a1, after a0, 56d
  section GD2 Tien va sau ban
  VietQR, van chuyen, doi soat, doi tra  :a2, after a1, 56d
  section GD3 Tang truong
  Affiliate, ads, Mall, Sheet, analytics :a3, after a2, 70d
  section GD4 Doi tac
  Cong kho, dich vu, tai xe              :a4, after a3, 56d
```

## Giai đoạn

| GĐ | Tên | Phạm vi | Cửa ra (nghiệm thu thật) |
| --- | --- | --- | --- |
| **0** | Nền móng | SAN-00: mô hình dữ liệu theo workspace, `/portal`, dọn shop mẫu, tài liệu | Tab tài khoản web đúng phạm vi, 404 hết, bảng mới và view admin sẵn. **Gần xong 14/12**: mô hình dữ liệu, `/portal`, dọn shop đã lên production; còn kiểm bằng trình duyệt và view tổng hợp cho `/admin` |
| **1** | Sàn tối thiểu (MVP pilot) | SAN-01 đến 05 cộng đặt hàng COD của SAN-06, SAN-11 cơ bản, SAN-12 | Ít nhất 5 shop thật đăng ký, được duyệt, đăng sản phẩm. Buyer đặt COD. Mọi trang sửa được trong bộ chỉnh sửa trên mobile |
| **2** | Tiền và sau bán | VietQR, SAN-07 đến 10 | Chu kỳ đối soát đầu tiên chạy đủ, một lần rút tiền, một đổi trả, một khiếu nại, đối soát lệch 0 |
| **3** | Tăng trưởng | SAN-13, 14, 15, 17 (Sheet, webhook), 18 | Chương trình affiliate có hoa hồng thật được chi. Quảng cáo có doanh thu đầu tiên. Một shop Mall được duyệt |
| **4** | Đối tác và tự động hóa | SAN-16, tự động hóa kiểu n8n bậc cao | Một kho đối tác vận hành đủ vòng đơn |
| **5** | Mở rộng | SAN-19 dashboard domain, SAN-20 tìm kiếm | Theo nhu cầu quản trị kinh doanh |

## Cổng quyết định giữa giai đoạn

| Cổng | Câu hỏi | Người quyết |
| --- | --- | --- |
| Trước GĐ1 | Mô hình dữ liệu đã đúng, không còn `mkt_*` chung dùng cho dev-store. **Đạt về dữ liệu 14/12** (sàn theo `mkt_marketplaces`) | Chủ sản phẩm |
| Trước GĐ2 | Có đối tác thanh toán và quy trình giữ tiền hộ hợp lệ | Chủ workspace, pháp chế |
| Trước GĐ3 | KPI vận hành GĐ2 đạt ([07.1](../07-kpi-rui-ro/01-kpi.md)) | Chủ sản phẩm |
| Trước mở công khai | Rà soát pháp lý, bảo mật, tải | Chủ workspace, hạ tầng |

## Thứ tự ưu tiên trong GĐ1

1. Nền tảng danh tính và vai trò.
2. Đăng ký người bán và duyệt.
3. Catalog và tìm kiếm.
4. Giỏ và đặt COD, tra cứu.
5. Seller Centre cơ bản (đơn, sản phẩm, thành viên).
6. Trang giao diện hoàn chỉnh trong bộ chỉnh sửa.

## Phụ thuộc bên ngoài

Đối tác thanh toán (webhook sao kê), hãng vận chuyển (khóa và hợp đồng), ý kiến pháp lý về nhận tiền hộ, giấy phép ngành hàng nhạy cảm. Cần khởi động sớm vì có thời gian chờ.
