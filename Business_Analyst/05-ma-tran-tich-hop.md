# 05 — Ma trận tích hợp

Khảo sát mã ngày 2026-12-04, commit gốc `7db52228`. Không gọi API đối tác. “Cần key” nghĩa là đường gọi có thật và dừng khi tenant chưa lưu khóa. Production: **không rõ** đã deploy commit này hay chưa. PR #236 chỉ xoá tài liệu cũ, không đổi tích hợp.

## Đổi trong ngày (PR #237, #238, #239 và tên miền)

| Việc | Trạng thái sau các PR | Bằng chứng | Chưa làm |
| --- | --- | --- | --- |
| Mã giảm giá mẫu trên storefront GZV Store / ASKZON | Đã bỏ | `docs/theme/gzv-market/script.js`, test `gzv-market-theme.test.ts` | Theme chưa resync. Mã chỉ tính khi shop tạo và checkout chấp nhận |
| Lời GPS đơn hàng trên tài khoản theme | Đã bỏ | PR #237 và #239: `gzv-market`, `gzv-beauty-commerce` | Bản đồ GPS hãng vận chuyển vẫn chưa có API, xem hàng GPS phía dưới |
| Tổng tiền giả trên mỹ phẩm | Đã bỏ | `beauty-01-cosmetics`, `gzv-beauty-commerce` | Hiện `—` hoặc “Đang tính…” cho đến khi script báo giá. Chưa resync |
| Toast “đã giao GZV Express” | Đã bỏ | PR #238 | Huy hiệu mặc định là “Giao hàng cửa hàng”, vẫn sửa được trong editor. GZV Express không có trong `CARRIER_IDS` |
| Tra cứu đơn khách | Mã | `src/lib/customer-accounts/guest-order-lookup.ts`, `GuestOrderLookup.tsx` | Cần mã đơn đầy đủ hoặc mã `GZV-` cộng số điện thoại hoặc email lúc mua. Giới hạn tần suất. Không trả số điện thoại, email, hay đơn tenant khác |
| Tên miền riêng, đường `/tai-khoan` | Mã | `serve-site.server.ts`: `/tai-khoan` và `/tai-khoan/...` chuyển 302 sang `/tai-khoan/{tenantId}/...` rồi vào app | `/profile` vẫn là cổng hồ sơ đã đăng nhập trên cùng host |
| File theme `tai-khoan.html` | Chưa đổi hướng | `docs/theme/gzv-market/script.js` vẫn `location.replace("/profile")` khi path là `/tai-khoan.html` | PR #237 ghi nhận việc này. Preview `/store/preview/` giữ trang theme. Không gọi là đã sửa |
| Tên miền `*.gzv.one` vừa là subdomain miễn phí vừa là domain riêng | Mã, PR #240 | `resolveActiveSiteByHost` trong `serve-site.server.ts`. Test `platform-host-resolve.test.ts` | Trước đây host như `cosmetic.gzv.one` chỉ được tìm như subdomain miễn phí. Nếu `theme_store_deployments.subdomain` là host khác, khách thấy trang tạo site. Nay miss subdomain thì đọc `tenant_domains` đã xác minh và domain đã ghim trên deployment. Host lạ vẫn về trang tạo site. Domain `pending` không resolve. Publish, connect, refresh, disconnect xóa cache miss của host đó. Title demo “GZV Store” được thay bằng title site của tenant nếu đã đặt. Chưa deploy, không migration |

Nhãn viết tắt trong bảng: **Mã** = đã có đường gọi, **Phần** = một phần, **UI** = chỉ giao diện hoặc khóa không được gửi, **Không** = chưa có trong `src/`.

## Livestream

Ba việc khác nhau cùng mang chữ live.

| Việc | Trạng thái | Mã | Còn lại |
| --- | --- | --- | --- |
| Market: dán link YouTube hoặc Facebook | Phần | `src/features/market/live.server.ts` (`findChannelLive`), khóa `livestream` trong `src/lib/tenant-keys/providers.ts` | Nhúng và dò link. Không thu sóng qua GZV. TikTok Live ghi là chưa có API công khai trong spec khóa |
| Market: GZV Stream và Cloudflare của shop | Mã, cần key | `live.server.ts`, `live-config.server.ts`, `LiveStudio.tsx` | Cần khóa Cloudflare Stream (nền tảng hoặc shop) và gói `market.live.*` |
| Market: máy chủ riêng WHIP, RTMP, WHEP | Phần | `live_selfhost` trong `providers.ts` | Shop tự đưa URL. GZV không kèm media server |
| Ghim món và cho vào giỏ từ phiên live | Mã | `seller-extra.functions.ts`, `routes/market/live.$id.tsx` | Thanh toán vẫn là giỏ Market, không thu một chạm trong player |
| Chat live | Phần | `live-chat.server.ts`, `services/gzv-live-chat/` | Không có binding Worker thì trang xem chuyển sang poll |
| Đêm nhạc F&B | Mã | `src/lib/fnb/live-events.ts`, `live-events-public.server.ts` | Ghế và VietQR. Không phát video |
| Book host livestream trên portfolio | Mã | `PublicGigBooking.tsx`, `pm-schema.ts` | Lịch việc, không phát sóng |

