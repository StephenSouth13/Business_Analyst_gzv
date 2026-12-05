# Livestream

Ba việc không trộn.

| Việc | Ai | Kết quả |
| --- | --- | --- |
| Market live | Shop và người xem | Video, ghim món, giỏ |
| Đêm nhạc F&B | Khách nhà hàng | Giữ ghế, VietQR |
| Book host | Khách thuê người dẫn | Lịch việc trên portfolio |

## Hành trình shop Market

1. Chọn cách phát: link YouTube hoặc Facebook, GZV Stream, Cloudflare của shop, hoặc máy chủ riêng.
2. Hệ thống kiểm gói `market.live.*` và khóa. Thiếu thì `needs_key` hoặc cần nâng gói.
3. Phát từ trình duyệt (WHIP) hoặc OBS (RTMP) khi provider cho phép.
4. Ghim SKU. Người xem thêm giỏ. Thanh toán vẫn là giỏ Market.
5. TikTok Live không có API trong spec khóa. Không hiện số người xem giả.

## Swimlane Market

```mermaid
flowchart TB
  subgraph shop [Shop]
    chon["Chon provider"]
    phat["Bat dau phat"]
    ghim["Ghim SKU"]
  end
  subgraph xem [Nguoi xem]
    play["Xem"]
    gio["Them gio"]
  end
  chon --> phat --> play
  ghim --> play --> gio
```

## Wireframe — cần đăng nhập

Studio phát cần shop đã đăng nhập.

```text
wireframe — cần đăng nhập
+--------------------------------------------------+
| Studio live    Provider: Cloudflare | thieu key  |
| [Camera]  [Mic]            [Len song]            |
| Dang ghim: SKU ao den                            |
+--------------------------------------------------+
```

Trang xem `/market/live` là công khai khi có phiên. Ảnh nếu tải được nằm ở [màn hình](../ui/man-hinh.md).
