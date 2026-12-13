# 05.3 — Hiện trạng và lộ trình chuyển đổi từ `mkt_*`

## Hiện trạng (kiểm tra mã và một truy vấn đọc có phép, 2026-12-09 đến 14)

| Điểm | Thực tế | Lệch so với mục tiêu |
| --- | --- | --- |
| Sàn `mkt_*` | Một sàn **chung cả nền tảng**: `mkt_settings` singleton, `mkt_sellers` khóa chính là `tenant_id`, `mkt_products`, `mkt_product_versions`, `mkt_skus`, `mkt_orders`, `mkt_seller_orders`, `mkt_order_lines` | Sàn phải thuộc **một workspace**, không dùng chung |
| Shop = tenant | Mỗi shop là một tenant riêng | Shop phải là **dòng của workspace sàn**, không phải tenant |
| Operator | `operator_tenant_id` trống trên production. Người mua của sàn dùng tài khoản của workspace operator, nên chưa chạy được | Mỗi workspace có cấu hình sàn riêng |
| Tab Tài khoản web của workspace | Thấy cả shop mẫu và shop test từ nơi khác | Chỉ thấy dữ liệu workspace mình |
| Kênh người bán (merge 13/12, đang tắt) | Xây trên mô hình `mkt_*` | Phải làm lại theo [05.2](./02-erd-muc-tieu.md) |
| `store.gzv.one` | Một website bán **một kho**, qua API công khai `/api/public/storefront` ghi `product_orders` | Không đổi. Không phải sàn nhiều shop |
| Shop mẫu và test | 5 shop (3 mẫu `mau-*` ngày 14/11, 2 test e2e ngày 30/11), gồm trạng thái đã duyệt | Chủ sở hữu đã quyết **xóa hẳn** |

## Nguyên tắc chuyển đổi

1. **Chỉ thêm, rồi chuyển, rồi mới gỡ.** Bảng mới chạy song song. `mkt_*` giữ nguyên đến khi không còn ai dùng.
2. Không làm hỏng `store.gzv.one` và các tenant khách.
3. Mọi thay đổi trên production qua PR, kiểm thử cục bộ, có kế hoạch quay lui.

## Các bước

```mermaid
flowchart TB
  P0["P0 Chot mo hinh va tai lieu"] --> P1["P1 Tao bang moi theo workspace, them RLS, view cho admin"]
  P1 --> P2["P2 Tai khoan web + vai tro seller, dang ky nguoi ban moi"]
  P2 --> P3["P3 Chuyen kenh nguoi ban sang bang moi, tat duong mkt_* cu"]
  P3 --> P4["P4 Don me / don con, thanh toan, doi soat tren bang moi"]
  P4 --> P5["P5 Don dep mkt_*: xoa shop mau/test, ngung dung"]
```

| Bước | Việc | Điều kiện hoàn thành |
| --- | --- | --- |
| P0 | Chốt tài liệu này, nhãn trạng thái | Chủ sản phẩm duyệt |
| P1 | Migration thêm bảng ([05.2](./02-erd-muc-tieu.md)), `marketplace_settings` cho GZV Dev Market, view cho `/admin` | Migration chỉ thêm, chạy thử trên bản sao |
| P2 | Vai trò seller trên tài khoản web, đăng ký và duyệt người bán trong workspace | Kiểm thử đăng ký, duyệt, từ chối trên dev-store |
| P3 | Kênh người bán đọc ghi bảng mới. Tắt đường `mkt_*` | Không còn mã nào gọi `mkt_*` cho dev-store |
| P4 | Đơn, thanh toán COD và VietQR, vận chuyển, sổ cái | Đặt một đơn thật qua dev-store, **hủy đơn thử sau khi kiểm** |
| P5 | Dọn `mkt_*` | Xem dưới |

## Xóa shop mẫu và shop test (đã được chủ sở hữu duyệt)

Quyết định ngày 14/12/2026: **xóa hẳn** các shop mẫu và shop test đang hiện trong sàn.

Cách thực hiện an toàn:

1. Lập **danh sách chính xác** các shop sẽ xóa (tên, slug, id, tenant). Chỉ gồm shop mẫu và shop test do đội GZV tạo. **Không** xóa tenant của khách thật.
2. **Sao lưu** (xuất dòng liên quan) trước khi xóa, lưu ngoài cơ sở dữ liệu.
3. Xóa theo thứ tự khóa ngoại, trong giao dịch, có thể kiểm tra số dòng trước và sau.
4. Ghi nhật ký kiểm toán ai, lúc nào, bao nhiêu dòng.
5. Chỉ chạy khi có người được phép chạy lệnh trên production, theo quy trình của nhóm hạ tầng.

Tình trạng 2026-12-14: **chưa xóa**. Tài liệu này không thực hiện việc xóa.

## Việc cần chủ sản phẩm quyết trước P1

| Câu hỏi | Gợi ý |
| --- | --- |
| Tên bảng và tiền tố (`mp_`, `shop_`...) | Một tiền tố thống nhất, ví dụ `mp_` |
| Danh tính đa sàn | Giai đoạn đầu không chia sẻ tài khoản giữa workspace |
| `store.gzv.one` có nâng thành sàn không | Không. Giữ một kho. Nếu cần sàn thì tạo workspace khác theo mô hình này |
