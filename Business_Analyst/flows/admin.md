# Admin và HQ

`/admin` dành cho `platform_admin`. Khi cờ `admin.hq-office` mở, trang chủ admin là cảnh 3D (`GzvHqScene`, `isHqOfficeOpen`). Cờ tắt thì bảng tổng quan cũ.

## Hành trình admin

1. Đăng nhập tài khoản nền tảng. Nhân viên cửa hàng không vào đây để thu ngân.
2. Xem tenant, gói, Theme Store, đơn Market, máy chủ Cloudflare.
3. Gắn tên miền hộ hoặc duyệt theme nếu màn đó được phép.
4. HQ là lớp nhìn. Sửa dữ liệu vẫn là form admin và RPC, có audit.

## Swimlane

```mermaid
flowchart TB
  subgraph admin [Platform admin]
    vao["Mo admin"]
    viec["Sua goi hoac theme"]
  end
  subgraph hq [Canh HQ]
    nhin["Di trong van phong 3D"]
  end
  subgraph duLieu [Du lieu]
    ghi["Ghi bang nen tang"]
  end
  vao --> nhin
  vao --> viec --> ghi
```

## Wireframe — cần đăng nhập

```text
wireframe — cần đăng nhập
+--------------------------------------------------+
| GZV HQ                                            |
| [san 3D: ban, phong, nguoi online]               |
| Viec that nam o menu: Tenant, Theme, Billing     |
+--------------------------------------------------+
```
