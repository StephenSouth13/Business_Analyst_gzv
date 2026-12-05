# 03 — Quy trình nghiệp vụ

Mỗi sơ đồ là đường **đang có trong mã**, không phải quy trình mục tiêu. Bước chưa có được ghi ngay dưới sơ đồ. Lounge và bar nằm trong F&B.

Nguồn chính: `src/lib/fnb/`, `src/lib/workspace/modules.ts`, `src/routes/book.*`, `src/routes/hoc-tap.*`, `src/routes/workspace/$tenantId/inventory.*`, `src/routes/workspace/$tenantId/bookings.*`, `src/features/market/`.

## F&B, gồm quán, nhà hàng, quầy bar

Vertical: `cafe` (không có module tài sản), `restaurant` (có tài sản), `hospitality` (nhà hàng cộng phòng). Module vận hành: `restaurant`.

```mermaid
flowchart TD
  moCa["Mo ca, nhap quy dau"] --> nhan["Nhan mon tai ban, QR hoac mang ve"]
  nhan --> gui["Gui bep hoac bar theo tram"]
  gui --> kds["KDS doi trang thai"]
  gui --> inBep["Agent in phieu ESC POS cong 9100"]
  kds --> thanhToan["Thu ngan thu tien"]
  thanhToan --> tienMat["Tien mat"]
  thanhToan --> vietqr["VietQR, khop SePay hoac Casso neu co key"]
  thanhToan --> vnpay["VNPay neu co key"]
  thanhToan --> the["The: nhan vien nhap ma chuan chi"]
  tienMat --> dong["Dong don"]
  vietqr --> dong
  vnpay --> dong
  the --> dong
  dong --> bill["Bill trinh duyet hoac lenh in nhiet"]
  dong --> hd["Hoa don dien tu Viettel neu co key"]
```

Đêm nhạc trong nhà hàng không phải livestream bán hàng. Đó là sự kiện ghế và thu tiền: `src/lib/fnb/live-events.ts`, trang công khai và VietQR.

| Bước | Trong mã | Ghi chú |
| --- | --- | --- |
| Mở, đóng ca | `TillDialog`, `payments.functions.ts` | Đếm tiền tay. Không có xung mở két |
| Cân món | cột `grams`, hộp thoại nhập gram | Không đọc cân điện tử |
| Quét mã vạch tại POS | chưa có cột barcode trên thực đơn | Quét chỉ có ở danh mục inventory |
| In bill lúc thu | `receipt.ts` mở hộp thoại in của trình duyệt | Lệnh in nhiệt `receipt` có trên agent nhưng POS không gọi lúc đóng đơn |
| GrabFood | kéo đơn khi có token, hoặc nhập CSV | ShopeeFood và BeFood chỉ nhập file |
| CukCuk, KiotViet, Sapo, iPOS | kéo đơn và webhook đã ký | Không thay màn POS GZV |

## Bán lẻ

Vertical `retail`: chi nhánh, kho, thành viên. Không có lịch dịch vụ trong profile.

```mermaid
flowchart TD
  nhap["Nhap hang, nha cung cap, dieu chinh ton"] --> sku["SKU, ma vach, gia"]
  sku --> web["Website theme hoac GZV Market"]
  web --> don["Don ban"]
  don --> tru["Tru ton"]
  don --> ship["Bao gia van chuyen Market neu shop bat"]
  ship --> giao["Nhan vien shop tao van don"]
```

**Chưa có** màn POS bán lẻ tương đương `PosScreen`. Thu ngân cửa hàng tạp hoá không có quầy riêng trong mã. Mã vạch dùng để tìm trong danh mục (`inventory.products`), không có SDK máy quét.

## Spa, salon, phòng khám, wellness

Bốn vertical `beauty`, `salon`, `wellness`, `clinic` dùng cùng sáu module: chi nhánh, nhân sự, dịch vụ, lịch, kho, thành viên.

```mermaid
flowchart TD
  dv["Tao dich vu, thoi luong, gia"] --> lich["Khach dat tren web hoac le tan ghi"]
  lich --> nguoi["Gan nguoi lam va gio trong"]
  nguoi --> den["Khach den, cap nhat lich"]
  den --> lam["Thuc hien dich vu"]
  lam --> thu["Thu tien, goi the thanh vien hoac diem"]
  thu --> lai["Cham soc sau buoi, CRM"]
```

Kho trong spa là vật tư, không phải quầy barcode. Không có máy POS thẩm mỹ riêng. Không rõ phần mềm đối tác spa (không thấy adapter kiểu một hãng spa trong `src/`).

## Giáo dục

Vertical `education`: chi nhánh, nhân sự, module `education`. Vertical `instructor` thêm dịch vụ, lịch, thành viên, portfolio.

```mermaid
flowchart TD
  lop["Lop, mon, giao vien"] --> hv["Hoc vien vao cong hoc tap"]
  hv --> hoc["Bai, luyen tap, kiem tra"]
  hoc --> diem["Diem danh va ket qua"]
  diem --> hocPhi["Hoc phi"]
  hocPhi --> baoCao["Bao cao hoc vu"]
```

Điểm danh học đường là màn hình nhân sự / giáo dục, khác máy chấm công ZKTeco của nhà hàng. Học phí: `src/lib/education/tuition.functions.ts`. Đợt này không đối chiếu từng màn cổng học với dữ liệu một trường thật.

## Đặt chỗ

Module `bookings` có lịch, và với lưu trú hoặc sự kiện còn phòng, vé, check-in, doanh thu theo khu (`subFeatures` trong `modules.ts`).

```mermaid
flowchart TD
  mo["Mo lich nhan vien hoac tai nguyen"] --> khach["Khach chon dich vu va gio"]
  khach --> giu["Giu cho"]
  giu --> xacNhan["Xac nhan hoac tu choi"]
  xacNhan --> nhac["Nhac lich khi kenh gui da cau hinh"]
  nhac --> den["Check in hoac hoan tat"]
  den --> thu["Thu tien hoac ghi cong no"]
```

Nhắc lịch đi qua hàng đợi (Zalo ZNS, email Resend, SMS, Telegram) khi tenant đã lưu khóa. Thiếu khóa thì không gửi và không ghi là đã gửi (`FEATURE_STATUS.md`, chiến dịch CSKH vẫn một phần).

## Sự kiện

Vertical `events`: chi nhánh, nhân sự, lịch, kho, tài sản, thành viên, portfolio.

```mermaid
flowchart TD
  suKien["Tao su kien va hang ve"] --> ban["Ban ve hoac giu cho"]
  ban --> checkin["Check in cua"]
  checkin --> khu["Doanh thu theo khu"]
  suKien --> hauCan["Tai san va kho vat tu"]
```

Livestream bán hàng trên Market là luồng khác: ghim sản phẩm, giỏ hàng, không phải soát vé. Xem [ma trận tích hợp](./05-ma-tran-tich-hop.md).

## Không rõ

- Quy trình lounge ngoài quán bar trong nhà hàng (vé cửa, minimum spend, nhiều quầy trong một đêm): không có vertical và không có bảng riêng. Coi là biến thể F&B cho đến khi chủ mô tả khác.
- Một tenant chạy đồng thời spa và nhà hàng: mã cho phép nhiều loại hình (`resolveTenantVerticals`). Đợt này không vẽ lại từng tổ hợp.
