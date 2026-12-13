# 04.7 — Voucher và khuyến mãi

## Loại

| Loại | Do ai tạo | Ai chịu chi phí | Phạm vi |
| --- | --- | --- | --- |
| Voucher sàn | Marketing sàn | Sàn | Mọi shop, hoặc ngành hàng chọn |
| Voucher shop | Shop | Shop | Chỉ sản phẩm shop |
| Voucher vận chuyển | Sàn hoặc shop | Người tạo | Giảm phí ship |
| Flash sale | Sàn mời, shop đăng ký sản phẩm | Shop (giá giảm) và có thể sàn hỗ trợ | Khung giờ, tồn giới hạn |
| Combo / mua kèm | Shop | Shop | Nhóm sản phẩm |
| Mã affiliate | Affiliate hoặc shop | Theo thiết lập | Riêng link |
| Điểm thưởng, hạng thành viên | Sàn | Sàn | Giai đoạn sau |

## Thuộc tính voucher

Mã, loại giảm (phần trăm hoặc số tiền, có trần), đơn tối thiểu, ngày hiệu lực, tổng lượt, lượt trên mỗi tài khoản, phạm vi sản phẩm hoặc ngành, nhóm khách, có cộng dồn với voucher khác không, nguồn ngân sách.

## Quy tắc áp dụng

```mermaid
flowchart TB
  G["Gio hang"] --> V1["Loc voucher hop le: han, pham vi, don toi thieu"]
  V1 --> V2["Ap voucher shop theo tung nhom shop"]
  V2 --> V3["Ap voucher san len tong con lai"]
  V3 --> V4["Ap voucher van chuyen"]
  V4 --> CHK{"Tong >= 0 va het han chua"}
  CHK -- "Dat" --> KQ["Tong thanh toan"]
  CHK -- "Loi" --> ER["Thong bao ma khong ap dung, ly do"]
```

- Thứ tự cố định: shop → sàn → vận chuyển. Giảm không bao giờ làm tổng âm.
- Lượt dùng **trừ khi đặt đơn**, **hoàn lại khi đơn hủy** nếu voucher còn hạn.
- Máy chủ tính lại mọi giảm giá. Số trên trình duyệt chỉ để xem.
- Chống lạm dụng: giới hạn theo tài khoản, thiết bị, SĐT, địa chỉ.
- Không dùng mã mẫu hoặc giảm giá giả trên theme. Khi chưa có voucher thật thì khối voucher ẩn.

## Phân bổ khi hoàn tiền

Đơn có nhiều shop và voucher sàn: phân bổ giảm giá theo tỷ lệ giá trị từng đơn con. Hoàn một đơn con thì hoàn phần giảm tương ứng, không hoàn cả voucher.

## Ngân sách

Voucher sàn có **ngân sách** do tài chính duyệt. Hết ngân sách thì tự dừng. Báo cáo: số lượt dùng, tổng chi, GMV phát sinh, chi phí trên mỗi đơn.