## Vận chuyển

`CARRIER_IDS` trong `src/features/market/p5/shipping/carriers.ts`: `ghtk`, `ghn`, `viettelpost`, `jnt`, `ahamove`. Báo giá và tạo đơn là HTTP thật trong `book.server.ts`. Webhook: `src/routes/api/public/market/carrier-webhook.ts`. Adapter giả `simulated.ts` chỉ được test gọi, checkout không dùng.

| Hãng | Trạng thái | Ghi chú |
| --- | --- | --- |
| GHN | Mã, cần key | ShopId và token. Cần mã quận, phường thì mới báo giá, không bịa phí |
| GHTK | Mã, cần key, chưa xác nhận tài khoản thật | `ghtk.server.ts` ghi chưa chạy đơn trên tài khoản GHTK thật. Đường tạo đơn vẫn là HTTP |
| Viettel Post | Mã, cần key | Đăng nhập rồi báo giá và tạo đơn |
| J&T | Mã, cần key | Digest trong `carriers.ts`. Webhook dùng private key |
| Ahamove | Mã, cần key | Ước tính, tạo, huỷ |
| SPX, GZV Express | Không | Có chữ trên theme và trợ lý nền tảng. Không có trong `CARRIER_IDS` |
| Grab Express, Be Express | Không | Không có adapter giao hàng nhanh |
| GPS trên bản đồ | UI | `LiveDeliveryMapCard.tsx` là hình minh hoạ, không gọi API vị trí hãng |
| Tạo vận đơn | Phần | Shop bấm tạo (`bookMarketCarrier`, `bookMarketGhtk`). Đặt hàng không tự book |
| Chọn hãng lúc đặt | Mã | `placeMarketOrder` nhận đủ năm hãng. `cart.tsx` ép kiểu TypeScript thành `ghtk` nhưng giá trị gửi đi vẫn là hãng khách chọn |

Đồ ăn ứng dụng, khác vận đơn Market:

| Nguồn | Trạng thái | File |
| --- | --- | --- |
| GrabFood | Phần | `delivery-live.ts` kéo khi có token. Không đồng bộ thực đơn. CSV trong `delivery.ts` |
| ShopeeFood | Phần | Chỉ `importShopeeFoodJson` |
| BeFood | Phần | Chỉ nhập CSV |

## Phần cứng

Tập trung ở F&B. Bán lẻ không có quầy.

| Thiết bị | Trạng thái | File | Còn lại |
| --- | --- | --- | --- |
| POS phần mềm nhà hàng | Mã | `PosScreen.tsx`, `pos.$tenantId.tsx` | Đây là quầy GZV, không phải máy POS ngân hàng |
| In bếp ESC/POS | Mã | `escpos.ts`, `print-agent.ts`, `tools/fnb-print-agent/agent.ts` | Agent TCP cổng 9100, poll khoảng 2 giây. Không USB, không Bluetooth. Lỗi không tự in lại |
| In bill lúc thu | Phần | `receipt.ts` dùng hộp thoại in trình duyệt | Hàm in nhiệt bill có, POS không gọi khi thanh toán |
| KDS | Mã | `KitchenDisplay.tsx`, `kds.$tenantId.tsx` | Trình duyệt. Trần 600 phiếu (`KDS_TICKET_CAP` trong `paging.ts`), chưa phân trang |
| Máy quét mã vạch | Không trên POS | Thực đơn không có cột barcode | Danh mục inventory có trường barcode và ô tìm |
| Két tiền | Phần | `TillDialog.tsx` đếm tiền | `escpos.ts` không gửi xung mở két |
| Máy cà thẻ | UI | `PaymentDialog.tsx` ô mã chuẩn chi | Không SDK. Ghi chú migration nói cổng máy để sau |
| VietQR | Mã | `table-qr.functions.ts`, `QrPayPage.tsx` | Cần BIN, số tài khoản, tên chủ. Không cần API key ảnh QR |
| Cân | Phần | Món tính theo gram, nhập tay | Không cổng cân |
| ZKTeco, Ronald Jack | Phần | `attendance-push.ts` nhận ATTLOG | Không socket, không trả lời heartbeat ADMS. Hàm đọc CSV chỉ thấy trong test, chưa thấy màn tải file |
| MISA AMIS và HR khác | UI | `staff.index.tsx` | Lưu link Sheet vào `localStorage`. Đường `/api/hr/sync/` hiện trên màn hình không có route |

## Kế toán và hệ POS

