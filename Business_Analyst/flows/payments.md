# Thanh toán và vận chuyển

Sequence đầy đủ: [diagrams/sequences.md](../diagrams/sequences.md).

## Hành trình thu tiền nhà hàng

1. Khách chọn tiền mặt, chuyển khoản, thẻ, hoặc VNPay.
2. VietQR hiện khi quán có BIN và số tài khoản. Không cần API key để vẽ QR.
3. SePay hoặc Casso gọi webhook. Parser chỉ lấy tiền vào, tìm cụm nội dung `GZ` cộng 8 ký tự hex, rồi RPC tất toán idempotent.
4. VNPay IPN kiểm chữ ký rồi đóng đơn nếu đủ tiền.

## Hành trình vận đơn Market

1. Checkout hỏi phí thật. Thiếu khóa hoặc thiếu mã phường thì không bịa phí.
2. Đơn lưu lựa chọn hãng. `cart.tsx` khai báo kiểu `ghtk` nhưng giá trị gửi đi là hãng khách chọn. Schema nhận đủ năm hãng.
3. Shop bấm tạo đơn. GHTK có HTTP, chưa có biên bản chạy tài khoản thật trong repo.
4. Webhook hãng đổi `mkt_shipments.status`. Không vẽ GPS nếu không có toạ độ.

## Swimlane

```mermaid
flowchart TB
  subgraph khach [Khach]
    chon["Chon cach tra"]
  end
  subgraph cong [Cong]
    ipn["IPN hoac webhook"]
  end
  subgraph app [GZV]
    khop["Khop so tien"]
    ship["Tao van don khi shop bam"]
  end
  chon --> ipn --> khop
  khop --> ship
```
