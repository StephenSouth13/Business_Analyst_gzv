# Sàn thương mại điện tử GZV — bộ tài liệu

Bộ tài liệu sản phẩm, nghiệp vụ, tổ chức cho **sàn** chạy trên nền tảng `webservice.gzv.one` (gzv-suite). Viết ngày **2026-12-14** theo định hướng do chủ sản phẩm (anh Long) chốt. Đây là tài liệu **mục tiêu và kế hoạch**, không phải bản mô tả mã đang chạy. Chỗ nào nói về hiện trạng đều có nhãn.

Bổ sung cho bộ [Business_Analyst](../Business_Analyst/README.md). Bộ đó mô tả mã hiện có (epic E1, E4 và [flows/marketplace.md](../Business_Analyst/flows/marketplace.md)). Bộ này là đặc tả đích cho riêng sàn và thay thế cách hiểu cũ "sàn `mkt_*` dùng chung cả nền tảng".

## Nguyên tắc nền (đã chốt 2026-12-14)

1. **Sàn là một theme**, do **một workspace** sở hữu. Không phải tầng riêng của cả nền tảng.
2. **Workspace = tenant.** Nhân sự nội bộ được quản lý ở `webservice.gzv.one/workspace/<id>`.
3. Website của sàn nhúng theme từ workspace đó. Pilot: workspace **GZV Dev Market** (`35518afb-9030-430c-8651-961c12272c58`), website <https://dev-store.gzv.one>.
4. Người mua, người bán, affiliate, đối tác **tự đăng ký trên tên miền website**. Họ là **tài khoản web của workspace đó**, có vai trò chỉ dùng được ở đó. Họ **không bao giờ** thành tenant hay workspace, và không vào được `/workspace`.
5. **`/admin` của nền tảng kiểm soát và ghi nhật ký 100%** mọi sàn, mọi theme.
6. Mọi trang của theme sửa được trong **bộ chỉnh sửa theme hiện có** (chế độ *Dễ dùng* và *Nâng cao*, thuộc tính `data-edit-id`). Không dựng HTML đóng băng, không dựng theme song song.
7. Không sao chép thương hiệu hay giao diện của sàn khác. Chỉ học mô hình vai trò (nguồn ở [02](./02-vai-tro-phan-quyen/01-mo-hinh-vai-tro.md)).

## Hiện trạng ngắn (không tô hồng)

Cập nhật 2026-12-14 sau khi merge và deploy production các PR #428, #441, #444, #449, #450, #455, #462 của `gzv-suite`. Chi tiết ở [05.3](./05-kien-truc-du-lieu-muc-tieu/03-lo-trinh-chuyen-doi.md).

| Việc | Trạng thái 2026-12-14 | Nguồn |
| --- | --- | --- |
| Sàn thuộc một workspace | **Có.** Bảng `mkt_marketplaces` (khóa `owner_tenant_id`). Dữ liệu sàn mang `owner_tenant_id`. Không còn sàn chung cả nền tảng | #444 |
| Shop không phải tenant | **Có.** `mkt_sellers.id` là khóa riêng, `seller_id` trên 29 bảng con, 18 hàm SQL theo `seller_id` | #449 |
| Vai trò trong shop | **Có ở dữ liệu và API.** `mkt_shop_members`: Quản lý tổng, Quản lý, Nhân viên, quyền chi tiết, cờ xem giá vốn | #450 |
| `dev-store.gzv.one` | Chạy **chế độ sàn** của theme `gzv-market` cho GZV Dev Market. 3 shop demo: Phin & Lá, Mộc Lụa, Da Sơn. API `/api/public/market/storefront`, `/checkout`. VietQR về workspace chủ sàn | #450, #455 |
| Người bán tự phục vụ | API `/api/public/market/seller/manage`: mở shop, gửi sản phẩm và SKU, nhân viên, đăng ký affiliate và đối tác (đều chờ duyệt). Form "Mở shop" ở `/seller`. Cờ `market.theme-sellers` chỉ bật cho GZV Dev Market | #462 |
| Duyệt và kiểm soát | `/admin/market` duyệt theo mã shop, tab "Các sàn" (bật tắt từng sàn, có nhật ký), tab "Đối tác". Tab Người bán trong CRM chỉ thấy shop của workspace mình | #444, #462 |
| `dev-store.gzv.one/portal` | Hết 404 | #428 |
| Shop mẫu và shop test (5 shop) | **Đã xóa hẳn** có sao lưu. Script E2E dọn dữ liệu test trong giao dịch | #441 |
| `store.gzv.one` | Không đổi: một kho, `/api/public/storefront`. Hồi quy COD đạt | kiểm 14/12 |
| Kiểm thử | E2E dev-store qua HTTP và DB 39/39 đạt. **Chưa kiểm bằng trình duyệt thật** | kiểm 14/12 |
| Còn thiếu trên theme | Form đăng ký đối tác, trang sản phẩm của người bán, trang nhân viên shop (đang làm). Tiền và sau bán (sổ cái, đối soát, rút tiền, đổi trả) chưa làm | 05.3 |
| Dashboard `dev-store.gzv.one/admin` cho quản trị kinh doanh | **Hoãn**, làm sau khi xong luồng sàn | quyết định 14/12 |

