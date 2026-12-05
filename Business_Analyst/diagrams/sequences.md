# Sequence — API chính

Mỗi sơ đồ bám hàm đang có. Không thêm bước “gửi email xác nhận” nếu mã không làm trong hàm đó.

## Checkout Market

`placeMarketOrder` trong `src/features/market/public.functions.ts`. Giỏ gửi `shippingChoices` với hãng `ghtk`, `ghn`, `viettelpost`, `jnt` hoặc `ahamove`.

```mermaid
sequenceDiagram
  participant Khach
  participant Gio as Gio Market
  participant Dat as placeMarketOrder
  participant Hang as API hang
  participant DB as Postgres
  Khach->>Gio: Chon hang va dia chi
  Gio->>Hang: Bao gia neu shop da co khoa
  Hang-->>Gio: Phi hoac loi thieu cau hinh
  Khach->>Dat: Dat voi idempotencyKey
  Dat->>DB: Kiem voucher va phi da chon
  Dat->>DB: Ghi mkt_orders va mkt_seller_orders
  Dat-->>Khach: Ma don hoac loi
```

Tạo vận đơn không nằm trong đặt hàng.

## IPN thanh toán

VNPay vào route IPN. Chữ ký sai thì không ghi đã trả. Nhánh F&B gọi `handleFnbVnpayIpn` và có thể đóng đơn. Nhánh Market tách theo mã giao dịch.

```mermaid
sequenceDiagram
  participant Cong as VNPay
  participant Ipn as Route IPN
  participant DB as Postgres
  Cong->>Ipn: POST ket qua
  Ipn->>Ipn: Kiem chu ky
  alt Chu ky sai
    Ipn-->>Cong: Tu choi
  else F&B du tien
    Ipn->>DB: Ghi thanh toan va dong don
  else Market
    Ipn->>DB: Cap nhat payment_status
  end
```

MoMo và ZaloPay có IPN riêng cho billing và Market. Stripe dùng webhook Theme Store. Không trộn các route này.

## Khớp sao kê

`parseBankFeed` trong `src/lib/fnb/bank-feed.ts`. SePay chỉ lấy `transferType` là tiền vào. Casso lấy số dương. Memo hợp lệ khớp `GZ` và 8 ký tự hex.

```mermaid
sequenceDiagram
  participant Ngan as SePay hoac Casso
  participant Hook as Webhook ngan hang
  participant Feed as bank-feed
  participant DB as RPC tat toan
  Ngan->>Hook: POST giao dich va secret
  Hook->>Feed: Doc secret va body
  alt Secret sai
    Hook-->>Ngan: 401
  else Tien vao dung memo
    Feed->>DB: fnb_settle_bank_credit hoac mkt
    DB-->>Hook: Da ghi hoac da tung ghi
  end
```

Cùng `reference` không ghi hai lần.

## Tạo vận đơn

`book.server.ts` và `ghtk.server.ts`. Shop đã đăng nhập.

```mermaid
sequenceDiagram
  participant Shop
  participant Book as bookMarketCarrier
  participant Hang as API hang
  participant DB as mkt_shipments
  Shop->>Book: Chon don va hang
  Book->>Book: credentialsReady
  alt Thieu khoa
    Book-->>Shop: Chua cau hinh
  else Du khoa
    Book->>Hang: Tao don
    Hang-->>Book: Ma van don hoac loi
    Book->>DB: Luu tracking
  end
```

Webhook sau đó vào `/api/public/market/carrier-webhook`, kiểm chữ ký, cập nhật status. `delivered` có thể đẩy trạng thái đơn shop.

## Publish theme

Đổi `theme_store_products.status` sang `published` chỉ đưa sản phẩm lên catalog. Đưa file HTML lên R2 là lệnh register, không tự chạy khi bấm publish trong admin.

```mermaid
sequenceDiagram
  participant Admin
  participant DB as theme_store_products
  participant Script as register-theme-product
  participant R2 as Cloudflare R2
  Admin->>DB: status published
  Note over Admin,Script: Lenh register la buoc rieng, chua chay thi site cu
  Admin->>Script: register slug
  Script->>R2: Ghi file theme
  Script-->>Admin: Xong hoac loi
```

Scanner chạy trong admin trước khi coi gói là sạch (`ThemeScanner`).

## Nối tên miền

`connectDomainCore` trong `src/lib/theme-store/vercel-deploy.functions.ts`.

```mermaid
sequenceDiagram
  participant Chu
  participant Core as connectDomainCore
  participant CF as Cloudflare
  participant DB as theme_store_deployments
  Chu->>Core: Ten mien va license
  Core->>CF: Tao hoac dung zone
  alt Zone active
    Core->>CF: Gan Workers Custom Domain
    Core->>DB: status ready
  else Chua tro NS
    Core->>DB: status pending
    Note over Core,DB: Cron refresh gan khi zone active
  end
```

Lỗi gắn được ghi `error` và ném ra, không để pending không lời giải thích.
