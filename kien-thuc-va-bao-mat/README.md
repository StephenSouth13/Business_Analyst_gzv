# Kiến thức, bảo mật và vận hành SaaS cho đội GZV

Bộ tài liệu gồm 3 phần:

1. **Đánh giá cấu trúc SaaS và bảo mật của gzv-suite** (đọc mã thật).
2. **Lộ trình kiến thức**, từ nền tảng tới từng ngành.
3. **Thư viện theo vai trò** cho cả đội.

Viết ngày **2026-12-14** theo yêu cầu của anh Long (quachthanhlong.com).

Phạm vi kiểm tra:

- Mã nguồn đọc ở `StephenSouth13/gzv-suite`, nhánh `main`, commit **`96dd232e`** (2026-12-14 10:09 ICT).
- Header HTTP và `/api/health` kiểm trực tiếp trên `webservice.gzv.one`. Lúc kiểm, health trả release `e5700bb77dfc`.
- Trạng thái repo (branch protection, Dependabot, secret scanning, lịch sử workflow) đọc qua GitHub API.

Bot **không** truy cập được database production của gzv-suite. Mọi kết luận về dữ liệu live đều ghi **chưa kiểm được**.

## Nhãn dùng trong bộ này

| Nhãn | Nghĩa |
| --- | --- |
| **[Đã kiểm]** | Đã thấy trong mã, trên GitHub API hoặc qua HTTP live ngày 14/12/2026 |
| **[Từ PR]** | Lấy từ mô tả PR hoặc ADR. Chưa tái hiện độc lập |
| **[Chưa kiểm được]** | Thiếu quyền hoặc thiếu công cụ. Cần người có quyền xác nhận |
| **[Đề xuất]** | Khuyến nghị, chưa ai duyệt |

## Mục lục

| Thư mục / file | Nội dung |
| --- | --- |
| [01-danh-gia-saas-bao-mat/01-scorecard.md](./01-danh-gia-saas-bao-mat/01-scorecard.md) | Bảng chấm 14 mảng (Tốt / Tạm / Rủi ro cao), kèm bằng chứng |
| [01-danh-gia-saas-bao-mat/02-danh-sach-sua.md](./01-danh-gia-saas-bao-mat/02-danh-sach-sua.md) | Danh sách sửa P0 / P1 / P2, có cỡ việc (nhỏ / vừa / lớn) |
| [01-danh-gia-saas-bao-mat/03-chua-kiem-duoc.md](./01-danh-gia-saas-bao-mat/03-chua-kiem-duoc.md) | Những gì chưa xác minh được và cách xác minh |
| [02-lo-trinh-kien-thuc/01-nen-tang.md](./02-lo-trinh-kien-thuc/01-nen-tang.md) | Tầng 1: bảo mật web, STRIDE, xác thực, mật mã, Postgres/RLS, SDLC an toàn khi code cùng AI |
| [02-lo-trinh-kien-thuc/02-kien-truc-saas.md](./02-lo-trinh-kien-thuc/02-kien-truc-saas.md) | Tầng 2: đa tenant, billing, SLO, quan sát hệ thống, DR, tuân thủ pháp luật Việt Nam, PCI DSS |
| [02-lo-trinh-kien-thuc/03-thoi-dai-ai.md](./02-lo-trinh-kien-thuc/03-thoi-dai-ai.md) | Tầng 3: bảo mật LLM, quản trị agent, con người trong vòng lặp |
| [02-lo-trinh-kien-thuc/04-theo-nganh.md](./02-lo-trinh-kien-thuc/04-theo-nganh.md) | Tầng 4: F&B, bán lẻ và TMĐT, giáo dục, sự kiện và vé, lưu trú |
| [02-lo-trinh-kien-thuc/05-lo-trinh-30-60-90-anh-long.md](./02-lo-trinh-kien-thuc/05-lo-trinh-30-60-90-anh-long.md) | Lộ trình 30/60/90 ngày riêng cho anh Long (CTO, builder, BA, sinh viên UEH) |
| [03-thu-vien-theo-vai-tro/README.md](./03-thu-vien-theo-vai-tro/README.md) | 12 vai trò: UI/UX, Frontend, Backend, Solution Architect, BA, QA, DevOps/SRE, Security, PM, Data/AI, CSKH/Sales, FDE (kỹ sư triển khai tại khách) |
| [04-nguon-tham-khao.md](./04-nguon-tham-khao.md) | Danh sách link đã kiểm mở được ngày 14/12/2026 |

## Đọc theo thứ tự

- **Anh Long:** 01 → 02/05 → 03/04-solution-architect → 03/08-security.
- **Thành viên mới:** README này → [03-thu-vien-theo-vai-tro/README.md](./03-thu-vien-theo-vai-tro/README.md) → file vai trò của mình → [02-lo-trinh-kien-thuc/01-nen-tang.md](./02-lo-trinh-kien-thuc/01-nen-tang.md).

## Quy tắc giữ tài liệu

Theo [Business_Analyst/12-quy-tac-bao-tri-tai-lieu.md](../Business_Analyst/12-quy-tac-bao-tri-tai-lieu.md):

- Không dán khóa, chuỗi kết nối hay nội dung `.env`.
- Không ghi "đã deploy" hoặc "đã áp migration" khi chưa kiểm.
- Đường dẫn file trong bộ này là đường dẫn trong repo `gzv-suite` ở commit `96dd232e`. Khi mã đổi, sửa tài liệu trong cùng PR hoặc ghi ngày rà lại.
- Lần rà sau thêm một dòng ngày bên dưới.

| Ngày | Commit gzv-suite | Ghi chú |
| --- | --- | --- |
| 2026-12-14 | `96dd232e` | Bản đầu |
| 2026-12-14 | `96dd232e` | Thêm vai trò 12: FDE (Forward Deployed Engineer), theo video https://www.youtube.com/watch?v=1auRP7Q3NN4 (đọc phụ đề) |
