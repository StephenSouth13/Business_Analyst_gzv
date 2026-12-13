# 01.1 — Tổng quan và giá trị

## Sàn là gì trong gzv-suite

gzv-suite là SaaS nhiều tenant. Mỗi **workspace** (tenant) có nhân sự nội bộ, kho, CRM, website. Mỗi website chọn một **theme**. Theme có thể mỏng (landing) hoặc là cả một sản phẩm sâu: sàn thương mại điện tử, LMS giáo dục, hoặc ngành khác. Sàn là **theme sâu đầu tiên**.

```mermaid
flowchart TB
  P["Nen tang webservice.gzv.one"] --> A["/admin nen tang: kiem soat 100 phan tram"]
  P --> W1["Workspace GZV Dev Market"]
  P --> W2["Workspace khac, vi du trung tam Edu"]
  W1 --> T1["Theme san gzv-market"]
  W2 --> T2["Theme LMS"]
  T1 --> D1["Website dev-store.gzv.one"]
  D1 --> B["Nguoi mua"]
  D1 --> S["Nguoi ban"]
  D1 --> AF["Affiliate"]
  D1 --> DT["Doi tac van hanh"]
  W1 --> ST["Nhan su noi bo: /workspace"]
```

## Hai tầng người dùng — không được nhầm

| Tầng | Ai | Vào đâu | Bản chất |
| --- | --- | --- | --- |
| Nội bộ | Chủ workspace, nhân viên vận hành sàn | `webservice.gzv.one/workspace/<id>` | Thành viên workspace, có vai trò RBAC workspace |
| Bên ngoài | Người mua, người bán, affiliate, đối tác | `dev-store.gzv.one` | **Tài khoản web** của workspace, vai trò chỉ có hiệu lực trên domain đó |
| Nền tảng | Đội GZV | `webservice.gzv.one/admin` | Platform admin, xem và kiểm toán mọi workspace |

Một người có thể vừa là người mua vừa là người bán trên cùng website (cùng một tài khoản web, nhiều vai trò). Người đó **không** tự động là nhân sự nội bộ.

## Giá trị mang lại

| Cho ai | Giá trị |
| --- | --- |
| Chủ workspace (nhà vận hành sàn) | Có sàn riêng, thương hiệu và tên miền riêng, thu phí và hoa hồng, không phải tự xây phần mềm |
| Người bán | Mở shop nhanh, quản lý sản phẩm, SKU, kho, đơn, đối soát và rút tiền ở một nơi. Có thể cấp quyền cho nhân viên và nối Google Sheet |
| Người mua | Nhiều shop một giỏ, COD và VietQR, mã giảm, tra cứu đơn, đổi trả có quy trình |
| Affiliate | Link riêng, theo dõi chuyển đổi, hoa hồng minh bạch |
| Đối tác vận hành | Nhận việc kho và giao, cập nhật trạng thái, đối soát phí |
| Nền tảng GZV | Một lõi dùng cho nhiều ngành. Thu phí gói và dịch vụ. Kiểm toán tập trung |

## Phạm vi sản phẩm

**Trong phạm vi:** shop nhiều người bán, SKU, kho theo shop, giỏ nhiều shop, thanh toán COD và VietQR, mã giảm, đơn, vận chuyển qua hãng, đối soát, rút tiền, đổi trả khiếu nại, affiliate, quảng cáo trong sàn, livestream gắn sản phẩm, đánh giá, chat mua và bán.

**Ngoài phạm vi giai đoạn đầu:** ví điện tử có giấy phép riêng, cho vay, vận tải tự có, cổng thanh toán thẻ quốc tế, app di động riêng (dùng web responsive trước).

## Nguyên tắc sản phẩm

1. **Một lõi, nhiều ngành.** Phần dùng chung (tài khoản web, vai trò, đơn, tiền, nhật ký) tách khỏi phần riêng của sàn.
2. **Cô lập theo workspace.** Mọi bảng dữ liệu sàn có `workspace_id`. Không có "sàn chung" ngầm.
3. **Kiểm toán được.** Mọi thao tác tiền, quyền, duyệt, xóa đều ghi nhật ký và `/admin` đọc được.
4. **Sửa được bằng bộ chỉnh sửa.** Mỗi trang là theme có `data-edit-id`, người vận hành đổi chữ, ảnh, bố cục không cần lập trình.
5. **Không tô hồng.** Tính năng chỉ được ghi "xong" khi chạy thật trên dev-store và có bằng chứng kiểm thử.
