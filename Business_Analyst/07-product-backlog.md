# 07 — Product backlog

Ưu tiên MoSCoW cho mục tiêu all-in-one. Must là lỗ hổng làm lời hứa đa kênh hoặc thu tiền bị sai. Should là việc cửa hàng hỏi thường. Could là mở rộng. Won't trong lát này là việc không có API hoặc cố ý để sau.

Story viết theo người dùng. Tiêu chí nghiệm thu là điều kiểm được trên mã hoặc trên một tenant thử, không phải cảm giác.

Đã có trong mã và không lập story “làm mới từ đầu”: POS nhà hàng, KDS, VietQR, SePay, Casso, VNPay, năm hãng vận chuyển Market, Viettel S-Invoice F&B, livestream Cloudflare, Content Studio. Những việc đó vào backlog chỉ khi còn lỗ.

## Epic E1 — Sàn đa kênh

### E1-S1 Đồng bộ đơn Shopee

Là chủ shop bán cả trên Shopee, tôi muốn đơn Shopee về cùng sổ GZV để không nhập lại.

- Given shop đã lưu khóa Shopee của chính shop. When có đơn mới trên Shopee. Then GZV tạo đơn gắn mã ngoài, không tạo đơn mẫu khi thiếu khóa.
- Given thiếu khóa. Then màn hình báo cần key và số đơn là không.
- Priority: **Must**. Hiện trạng: **Không**.

### E1-S2 Tồn kho hai chiều Shopee

Là quản lý kho, tôi muốn bán trên web trừ tồn trên Shopee và ngược lại, trong một quy tắc đã chọn (GZV là sổ chính hoặc sàn là sổ chính).

- Given một SKU đã map. When tồn đổi ở sổ chính. Then bên kia nhận đúng số và lần đẩy được ghi để khỏi lặp.
- Given map sai mã. Then không trừ tồn của SKU khác.
- Priority: **Must**. Phụ thuộc E1-S1.

### E1-S3 Đơn và tồn TikTok Shop

Cùng tiêu chí E1-S1 và E1-S2, kênh TikTok Shop, không dùng API đăng video của Content Studio.

- Priority: **Must**. Hiện trạng: **Không**.

### E1-S4 Đơn và tồn Lazada

Cùng tiêu chí, kênh Lazada.

- Priority: **Should**. Hiện trạng: **Không**. KPI agency hôm nay là nhập tay (`agency-schema.ts`).

## Epic E2 — Vận chuyển và lời hứa giao hàng

### E2-S1 Biên bản GHTK trên tài khoản thật

Là chủ shop, tôi muốn một đơn sandbox hoặc đơn thật nhỏ tạo được mã vận đơn GHTK.

- Given token và mã shop hợp lệ. When bấm tạo đơn. Then lưu `label` trả về, không ghi mã giả.
- Given token sai. Then lỗi đã che token.
- Priority: **Must**. Mã đã có. Chưa có biên bản tài khoản thật (`ghtk.server.ts`).

### E2-S2 Bỏ chữ hãng chưa nối

Là người mua, tôi chỉ thấy hãng mà `CARRIER_IDS` thực sự báo giá được.

- Given SPX hoặc GZV Express chưa có adapter. Then trợ lý và theme không hứa theo dõi GPS của hãng đó như việc đã có. Việc theme là story riêng vì phải qua editor, không sửa cứng một khách.
- Priority: **Should**.

### E2-S3 Vị trí đơn từ hãng

Là người mua, tôi thấy mốc trạng thái webhook đã lưu, và chỉ hiện bản đồ khi hãng trả toạ độ thật.

- Given webhook hợp lệ. Then trạng thái shipment đổi.
- Given không có toạ độ. Then không vẽ GPS giả (`LiveDeliveryMapCard` hôm nay là hình minh hoạ).
- Priority: **Should**.

### E2-S4 Grab Express và Be Express

- Priority: **Could**. Chưa có mã. Chỉ làm khi có hợp đồng API.

## Epic E3 — Hoá đơn và sổ kế toán

### E3-S1 Adapter MISA meInvoice cho F&B

Là kế toán, tôi xuất được số hoá đơn từ MISA sau khi đã lưu tài khoản, cùng cách Viettel đang làm.

- Given đủ khóa và mẫu số. When xuất từ đơn đã thu. Then lưu số nhà cung cấp trả về.
- Given provider MISA. Then không còn `unsupported` trong khi UI vẫn để chọn, trừ khi ẩn lựa chọn.
- Priority: **Should**. Hôm nay: khóa lưu, không gửi (`einvoice.ts`).

### E3-S2 Adapter VNPT cho F&B

Cùng tiêu chí E3-S1 với VNPT. Priority: **Should**.

### E3-S3 Sổ MISA AMIS

Là kế toán, tôi đẩy chứng từ bán hàng sang AMIS, không chỉ xuất HĐĐT.

- Priority: **Could**. Hiện trạng: **Không**. Ô “MISA AMIS HRM” ở nhân sự không tính, vì nó chỉ lưu trình duyệt.

### E3-S4 Một khóa HĐĐT cho từng shop Market

