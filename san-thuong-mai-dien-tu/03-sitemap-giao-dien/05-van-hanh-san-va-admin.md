# 03.5 — Giao diện nhà vận hành và `/admin`

## Nơi làm việc của nhà vận hành: `/workspace/<id>`

Nhân sự nội bộ làm việc tại `webservice.gzv.one/workspace/<id>` (đã có CRM, kho, website, theme, tab **Tài khoản web**...). Sàn thêm một nhóm mục **Sàn** vào workspace sở hữu theme sàn. Chỉ hiện khi theme sàn được bật.

```text
Sàn
 ├─ Tổng quan sàn          (GMV, đơn, shop mới, khiếu nại mở, rút tiền chờ)
 ├─ Người bán              (hồ sơ chờ duyệt | đang hoạt động | bị khóa | Mall)
 ├─ Sản phẩm               (hàng chờ duyệt | báo cáo vi phạm | tìm theo shop)
 ├─ Ngành hàng             (cây danh mục, thuộc tính, hoa hồng theo ngành)
 ├─ Đơn hàng               (mọi shop, tìm theo mã, can thiệp)
 ├─ Đổi trả và khiếu nại   (hàng đợi, SLA, phán quyết)
 ├─ Tài chính              (đối soát, rút tiền, sổ cái, hoàn tiền, hóa đơn phí)
 ├─ Khuyến mãi             (voucher sàn, flash sale, chiến dịch)
 ├─ Quảng cáo              (đơn quảng cáo chờ duyệt, vị trí, doanh thu)
 ├─ Affiliate              (hồ sơ, chiến dịch, hoa hồng chờ chi)
 ├─ Đối tác vận hành       (kho, dịch vụ, tài xế)
 ├─ Chính sách             (điều khoản, phí, hạng shop)
 ├─ Nội dung giao diện     (mở bộ chỉnh sửa theme)
 └─ Cài đặt sàn            (hoa hồng mặc định, chu kỳ đối soát, phương thức thanh toán, vận chuyển)
```

**Tab Tài khoản web** (đã có trong workspace) là nơi chủ workspace quản lý các loại user của website: Buyer, Seller, Affiliate, Đối tác. Lọc theo vai trò, xem hồ sơ, khóa, đặt lại, xem shop và thành viên shop. Tab này **chỉ liệt kê tài khoản của workspace đang mở**, không bao giờ hiện shop của nơi khác. **[Hiện có]** từ 14/12 (#444): tab Người bán chỉ thấy shop của workspace sở hữu sàn.

### Wireframe: Duyệt người bán

```text
[Bộ lọc: loại hình | ngành hàng | ngày nộp | người duyệt]
[Danh sách hồ sơ: shop | loại | ngày nộp | trạng thái | SLA còn lại]
[Chi tiết hồ sơ: thông tin, giấy tờ (số che), kiểm tra tự động (trùng CCCD/SĐT/ngân hàng, blacklist)]
[Hành động: Duyệt | Yêu cầu bổ sung (chọn lý do) | Từ chối (bắt buộc lý do) | Chuyển pháp chế]
[Nhật ký xử lý bên phải]
```

### Wireframe: Đối soát và rút tiền

```text
[Kỳ đối soát: mở | đang chốt | đã chốt]
[Bảng theo shop: tiền hàng | hoa hồng | phí | hoàn | phạt | ròng | trạng thái]
[Rút tiền chờ duyệt: shop | số tiền | tài khoản | rủi ro (cờ) | Duyệt | Từ chối | Giữ]
[Xuất file ngân hàng; nhập kết quả chuyển]
```

## `/admin` của nền tảng (kiểm soát 100 %)

| Mục | Chức năng |
| --- | --- |
| Workspace và theme | Danh sách workspace, theme sở hữu, trạng thái, gói, tên miền, ngày tạo |
| Sàn theo workspace **[Hiện có một phần]**: `/admin/market` có tab "Các sàn" bật tắt từng sàn (có nhật ký), tab "Đối tác", duyệt shop theo mã shop (#462) | Với mỗi workspace có theme sàn: số shop, đơn, GMV, khiếu nại, cờ bất thường. **Không có số liệu "sàn chung"** |
| Tài khoản web | Tra theo email, SĐT, trên mọi workspace, chỉ để hỗ trợ. Truy cập chi tiết ghi nhật ký |
| Nhật ký kiểm toán | Tìm theo workspace, hành động, người, thời gian. Xuất |
| Khóa khẩn cấp | Khóa shop, khóa sàn, khóa tài khoản. Lý do bắt buộc. Báo cho chủ workspace |
| Gói và hạn mức | Giới hạn shop, SKU, thành viên, dung lượng, module (AI, tự động hóa) |
| Kiểm tra sức khỏe | Trạng thái domain, theme đã publish, lỗi 404/500, hàng đợi đối soát kẹt |
| Quản lý theme | Danh mục theme, phiên bản, đồng bộ, khôi phục. Chỉ thêm, không xóa theme khách |
| Tuân thủ | Báo cáo hồ sơ pháp lý, yêu cầu xóa dữ liệu cá nhân |

Nguyên tắc: **mọi bảng dữ liệu sàn mới phải có hook đọc cho `/admin`** ngay từ lúc thiết kế. Không thêm bảng mà admin không nhìn thấy được. Điều này nằm trong [DoD](../06-to-chuc-quy-trinh/02-agile-scrum.md).

## Dashboard theo domain `dev-store.gzv.one/admin` **[Hoãn]**

Đã quyết làm sau khi xong luồng sàn. Mục đích: người quản trị kinh doanh (đồng sáng lập phụ trách doanh số) chỉ cần xem số liệu và duyệt việc, không cần `/workspace`. Dự kiến: Tổng quan doanh số, Đơn, Người bán, Duyệt, Tài chính (chỉ xem). Dùng chung dữ liệu và quyền với mục Sàn trong workspace, không tạo nguồn thứ hai.
