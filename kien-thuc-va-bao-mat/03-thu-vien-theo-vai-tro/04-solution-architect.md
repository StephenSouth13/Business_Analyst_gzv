# Solution Architect

## 1. Vai trò ở GZV

Giữ `docs/ARCHITECTURE.md` đúng và sống. Quyết định chỗ đặt mã:

- Edge (Worker)
- Core (Supabase)
- `gzv-guard` (Rust, định hướng)
- `gzv-worker` (Go)

Duyệt ADR và giữ các ràng buộc cứng:

- Supabase gói Free, không nâng.
- Worker dưới 7 MB.
- Một editor.
- Một kho commerce.

## 2. Kiến thức phải nắm

- Kiến trúc SaaS đa tenant (pool, bridge, silo), noisy neighbor, hạn mức theo gói.
- Mô hình C4 để vẽ hệ thống. ADR để ghi quyết định.
- Mẫu phân tán: saga, outbox, idempotency, retry có backoff, circuit breaker.
- Giới hạn nền tảng: Cloudflare Workers, Queues, Durable Objects, Hyperdrive. Supabase (kết nối, compute gói Free).
- Bảo mật kiến trúc:
  - Phòng thủ nhiều lớp (RLS vẫn bật kể cả khi có `gzv-guard`).
  - Ranh giới tin cậy.
  - Threat model.
- Chi phí và khả năng mở rộng: tách dữ liệu nóng và lạnh, đưa dữ liệu nặng sang R2.

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Kiến trúc chuẩn (đã duyệt 11/12/2026) | `docs/ARCHITECTURE.md` (4 tầng, Medusa-inspired, ngân sách bundle, QA gates) |
| Luật làm việc | `AGENTS.md` |
| ADR | `docs/decisions/ADR-001-workspace-model.md` … `ADR-005-system-guide-and-extension.md`, `docs/payments/ADR-007-payments-tax.md` |
| Migration nháp chờ duyệt | `docs/decisions/*.DRAFT.sql` (payments_core, tax_einvoice, tenant_payout_ledger, ai_platform_agent…) |
| Sơ đồ | `docs/diagrams/`, `Business_Analyst/diagrams/c4.md` (repo này) |
| Audit cũ | `docs/audit/00-state.md` … `09-final-remediation-summary.md` |
| Ngân sách bundle | `docs/ARCHITECTURE.md` §5, `vite.config.ts` |
| Dịch vụ | `services/gzv-worker`, `services/gzv-live-chat` |

## 4. Trách nhiệm bảo mật

- Chịu trách nhiệm cuối (A) cho cô lập tenant và toàn vẹn tiền ở mức thiết kế.
- Mọi ADR có mục "mối đe dọa" theo STRIDE và "dữ liệu cá nhân nào bị chạm".
- Quyết lộ trình **giảm service role** (P1-5) và **kiểu tiền thống nhất** (P1-1).
- Định nghĩa cổng merge tối thiểu khi không có CI tự động (P0-3).
- Đặt RPO và RTO, duyệt kiến trúc backup mới (P0-1).

## 5. Lỗi kiến trúc thường gặp trong mã của ta

- **Ba quy ước đơn vị tiền** cùng tồn tại (#458). Nguyên nhân: không có quyết định kiến trúc sớm về kiểu tiền.
- **Hai nguồn sự thật** cho tài khoản ngân hàng: `global:store.vietqr.*`, `customer_payment_accounts`, `billing_bank_accounts` (ADR-007 §2 mục 11).
- **Hai thiết kế chồng nhau** trong 2 PR cùng ngày (#457 và #461 về chế độ thu tiền). Cần một ADR chốt trước khi code.
- **Backup phụ thuộc một dịch vụ** (GitHub Actions). Nó chết theo billing.
- **Service role là mặc định** thay vì ngoại lệ.

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Đọc hết `docs/ARCHITECTURE.md`, ADR, `docs/audit/`.
  - Vẽ C4 mức 2 cho luồng tiền.
  - Học AWS SaaS Lens và Azure multitenant guide.
- **60 ngày:**
  - Viết ADR-008 "Kiểu tiền và đơn vị".
  - Viết ADR-009 "Service role chỉ cho webhook, cron, admin".
  - Thiết kế lịch backup không phụ thuộc GitHub.
- **90 ngày:**
  - Kế hoạch đưa dữ liệu nặng khỏi Supabase (P2-7).
  - Tiêu chí bật `gzv-guard`.
  - SLO cho 3 luồng chính.

## 7. Tài liệu (đã kiểm link)

- https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html
- https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview
- https://c4model.com/
- https://martinfowler.com/articles/patterns-of-distributed-systems/
- https://martinfowler.com/articles/microservices.html
- https://microservices.io/patterns/data/saga.html
- https://12factor.net/
- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/queues/
- https://developers.cloudflare.com/hyperdrive/
- https://supabase.com/docs/guides/deployment/going-into-prod
- https://www.threatmodelingmanifesto.org/
- https://sre.google/workbook/implementing-slos/
- https://roadmap.sh/software-architect
