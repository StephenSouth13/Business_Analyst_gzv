# 02.1 — Mô hình vai trò

Mô hình vai trò của shop học cách chia **ba cấp** của trung tâm người bán các sàn lớn: [Shopee Seller Center — phân quyền](https://banhang.shopee.vn/edu/article/5754) và [thiết lập Quản lý, phân quyền nhân viên](https://help.shopee.vn/portal/1/article/98758). Chúng ta chỉ lấy ý tưởng phân cấp. Tên, giao diện, chữ của ta tự viết.

## Bốn lớp danh tính

```mermaid
flowchart TB
  subgraph L1 ["Lop 1 Nen tang"]
    PA["Platform admin"]
  end
  subgraph L2 ["Lop 2 Workspace noi bo"]
    WO["Chu workspace"]
    WS["Nhan su workspace: van hanh san, nganh hang, CSKH, tai chinh, phap che"]
  end
  subgraph L3 ["Lop 3 Tai khoan web tren dev-store.gzv.one"]
    BU["Buyer"]
    SE["Seller: chu shop"]
    AF["Affiliate"]
    PT["Doi tac van hanh"]
  end
  subgraph L4 ["Lop 4 Thanh vien shop"]
    QLT["Quan ly tong"]
    QL["Quan ly"]
    NV["Nhan vien"]
  end
  SE --> QLT --> QL --> NV
  PA -. "kiem toan" .-> WO
  WO --> WS
  WS -. "van hanh" .-> SE
```

| Lớp | Đăng nhập ở | Phạm vi dữ liệu | Có thể là tenant? |
| --- | --- | --- | --- |
| 1. Platform admin | `webservice.gzv.one/admin` | Mọi workspace (đọc, kiểm toán, khóa khẩn cấp) | Không |
| 2. Workspace (chủ, nhân sự) | `webservice.gzv.one/workspace/<id>` | Chỉ workspace của mình | Workspace **là** tenant |
| 3. Tài khoản web | `dev-store.gzv.one` | Dữ liệu của chính họ và shop họ thuộc về, trong workspace này | **Không bao giờ** |
| 4. Thành viên shop | `dev-store.gzv.one/kenh-nguoi-ban` | Chỉ shop mình, chỉ mục được cấp | **Không** |

## Vai trò hệ sinh thái trên website

| Vai trò | Mô tả | Cách có được |
| --- | --- | --- |
| **Buyer** (người mua) | Đặt hàng, thanh toán, đánh giá, đổi trả, chat | Tự đăng ký trên website |
| **Seller** (người bán) | Sở hữu một hoặc nhiều shop. Mỗi shop có hạng | Buyer nộp hồ sơ người bán, nhà vận hành duyệt |
| — Shop thường | Hạng mặc định sau duyệt | |
| — Shop Yêu thích / Yêu thích+ | Hạng theo điểm chất lượng: giao đúng hạn, tỷ lệ hủy, đánh giá, phản hồi chat. Hiển thị huy hiệu, ưu tiên hiển thị | Tự động đạt chỉ số hoặc nhà vận hành cấp |
| — **Shop Mall / chính hãng** | Thương hiệu hoặc nhà phân phối ủy quyền, có hợp đồng và giấy tờ | Nộp hồ sơ riêng, pháp chế duyệt |
| **Affiliate / Nhà sáng tạo** | Quảng bá bằng link, livestream, video, nhận hoa hồng | Đăng ký chương trình, duyệt |
| **Đối tác vận hành** | Kho bãi, đối tác dịch vụ (chụp ảnh, đóng gói, CSKH thuê ngoài), tài xế giao | Nhà vận hành mời hoặc đối tác nộp hồ sơ |

Một tài khoản web có thể giữ **nhiều vai trò** (ví dụ vừa Buyer vừa Seller). Vai trò là bản ghi riêng, thu hồi độc lập.

## Ba cấp trong một shop

| Cấp | Quyền | Quản lý ai |
| --- | --- | --- |
| **Quản lý tổng** | Toàn quyền mọi mục của shop. Là chủ shop (Seller) hoặc người chủ shop chỉ định. Tạo tài khoản **Quản lý**. Xem giá vốn, doanh thu, ví, rút tiền. Đóng shop | Quản lý, Nhân viên |
| **Quản lý** | Các mục theo **cấu hình** do Quản lý tổng đặt. Tạo tài khoản **Nhân viên** trong phạm vi quyền của chính mình, không cấp vượt quyền | Nhân viên |
| **Nhân viên** | **Chỉ các khu vực được cấp**, ví dụ: Đơn hàng, Sản phẩm, CSKH (chat, đánh giá, khiếu nại), Quảng cáo. Mặc định **ẩn giá vốn và dữ liệu nhạy cảm** | Không |

> **Hiện trạng 2026-12-14 (#450):** ba cấp đã có ở dữ liệu: bảng `mkt_shop_members` với `owner` = Quản lý tổng, `manager` = Quản lý, `staff` = Nhân viên, cột `permissions[]` và `can_view_cost`. Vai trò hệ sinh thái lưu ở `customer_account_roles` (#444). Giao diện quản lý nhân viên trên theme đang làm.

Quy tắc bất biến:

1. Người dưới cấp không được cấp quyền cao hơn chính quyền mình có (không leo thang).
2. Chỉ **Quản lý tổng** xóa Quản lý. Quản lý chỉ xóa Nhân viên do mình tạo.
3. Mỗi shop có **ít nhất một** Quản lý tổng. Không thể gỡ Quản lý tổng cuối cùng.
4. Thành viên có thể thuộc **nhiều shop**. Quyền tính riêng từng shop.
5. Thao tác thay đổi quyền, ví, rút tiền, đổi tài khoản ngân hàng luôn vào nhật ký và cần xác thực lại (OTP hoặc mật khẩu).
6. Ví, rút tiền, tài khoản ngân hàng chỉ **Quản lý tổng**, trừ khi quyền riêng được cấp rõ cho Quản lý. Nhân viên không bao giờ.

## Vai trò nội bộ workspace phục vụ sàn

Do chủ workspace gán trong `/workspace`. Tên đề xuất, ánh xạ sang RBAC workspace hiện có và bổ sung khi cần.

| Vai trò | Việc chính |
| --- | --- |
| Chủ workspace | Cấu hình sàn, giá hoa hồng, duyệt cấp cao, xem tài chính |
| Vận hành sàn | Giám sát đơn, SLA, sự cố |
| Phát triển nhà bán (seller success) | Onboarding, huấn luyện, chăm shop |
| Ngành hàng | Duyệt danh mục, chương trình, chiến dịch |
| Kiểm duyệt sản phẩm | Duyệt sản phẩm, xử lý vi phạm |
| Pháp chế | Duyệt hồ sơ Mall, bản quyền, hàng cấm |
| CSKH | Khiếu nại, hỗ trợ buyer và seller |
| Tài chính đối soát | Đối soát, duyệt rút tiền, hoàn tiền |
| Marketing và ads | Banner, voucher sàn, duyệt quảng cáo |
| Logistics | Hãng vận chuyển, đối tác kho, sự cố giao |

Chi tiết nhân sự ở [06.1](../06-to-chuc-quy-trinh/01-phong-ban-va-nhan-su.md).