Là shop trên Market, tôi dùng tài khoản hoá đơn của shop, không phụ thuộc biến môi trường chung của nền tảng.

- Priority: **Should**. Hôm nay Market POST bằng env nền tảng (`p5/einvoice.ts`).

## Epic E4 — Sàn cửa hàng

### E4-S1 In bill nhiệt khi thu

Là thu ngân, tôi in bill ra máy đã ghép, không chỉ hộp thoại của trình duyệt.

- Given máy in bill online. When đóng đơn. Then có job `receipt` hoặc `bill` và agent nhận.
- Given agent offline. Then thu ngân thấy lỗi, đơn vẫn đã thu, không nuốt lỗi.
- Priority: **Should**. In bếp đã có.

### E4-S2 Quét mã trên POS nhà hàng

Là thu ngân, tôi quét mã món và dòng món đúng hiện ra.

- Given thực đơn có barcode. When nhập đúng mã. Then thêm đúng món.
- Given mã lạ. Then không thêm món ngẫu nhiên.
- Priority: **Should**. Hôm nay thực đơn không có cột barcode.

### E4-S3 POS bán lẻ

Là thu ngân cửa hàng, tôi có quầy bán SKU, trừ tồn, mở ca, tách khỏi POS nhà hàng.

- Priority: **Must** nếu all-in-one gồm tạp hoá. Hôm nay vertical `retail` không có quầy.
- Phụ thuộc ý chủ: dùng lại `PosScreen` hay màn mới. **Không rõ** cho đến khi chủ chọn. Story không được gắn tên một cửa hàng vào mã.

### E4-S4 Xung mở két

- Priority: **Could**. Chưa có byte trong `escpos.ts`.

### E4-S5 Cân điện tử

- Priority: **Could**. Gram hôm nay nhập tay.

### E4-S6 Máy cà thẻ

Là thu ngân, tôi không gõ mã chuẩn chi nếu máy trả kết quả có chữ ký.

- Priority: **Could**. Cần chọn hãng. Hôm nay là ô nhập tay.
- **Không rõ** hãng máy chủ muốn (không thấy trong mã).

### E4-S7 Tải file chấm công

Là quản lý, tôi tải CSV chấm công nếu máy không đẩy ATTLOG.

- Given file đúng cột. Then các dòng mới được ghi, dòng trùng bị bỏ.
- Hàm `parseAttendanceCsv` đã có và mới thấy test gọi. Priority: **Could**.

## Epic E5 — Live bán hàng

### E5-S1 TikTok Live

- Priority: **Won't** cho đến khi hãng có API công khai mà mã có thể gọi. Spec khóa đã nói chưa có. Không dựng số viewer giả.

### E5-S2 Thu tiền trong player

- Priority: **Could**. Giỏ hiện tại đã nhận `liveSessionId`. Thu một chạm là việc mới.

## Epic E6 — POS đối tác thành một sổ

### E6-S1 Đơn KiotViet, Sapo, CukCuk, iPOS thành đơn đọc được

Là quản lý, tôi thấy đơn kéo về trong báo cáo và biết chúng không nằm trên sơ đồ bàn GZV, trừ khi story này đổi điều đó.

- Given khóa đúng. When kéo. Then mỗi đơn ngoài một dòng, idempotent theo mã ngoài.
- Given muốn đẩy món từ GZV sang đối tác. Then đó là story khác, hôm nay chưa có.
- Priority: **Should**. Kéo một chiều đã có trong `pos-live.ts`.

### E6-S2 GrabFood đủ món

- Priority: **Could**. Hôm nay dòng món trong `pullGrabLive` để trống.

## Epic E7 — Nói thẳng trên sản phẩm

### E7-S1 HRIS không báo đã lưu máy chủ

Là quản lý nhân sự, khi tôi bấm lưu MISA AMIS, sản phẩm không nói đã nối webhook nếu route không tồn tại.

- Given chưa có `api/hr/sync`. Then nút không báo thành công kiểu đã nối máy chủ. Link Sheet nếu vẫn chỉ ở trình duyệt thì câu chữ phải nói vậy.
- Priority: **Must**. Đây là lời hứa sai, không phải thiếu hãng.

## Thứ tự gợi ý

```mermaid
flowchart LR
  e7["E7 Loi hua sai"] --> e2["E2 Van don that"]
  e2 --> e3["E3 Hoa don MISA VNPT"]
  e3 --> e1["E1 San da kenh"]
  e4["E4 Quay va may in"] --> e1
  e6["E6 POS doi tac"] --> e1
```

E5 TikTok Live để ngoài thứ tự. E4-S3 POS bán lẻ đi song song với E1 nếu chủ coi tạp hoá là Must.

## Epic E8 — Theme Store, editor, scanner

### E8-S1 Publish theme không lệch editor

Là platform admin, tôi đưa một theme từ nháp lên published rồi register, và mọi chữ khách sửa vẫn nằm trong biên editor.

