# 02 — Persona và vai trò

Có hai lớp. Lớp tài khoản là `app_role` trên `tenant_members` (`src/features/auth/role-catalog.ts`). Lớp F&B là preset mục được mở (`src/modules/fnb/access.ts`). Preset bếp, phục vụ và bar dùng chung role `staff`. Lễ tân nhà hàng dùng `receptionist`. RLS vẫn xét quyền `fnb.*` của role, không thêm enum mới.

Tên tiếng Việt lấy từ catalog và `PRESET_LABEL`.

## Persona vận hành

### Chủ cửa hàng

- **Role:** `tenant_owner` — nhãn “Chủ / Ban giám đốc”.
- **Việc:** mở tenant, chọn loại hình, mời người, xem doanh thu, nối khóa thanh toán và vận chuyển, xuất bản website.
- **F&B:** preset `owner`, mở mọi mục kể cả tài khoản nhân viên.
- **Không làm hộ:** không tự ý có số liệu đối tác khi chưa dán khóa.

### Quản lý

- **Role:** `manager`.
- **Việc:** ca, thực đơn, kho, lịch, duyệt bài, xem báo cáo vận hành.
- **F&B:** preset `manager`. Không vào mục tài khoản (`accounts` bị khóa).

### Marketing

- **Role:** `marketing`.
- **Việc:** website, chiến dịch, Content Studio, form, hộp thư.
- **F&B:** chỉ website, marketing, nhiệm vụ, sơ đồ bàn. Không doanh thu, tài chính, lương, hoá đơn, tích hợp. Khóa này nằm trong `LOCKED_OFF`, không phải chỉ ẩn nút.

### Thu ngân

- **Role:** `cashier`.
- **Việc:** mở ca, nhận món, thu tiền mặt, VietQR, ghi mã chuẩn chi thẻ, in bill.
- **F&B:** quầy, thực đơn, đặt bàn, nhiệm vụ, hoá đơn, sơ đồ. Không lương, không website, không cấu hình khóa.

### Bếp

- **Role ứng dụng:** `staff`. **Preset:** `kitchen`.
- **Việc:** KDS, nhận phiếu theo trạm, đổi trạng thái món.
- **Không:** doanh thu, web, khóa đối tác, quầy thu.

### Pha chế / Bar

- **Role ứng dụng:** `staff`. **Preset:** `bar`.
- **Việc:** cùng nhóm mục với bếp (bếp, nhiệm vụ, thực đơn, sơ đồ). Tách bar với bếp nóng bằng trạm in và bộ lọc KDS, không bằng role riêng.
- **Lounge:** không có loại hình lounge. Quầy bar trong nhà hàng hoặc quán dùng vertical `restaurant` hoặc `cafe` cộng preset này.

### Phục vụ và lễ tân nhà hàng

- Phục vụ: preset `waiter`, role `staff`. Có bếp trên mục (để theo phiếu), không có quầy thu.
- Lễ tân: preset `host`, role `receptionist`. Đặt bàn, CRM, thực đơn, sơ đồ.

### Kế toán cửa hàng

- **Role:** `accountant`.
- **F&B:** doanh thu, tài chính, lương, hoá đơn. Không website, không bếp, không khóa tích hợp.

### Giáo viên và quản lý học vụ

- `teacher`, `academic_admin`. Module `education` trên vertical `education` và `instructor`.
- Quyền nằm ở nhóm `EDUCATION_PERMISSIONS` trong `src/lib/rbac/permissions.ts`. Ma trận chi tiết từng key: không chép lại ở đây, đọc file đó khi viết story học vụ.

### Lễ tân dịch vụ, buồng phòng, kỹ thuật, cộng tác viên

Dùng cho lưu trú và sự kiện: `receptionist`, `housekeeping`, `technician`, `sales_agent`. Nhóm quyền `DEFAULT_VENUE_ROLE_GRANTS` và `DEFAULT_HOSPITALITY_ROLE_GRANTS`.

### Nhân viên chung

- **Role:** `staff`. Ngoài F&B, đây là nhân viên chưa tách preset.

## Persona nền tảng

| Persona | Role | Việc trong mã |
| --- | --- | --- |
| Platform admin | `platform_admin` | Tenant, gói, Theme Store, cờ livestream Market, không gán như nhân viên cửa hàng |
| Tài chính / vận hành / AI / hỗ trợ nền tảng | `platform_finance`, `platform_ops`, `platform_ai_manager`, `platform_support` | Catalog có. Không nằm trong danh sách role cửa hàng được mời |
| Kiểm thử và duyệt theme | `theme_tester`, `theme_reviewer` | Cùng nhóm nền tảng |
| Khách cuối | `customer` | Đặt chỗ, mua Market, học tập. Không vào POS |

“Tenant admin” trong lời nói hàng ngày trùng **Chủ** (`tenant_owner`), cộng màn hình vai tuỳ chỉnh ở Cài đặt vai trò (`src/lib/workspace-roles/member-access.ts`). Không có role tên `tenant_admin` trong catalog.

## Khách cuối, theo ngành

| Khách | Đường vào | Việc |
| --- | --- | --- |
| Khách bàn | QR bàn, gọi món, đặt bàn | `goi-mon`, `dat-mon`, `dat-ban`, `ban.$token` |
| Khách spa / lịch hẹn | `/book/$tenantId` | Chọn dịch vụ, người làm, giờ |
| Phụ huynh / học viên | `/hoc-tap/$tenantId` | Bài, lịch, học phí |
| Người mua Market | `/market` | Giỏ, livestream, đơn |
| Khách sự kiện | Vé trong module bookings | Check-in, khu vực. Sự kiện đêm nhạc F&B là luồng riêng `live-events` |

## Sơ đồ lớp quyền

```mermaid
flowchart TD
  plat["Platform admin"] --> tenant["Tenant Chu"]
  tenant --> mgr["Quan ly"]
  tenant --> mkt["Marketing"]
  tenant --> cash["Thu ngan"]
  tenant --> acc["Ke toan"]
  mgr --> staff["Nhan vien staff"]
  staff --> kitchen["Preset bep"]
  staff --> bar["Preset bar"]
  staff --> waiter["Preset phuc vu"]
  tenant --> edu["Quan ly hoc vu va giao vien"]
  plat --> shop["Cua hang Market trong tenant"]
```

Quyền thật là phép cộng các nhóm grant, rồi chặn thêm bởi preset F&B và bởi module mà loại hình không có. Xem [06](./06-ma-tran-du-lieu-phan-quyen.md).