| Hệ | Trạng thái | File | Còn lại |
| --- | --- | --- | --- |
| Viettel S-Invoice, F&B | Mã, cần key | `src/modules/fnb/einvoice.ts` `issueViettelInvoice` | Login và createInvoice. Cần mẫu số và ký hiệu |
| MISA meInvoice, F&B | UI | `precheck` trả `unsupported` | Khóa lưu, không gửi |
| VNPT, F&B | UI | Cùng `precheck` | Khóa lưu, không gửi |
| Hoá đơn A4 trong app | Mã | `InvoicesPage.tsx` | Bản in nội bộ, không phải HĐĐT cơ quan thuế |
| Market HĐĐT VNPT, Viettel, MISA | Phần | `src/features/market/p5/einvoice.ts`, `tax.functions.ts` | Dựng body. POST khi đủ biến môi trường nền tảng, không phải khóa từng shop. Thiếu biến thì không bịa số hoá đơn |
| MISA AMIS kế toán | Không | Không thấy sổ cái hay chứng từ MISA trong `src/` | Khác ô HR ở trên |
| KiotViet | Phần, cần key | `pos-live.ts` token rồi `public.kiotapi.com/orders` | Kéo đơn. Webhook nhận JSON đã chuẩn hoá, có chữ ký `X-Fnb-Signature`. Không đẩy tồn hai chiều |
| Sapo | Phần, cần key | `admin/orders.json` và header token | Cùng kiểu kéo đơn |
| CukCuk | Phần, cần key | Bearer tới base URL, mặc định `api.cukcuk.vn` | Cùng webhook |
| iPOS | Phần, cần key | Bearer, mặc định `api.ipos.vn` | Cùng webhook |
| Sapo, KiotViet, CukCuk trên landing theme | Không tính | `docs/theme/gzv-fnb/` | Lời marketing, không phải adapter thứ hai |

Đơn POS đối tác vào bảng sự kiện và báo cáo. Chúng không mở thành order trên `PosScreen`.

## Sàn thương mại và kênh khác

| Kênh | Trạng thái | Việc mã làm | Không làm |
| --- | --- | --- | --- |
| TikTok Shop | Không | Không có trong `src/` | Sản phẩm, tồn, đơn |
| Shopee | Không | Nhãn trong `agency-schema.ts` để nhập KPI tay | API đơn và tồn |
| Lazada | Không | Cùng nhãn agency | API đơn và tồn |
| TikTok, Facebook, Instagram đăng bài | Mã, cần OAuth | `src/features/content-studio/social-publish.server.ts` | Không phải shop |
| F&B đăng Facebook | Mã, cần page token | `src/modules/fnb/social.ts` | Instagram và TikTok ở file này trả `needs_contract` |
| Google Sheets | Mã, cần service account | `src/lib/tenant-keys`, đồng bộ vận hành và form, xuất nhập sản phẩm | Không thay sàn |
| Zalo OA | Mã, cần app Zalo | OAuth, webhook `src/routes/api/integrations/zalo/webhook.ts`, ZNS nhà hàng | Đăng bài OA cho F&B chưa có |
| Hộp thư đa kênh | Phần | `src/features/inbox/` dùng token Content Studio | Không kéo đơn sàn |

## Webhook thanh toán

| Cổng | Trạng thái | Đường vào |
| --- | --- | --- |
| SePay | Mã, cần key | `src/lib/fnb/bank-feed.ts`, hook `src/routes/api/public/hooks/bank-payment.ts`, feed theo tenant. Khớp nội dung chuyển khoản rồi gọi RPC tất toán |
| Casso | Mã, cần key | Cùng bộ parser, header secure-token |
| HMAC ngân hàng khác | Mã, cần key | Nhánh `generic` và lựa chọn HMAC trong khóa `bank_webhook` |
| VNPay IPN | Mã, cần key | IPN dùng chung. Nhánh F&B đóng đơn khi đủ tiền. Nhánh Market tách mã giao dịch |
| MoMo | Mã, cần key | Billing và Market. Không gắn vào POS nhà hàng |
| ZaloPay | Mã, cần key nền tảng hoặc Market | IPN Market và billing |
| Stripe | Mã | Webhook Theme Store `src/routes/store/webhooks.stripe.ts` và billing |

Khóa SePay, Casso, VNPay, MoMo nằm ở từng tenant khi luồng đó hỗ trợ BYO. Market còn một lớp biến môi trường của nền tảng. Đợt này không kiểm tra biến nào đang có trên Worker.

## Việc còn lại, rút gọn

1. Sàn TikTok Shop, Shopee, Lazada: chưa có đồng bộ.
2. MISA và VNPT trên F&B: lưu khóa, chưa có adapter. Kế toán MISA: chưa có.
3. SPX, Grab Express, Be Express, GPS hãng: chưa có hoặc chỉ là hình.
4. Quầy bán lẻ, quét mã, cân, két, máy cà thẻ: chưa nối thiết bị.
5. Bill nhiệt lúc thu tiền: chưa gắn vào POS.
6. GHTK: mã có, chưa có biên bản chạy tài khoản thật trong repo.
7. Đơn CukCuk, KiotViet, Sapo, iPOS: một chiều, không thành đơn POS nội bộ và không đẩy tồn ngược.

Chi tiết story: [backlog](./07-product-backlog.md).
