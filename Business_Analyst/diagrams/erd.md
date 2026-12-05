# ERD các bảng chính

Không phải toàn bộ schema. Cột dưới là khóa và trạng thái dùng để đọc luồng. Nguồn là file migration ghi cạnh mỗi hình. Sơ đồ BeautyOS cũ trong `db_diagram/` không thay thế các hình này.

## Tenant

`tenants` và `tenant_members` có từ migration nền. `branches` gắn tenant.

```mermaid
erDiagram
  TENANTS ||--o{ TENANT_MEMBERS : co
  TENANTS ||--o{ BRANCHES : co
  TENANTS {
    uuid id PK
    text slug
  }
  TENANT_MEMBERS {
    uuid tenant_id FK
    uuid user_id FK
    text role
    text status
  }
  BRANCHES {
    uuid id PK
    uuid tenant_id FK
  }
```

## Nhà hàng

`20261013110000_fnb_orders_kitchen.sql`, thanh toán `20261013120000_fnb_payments_cashier.sql`.

```mermaid
erDiagram
  FNB_ORDERS ||--o{ FNB_ORDER_LINES : gom
  FNB_ORDERS ||--o{ FNB_KITCHEN_TICKETS : phieu
  FNB_KITCHEN_TICKETS ||--o{ FNB_ORDER_LINES : chua
  FNB_ORDERS ||--o{ FNB_PAYMENTS : thu
  FNB_ORDERS {
    uuid id PK
    uuid tenant_id FK
    int order_no
    text status
  }
  FNB_ORDER_LINES {
    uuid id PK
    uuid order_id FK
    text status
    int grams
  }
  FNB_KITCHEN_TICKETS {
    uuid id PK
    text station_code
    text status
  }
  FNB_PAYMENTS {
    uuid id PK
    text method
    bigint amount_cents
    text status
  }
```

`method` là `cash`, `transfer`, `card`. `fnb_payments.status` là `settled` hoặc `refunded`.

## Đặt chỗ

`appointments` trong `20260618005330_ea7971e7-08d8-42d1-9598-9ffd228d670f.sql`.

```mermaid
erDiagram
  APPOINTMENTS ||--o{ APPOINTMENT_SERVICES : gom
  SERVICES ||--o{ APPOINTMENT_SERVICES : la
  APPOINTMENTS {
    uuid id PK
    uuid tenant_id FK
    uuid branch_id FK
    text status
    timestamptz starts_at
  }
  APPOINTMENT_SERVICES {
    uuid appointment_id FK
    uuid service_id FK
    int price_cents
  }
```

## Market

`20261113100000_gzv_market_phase1.sql` và vận đơn trong `20261114230000_gzv_market_p5.sql`.

```mermaid
erDiagram
  MKT_ORDERS ||--o{ MKT_SELLER_ORDERS : tach
  MKT_SELLER_ORDERS ||--o{ MKT_SHIPMENTS : giao
  MKT_ORDERS {
    uuid id PK
    text order_code
    text status
    text payment_status
  }
  MKT_SELLER_ORDERS {
    uuid id PK
    uuid tenant_id FK
    text status
    text tracking_code
  }
  MKT_SHIPMENTS {
    uuid id PK
    text carrier
    text tracking_code
    text status
  }
```

## Theme

`20260620160848_theme_store_init.sql`. Deployment do các migration sau thêm. `connectDomainCore` ghi `theme_store_deployments`.

```mermaid
erDiagram
  THEME_STORE_PRODUCTS ||--o{ THEME_STORE_LICENSES : ban
  THEME_STORE_LICENSES ||--o| THEME_STORE_DEPLOYMENTS : mien
  THEME_STORE_ORDERS ||--o{ THEME_STORE_ORDER_ITEMS : gom
  THEME_STORE_PRODUCTS ||--o{ THEME_STORE_ORDER_ITEMS : la
  THEME_STORE_PRODUCTS {
    uuid id PK
    text slug
    text status
  }
  THEME_STORE_LICENSES {
    uuid id PK
    uuid tenant_id FK
    uuid product_id FK
  }
  THEME_STORE_DEPLOYMENTS {
    uuid license_id FK
    text domain
    boolean domain_verified
    text status
  }
```

Quan hệ license được rút từ cách `connectDomainCore` đọc `theme_store_licenses.tenant_id`. Nếu một migration sau đổi cardinality, sửa hình này trong cùng PR.
