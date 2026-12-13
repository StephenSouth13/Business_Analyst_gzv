# 01.2 — Mô hình doanh thu

Mọi tỷ lệ và mức phí ở đây là **[Đề xuất]**, dùng để dựng chức năng cấu hình được. Chủ sản phẩm chốt con số trước khi bật thu thật. Phần mềm phải để các mức này **cấu hình theo workspace**, không hằng số trong mã.

## Hai chủ thể thu tiền

| Chủ thể | Thu từ ai | Khoản |
| --- | --- | --- |
| **GZV (nền tảng)** | Chủ workspace | Phí gói workspace, add-on (AI, n8n, tên miền, dung lượng) |
| **Chủ workspace (nhà vận hành sàn)** | Người bán, affiliate (qua chi phí), người mua (phí dịch vụ nếu có) | Phí gói shop, hoa hồng, quảng cáo, phí Mall, phí dịch vụ |

GZV không thu trên GMV của sàn nếu chủ workspace chỉ trả phí gói. Mô hình chia sẻ doanh thu theo GMV là lựa chọn gói cao, ghi riêng trong hợp đồng.

## Nguồn thu của nhà vận hành sàn

| # | Nguồn | Cách tính [Đề xuất] | Ghi chú |
| --- | --- | --- | --- |
| 1 | **Phí gói shop** | Gói Cơ bản miễn phí trong giai đoạn kích hoạt. Gói Pro theo tháng cho hạn mức SKU, nhân viên, kho, API Google Sheet | Giới hạn hiển thị rõ ở trang gói |
| 2 | **Hoa hồng đơn hàng** | % trên giá trị hàng đã giao thành công, theo **ngành hàng** (mỹ phẩm, thời trang, gia dụng...). Khung 2–8 % | Không tính trên đơn hủy, hoàn. Tính khi đơn chốt đối soát |
| 3 | **Phí giao dịch thanh toán** | Phần trăm nhỏ hoặc cố định cho VietQR đối soát tự động. COD: phí xử lý thu hộ | Chuyển nguyên giá vốn của đối tác thanh toán, cộng biên nhỏ |
| 4 | **Quảng cáo trong sàn** | Đặt thầu vị trí: sản phẩm nổi bật, đầu danh mục, banner shop. Trả theo lượt bấm (CPC) hoặc theo ngày | Số dư quảng cáo nạp trước, trừ dần |
| 5 | **Phí Shop Mall / chính hãng** | Phí xác minh một lần cộng phí duy trì theo năm, kèm hợp đồng ủy quyền thương hiệu | Cam kết hoàn tiền gấp bội nếu hàng giả (xem [rủi ro](../07-kpi-rui-ro/02-rui-ro.md)) |
| 6 | **Phí dịch vụ vận hành** | Kho và đóng gói hộ (fulfillment) qua đối tác. Phí chụp ảnh, nhập liệu SKU hộ | Chỉ khi có đối tác ký hợp đồng |
| 7 | **Phí rút tiền nhanh** | Rút trong ngày có phí. Rút theo chu kỳ thường miễn phí | Khung cố định hoặc phần trăm nhỏ |
| 8 | **Phí vi phạm** | Phạt tỷ lệ hủy đơn cao, giao trễ, hàng sai mô tả. Trừ vào số dư chờ đối soát | Chính sách công khai, có kháng nghị |

## Chi phí của người bán (để thấy tổng gánh)

```mermaid
flowchart LR
  G["Gia ban khach tra"] --> H["Hoa hong ngành hàng"]
  G --> TT["Phi thanh toan"]
  G --> VC["Phi van chuyen shop chiu neu co"]
  G --> VCH["Chi phi voucher shop tai tro"]
  G --> AD["Quang cao da dung"]
  G --> NET["Tien shop nhan sau doi soat"]
```

## Doanh thu của nền tảng GZV từ sàn

| Khoản | Mô tả |
| --- | --- |
| Gói workspace | Theo bậc. Sàn nhiều shop thuộc bậc có module sàn |
| Add-on AI | Trợ lý, quét và dựng theme, hạn mức token |
| Add-on tự động hóa (n8n-style) | Bậc cao. Workflow, nối API, webhook |
| Add-on tên miền và Mall | Tên miền riêng, chứng thư, CDN |
| Dung lượng | Ảnh, video, livestream lưu trữ |

## Mô hình tài chính tối thiểu cần dựng trong sản phẩm

- Bảng giá và hoa hồng **theo workspace, theo ngành hàng, theo hạng shop**, có hiệu lực từ ngày, có lịch sử.
- Sổ cái (ledger) hai bút toán cho mọi khoản: tiền hàng, hoa hồng, phí, hoàn, rút. Chi tiết ở [04.4](../04-luong-nghiep-vu/04-doi-soat-va-rut-tien.md).
- Báo cáo doanh thu nhà vận hành: GMV, take rate, doanh thu quảng cáo, chi phí voucher tự tài trợ.

## Công thức theo dõi

- **GMV** = tổng giá trị hàng đặt thành công trong kỳ.
- **Take rate** = (hoa hồng + phí + quảng cáo) ÷ GMV.
- **Doanh thu ròng nhà vận hành** = take rate × GMV − chi phí voucher sàn tài trợ − chi phí đối tác − hoàn tiền sàn chịu.

Điểm hòa vốn pilot: xem [KPI](../07-kpi-rui-ro/01-kpi.md).
