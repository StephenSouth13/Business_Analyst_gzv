# 06.2 — Agile / Scrum cho sàn

Khớp với [09 — Definition of Ready/Done](../../Business_Analyst/09-definition-of-ready-done.md) và [10 — Nghi thức sprint](../../Business_Analyst/10-mau-nghi-thuc-sprint.md) của bộ BA. Phần dưới bổ sung cho riêng sàn.

## Cấu trúc squad

| Squad | Phạm vi | Thành viên [Đề xuất, pilot → scale] |
| --- | --- | --- |
| **S1 Danh tính và Seller Centre** | Tài khoản web, vai trò, shop, thành viên, đăng ký và duyệt | 1–2 dev + QA chung → 4 dev, 1 QA |
| **S2 Catalog và Tìm kiếm** | Danh mục, sản phẩm, SKU, duyệt, tìm kiếm, trang sản phẩm | 1 dev → 4 dev |
| **S3 Mua hàng và Thanh toán** | Giỏ, thanh toán COD và VietQR, voucher, đơn, vận chuyển | 1–2 dev → 5 dev |
| **S4 Tài chính** | Sổ cái, đối soát, rút tiền, hoàn tiền | 1 dev → 3 dev |
| **S5 Tăng trưởng** | Affiliate, quảng cáo, livestream, flash sale | pilot chưa lập → 3 dev |
| **S6 Nền tảng và Theme** | `/admin`, nhật ký, bộ chỉnh sửa, trang lỗi, hiệu năng, bảo mật | 1 dev + hạ tầng → 3 dev |

Pilot: gộp S1+S2, S3+S4, S5 và S6 để 2 squad nhỏ làm trước. Scale: mỗi squad 5–8 người gồm dev, QA, một thiết kế.

## Nhịp

| Mục | Quy ước |
| --- | --- |
| **Sprint** | **2 tuần**. Bắt đầu thứ Hai, kết thúc thứ Sáu tuần sau |
| Sprint planning | Thứ Hai đầu sprint, tối đa 2 giờ. Mục tiêu sprint là một câu |
| Daily | 15 phút. Ba câu hỏi: hôm qua, hôm nay, vướng gì |
| Backlog refinement | Giữa sprint, 1 giờ. Chỉ lấy story đủ **Definition of Ready** |
| Sprint review | Thứ Sáu cuối sprint, **demo trên dev-store**, không demo trên máy cá nhân |
| Sprint retrospective | Sau review, 45 phút. Mỗi retro ra tối đa 3 cải tiến có người chịu |
| Release | Cuối sprint khi review đạt. Hotfix ngoài nhịp có quy trình riêng |
| Kế hoạch quý | Roadmap theo [giai đoạn](./04-lo-trinh-giai-doan.md), điều chỉnh mỗi quý |

## Vai trò Scrum

| Vai trò | Ai |
| --- | --- |
| Product owner | Chủ sản phẩm (Long) hoặc người được giao theo mảng |
| Scrum master | Một thành viên luân phiên hoặc BA, không kiêm tech lead |
| Đội phát triển | Dev, QA, thiết kế của squad |
| Stakeholder | Vận hành sàn, tài chính, pháp chế, CSKH. Tham gia review |

## Definition of Ready (thêm cho sàn)

Cộng với DoR chung, story sàn cần:

- Ghi rõ **vai trò** nào dùng (Buyer, Seller cấp nào, Affiliate, Đối tác, nhân sự workspace, admin).
- Ghi rõ quyền (khóa quyền) và dữ liệu nhạy cảm nào chạm tới.
- Có wireframe hoặc mô tả trang trong [03](../03-sitemap-giao-dien/01-sitemap-tong.md) nếu có giao diện.
- Nêu ảnh hưởng tới tiền hoặc tồn nếu có, kèm cách quay lui.

## Definition of Done (thêm cho sàn)

Cộng với DoD chung, story sàn **chỉ Done** khi:

1. Mã có kiểm thử đơn vị cho quy tắc nghiệp vụ, kiểm thử tích hợp cho luồng.
2. **Chạy thật trên dev-store** theo kịch bản, có bằng chứng (ảnh, video, log). Không chấp nhận "đã làm theo mã".
3. Phân quyền kiểm ở máy chủ: có test truy cập trái quyền bị từ chối, có test cô lập workspace.
4. Mọi thao tác nhạy cảm vào **nhật ký kiểm toán**, và `/admin` đọc được (view tổng hợp).
5. Migration **chỉ thêm**, có kế hoạch quay lui.
6. Trang mới là **theme sửa được**: mọi phần tử có `data-edit-id`, mở được ở chế độ Dễ dùng và Nâng cao, có trạng thái rỗng, đang tải, lỗi, đã kiểm trên điện thoại.
7. Không còn dữ liệu mẫu cứng (tiền, hãng vận chuyển, đánh giá giả) trên giao diện.
8. Tài liệu bộ này cập nhật (nhãn, ngày).
9. Đơn thử khi kiểm thử **được hủy** hoặc đánh dấu rõ, không để dữ liệu rác trên sàn.
10. PR được review. Kiểm thử chạy cục bộ nếu CI không dùng được. Không merge khi chưa có duyệt của người có thẩm quyền.

## Quản lý thay đổi

- Mọi thay đổi vào nhánh chính qua PR. Không đẩy trực tiếp, không force-push (riêng kho tài liệu này được chủ sở hữu cho đẩy thẳng).
- Thay đổi chạm tiền, quyền, dữ liệu khách: hai người xem xét, ghi chú rủi ro và quay lui trong PR.
- Phát hành có bản sao lưu và đường quay lui. Triển khai tự động chỉ khi kiểm tra sức khỏe sau triển khai đạt, nếu không tự quay lại.

## Chỉ số của đội

Velocity tham khảo, không dùng để so sánh squad. Theo dõi **tỷ lệ story Done có bằng chứng chạy thật**, **số lỗi thoát ra sản xuất mỗi sprint**, **thời gian từ merge tới chạy thật** (lead time).
