# 07.1 — KPI

Mục tiêu là **[Đề xuất]**, đặt để đo pilot và hiệu chỉnh sau khi có dữ liệu thật. Không dùng làm cam kết.

## Cây chỉ số

```mermaid
flowchart TB
  GMV["GMV"] --> CUNG["Cung: shop va san pham"]
  GMV --> CAU["Cau: nguoi mua va don"]
  GMV --> CL["Chat luong: giao dung, it khieu nai"]
  CUNG --> A1["Shop hoat dong, SKU"]
  CAU --> A2["Truy cap, chuyen doi, don"]
  CL --> A3["Hoan thanh, doi tra, danh gia"]
  GMV --> TR["Take rate"]
  TR --> REV["Doanh thu nha van hanh"]
```

## KPI kinh doanh

| Nhóm | Chỉ số | Cách tính | Mục tiêu pilot (3 tháng đầu mở thật) |
| --- | --- | --- | --- |
| Cung | Shop được duyệt | Số shop trạng thái đã duyệt | ≥ 20 |
| | Shop hoạt động | Shop có ≥ 1 đơn trong 30 ngày ÷ shop duyệt | ≥ 40 % |
| | Sản phẩm đang bán | SKU đã duyệt và còn tồn | ≥ 500 |
| Cầu | Người mua đăng ký | Tài khoản buyer | ≥ 1.000 |
| | Tỷ lệ chuyển đổi | Đơn ÷ phiên truy cập | ≥ 1,0 % |
| | Đơn hàng | Đơn con thành công | ≥ 300/tháng |
| Giá trị | GMV | Tổng tiền hàng đã giao | Theo kế hoạch tài chính của chủ workspace |
| | Giá trị đơn trung bình | GMV ÷ đơn | Theo ngành |
| | Take rate | (Hoa hồng + phí + quảng cáo) ÷ GMV | 4–8 % |
| Giữ chân | Buyer mua lần 2 trong 60 ngày | | ≥ 15 % |
| Tăng trưởng | Doanh thu affiliate | GMV từ ref | ≥ 10 % GMV (sau GĐ3) |

## KPI vận hành

| Chỉ số | Mục tiêu |
| --- | --- |
| Thời gian duyệt người bán (trung vị) | ≤ 2 ngày làm việc |
| Thời gian duyệt sản phẩm | ≤ 1 ngày làm việc |
| Giao đúng hạn | ≥ 95 % |
| Tỷ lệ hủy do shop | ≤ 3 % |
| Tỷ lệ đổi trả và hoàn tiền | ≤ 5 % GMV |
| Khiếu nại xử lý đúng SLA | ≥ 95 % |
| Phản hồi chat đầu tiên của CSKH | ≤ 5 phút giờ hành chính |
| Đối soát lệch (số tiền chưa khớp) | ≤ 0,1 % giá trị |
| Rút tiền xử lý đúng hạn | ≥ 98 % |

## KPI sản phẩm và kỹ thuật

| Chỉ số | Mục tiêu |
| --- | --- |
| Tính sẵn sàng của dev-store (đo bằng kiểm tra mỗi phút) | ≥ 99,5 % |
| Thời gian tải trang chủ trên 4G (LCP) | ≤ 2,5 s |
| Lỗi 404/500 trên trang công khai | 0 trên các đường dẫn trong sitemap |
| Story Done có bằng chứng chạy thật | 100 % |
| Lỗi nghiêm trọng thoát ra sản xuất mỗi sprint | 0 |
| Thời gian từ merge tới chạy thật | ≤ 1 ngày |
| Tỷ lệ lệnh nhạy cảm có nhật ký | 100 % |
| Trang sàn sửa được trong bộ chỉnh sửa | 100 % trang trong sitemap |

## KPI theo vai trò

| Vai trò | Chỉ số |
| --- | --- |
| Phát triển nhà bán | Shop kích hoạt (có đơn đầu) trong 14 ngày sau duyệt ≥ 50 % |
| Ngành hàng | Số shop và SKU mỗi ngành, tỷ lệ ngành có ≥ 5 shop |
| Marketing | Chi phí mỗi đơn mới, ROI voucher |
| CSKH | CSAT ≥ 4,2/5, tỷ lệ khiếu nại tái mở ≤ 10 % |
| Tài chính | Đóng kỳ đúng hạn, lệch bằng 0 |
| Pháp chế | Sản phẩm vi phạm gỡ trong 24 giờ kể từ báo cáo |

## Nhịp báo cáo

Hằng ngày: đơn, khiếu nại, rút tiền chờ. Hằng tuần: tất cả KPI trong sprint review. Hằng tháng: tài chính và take rate. Báo cáo lên dashboard `/workspace` (và `/admin` theo từng workspace). Dashboard theo domain thuộc phần hoãn.
