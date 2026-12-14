# 07.2 — Rủi ro

Mức: **Cao / Trung bình / Thấp** = tích khả năng và tác động theo đánh giá hiện tại [Đề xuất]. Mỗi rủi ro cần người phụ trách ghi ở backlog.

## Bảng rủi ro

| # | Rủi ro | Mức | Biện pháp | Chủ |
| --- | --- | --- | --- | --- |
| R1 | **Mô hình dữ liệu cũ `mkt_*` lệch** làm lộ hoặc trộn dữ liệu giữa workspace | Trung bình (giảm từ Cao sau #444, #449 ngày 14/12) | Làm theo [05.3](../05-kien-truc-du-lieu-muc-tieu/03-lo-trinh-chuyen-doi.md). Test cô lập workspace là điều kiện DoD. Không bật kênh người bán cũ | Tech lead |
| R2 | **Nhận tiền hộ (trung gian thanh toán)**, quy định pháp lý | Cao | Tư vấn pháp lý trước GĐ2. Giai đoạn đầu: COD và chuyển khoản trực tiếp có đối soát, chưa giữ số dư lớn. Hợp đồng với đối tác thanh toán có phép | Chủ workspace, pháp chế |
| R3 | **Gian lận người bán** (shop ảo, lừa đảo, rút tiền rồi biến mất) | Cao | KYC, giữ tiền 7 ngày, hạn mức rút shop mới, trùng CCCD/SĐT/ngân hàng, cảnh báo bất thường | Vận hành, tài chính |
| R4 | **Hàng giả, hàng cấm, quảng cáo sai sự thật** (mỹ phẩm, thực phẩm chức năng) | Cao | Kiểm duyệt trước khi hiển thị, chứng nhận bắt buộc, Mall có hợp đồng ủy quyền, cam kết hoàn gấp bội, báo cáo nhanh | Pháp chế |
| R5 | **Rò rỉ dữ liệu cá nhân** (buyer, giấy tờ, ngân hàng) | Cao | Phân quyền theo [02](../02-vai-tro-phan-quyen/02-ma-tran-phan-quyen.md), che dữ liệu, mã hóa, nhật ký truy cập, rà soát định kỳ, tuân thủ quy định bảo vệ dữ liệu cá nhân | Tech lead, hạ tầng |
| R6 | **Lỗ hổng phân quyền** (nhân viên shop xem giá vốn hoặc rút tiền) | Cao | Kiểm ở máy chủ, lọc trường trả về, test trái quyền, hai người duyệt thay đổi quyền | QA, tech lead |
| R7 | **Bảo mật chuỗi cung ứng mã nguồn**: sự cố kho GitHub, lộ bí mật | Cao | Đổi mọi khóa, bật khóa cứng 2FA, ký commit, khóa nhánh chính, theo dõi audit log. Dài hạn: kho git tự lưu (Forgejo, GitLab CE) sau Cloudflare Access. Giao nhóm bảo mật và hạ tầng | Hạ tầng |
| R8 | **Cold start**: sàn trống người bán và người mua | Cao | Chiến dịch tuyển shop chủ lực, ưu đãi phí đầu, ngành hẹp trước (ví dụ mỹ phẩm), hợp tác affiliate, không mở rộng ngành khi chưa đạt mật độ | Ngành hàng, marketing |
| R9 | **Hoàn tiền, nợ** khi shop rút trước rồi có khiếu nại | Trung bình | Giữ tiền, ghi nợ, trừ đơn sau, chặn rút khi nợ, điều khoản rõ | Tài chính |
| R10 | **Giao hàng và COD**: bom hàng, thất lạc, đối soát chậm | Trung bình | Hãng có SLA, giới hạn COD, danh sách đen, bảo hiểm hàng giá trị cao | Logistics |
| R11 | **Quá tải kỹ thuật** (tìm kiếm, ảnh, đơn cao điểm) | Trung bình | Chỉ mục, cache, CDN, kiểm thử tải trước chiến dịch, giám sát, dịch vụ tìm kiếm riêng khi cần | Tech lead |
| R12 | **Đội nhỏ gánh phạm vi rộng** | Cao | Làm theo giai đoạn, cắt phạm vi, chỉ làm sâu một ngành trước | Chủ sản phẩm |
| R13 | **Bộ chỉnh sửa theme khó dùng trên mobile**, sửa theme làm vỡ trang | Trung bình | SAN-12. Giữ `data-edit-id` ổn định, xem trước, khôi phục bản | S6 |
| R14 | **Dữ liệu mẫu giả** làm sai lệch cảm nhận (tiền cứng, đánh giá giả) | Trung bình | Quét theme tìm dữ liệu cứng, nhãn demo, không để lên live | QA |
| R15 | **Sao chép giao diện hoặc thương hiệu** sàn khác | Trung bình | Thiết kế riêng, chỉ học mô hình, rà soát pháp lý hình ảnh và thương hiệu | Thiết kế |
| R16 | **Phụ thuộc nhà cung cấp** (Cloudflare, Supabase, hãng ship, đối tác thanh toán) | Trung bình | Lớp tích hợp thay thế được, sao lưu, kiểm tra sức khỏe, kế hoạch khẩn cấp | Hạ tầng |
| R17 | **Thông tin ngoài phạm vi kiểm chứng** (số liệu chưa đo) | Trung bình | Mọi số [Đề xuất] hiệu chỉnh bằng dữ liệu pilot, ghi nhãn rõ | BA |
| R18 | **Thuế và hóa đơn** (người bán nhỏ, hóa đơn phí sàn, thuế thu nhập) | Trung bình | Tư vấn thuế, xuất hóa đơn phí sàn, hỗ trợ khai báo theo quy định hiện hành | Tài chính |
| R19 | **Livestream và nội dung** vi phạm | Trung bình | Duyệt affiliate, báo cáo, quyền cắt, lưu bằng chứng | Marketing, pháp chế |
| R20 | **Mất dữ liệu do thao tác sai** (xóa, migration) | Trung bình | Sao lưu trước thay đổi, migration chỉ thêm, quy trình xóa hai người, đường quay lui | Hạ tầng |

## Ma trận (tóm tắt)

```mermaid
quadrantChart
  title Rui ro: kha nang va tac dong
  x-axis "Kha nang thap" --> "Kha nang cao"
  y-axis "Tac dong thap" --> "Tac dong cao"
  quadrant-1 "Uu tien cao"
  quadrant-2 "Theo doi sat"
  quadrant-3 "Chap nhan"
  quadrant-4 "Giam thieu"
  "R1 mo hinh du lieu": [0.8, 0.9]
  "R2 tien ho": [0.55, 0.95]
  "R3 gian lan shop": [0.75, 0.8]
  "R4 hang gia": [0.7, 0.85]
  "R6 phan quyen": [0.5, 0.85]
  "R8 cold start": [0.85, 0.7]
  "R11 qua tai": [0.4, 0.5]
  "R14 du lieu gia": [0.5, 0.35]
```

## Rủi ro thực hiện ngay (cập nhật 2026-12-14)

Đã xử lý trong ngày: mô hình dữ liệu lệch (R1, nay sàn theo `mkt_marketplaces` và shop có mã riêng), `/portal` 404, shop mẫu và test lẫn vào tab Tài khoản web (đã xóa, tab chỉ thấy shop của workspace mình).

Còn mở:

1. Giao diện mới **chưa kiểm bằng trình duyệt thật**. E2E 39/39 mới qua HTTP và DB.
2. Theme thiếu form đăng ký đối tác, trang sản phẩm người bán, trang nhân viên shop.
3. Theme `gzv-market` dùng chung cho dev-store (chế độ sàn) và store.gzv.one (một shop): mọi sửa theme phải kiểm hồi quy cả hai.
4. Cột cũ `mkt_sellers.tenant_id` còn tồn tại, cần gỡ dần bằng PR riêng khi không còn mã dùng.
5. Bộ chỉnh sửa Nâng cao khó dùng trên điện thoại.
6. Sự cố kho GitHub: đã chuyển cho nhóm bảo mật và hạ tầng, nằm ngoài phạm vi mảng sàn nhưng ảnh hưởng toàn bộ kế hoạch phát hành.

## Rà soát

Rủi ro xem lại mỗi sprint review, tổng rà mỗi quý. Rủi ro mới ghi vào bảng trên với chủ và hạn.
