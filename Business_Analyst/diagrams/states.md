# Trạng thái

Giá trị lấy từ check constraint hoặc enum trong migration. Mũi tên là đường mã cho phép, không phải mọi cặp trạng thái đều đi được.

## Đơn nhà hàng

`fnb_orders.status` trong `20261013110000_fnb_orders_kitchen.sql`: `open`, `closed`. Dòng món có `staged`, `fired`, rồi theo phiếu. Phiếu bếp có máy trạng thái riêng.

```mermaid
stateDiagram-v2
  [*] --> open
  open --> closed: du tien
  closed --> [*]
```

## Phiếu bếp

`fnb_advance` chỉ cho các bước dưới. `cancelled` khi void hết dòng của phiếu.

```mermaid
stateDiagram-v2
  [*] --> new
  new --> acknowledged
  new --> in_progress
  new --> ready
  acknowledged --> in_progress
  acknowledged --> ready
  in_progress --> ready
  ready --> picked_up
  ready --> in_progress
  new --> cancelled
  picked_up --> [*]
  cancelled --> [*]
```

## Đơn Market

Đơn người mua `mkt_orders.status`: `awaiting_payment`, `placed`, `cancelled`, `completed`. Thanh toán riêng: `unpaid`, `paid`, `refunded`, `expired`.

Đơn từng shop `mkt_seller_orders` sau `20261113130000_gzv_market_phase2.sql`.

```mermaid
stateDiagram-v2
  [*] --> awaiting_payment
  awaiting_payment --> processing: da tra hoac COD
  processing --> ready_to_ship
  ready_to_ship --> shipped
  shipped --> delivered
  delivered --> completed
  delivered --> return_requested
  return_requested --> returned
  returned --> refunded
  processing --> cancelled
  awaiting_payment --> cancelled
```

Hủy khi `cancelled` hoặc `return_requested` bắt buộc có lý do trong hàm phase 2. UI shop (`updateMarketSellerOrder`) chỉ gửi một phần các trạng thái này: `ready_to_ship`, `shipped`, `delivered`, `completed`, `cancelled`, `returned`.

Vận đơn `mkt_shipments.status`: `created`, `in_transit`, `delivered`, `cancelled`, `failed` (`20261114230000_gzv_market_p5.sql`).

## Đặt chỗ

`AppointmentStatus` trong `src/lib/scheduling/types.ts`. Bảng `appointments` lưu `status` dạng text. Phòng và vé (`room_bookings`, vé) dùng `pending`, `confirmed`, `cancelled`.

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> confirmed
  confirmed --> checked_in
  checked_in --> completed
  pending --> cancelled
  confirmed --> cancelled
  confirmed --> no_show
  completed --> [*]
  cancelled --> [*]
  no_show --> [*]
```

Đêm nhạc F&B và vé sự kiện không dùng hết các trạng thái này. Không rõ từng màn có khóa bước `checked_in` hay chỉ ghi chữ. Khi viết story check-in, đọc hàm của màn đó.

## Vòng đời sản phẩm theme

Enum `theme_store_product_status`: `draft`, `published`, `archived` (`20260620160848_theme_store_init.sql`).

Đơn mua theme: `pending`, `paid`, `failed`, `refunded`, `canceled`.

Giấy phép tên miền: `theme_store_deployments.status` là `pending` hoặc `ready` trong `connectDomainCore`.

```mermaid
stateDiagram-v2
  [*] --> draft
  draft --> published: admin dua len catalog
  published --> archived
  archived --> published
  published --> [*]
```

`published` chưa có nghĩa file đã lên R2. Bước register là việc riêng, xem sequence publish.