- Given sản phẩm đang `draft`. When admin chuyển `published` và chạy register đúng slug. Then store liệt kê được sản phẩm và file trên R2 khớp bản nguồn.
- Given một field không có `data-edit-id` (hoặc mốc editor tương đương). Then QA scanner báo, không coi là xong.
- Priority: **Must**. Đường mã đã có. Story này là cửa Done của mỗi theme, không phải tính năng mới.

### E8-S2 Scanner chặn theme hứa sai

Là người duyệt theme, tôi thấy scanner báo chỗ tổng tiền cứng hoặc lời GPS không có API.

- Given theme còn số tiền mẫu hoặc toast hãng chưa có trong `CARRIER_IDS`. When chạy scanner. Then có cảnh báo. PR #237 và #238 đã gỡ hai trường hợp này trên `gzv-market` và mỹ phẩm.
- Priority: **Should**.

## Epic E9 — Website builder

### E9-S1 Nối tên miền xong thì site mở bằng host đó

Là chủ, tôi gắn tên miền vào giấy phép theme và, sau khi trỏ nameserver, khách mở đúng site.

- Given zone Cloudflare active. When `connectDomainCore` gắn Workers Custom Domain. Then `theme_store_deployments.status` là `ready` và `domain_verified` đúng.
- Given zone chưa active. Then trạng thái `pending`, không báo đã sống.
- Priority: **Must**. Mã đã có trong `vercel-deploy.functions.ts`. Production của từng tên miền: **không rõ**.

## Epic E10 — CRM

### E10-S1 Lead từ form vào CRM

Là lễ tân, tôi thấy submission form thành khách hoặc lead, không thành dòng giả.

- Given form đã bật tích hợp. When khách gửi. Then một bản ghi thuộc đúng tenant.
- Priority: **Should**. Đường form và CRM đã có. Story này khóa việc không được ghi nhầm tenant.

## Epic E11 — Nhân sự và chấm công

### E11-S1 Chấm công nhà hàng bằng ATTLOG

Là quản lý, tôi thấy punch khi máy ZKTeco hoặc Ronald Jack đẩy log, và không thấy “đã nối” khi chưa có punch.

- Given token đúng. When máy POST ATTLOG. Then một dòng trong `fnb_device_punches`.
- Given không có punch 24 giờ. Then trạng thái “quiet” không được viết thành “máy tắt”.
- Priority: **Should**. Mã đã có. CSV upload vẫn là E4-S7.

## Epic E12 — AI, gồm GZV AI local

### E12-S1 Trả lời khi có khóa hoặc node local

Là quản lý, tôi nhận câu trả lời từ khóa tenant hoặc từ node GZV AI local đã cấu hình, và im lặng có thông báo khi chưa có.

- Given không khóa và node local không sẵn. When hỏi. Then không có đoạn văn mẫu.
- Given node local khỏe. When hỏi qua gateway. Then dùng node đó trước khi gọi mây, theo `gateway.server.ts`.
- Priority: **Must** cho lời hứa AI. Đường mã đã có. Chưa đo node local trên production.

## Epic E13 — Automation

### E13-S1 Việc tự động không báo đã gửi khi kênh tắt

Là marketing, tôi lập một automation và chỉ thấy “đã gửi” khi nhà cung cấp nhận.

- Given thiếu khóa Zalo, email hoặc SMS. When rule chạy. Then trạng thái là chưa cấu hình, không phải đã gửi.
- Priority: **Must**. Cùng tinh thần E7.

## Epic E14 — Admin và HQ

### E14-S1 Văn phòng 3D không thay kiểm soát

Là platform admin, tôi mở HQ khi cờ bật, và mọi thao tác tenant vẫn đi qua màn admin có audit, không qua cảnh 3D.

- Given cờ `admin.hq-office` tắt. Then vào `/admin` thấy bảng tổng quan cũ.
- Given cờ bật. Then cảnh HQ mở được. Việc sửa gói, theme, tên miền không nằm trong cảnh 3D.
- Priority: **Could**.

## Epic E15 — Tài khoản khách trên storefront

### E15-S1 Tra cứu một đơn

Là khách chưa đăng nhập, tôi tra một đơn của đúng shop bằng mã và số điện thoại hoặc email lúc mua.

- Given mã và liên hệ khớp. When gửi form. Then thấy trạng thái, dòng hàng, tổng tiền.
- Given sai liên hệ, đơn tenant khác, hoặc quá số lần. Then không thấy đơn và không thấy số điện thoại hay email đã lưu.
- Priority: **Must**. Đã có trong mã (`guest-order-lookup.ts`, test cùng tên). Chưa deploy.

### E15-S2 `tai-khoan.html` không đẩy sang `/profile` trên tên miền riêng

Là khách mở tài khoản từ menu theme trên tên miền riêng, tôi tới trang tra cứu, không bị `script.js` đẩy sang `/profile`.

- Given path là `/tai-khoan.html` trên theme `gzv-market`. When script chạy. Then không `location.replace("/profile")`, trừ khi người dùng đã đăng nhập và chủ đích mở hồ sơ.
- Priority: **Should**. Hôm nay script vẫn replace. Đường app `/tai-khoan` thì đã redirect đúng tenant.
