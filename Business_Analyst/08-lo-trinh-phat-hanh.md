# 08 — Lộ trình phát hành

Không hẹn ngày. Mỗi lát là một tập story có thể phát hành riêng. `git push` không đưa site lên. Lát nào đụng schema thì người viết story áp migration trong ngày, rồi mới giao mã. Đợt tài liệu này không áp migration và không deploy.

```mermaid
flowchart LR
  r0["R0 Dang co trong ma"] --> r1["R1 Loi hua dung"]
  r1 --> r2["R2 Thu va hoa don"]
  r2 --> r3["R3 San va so chung"]
  r1 --> r4["R4 Quay va thiet bi"]
  r3 --> r5["R5 Da kenh on dinh"]
  r4 --> r5
```

## R0 — Đang có trong mã

Giữ và đừng viết lại: POS và KDS nhà hàng, VietQR, SePay, Casso, VNPay, in bếp qua agent, năm hãng vận chuyển Market, Viettel S-Invoice cho F&B, livestream Cloudflare hoặc link YouTube và Facebook, Content Studio, Google Sheets, Zalo OA và ZNS khi có khóa.

Cửa ra của tài liệu này là bộ BA. Không có thay đổi ứng dụng.

## R1 — Lời hứa đúng với mã

| Story | Vì sao vào lát này |
| --- | --- |
| E7-S1 | Màn nhân sự báo nối HRIS trong khi không có route |
| E2-S1 | GHTK đã có HTTP, thiếu biên bản tài khoản thật |
| E2-S2 | Chữ SPX và GPS trên bề mặt người mua |

Không thêm hãng mới trong lát này.

## R2 — Thu tiền và hoá đơn

| Story | Ghi chú |
| --- | --- |
| E4-S1 | Bill nhiệt lúc thu, agent đã có |
| E3-S1, E3-S2 | MISA và VNPT F&B, hoặc ẩn lựa chọn cho đến khi có adapter |
| E3-S4 | Khóa hoá đơn theo shop Market |

SePay và Viettel đã ở R0. Lát này bịt lỗ “chọn được nhưng không gửi”.

## R3 — Một sổ bán hàng

| Story | Ghi chú |
| --- | --- |
| E6-S1 | Đơn POS đối tác đọc được, không giả lập |
| E1-S1, E1-S2 | Shopee trước, vì lời trên theme đã nhắc sàn này |
| E1-S3 | TikTok Shop, tách khỏi đăng video |

Lazada (E1-S4) có thể trượt sang R5 nếu hợp đồng API chưa có. Không dựng đơn giả để demo.

## R4 — Quầy và thiết bị

| Story | Ghi chú |
| --- | --- |
| E4-S3 | POS bán lẻ, sau khi chủ chọn tái sử dụng POS nhà hàng hay màn mới |
| E4-S2 | Barcode trên quầy |
| E4-S4, E4-S5, E4-S6 | Két, cân, máy cà thẻ khi đã chọn hãng |

E4-S6 không vào lát nếu chưa có tên hãng. Ghi **không rõ** thay vì chọn hộ.

## R5 — Đa kênh ổn định

Webhook tồn không bán âm, đối soát lệch sàn, GPS thật nếu hãng có API, Grab Express hoặc Be chỉ khi có hợp đồng (E2-S4). TikTok Live (E5-S1) đứng ngoài cho đến khi có API.

## Cách nhận lát cắt

Một lát xong khi mọi story Must của lát đạt [Definition of Done](./09-definition-of-ready-done.md) và ma trận [05](./05-ma-tran-tich-hop.md) được sửa cùng PR. Theme chỉ tính xong sau khi register hoặc sync đúng slug, không tính lúc sửa file trong `docs/theme/`.

## Không rõ

- Chủ có muốn POS bán lẻ trong R4 hay để sau Shopee: chưa chốt trong mã. Bảng trên đặt Shopee ở R3 và quầy bán lẻ ở R4. Đổi thứ tự thì sửa file này, đừng sửa ngầm trong sprint.
- Giá gói tái cơ cấu F&B: vẫn Liên hệ.
