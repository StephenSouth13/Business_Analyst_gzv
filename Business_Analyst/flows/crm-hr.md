# CRM, nhân sự, chấm công

CRM workspace: `/workspace/$tenantId/crm` (khách, liên hệ, lead, phân khúc). Form: `/workspace/$tenantId/forms` và lead embed. Nhân sự: `/workspace/$tenantId/staff`. Chấm công nhà hàng là ATTLOG, khác điểm danh lớp học.

## Hành trình lễ tân

1. Khách để form trên website.
2. Lead vào đúng tenant.
3. Gắn khách đã có hoặc tạo mới.
4. Đặt lịch từ hồ sơ khách nếu ngành có module bookings.

## Hành trình quản lý nhân sự

1. Mời người bằng email. Vai nằm trên `tenant_members`, đổi qua RPC.
2. F&B gán preset (thu ngân, bếp, bar) để khóa mục tiền.
3. Máy chấm công đẩy ATTLOG. Trang thiết bị chỉ nói “gần đây” khi có punch trong 24 giờ.
4. Ô HRIS (MISA AMIS, Base, Lark, Bitrix) trên `staff.index.tsx` lưu link Sheet vào `localStorage`. Không có route `/api/hr/sync`.

## Swimlane

```mermaid
flowchart TB
  subgraph khach [Khach]
    form["Gui form"]
  end
  subgraph leTan [Le tan]
    lead["Nhan lead"]
    hen["Tao lich"]
  end
  subgraph may [May cham cong]
    push["POST ATTLOG"]
  end
  subgraph ql [Quan ly]
    xem["Xem punch"]
  end
  form --> lead --> hen
  push --> xem
```

## Wireframe — cần đăng nhập

```text
wireframe — cần đăng nhập
+--------------------------------------------------+
| CRM    [Khach] [Lead] [Phan khuc]                |
| Nguyen A    090...    Lan tuong tac: form dat ban|
+--------------------------------------------------+
| Nhan su   Cham cong                              |
| ZKTeco SN ...    punch gan nhat: hom nay         |
| HRIS: luu tren trinh duyet, chua co webhook      |
+--------------------------------------------------+
```
