# 04.5 — Đổi trả và khiếu nại

## Luồng

```mermaid
flowchart TB
  A["Buyer tao yeu cau: ly do, anh, mo ta"] --> B{"Trong han doi tra"}
  B -- "Khong" --> X["Tu choi tu dong, giai thich"]
  B -- "Co" --> C["Shop xem xet"]
  C -- "Dong y" --> D["Chon: hoan tien | doi hang | tra hang"]
  C -- "Tu choi" --> E["Buyer khang nghi len san"]
  C -- "Qua 48 gio khong phan hoi" --> E
  E --> F["CSKH / dieu tra vien xem bang chung"]
  F -- "Buyer dung" --> D
  F -- "Shop dung" --> G["Dong, giai thich"]
  D --> H["Tra hang ve shop hoac kho"]
  H --> I["Kiem tra hang"]
  I -- "Dat" --> J["Hoan tien / gui hang doi"]
  I -- "Khong dat" --> K["Tranh chap lai, san phan quyet"]
```

## Loại yêu cầu

| Loại | Ví dụ | Mặc định [Đề xuất] |
| --- | --- | --- |
| Chưa nhận hàng | Quá hạn, thất lạc | Sàn hoàn tiền sau khi hãng xác nhận mất, rồi truy hoàn từ hãng hoặc shop |
| Sai, thiếu, lỗi, hư hỏng | | Buyer chịu 0 phí. Shop chịu phí trả hàng |
| Không giống mô tả, nghi giả | Hàng giả, kém chất lượng | Chuyển ưu tiên cao. Mall: cam kết hoàn gấp bội |
| Đổi ý | Không muốn nữa | Theo chính sách shop. Buyer chịu phí trả. Hàng còn nguyên, trừ ngành hàng không hỗ trợ (mỹ phẩm đã mở) |
| Hủy khi chưa giao | | Xem [04.3](./03-mua-hang-thanh-toan-giao-hang.md) |

## SLA

| Bước | Thời hạn [Đề xuất] |
| --- | --- |
| Shop phản hồi | 48 giờ |
| Sàn nhận tranh chấp, phán quyết | 3 ngày làm việc |
| Hoàn tiền sau khi nhận hàng trả | 3 ngày làm việc |
| Khiếu nại về hàng giả | Ưu tiên trong 24 giờ |

## Bằng chứng

Ảnh và video mở hộp, tin nhắn chat trong sàn (chat ngoài sàn không được tính), dữ liệu vận đơn, lịch sử đơn. Mọi thứ lưu trong hồ sơ khiếu nại, shop và buyer đều thấy phần của mình.

## Hệ quả tới shop

- Điểm hạng: khiếu nại thắng của buyer trừ điểm.
- Lặp lại nhiều lần: nhắc, ẩn sản phẩm, khóa shop. Xem [04.2](./02-san-pham-sku-duyet.md).
- Tiền: hoàn tiền trừ vào sổ shop ([04.4](./04-doi-soat-va-rut-tien.md)).

## Quyền

- CSKH và Ngành hàng: xử lý. Tài chính: thực hiện hoàn tiền. Pháp chế: hàng giả, vi phạm bản quyền, hồ sơ Mall.
- Nhân viên shop xử lý được nếu có quyền mục CSKH và Đơn hàng, nhưng **chấp nhận hoàn tiền vượt ngưỡng** cần Quản lý hoặc cao hơn.
