# 04.4 — Đối soát và rút tiền

## Nguyên tắc

1. **Sổ cái kép (ledger):** mọi khoản tiền là bút toán ghi nợ và có, không sửa, chỉ thêm bút toán điều chỉnh.
2. Tiền hàng không thuộc shop cho tới khi **đơn con hoàn tất kỳ giữ**.
3. Mỗi đơn con có **bảng phân rã**: tiền hàng, giảm giá shop, giảm giá sàn, hoa hồng, phí thanh toán, phí vận chuyển shop chịu, hoàn, phạt.

## Dòng tiền

```mermaid
flowchart LR
  B["Buyer tra tien"] --> T["Tai khoan trung gian cua nha van hanh"]
  T --> L["So cai"]
  L --> CD["Cho doi soat"]
  CD -->|"Qua han doi tra"| KR["Co the rut"]
  KR -->|"Yeu cau rut"| DR["Duyet rut tien"]
  DR --> SHB["Ngan hang shop"]
  L --> HH["Hoa hong va phi: doanh thu nha van hanh"]
  KR --> GU["Giu lai: khieu nai, phat, no hoan"]
```

## Chu kỳ

| Bước | Mô tả | Mặc định [Đề xuất] |
| --- | --- | --- |
| Ghi nhận | Khi đơn con **giao thành công** | |
| Giữ | Bắt đầu thời hạn đổi trả | 7 ngày sau giao |
| Chốt kỳ | Gom các đơn hết hạn giữ | Hàng tuần |
| Có thể rút | Số dư sau kỳ chốt, trừ phạt và hoàn | |
| Rút tiền | Shop yêu cầu, tài chính duyệt, chuyển khoản | Tối thiểu 200.000 đ, xử lý trong 2 ngày làm việc |
| COD | Tiền thu hộ về qua hãng. Chỉ coi là đã nhận khi hãng đối soát chuyển về sàn | Trễ hơn VietQR vài ngày |

## Trường hợp đặc biệt

| Tình huống | Xử lý |
| --- | --- |
| Hoàn tiền sau khi shop đã rút | Ghi **nợ** cho shop, trừ vào đơn tiếp theo hoặc yêu cầu nộp lại |
| Shop bị khóa | Giữ số dư theo điều khoản cho đến khi hết khiếu nại |
| Đổi tài khoản ngân hàng | OTP, giữ rút 24 giờ, báo mọi thành viên cấp Quản lý tổng |
| Lệch giữa hãng và sàn | Hàng đợi sai lệch, tài chính xử lý, có trần tự động cho lệch nhỏ |
| Affiliate | Hoa hồng ghi sổ riêng, chi sau khi đơn hết thời hạn đổi trả |

## Báo cáo

Sao kê theo shop, theo kỳ, theo đơn. Xuất file. Hóa đơn phí sàn gửi cho shop. Báo cáo cho nhà vận hành: số dư giữ hộ, số phải trả, doanh thu thật.

## Kiểm soát nội bộ

- Hai người: người tạo lệnh chi và người duyệt phải khác nhau [Đề xuất].
- Hạn mức duyệt theo vai trò. Lệnh lớn cần chủ workspace.
- Mỗi bước vào nhật ký. `/admin` thấy tổng số phải trả toàn workspace và cảnh báo bất thường.
- **Giai đoạn đầu không tự chuyển tiền bằng API ngân hàng.** Xuất file, duyệt tay, ghi kết quả. Tự động hóa sau khi quy trình ổn.
