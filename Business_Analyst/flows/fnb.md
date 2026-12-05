# F&B — POS, KDS, đặt bàn

Route: `/pos/$tenantId`, `/kds/$tenantId`, `/dat-mon/$tenant`, `/dat-ban/$tenant`, workspace `restaurant.*`. Mã: `PosScreen.tsx`, `KitchenDisplay.tsx`, `orders.functions.ts`.

## Hành trình thu ngân

1. Mở ca, nhập quỹ đầu (`TillDialog`).
2. Chọn bàn hoặc đơn mang về.
3. Thêm món. Món tính ký nhập gram tay.
4. Gửi bếp. Hệ thống tạo phiếu theo `station_code` (bếp nóng, bar).
5. Thu tiền mặt, VietQR, VNPay nếu có khóa, hoặc ghi mã chuẩn chi thẻ.
6. Đóng đơn khi đủ tiền. Bill lúc này mở hộp thoại in của trình duyệt. In nhiệt bill chưa gắn bước này.

## Hành trình bếp

1. Mở KDS, lọc trạm.
2. Phiếu mới kêu (nếu trình duyệt cho phép tiếng).
3. Nhận, đang làm, xong, phục vụ đã bưng.
4. Trần 600 phiếu (`KDS_TICKET_CAP`). Phiếu cũ hơn không hiện.

## Hành trình khách tại bàn

1. Quét QR bàn.
2. Gọi món, ghi chú.
3. Trả VietQR nếu quán bật tài khoản nhận.
4. SePay hoặc Casso khớp nội dung thì đơn tự ghi đã trả, nếu webhook đã cấu hình.

## Swimlane

```mermaid
flowchart TB
  subgraph khach [Khach]
    qr["Quet QR hoac dat ban"]
    mon["Chon mon"]
  end
  subgraph thu [Thu ngan]
    ca["Mo ca"]
    gui["Gui bep"]
    thuTien["Thu tien"]
  end
  subgraph bep [Bep hoac bar]
    kds["Doi trang thai phieu"]
  end
  qr --> mon --> gui
  ca --> gui --> kds --> thuTien
```

## Wireframe — cần đăng nhập

POS, KDS và sơ đồ bàn cần thành viên tenant. Ảnh dưới là khung, không phải ảnh chụp.

```text
wireframe — cần đăng nhập
+--------------------------------------------------+
| POS   Chi nhanh v  | Ca dang mo                  |
+------------------+-------------------------------+
| Tim mon          | Ban 4        Don #128         |
| [ ] Pho          | 1 Pho              85.000     |
| [ ] Ca phe       |                               |
|                  | Tong             ...          |
|                  | [Gui bep]  [Thanh toan]       |
+------------------+-------------------------------+
```
