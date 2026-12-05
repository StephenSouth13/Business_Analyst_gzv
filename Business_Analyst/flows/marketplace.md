# Marketplace, storefront và mỹ phẩm

Hai lớp bán hàng:

- **GZV Market** trong app: `/market`, giỏ `/market/cart`. Đơn nằm ở `mkt_orders`.
- **Storefront theme** (`gzv-market`, `beauty-01-cosmetics`, `gzv-beauty-commerce`) gọi API công khai theo hostname. Không dùng mã giảm giá mẫu và không hứa GPS.

## Hành trình người mua Market

1. Xem shop và sản phẩm công khai.
2. Thêm giỏ. Nếu đang xem live, dòng giữ `liveSessionId`.
3. Chọn địa chỉ và hãng đã báo giá (GHN, GHTK, Viettel Post, J&T, Ahamove) khi shop đã có khóa.
4. Đặt. Shop tự bấm tạo vận đơn sau, không tự book lúc đặt.
5. Tra đơn. Khách đăng nhập dùng “Đơn của tôi”. Khách vãng lai dùng tra cứu.

## Hành trình storefront

1. Theme tải catalog theo hostname.
2. Giỏ tính lại. Mỹ phẩm hiện “Đang tính…” cho đến khi có báo giá, không còn số 389.000 cứng.
3. Thanh toán. Không còn toast đã giao GZV Express.
4. Trang tài khoản: đơn lưu trong trình duyệt này, cộng form tra cứu.
5. Trên tên miền riêng, link `/tai-khoan/...` vào app đúng tenant. File `tai-khoan.html` của `gzv-market` vẫn nhảy `/profile`.

## Swimlane

```mermaid
flowchart TB
  subgraph mua [Nguoi mua]
    xem["Xem san pham"]
    gio["Gio hang"]
    tra["Tra cuu don"]
  end
  subgraph shop [Shop]
    khoa["Luu khoa van chuyen"]
    book["Tao van don"]
  end
  subgraph nen [Nen tang]
    quote["Bao gia that"]
    don["Ghi mkt_orders"]
  end
  xem --> gio --> quote --> don --> tra
  khoa --> quote
  don --> book
```

Ảnh trang Market và store: [màn hình](../ui/man-hinh.md).
