# 01 — Bảng chấm cấu trúc SaaS và bảo mật gzv-suite

Ngày 2026-12-14, commit `96dd232e`.

Chuẩn đối chiếu:

- OWASP ASVS 5.0 mức L2
- OWASP Top 10:2025 (có so với bản 2021)
- OWASP API Security Top 10:2023
- OWASP Top 10 for LLM Applications 2025
- Thực hành đa tenant của Supabase, Cloudflare và AWS SaaS Lens

Mức chấm:

- **Tốt:** đạt chuẩn, chỉ cần giữ.
- **Tạm:** có nền nhưng còn lỗ, sửa theo kế hoạch.
- **Rủi ro cao:** có thể mất tiền, mất dữ liệu hoặc lộ dữ liệu. Sửa ngay.

## Trả lời ngắn câu hỏi "cấu trúc SaaS của chúng ta ổn chứ?"

**Kiến trúc định hướng thì đúng hướng.** Các điểm đúng:

- Một sản phẩm đa tenant.
- Supabase là nguồn sự thật duy nhất, có RLS.
- Cloudflare Worker ở edge, file trên R2.
- Tính năng mới đi sau cờ, mặc định ẩn.
- Có ADR, có ngân sách bundle.
- Quy tắc ghi rõ trong `AGENTS.md` và `docs/ARCHITECTURE.md`.

Với một nền tảng phần lớn viết bằng vibe code, phần khung này **tốt hơn mức thường gặp**.

**Phần vận hành và kỷ luật kiểm soát thì chưa đạt chuẩn SaaS đang có khách trả tiền.** 5 điểm yếu lớn:

1. Backup ngoài Supabase đã dừng 7 ngày.
2. Không còn cổng kiểm tự động nào trước khi merge.
3. Thanh toán có chuỗi lỗi cùng một gốc: đơn vị tiền và idempotency.
4. Đang không có công cụ nào cảnh báo lỗ hổng thư viện hay bí mật lộ.
5. Hầu hết mã server dùng service role, nên RLS không còn là lớp chặn thật ở phía app.