## Nhãn trạng thái dùng trong bộ này

| Nhãn | Nghĩa |
| --- | --- |
| **[Hiện có]** | Đã có trong mã hoặc đang chạy, đã kiểm |
| **[Mục tiêu]** | Đặc tả đích, chưa làm |
| **[Giai đoạn n]** | Mục tiêu, kèm giai đoạn trong [lộ trình](./06-to-chuc-quy-trinh/04-lo-trinh-giai-doan.md) |
| **[Hoãn]** | Đã quyết làm sau |
| **[Đề xuất]** | Con số hoặc lựa chọn chưa chốt, cần chủ sản phẩm duyệt |

## Mục lục

| Thư mục | Nội dung |
| --- | --- |
| [01-tong-quan-mo-hinh-kinh-doanh](./01-tong-quan-mo-hinh-kinh-doanh/) | Giá trị, đối tượng, doanh thu |
| [02-vai-tro-phan-quyen](./02-vai-tro-phan-quyen/) | Mô hình vai trò, ma trận quyền, dữ liệu nhạy cảm |
| [03-sitemap-giao-dien](./03-sitemap-giao-dien/) | Từng trang cho người mua, kênh người bán, affiliate, đối tác, vận hành, wireframe chữ |
| [04-luong-nghiep-vu](./04-luong-nghiep-vu/) | Đăng ký người bán, sản phẩm, đơn hàng, đối soát, rút tiền, đổi trả, affiliate, voucher |
| [05-kien-truc-du-lieu-muc-tieu](./05-kien-truc-du-lieu-muc-tieu/) | Dữ liệu theo workspace, ERD đích, lộ trình chuyển từ `mkt_*` |
| [06-to-chuc-quy-trinh](./06-to-chuc-quy-trinh/) | Phòng ban, nhân sự, Agile/Scrum, backlog, lộ trình |
| [07-kpi-rui-ro](./07-kpi-rui-ro/) | KPI, rủi ro, biện pháp |

Thứ tự đọc cho người mới: README này → 01 → 02 → 03 → 04 → 05 → 06 → 07.

## Quy tắc giữ tài liệu

- Cùng quy tắc với [12 — Quy tắc giữ tài liệu](../Business_Analyst/12-quy-tac-bao-tri-tai-lieu.md): không ghi khóa, `.env`, số tài khoản đầy đủ, CCCD.
- Khi một mục chuyển từ **[Mục tiêu]** sang **[Hiện có]**, sửa nhãn và ghi ngày, commit trong cùng thay đổi.
- Con số **[Đề xuất]** chỉ thành quyết định khi chủ sản phẩm duyệt, ghi vào [backlog](./06-to-chuc-quy-trinh/03-backlog-epic.md).
