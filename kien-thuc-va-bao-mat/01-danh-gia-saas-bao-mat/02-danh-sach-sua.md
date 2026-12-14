# 02 — Danh sách sửa theo ưu tiên

Ngày 2026-12-14. Mọi mục là **[Đề xuất]**. Cái nào chạm DB migration, bí mật hay billing thì cần anh Long duyệt theo `AGENTS.md`.

**Ưu tiên:**

- **P0**: có thể mất tiền, mất dữ liệu hoặc lộ dữ liệu ngay. Làm trong tuần này.
- **P1**: lỗ thật, làm trong 30 ngày.
- **P2**: nợ kỹ thuật, làm trong 90 ngày.

**Cỡ việc:**

- **Nhỏ**: dưới 1 ngày.
- **Vừa**: 1–5 ngày.
- **Lớn**: trên 1 tuần, hoặc cần migration hay quyết định kinh doanh.

## P0 — làm ngay

| # | Việc | Vì sao (bằng chứng) | Cỡ | Ai |
| --- | --- | --- | --- | --- |
| P0-1 | **Khôi phục backup ngoài Supabase ngay.** Chạy tay `scripts/db-backup-to-r2.ts --apply` từ một máy có secret. Sau đó chuyển lịch chạy khỏi GitHub Actions: Cron Trigger của Cloudflare gọi `gzv-worker`, hoặc tác vụ hẹn giờ trên máy chủ. Rồi diễn tập khôi phục vào project trống và ghi biên bản | `db-backup.yml`: 37/39 lần lỗi. Lần thành công cuối 07/12 07:47 ICT. Supabase Free không giữ backup | Nhỏ (chạy tay) + Vừa (chuyển lịch) | DevOps/SRE. Anh Long giữ khóa age |
| P0-2 | **Đóng chuỗi lỗi thanh toán:** CI → merge → deploy #467, #461, #464, #463, #465, #466. Sau đó **đối soát production**: `gateway_payments` có giao dịch nào thu ×100 không, và hoàn tiền nếu có | ADR-007 §2, PR #458–#467 | Vừa | Backend thanh toán, QA |
| P0-3 | **Cổng merge tối thiểu khi Actions chết:** PR chạm tiền, auth, RLS hoặc migration phải có báo cáo CI thật (SHA + số liệu) **và** một người khác duyệt. Bật required review ≥ 1 cho `main`. Khi billing GitHub ổn lại thì bật required status checks (Quality, Security) | Branch protection: 0 review, không check, admin không bị ép | Nhỏ | Anh Long (quyền repo), Solution Architect |
| P0-4 | **Bật lại "mắt" cho chuỗi cung ứng.** Bật Dependabot alerts. Thêm `gitleaks` và `osv-scanner` vào CI thủ công trên máy. Secret scanning của GitHub cho repo private cần gói trả phí, nên phải chạy gitleaks thay. Sửa `SECURITY.md` cho đúng thực tế | API: Dependabot alerts disabled (403), secret scanning disabled (404). `SECURITY.md` ghi "run continuously" | Nhỏ | DevOps, Security |
| P0-5 | **Tách khóa và bỏ bí mật dạng rõ.** Đặt `FORM_FILL_SECRET` riêng, không dùng lại khóa service role. Kiểm `EXTERNAL_DB_ENCRYPTION_KEY` trên prod trước khi deploy #465. Bật `REQUIRE_ADMIN_MFA=true` sau khi mọi admin đã đăng ký MFA | `docs/audit/09-final-remediation-summary.md` mục 3. #465. `require-platform-admin.server.ts:19` | Nhỏ | Anh Long (secret), DevOps |

## P1 — trong 30 ngày