Các lỗi tìm thấy hôm nay (#458–#467) không phải lỗi lẻ. Chúng lặp lại các mẫu dưới đây, và mẫu nào cũng đến từ việc **sinh mã nhanh nhưng thiếu đặc tả bất biến và thiếu test phủ chéo**:

- Không có kiểu tiền thống nhất.
- Gọi bên ngoài trước khi khóa trạng thái.
- Tin vào URL.
- Lưu bí mật ở dạng rõ.

## Bảng chấm

| # | Mảng | Mức | Chuẩn liên quan | Bằng chứng chính |
| --- | --- | --- | --- | --- |
| 1 | Sao lưu và khôi phục (DR) | **Rủi ro cao** | ASVS V14 (Data Protection), Top10:2025 A10 | Xem [1](#1-sao-lưu-và-khôi-phục) |
| 2 | Toàn vẹn thanh toán | **Rủi ro cao** | ASVS V2 (Business Logic), API6:2023, cheat sheet Payment Gateway | Xem [2](#2-toàn-vẹn-thanh-toán) |
| 3 | Quy trình code và cổng merge | **Rủi ro cao** | NIST SSDF PO/PS, OpenSSF Scorecard (Branch-Protection, CI-Tests) | Xem [3](#3-quy-trình-code-và-cổng-merge) |
| 4 | Chuỗi cung ứng phần mềm | **Rủi ro cao** | Top10:2025 A03 Software Supply Chain Failures | Xem [4](#4-chuỗi-cung-ứng-phần-mềm) |
| 5 | Cô lập tenant và phân quyền | **Tạm** | Top10:2025 A01, API1/API5:2023, ASVS V8 | Xem [5](#5-cô-lập-tenant-và-phân-quyền) |
| 6 | Quản lý bí mật | **Tạm** | ASVS V13, cheat sheet Secrets Management | Xem [6](#6-quản-lý-bí-mật) |
| 7 | Xác thực và phiên | **Tạm** | Top10:2025 A07, ASVS V6/V7 | Xem [7](#7-xác-thực-và-phiên) |
| 8 | Bảo vệ ở edge (header, CSP, rate limit, WAF) | **Tạm** | Top10:2025 A02, API4:2023 | Xem [8](#8-bảo-vệ-ở-edge) |
| 9 | Làm sạch HTML, theme và SSRF | **Tạm** (gần Tốt) | Top10:2025 A05 Injection, API7:2023 SSRF | Xem [9](#9-làm-sạch-html-theme-ssrf) |
| 10 | AI / LLM | **Tạm** (gần Tốt) | OWASP LLM01, LLM02, LLM06 2025 | Xem [10](#10-ai--llm) |
| 11 | Quan sát hệ thống và ứng phó sự cố | **Rủi ro cao** | Top10:2025 A09, NIST SP 800-61r3 | Xem [11](#11-quan-sát-và-ứng-phó-sự-cố) |
| 12 | Khả năng mở rộng | **Tạm** | AWS SaaS Lens, giới hạn Cloudflare Workers | Xem [12](#12-khả-năng-mở-rộng) |
| 13 | Kiểm thử | **Tạm** | ASVS V1, SSDF PW.8 | Xem [13](#13-kiểm-thử) |
| 14 | Tuân thủ pháp lý | **Rủi ro cao** (chưa kiểm) | Luật 91/2025/QH15, NĐ 356/2025, NĐ 70/2025, PCI DSS | Xem [14](#14-tuân-thủ-pháp-lý) |

Tổng: **Tốt 0 · Tạm 8 · Rủi ro cao 6**. Chưa mảng nào đủ chắc để chấm Tốt trọn vẹn.

---

## 1. Sao lưu và khôi phục

**[Đã kiểm]**

- Workflow `.github/workflows/db-backup.yml` chạy `pg_dump`, mã hóa bằng age rồi đẩy lên R2. Đây là **bản sao duy nhất ngoài Supabase**, vì gói Free không có backup. Chính ghi chú đầu file nói vậy.
- Lịch sử 39 lần chạy: **37 lần lỗi, 2 lần thành công**.
  - Lần thành công cuối: 2026-12-07 07:47 ICT.
  - Các lần lỗi gần nhất (09/12 → 13/12) có cùng thông báo của GitHub: *"job was not started because recent account payments have failed or your spending limit needs to be increased"*.
- Kết luận: từ 07/12 tới nay, **không có bản backup tự động nào ngoài Supabase**.
- Runbook `docs/security/production-security-runbook.md` (mục *Backup And Restore Drill*) yêu cầu diễn tập khôi phục hằng tháng. **Không tìm thấy biên bản diễn tập nào** trong `docs/`.
- Thiết kế script thì tốt (`scripts/db-backup-to-r2.ts`, `src/lib/backups/db-dump-crypto.ts`):
  - Fail-closed khi thiếu khóa age.
  - Từ chối nhận private key.
  - Bucket riêng.
  - Giữ 30 bản ngày và 12 bản tháng.

**[Chưa kiểm được]**

- Có bản dump thủ công nào gần đây trên máy anh Long không. `docs/roadmap/PROGRESS.md` có nhắc `D:/CRM/backups`.

## 2. Toàn vẹn thanh toán

**[Từ PR] + [Đã kiểm mã]** theo `docs/payments/ADR-007-payments-tax.md` §2:

| Lỗi | Mẫu gốc | PR | Trạng thái 14/12 |
| --- | --- | --- | --- |
| Thu qua cổng gấp 100 lần (vé `ticket.functions.ts:1160`, cửa hàng `storefront.server.ts:1009`, khóa học `course-checkout.server.ts:64`) | Không có kiểu tiền thống nhất | #467 | Mở, chờ CI |
| Checkout của tenant thu về merchant chung của nền tảng (`gateway.server.ts:107,123`) | Cấu hình theo tenant rơi về giá trị env | #461 | Mở |
| Hai IPN đồng thời fulfil 2 lần (`src/lib/payments/fulfill.server.ts:64-157`) | Không khóa trạng thái nguyên tử | #464 | Mở |
| Hoàn tiền sàn gọi cổng trước, kiểm idempotency sau (`escrow.functions.ts:132` → `:155`) | Gọi bên ngoài trước khi giữ chỗ | #463 | Mở |
| Mật khẩu khóa học lưu dạng rõ trong `metadata.revealPassword` | Bí mật dạng rõ | #465 | Mở |
| UUID tenant nằm trong URL webhook công khai (`bank-payment.ts:392-395`, `src/routes/api/public/fnb/bank-feed.$tenantId.ts`) | Tin URL, lộ định danh | #466 | Mở |
| 223 cột tiền, 3 quy ước (đồng, đồng×100, lẫn lộn) | Không có kiểu tiền thống nhất | #458 (tài liệu), #459, #460 | #460 đã merge, chưa deploy |
| Webhook ngân hàng khớp memo lỏng, nhận trả dư mà không ghi phần dư (`bank-payment.ts:222-229,265`) | Thiếu kiểm số tiền chính xác | Chưa có PR | Mở |

**Điểm tốt [Đã kiểm]:**

- IPN của VNPay, MoMo và Stripe đều kiểm chữ ký trước khi ghi (`src/routes/api/public/payments/vnpay-ipn.ts`, `momo-ipn.ts`).
- Cổng chưa cấu hình thì trả 503, không bao giờ đánh dấu "paid".
- So sánh dùng `timingSafeEqual` (`src/routes/api/public/hooks/bank-payment.ts:158-176`).
- Bảng `mkt_*` chỉ service role ghi được.
- Khóa của tenant mã hóa AES-GCM.

**[Chưa kiểm được]** Production đã thu sai tiền khách lần nào chưa. Cần so `gateway_payments.amount_cents` với `total_cents` trên DB live.

## 3. Quy trình code và cổng merge

**[Đã kiểm]** qua GitHub API:

- Branch protection của `main`: số người duyệt bắt buộc **0**, required status checks **không có**, `enforce_admins` **tắt**. Force-push bị chặn, thế là tốt.
- GitHub Actions không chạy được vì lỗi thanh toán tài khoản: workflow Quality và Security ngày 14/12 đều fail ngay.
- CI hiện chạy tay trên máy anh Long qua bot CI.
- Hệ quả: một agent AI có thể merge PR chưa test mà không gì chặn lại. Hôm nay mọi PR vẫn chạy CI đủ, nhưng việc đó **dựa vào kỷ luật, không dựa vào hệ thống**.
- Ma trận rủi ro R7 (`san-thuong-mai-dien-tu/07-kpi-rui-ro/02-rui-ro.md`) đã ghi nhận một sự cố kho GitHub trước đây.

## 4. Chuỗi cung ứng phần mềm

**[Đã kiểm]**

- GitHub API trả *"Dependabot alerts are disabled for this repository"* (403) và *"Secret scanning is disabled"* (404).
- `SECURITY.md` ghi Dependabot và workflow Security "run continuously". **Điều này không còn đúng.**
- Có 2 lockfile cùng lúc: `bun.lock` và `pnpm-lock.yaml` (`package.json` khai `packageManager: pnpm@11.9.0`). Hai lockfile có thể trôi lệch nhau.
- 97 dependency chạy, 29 dev dependency. PR #456 của Dependabot gom 69 bản cập nhật vẫn đang mở.
- Chưa có chính sách chặn gói vừa phát hành (ví dụ `minimumReleaseAge` của pnpm). Đây là lớp phòng *slopsquatting*: kẻ tấn công đăng ký sẵn tên gói mà AI hay bịa ra.
- Điểm tốt:
  - `xlsx` lấy từ tarball CDN có ghim integrity, có ghi chú kiểm CVE (`osv-scanner.toml`).
  - `pnpm install --frozen-lockfile` dùng trong CI.

## 5. Cô lập tenant và phân quyền

**[Đã kiểm]**

- RLS bật trong 192 file migration, có helper `has_tenant_permission` / `has_branch_access` (`docs/ARCHITECTURE.md` §6).
- Nhưng **364 file trong `src/` dùng service role** (`supabaseAdmin` / `SUPABASE_SERVICE_ROLE_KEY`). 207 file có `createServerFn` dùng service role.
  - Service role **bỏ qua RLS**. Vì vậy với các đường này, lớp chặn thật là các helper ở app: `requirePermission` (94 lần gọi), `requireTenantMember` (67), `requireTenantPermission` (61)…
  - Nếu một hàm quên gọi helper thì RLS **không cứu được**.
- Quét heuristic: 17 file server dùng service role mà không thấy helper xác thực nào.
  - Phần lớn là API công khai có chủ đích: OTP, tra đơn khách, legal, push.
  - Các file mẫu đã mở đều có rate limit (`src/lib/customer-accounts/phone-otp.functions.ts` giới hạn 5 lần thử).
  - Danh sách đủ ở [02-danh-sach-sua.md](./02-danh-sach-sua.md) mục P1-3.
- `docs/audit/00-state.md` mục 4: **67 hàm `SECURITY DEFINER`** cho `authenticated` quyền `EXECUTE` mà chưa rà từng hàm. Có 162 file migration chứa `security definer`.
- Có 55 dòng `USING (true)` trong migration. Cần rà xem có phải dữ liệu công khai thật không.
- `tenantId` đi theo URL `/workspace/$tenantId` là chuẩn. Server kiểm thành viên theo phiên, ví dụ `src/routes/api/workspace/$tenantId/owner-notes.$noteId.reveal.ts` → `runOwnerNotesHttp`. Tốt.
- Có test chặn mã gắn cứng tenant: `src/lib/workspace/tenant-agnostic-code.test.ts`. Có script ma trận RLS `scripts/rls-matrix-check.mjs` (cần `.env`).

**[Chưa kiểm được]**

- Migration Session 2 (`20261211140000_session2_rls_storage_p0.sql`) đã áp lên live chưa.
- `npm run test:rls` chạy lần cuối khi nào.

## 6. Quản lý bí mật

**[Đã kiểm]**

- Quy tắc rõ: bí mật chỉ ở `.env` hoặc Worker secrets (`AGENTS.md`).
- Khóa của tenant mã hóa AES-GCM có AAD.
- `EXTERNAL_DB_ENCRYPTION_KEY` fail-closed (`SECURITY.md`).
- Log đi qua `redactSecrets` (`src/lib/ai/redact.ts`, `src/lib/security/redact.ts`).
- Quét mẫu khóa trong toàn repo:
  - Không thấy private key, `sk_live`, `ghp_` hay `AKIA` nào bị commit.
  - Hai migration (`20260713060000_deploy_queue_pg_cron.sql`, `20260721020000_deploy_pipeline_hardening.sql`) chứa JWT có `role = anon`. Khóa anon vốn công khai, rủi ro thấp, nhưng nên để trong Vault.
- Còn lỗ:
  - `FORM_FILL_SECRET` đang dùng lại khóa service role làm khóa ký (`docs/audit/09-final-remediation-summary.md`, "Trước khi deploy" mục 3). Dùng chung khóa là vi phạm nguyên tắc tách khóa.
  - Mật khẩu dạng rõ (#465).
  - Secret scanning của GitHub tắt.

## 7. Xác thực và phiên

**[Đã kiểm]**

- Có MFA cho platform admin (AAL2), nhưng **chỉ khi** `REQUIRE_ADMIN_MFA=true` (`src/lib/admin/require-platform-admin.server.ts:19`).
- Vai trò admin đọc từ bảng `user_roles` bằng server, không tin JWT metadata (`src/features/ai-platform/admin-bypass.server.ts`).
- Có Turnstile (`src/lib/security/turnstile.server.ts`).

**[Chưa kiểm được]**

- Prod có bật `REQUIRE_ADMIN_MFA` không.
- Rate limit của Supabase Auth đặt bao nhiêu.
- Form đăng nhập có Turnstile không: grep chỉ thấy Turnstile ở `src/routes/api/genzer/ai-fill.ts`.

Đây là các điểm then chốt chống credential stuffing do AI tự động hóa.

## 8. Bảo vệ ở edge

**[Đã kiểm live]** `https://webservice.gzv.one/auth` trả:

- HSTS `max-age=31536000; includeSubDomains`
- `x-content-type-options: nosniff`
- `x-frame-options: SAMEORIGIN`
- `referrer-policy`, `permissions-policy`
- CSP có `object-src 'none'`, `frame-ancestors 'self'`

**Điểm yếu:**

- CSP của app có `script-src 'self' 'unsafe-inline' 'unsafe-eval'` (`src/lib/security/http.server.ts:44`). Như vậy CSP gần như không chặn được XSS ở `/admin` và `/workspace`, đúng nơi có quyền cao nhất.
- Rate limit:
  - 120 file gọi.
  - Có 2 tầng: bộ đếm trong isolate và bộ đếm DB (`src/lib/security/rate-limit.server.ts`).
  - **Tầng DB fail-open khi DB chậm hoặc chết.** Tầng isolate chỉ đếm cục bộ, nên bị phân tán qua nhiều isolate.
  - Tra đơn khách chỉ dùng bộ đếm isolate (`src/lib/customer-accounts/guest-order-lookup.ts`).
- Body limit, chặn chunked trên API public (`src/lib/security/body-limit.ts`): tốt.

**[Chưa kiểm được]** WAF managed rules và rate limiting rule trên Cloudflare đã bật chưa. Bot không có quyền đọc cấu hình zone.

## 9. Làm sạch HTML, theme, SSRF

**[Đã kiểm]**

- Có nhiều lớp sanitizer:
  - `src/lib/theme-store/gzv-studio-sanitize.ts`
  - `sanitize-section-html.server.ts`
  - `sanitize-embed-html.server.ts`
  - `src/lib/theme-import/sanitize-imported-html.ts`
- SVG cover được sandbox (S3-1 trong `docs/audit/06-api-rbac-worker-security.md`).
- Proxy ảnh chặn SSRF.
- AI chỉ tải URL qua `fetchPublicPage` (chặn IP nội bộ).
- 13 file có `dangerouslySetInnerHTML`. Cần bảo đảm mọi file đều nhận HTML đã làm sạch.
- **Mẫu nguy hiểm:** `src/lib/theme-store/native-collection-detector.ts:487` chạy `new Function("return (" + literal + ")")` trên văn bản theme do AI sinh, được gọi từ `ai-generator.functions.ts`.
  - Chú thích trong mã cho rằng an toàn vì "không gọi hàm". Thực tế một IIFE trong literal **vẫn tự chạy**.
  - Trên Cloudflare Workers, `new Function` thường bị runtime chặn, nên đoạn này có lẽ chỉ âm thầm không làm gì. **[Chưa kiểm được]**
  - Nếu sau này đoạn mã chuyển sang Node (`gzv-worker` hoặc script) thì thành lỗ chạy mã từ xa.

## 10. AI / LLM

**[Đã kiểm]**

- Chatbot chỉ trả lời (completion-only), không có tool. Mã khóa cứng danh sách hành động cấm: merge, deploy, DNS, SQL live, xóa dữ liệu, đọc bí mật (`src/features/ai-platform/assist-safety.ts`). Đúng LLM06 (Excessive Agency).
- Platform agent: tool đọc chạy thật, còn **tool ghi chỉ là đề xuất, người dùng duyệt** (`src/features/platform-agent/orchestrator.ts:11-12`). Cờ `ai.platform-agent` mặc định ẩn. Đúng tinh thần con người trong vòng lặp.
- Có ngân sách token mỗi lượt (24.000), số bước và thời gian (`docs/GZV_AI_GUARDRAILS.md`). Có hạn mức theo người và theo workspace.
- Có chặn SSRF (`src/features/ai-platform/url-guard.ts`) và lọc bí mật khỏi log.
- **Lỗ:** lọc prompt injection gián tiếp mới thấy ở bộ nhớ local-v3 (`src/features/ai-platform/local-v3/memory.ts:168`). Dữ liệu huấn luyện chatbot lấy từ website của tenant (nội dung bên ngoài) chưa thấy lớp lọc tương tự. Đây là LLM01.
- **[Chưa kiểm được]**
  - Node AI local (Ollama qua cloudflared và Caddy) có xác thực đúng không.
  - App Builder có chạy mã do AI sinh ở phía server không.

## 11. Quan sát và ứng phó sự cố

**[Đã kiểm]**

- Có `/api/health` trả release. Có Workers Logs và `[ai-trace]`.
- `src/lib/error-capture.ts` chỉ giữ lỗi cuối trong 5 giây để `server.ts` in stack.
- **Không thấy dịch vụ gom lỗi** (Sentry, OpenTelemetry hay tương đương).
- Không thấy giám sát uptime tự động, cũng không thấy SLO.
- Cảnh báo bảo mật mới có 2 nguồn, đều về cấp tenant (runbook mục *Sensitive Admin Alerts*).
- **Không tìm thấy tài liệu ứng phó sự cố** (incident response) trong `docs/`. Mới có checklist đổi khóa trong runbook.

## 12. Khả năng mở rộng

**[Đã kiểm]**

- Worker server gzip 4,60 MB, theo CI #460 ngày 14/12. Dưới mục tiêu 7 MB, trần là 10 MB.
- `/admin/**` và `/workspace/**` đặt `ssr:false`, có test giữ (`src/lib/bundle/ssr-route-stubs.ts`).
- Cờ tính năng mặc định ẩn (`src/lib/features/catalog.ts`), triển khai theo các nấc hidden → admin_only → beta → everyone. Đây là cách canary tốt.
- Việc nặng có hướng chuyển sang `services/gzv-worker` (Go) và `services/gzv-live-chat` (Durable Objects).
- Supabase ở gói Free, và chủ sản phẩm đã quyết **không nâng gói**. Vậy trần về kết nối, dung lượng và compute là ràng buộc cứng. Hướng đúng: chuyển dữ liệu nặng (log, ảnh, snapshot, analytics, backup) ra R2 hoặc dịch vụ khác, giữ Supabase làm "khung".
- **[Chưa kiểm được]**
  - Dung lượng DB hiện tại, số kết nối đỉnh.
  - Hyperdrive đã dùng chưa: `vite.config.ts:173-179` có nhắc.
  - Chưa có kiểm thử tải.

## 13. Kiểm thử

**[Đã kiểm]**

- 774 file test.
- CI #460: vitest 5.378 pass, 3 fail. Cả 3 là lỗi baseline đã biết.
- Có tsc với heap 8 GB, build, đo gzip.
- Có E2E qua script (`scripts/*-e2e.mjs`) và ma trận RLS (`scripts/rls-matrix-check.mjs`).
- **Thiếu:**
  - E2E trình duyệt.
  - Test hợp đồng cho từng cổng thanh toán theo `docs/ARCHITECTURE.md` §7.3 (mới có `vnpay.test.ts`, `momo.test.ts`).
  - Test bất biến tiền tệ (property test).
  - Test đồng thời (race) cho IPN.
  - Toàn bộ chạy tay, không tự động.

## 14. Tuân thủ pháp lý

**[Chưa kiểm được]**, vì cần pháp chế.

- **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** có hiệu lực từ 01/01/2026, kèm **NĐ 356/2025/NĐ-CP** thay NĐ 13/2023. gzv-suite xử lý dữ liệu cá nhân của khách cuối cho nhiều tenant: số điện thoại, email, đơn hàng, học viên (có thể là trẻ em), khách lưu trú.
- **Luật An ninh mạng 116/2025/QH15** và **Luật Thương mại điện tử 122/2025/QH15** có hiệu lực từ 01/07/2026.
- **NĐ 70/2025/NĐ-CP** (sửa NĐ 123/2020) bắt buộc hóa đơn điện tử khởi tạo từ máy tính tiền cho nhiều ngành bán lẻ và ăn uống từ 01/06/2025. Điều này ảnh hưởng trực tiếp module POS/F&B.
- Chế độ "gom tiền về GZV rồi chi trả" là thu hộ. ADR-007 §6 ghi pháp lý **chưa xác nhận**.
- Có trang `/data-deletion` (PROGRESS dòng 328). Chưa thấy bản đánh giá tác động xử lý dữ liệu (DPIA) hay hồ sơ xử lý dữ liệu.
