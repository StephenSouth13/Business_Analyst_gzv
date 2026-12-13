# 04.6 — Affiliate và hoa hồng

## Luồng

```mermaid
sequenceDiagram
  actor A as Affiliate
  participant S as He thong
  actor B as Buyer
  participant F as Tai chinh
  A->>S: Dang ky chuong trinh, duoc duyet
  A->>S: Lay link co ref cho san pham
  B->>S: Bam link, ghi cookie ref (han 7 ngay)
  B->>S: Dat hang trong han
  S->>S: Gan don cho affiliate theo quy tac attribution
  S->>S: Don giao thanh cong, het han doi tra
  S->>F: Ghi hoa hong vao so cai
  F->>A: Chi hoa hong khi dat nguong rut
```

## Quy tắc ghi nhận (attribution)

| Mục | Quy tắc [Đề xuất] |
| --- | --- |
| Cửa sổ | 7 ngày từ lần bấm cuối |
| Chuẩn | Lần bấm cuối (last click) thắng |
| Buyer tự dùng link của mình | Không tính hoa hồng |
| Livestream | Đơn đặt trong phiên live có gắn ID phiên tính cho người phát |
| Đơn hủy, hoàn | Trừ hoa hồng |
| Hai affiliate | Chỉ một người nhận hoa hồng. Không cộng dồn |

## Hai loại hoa hồng

- **Hoa hồng sàn:** sàn đặt khung cho từng ngành. Sàn chịu từ phần take rate.
- **Hoa hồng shop:** shop đặt riêng cho từng sản phẩm hoặc chiến dịch, **cao hơn hoặc bằng mức sàn tối thiểu**. Shop chịu, trừ vào tiền shop khi đối soát.

## Kiểm soát gian lận

- Chặn tự bấm, bấm tự động (bot), nhiều đơn ảo từ cùng thiết bị hoặc cùng địa chỉ.
- Gắn cờ affiliate có tỷ lệ hủy cao bất thường.
- Giữ hoa hồng cho đến hết hạn đổi trả. Có quyền thu hồi khi phát hiện vi phạm.

## Quản lý

| Ai | Làm gì |
| --- | --- |
| Marketing | Duyệt affiliate, chiến dịch, đặt khung hoa hồng |
| Tài chính | Chi hoa hồng, xử lý thu hồi |
| Shop (Quản lý tổng, hoặc được cấp) | Đặt hoa hồng riêng, duyệt hợp tác trực tiếp |
| Affiliate | Xem báo cáo của mình (xem [03.4](../03-sitemap-giao-dien/04-affiliate-va-doi-tac.md)) |

Livestream gắn sản phẩm dựa trên khả năng livestream sẵn có của nền tảng (Cloudflare hoặc nhúng link YouTube, Facebook). Đơn từ live ghi `live_session_id`.
