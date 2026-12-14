# Lộ trình 30/60/90 ngày cho anh Long

Hồ sơ: CTO và builder, vừa vibe code cùng AI vừa code tay. Có nền BA, đang học Kinh tế ở UEH. Mục tiêu: **nắm đủ để duyệt và ra quyết định**, không cần tự viết hết mã. Khoảng 5–7 giờ mỗi tuần.

## Ngày 1–30: "Biết mình đang ở đâu"

| Tuần | Học | Làm ngay trên gzv-suite |
| --- | --- | --- |
| 1 | OWASP Top 10:2025 (đọc phần tóm tắt từng mục). PortSwigger: lab Access control và IDOR | Duyệt P0-1 (backup) và P0-3 (cổng merge). Tự chạy một lần diễn tập khôi phục cùng DevOps |
| 2 | Supabase RLS, Postgres RLS docs. Cheat sheet Multi-Tenant | Đọc 3 policy thật trong `supabase/migrations`. Hỏi đội: hàm nào dùng service role, vì sao |
| 3 | OWASP LLM Top 10 2025, OpenSSF AI Code Assistant guide | Viết "quy tắc duyệt mã AI" 1 trang cho đội (dựa trên [Tầng 1 mục 1.6](./01-nen-tang.md)) |
| 4 | Threat Modeling Manifesto + STRIDE | Vẽ sơ đồ luồng dữ liệu checkout → IPN → fulfil, cùng bot Thanh toán |

## Ngày 31–60: "Đặt luật chơi"

| Tuần | Học | Làm |
| --- | --- | --- |
| 5 | Google SRE: chương SLO + workbook Implementing SLOs | Chốt 3 SLO đầu tiên: storefront, checkout, đăng nhập |
| 6 | NIST SP 800-61r3 (đọc phần tổng quan) | Duyệt tài liệu ứng phó sự cố 1 trang (P1-8) |
| 7 | Luật 91/2025 + NĐ 356/2025 (đọc mục lục, quyền chủ thể, thông báo vi phạm) | Lập danh mục dữ liệu cá nhân gzv-suite đang xử lý. Hẹn pháp chế về thu hộ |
| 8 | AWS SaaS Lens (phần tenant isolation, metering) | Quyết lộ trình giảm service role (P1-5) và kiểu tiền thống nhất (P1-1) |

## Ngày 61–90: "Chuẩn hóa để mở rộng"

| Tuần | Học | Làm |
| --- | --- | --- |
| 9 | NIST AI RMF (core), OWASP Agentic AI threats | Viết chính sách agent: quyền, duyệt, nhật ký, rà soát 30 ngày |
| 10 | Cloudflare Workers limits, Queues, Hyperdrive | Kế hoạch đưa dữ liệu nặng khỏi Supabase (P2-7) |
| 11 | PCI DSS (tổng quan) + Payment Gateway cheat sheet | Duyệt kết quả đối soát thanh toán, quyết mô hình thu hộ |
| 12 | OpenSSF Scorecard, SLSA | Tự chấm lại [scorecard](../01-danh-gia-saas-bao-mat/01-scorecard.md). Mục tiêu: không còn "Rủi ro cao" ở mục 1–4 |

## Thói quen hằng tuần (15 phút)

- Đọc báo cáo CI thật. Hỏi "SHA nào, lệnh nào, bao nhiêu pass".
- Mở `/api/health` và thử một luồng khách thật.
- Hỏi một câu "nếu kẻ xấu làm X thì sao?" cho tính năng mới.

## Gắn với môn học UEH

- **Đánh giá tác động** (VB2-2026): áp phương pháp đánh giá tác động cho DPIA (đánh giá tác động xử lý dữ liệu cá nhân) mà Luật 91/2025 yêu cầu. Đây vừa là bài tập vừa là hồ sơ thật.
- Kinh tế học và quản trị: dùng error budget như một "ngân sách rủi ro" để cân tốc độ ra tính năng với độ ổn định.