| # | Việc | Bằng chứng | Cỡ |
| --- | --- | --- | --- |
| P1-1 | **Kiểu tiền thống nhất.** Một kiểu `Money`/`Vnd` có brand trong TypeScript. Đổi đơn vị chỉ ở ranh giới adapter. Lint chặn phép nhân/chia 100 rải rác. Lộ trình gỡ cột ×100 (cần migration nên anh duyệt) | 223 cột, 3 quy ước (#458). `src/features/market/p5/money.ts` | Lớn |
| P1-2 | **Khóa trạng thái trước khi gọi ngoài**, áp cho mọi luồng tiền: claim nguyên tử bằng `UPDATE … WHERE status='pending' RETURNING` hoặc idempotency key, sau đó mới gọi cổng hay fulfil | #463, #464. `docs/ARCHITECTURE.md` §3 (saga có bù trừ) | Vừa |
| P1-3 | **Rà 17 file server dùng service role mà không có helper xác thực:** `src/routes/api/integrations/zalo/callback.ts`, `src/features/platform-site/legal.functions.ts`, `src/features/email/email-verification.functions.ts`, `src/features/universal-form/universal-form.functions.ts`, `src/lib/theme-store/serve-site.server.ts`, `src/lib/theme-store/push-notifications.functions.ts`, `src/lib/pwa/platform-push.functions.ts`, `src/lib/audit/persist-audit-event.ts`, `src/lib/booking/order-lookup.functions.ts`, `src/lib/booking/public-manage-booking.functions.ts`, `src/lib/customer-accounts/guest-order-lookup.functions.ts`, `phone-otp.functions.ts`, `email-otp.functions.ts`, `shop-orders.functions.ts`, `accounts.functions.ts`, `membership.functions.ts`, `src/lib/partners/public.functions.ts`. Mỗi file ghi rõ: công khai có chủ đích, hay thiếu kiểm | Quét heuristic 14/12 | Vừa |
| P1-4 | **Rà 67 hàm `SECURITY DEFINER`** (mục 4 trong `docs/audit/00-state.md`). Mỗi hàm phải kiểm `auth.uid()` và tenant, có `SET search_path`. Hàm nào không cần cho client gọi thì thu quyền `EXECUTE` | `docs/audit/06-api-rbac-worker-security.md` "Còn lại" | Vừa |
| P1-5 | **Giảm service role trên đường của người dùng.** Hàm đọc theo người dùng thì gọi bằng JWT của họ để RLS có hiệu lực. Service role chỉ dùng cho webhook, cron và hàm admin | 364 file `src/` dùng service role | Lớn |
| P1-6 | **CSP `/admin` và `/workspace`**: bỏ `'unsafe-eval'`, chuyển sang nonce hoặc hash cho inline script. Chạy report-only trước | `src/lib/security/http.server.ts:44`, header live | Vừa |
| P1-7 | **Quan sát hệ thống:** gom lỗi (Sentry gói free hoặc Workers Logs + Logpush lên R2), giám sát uptime cho `/`, `/auth`, `/api/health`, `store.gzv.one`, cảnh báo qua Telegram hoặc email. Đặt SLO đầu tiên (ví dụ 99,5 % cho checkout) | Không thấy dịch vụ gom lỗi hay uptime | Vừa |
| P1-8 | **Tài liệu ứng phó sự cố 1 trang:** ai gọi ai, cách khóa tài khoản, đổi khóa, rollback (`wrangler rollback` đã có trong `gzv-deploy.ps1`), mẫu thông báo khách và cơ quan chức năng. Luật 91/2025 có yêu cầu thông báo vi phạm dữ liệu | Không thấy IR doc | Nhỏ |
| P1-9 | **Edge:** xác nhận WAF managed rules và rate limiting rule của Cloudflare cho `/auth`, `/api/public/*`, IPN. Sửa rate limit DB để **fail-closed** cho các bucket nhạy cảm (OTP, đăng nhập, reveal) | `rate-limit.server.ts` fail-open | Nhỏ |
| P1-10 | **Webhook ngân hàng:** khớp số tiền chính xác, ghi phần trả dư, thêm timestamp chống replay | ADR-007 §2 P1 mục 7–8 | Vừa |
| P1-11 | **Bỏ `new Function`** ở `native-collection-detector.ts:487`, thay bằng parser JSON5 hoặc AST không chạy mã | Mẫu chạy mã từ dữ liệu AI | Nhỏ |
| P1-12 | **Lọc prompt injection gián tiếp** cho dữ liệu huấn luyện chatbot lấy từ website tenant, dùng lại cách của `local-v3/memory.ts:168`. Gắn nhãn "dữ liệu không tin cậy" trong prompt | LLM01 | Nhỏ |
| P1-13 | **Pháp lý:** xác nhận thu hộ (chế độ pooled), lập hồ sơ xử lý dữ liệu cá nhân theo Luật 91/2025 + NĐ 356/2025, rà POS theo NĐ 70/2025 | ADR-007 §6 | Lớn (cần pháp chế) |
| P1-14 | **Diễn tập khôi phục hằng tháng**, ghi biên bản vào `docs/infra/` | Runbook yêu cầu, chưa có biên bản | Nhỏ / tháng |

## P2 — trong 90 ngày

| # | Việc | Bằng chứng | Cỡ |
| --- | --- | --- | --- |
| P2-1 | Bỏ một trong hai lockfile (giữ `pnpm-lock.yaml`). Đặt `minimumReleaseAge` để chặn gói vừa đăng | `bun.lock` + `pnpm-lock.yaml` | Nhỏ |
| P2-2 | Xử lý PR #456 (69 bản cập nhật) theo nhóm nhỏ, có test | PR #456 | Vừa |
| P2-3 | Rate limit phân tán: Durable Object hoặc Cloudflare Rate Limiting binding thay bộ đếm trong isolate | `guest-order-lookup.ts` chỉ đếm cục bộ | Vừa |
| P2-4 | Escape ký tự `%` và `_` trong `ilike` theo input người dùng | `guest-order-lookup.functions.ts:38` | Nhỏ |
| P2-5 | Test hợp đồng cho mọi `PaymentProvider`. Property test cho tiền. Test đồng thời cho IPN | `docs/ARCHITECTURE.md` §7 | Vừa |
| P2-6 | E2E trình duyệt (Playwright) cho 5 luồng tiền chính: checkout, vé, khóa học, đặt phòng, hoàn tiền | Chưa có E2E trình duyệt | Vừa |
| P2-7 | Chuyển dữ liệu nặng khỏi Supabase: log, analytics, snapshot sang R2, Analytics Engine hoặc D1. Giữ Supabase làm khung (theo quyết định của anh Long) | Gói Free, không nâng | Lớn |
| P2-8 | Kiểm thử tải (k6) cho storefront và checkout trước chiến dịch | Chưa có | Vừa |
| P2-9 | Rà 55 policy `USING (true)` và 13 chỗ `dangerouslySetInnerHTML` | Quét 14/12 | Vừa |
| P2-10 | Chuyển khóa anon trong 2 migration pg_cron sang Vault, ghi chú rõ đó là khóa công khai | 2 migration `20260713060000`, `20260721020000` | Nhỏ |
| P2-11 | Lộ trình `gzv-guard` (Rust): chỉ làm khi có bottleneck thật, theo `docs/ARCHITECTURE.md` §2 | Định hướng | Lớn |
