# 04.3 — Mua hàng, thanh toán, giao hàng

## Tổng luồng

```mermaid
sequenceDiagram
  actor B as Buyer
  participant W as dev-store
  participant S as He thong san
  participant P as Cong thanh toan VietQR
  participant SH as Shop
  participant C as Hang van chuyen
  B->>W: Chon san pham, gio, ma giam
  W->>S: Tinh lai gio: ton, gia, voucher, phi ship theo shop
  B->>W: Dat hang: dia chi, COD hoac VietQR
  S->>S: Tach thanh don con theo shop, giu ton
  alt VietQR
    S->>B: Hien QR, so tien, noi dung chuyen khoan
    P->>S: Tien ve (webhook sao ke)
    S->>S: Khop noi dung, danh dau da thanh toan
  else COD
    S->>S: Danh dau cho thu ho
  end
  S->>SH: Don moi
  SH->>S: Xac nhan, dong goi, tao van don
  S->>C: Van don
  C->>B: Giao hang
  C->>S: Cap nhat trang thai
  C->>S: Da giao, thu ho COD
  S->>B: Moi danh gia
```

## Đơn mẹ và đơn con

Một lần thanh toán của buyer tạo **một đơn mẹ** và **một đơn con cho mỗi shop**. Vận chuyển, hủy, đổi trả, đối soát chạy trên **đơn con**. Buyer thấy gộp, shop chỉ thấy đơn con của mình.

## Trạng thái đơn con

```mermaid
stateDiagram-v2
  [*] --> ChoThanhToan: VietQR
  [*] --> Moi: COD
  ChoThanhToan --> Moi: da nhan tien
  ChoThanhToan --> Huy: het han
  Moi --> XacNhan
  Moi --> Huy
  XacNhan --> DongGoi
  DongGoi --> DangGiao
  DangGiao --> DaGiao
  DangGiao --> GiaoThatBai
  GiaoThatBai --> DangGiao
  GiaoThatBai --> HoanVe
  DaGiao --> HoanTat: sau thoi han doi tra
  DaGiao --> DoiTra
  DoiTra --> HoanTien
  HoanVe --> Huy
  Huy --> [*]
  HoanTat --> [*]
```

## Thanh toán

| Phương thức | Hành vi | Lưu ý |
| --- | --- | --- |
| **COD** | Đơn vào xử lý ngay. Tiền thu khi giao, hãng chuyển lại sau đối soát | Giới hạn giá trị tối đa mỗi đơn và danh sách đen từ chối nhận [Đề xuất]. Tính phí xử lý thu hộ |
| **VietQR** | QR theo số tiền và nội dung duy nhất. Tự khớp bằng webhook sao kê (SePay, Casso hoặc tương đương do workspace cấu hình). Hết hạn sau 30 phút, trả lại tồn [Đề xuất] | Không tự đánh dấu đã trả khi chưa có tiền về. Có nút "tôi đã chuyển" chỉ để nhắc, không đổi trạng thái |
| Tiền về sai số, sai nội dung | Vào hàng đợi **tiền chưa khớp**, tài chính xử lý tay | Không mất tiền khách |

Tiền thanh toán vào **tài khoản của nhà vận hành sàn** (nhận hộ), không vào tài khoản shop. Shop nhận tiền sau đối soát ([04.4](./04-doi-soat-va-rut-tien.md)). Đây là điều cần tư vấn pháp lý về trung gian thanh toán trước khi mở rộng ([rủi ro](../07-kpi-rui-ro/02-rui-ro.md)).

## Vận chuyển

- Báo giá thật từ hãng đã cấu hình (GHN, GHTK, Viettel Post, J&T, Ahamove khi có khóa). Chưa có báo giá thì hiện "đang tính", không hiện số cứng.
- Shop tạo vận đơn, hoặc kho đối tác tạo ở Giai đoạn 4.
- Trạng thái hãng đồng bộ về đơn con. Quá hạn ở mỗi bước thì cảnh báo SLA.

## Hủy đơn

| Thời điểm | Ai hủy | Kết quả |
| --- | --- | --- |
| Đơn "mới" | Buyer tự hủy | Hủy ngay, trả tồn. VietQR đã trả thì hoàn tiền |
| Sau xác nhận | Buyer gửi yêu cầu, shop đồng ý hoặc sàn can thiệp | Theo chính sách |
| Shop không giao | Shop hoặc sàn | Hủy, tính điểm vi phạm cho shop |

## Tra cứu

Buyer đã đăng nhập: "Đơn của tôi". Khách chưa đăng nhập: mã tra cứu và SĐT. **Mã hiển thị ở trang thành công phải đủ để tra cứu**.
