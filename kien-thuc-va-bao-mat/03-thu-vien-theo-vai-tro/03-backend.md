# Backend

## 1. Vai trò ở GZV

Phụ trách phía server của gzv-suite:

- Server function (`createServerFn`) và route `/api/*` chạy trên Cloudflare Worker.
- Schema Supabase Postgres, RLS và hàm SQL.
- Tích hợp cổng thanh toán, webhook và IPN.
- Job nặng ở `services/gzv-worker` (Go).

**Đây là vai trò giữ hai bất biến quan trọng nhất: cô lập tenant và toàn vẹn tiền.**

## 2. Kiến thức phải nắm

**Postgres**

- Transaction và mức cô lập.
- `SELECT … FOR UPDATE`.
- `UPDATE … WHERE status = 'pending' RETURNING` để claim nguyên tử.
- Unique constraint làm chốt idempotency.
- Index.

**RLS**

- `USING` và `WITH CHECK`.
- `SECURITY DEFINER` phải kèm `SET search_path = ''`.
- Service role bỏ qua RLS.

**API**

- Validate input bằng zod.
- Lỗi trả về không lộ chi tiết nội bộ.
- Rate limit.
- Giới hạn body.

**Thanh toán**

- Ký HMAC và so sánh hằng thời gian.
- IPN có thể đến nhiều lần và đồng thời.
- Return URL không đáng tin, chỉ IPN mới là nguồn sự thật.
- Đối soát.
- Saga có bù trừ.

**Workers**

- Giới hạn CPU và bộ nhớ.
- Không có Node đầy đủ, `nodejs_compat` có giới hạn.
- Không `eval`.

**Tiền**

- Số nguyên, một đơn vị.
- Đổi đơn vị chỉ ở ranh giới.

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Client Supabase quyền cao (bỏ qua RLS) | `src/integrations/supabase/client.server.ts` (`supabaseAdmin`) |
| Kiểu DB (sửa tay, phải đồng bộ) | `src/integrations/supabase/types.ts` |
| Migration | `supabase/migrations/<YYYYMMDDHHMMSS>_name.sql` (446 file). Bản nháp cần duyệt để ở `docs/decisions/*.DRAFT.sql` |
| Quyền | `src/lib/rbac/permissions.ts`. Thành viên chỉ qua `set_tenant_member` / `remove_tenant_member`. Helper `requireTenantPermission`, `requireTenantMember`, `requirePermission` |
| Admin nền tảng | `src/lib/admin/require-platform-admin.server.ts` (MFA AAL2 khi `REQUIRE_ADMIN_MFA=true`) |
| Rate limit | `src/lib/security/rate-limit.server.ts` (`assertRateLimit`, `consumeLocalRateLimit`) |
| Header, body limit, Turnstile | `src/lib/security/http.server.ts`, `body-limit.ts`, `turnstile.server.ts` |
| Thanh toán | `src/lib/payments/gateway.server.ts` (`startGatewayPayment` nhận **đồng**), `fulfill.server.ts`, `vnpay.ts`, `momo.ts`, `hmac.ts`. IPN ở `src/routes/api/public/payments/vnpay-ipn.ts`, `momo-ipn.ts`. Webhook ngân hàng ở `src/routes/api/public/hooks/bank-payment.ts` |
| Khóa của tenant (mã hóa) | `src/lib/tenant-keys/providers.ts` |
| File | Chỉ R2: `src/lib/storage/r2.server.ts`. Supabase Storage bị test và trigger chặn |
| Job | `services/gzv-worker/` (Go), `services/gzv-live-chat/` (Durable Objects, `wrangler.jsonc`) |
| Kiểm schema và RLS | `npm run db:check`, `npm run test:rls`, `RBAC_WRITE=1 npx vitest run src/lib/rbac/role-permission-matrix.test.ts` |
| Thiết kế thanh toán | `docs/payments/ADR-007-payments-tax.md` |

**Mẫu server function an toàn:**

1. `createServerFn`.
2. `validator(zod)`.
3. Lấy user từ phiên.
4. `requireTenantPermission(tenantId, "perm.key")`.
5. Truy vấn có `.eq("tenant_id", tenantId)`.
6. Trả về đúng các cột cần.

**Mẫu luồng tiền an toàn:**

1. Tạo bản ghi `pending` có idempotency key duy nhất.
2. Gọi cổng.
3. IPN: kiểm chữ ký → kiểm số tiền khớp bản ghi → `UPDATE … WHERE status='pending' RETURNING`.
4. Chỉ nhánh claim thành công mới fulfil.

## 4. Trách nhiệm bảo mật

- Mọi đường dùng service role phải tự kiểm quyền. Ưu tiên dùng JWT của người dùng để RLS có hiệu lực (P1-5).
- Không lấy `tenant_id` từ body hay URL rồi tin luôn. Đối chiếu với thành viên của phiên.
- Webhook và IPN: kiểm chữ ký, kiểm số tiền, kiểm trùng, chống replay.
- Bí mật: chỉ đọc từ env. Mỗi mục đích một khóa. Không log bí mật (dùng `redactSecrets`).
- Không lưu mật khẩu hay bí mật dạng rõ trong `metadata`.
- Migration: chỉ thêm, idempotent, INSERT policy có `WITH CHECK`. **Không chạy lên live khi anh Long chưa duyệt.**

## 5. Lỗi thường gặp trong mã của ta (bằng chứng 14/12/2026)

| Lỗi | Ví dụ | Bài học |
| --- | --- | --- |
| Truyền đồng×100 vào hàm nhận đồng | #467: `ticket.functions.ts:1160`, `storefront.server.ts:1009`, `course-checkout.server.ts:64` | Kiểu tiền có brand. Test số tiền ở ranh giới |
| Fulfil không nguyên tử | #464: `fulfill.server.ts:64-157` | Claim bằng UPDATE có điều kiện |
| Gọi cổng trước, kiểm idempotency sau | #463: `escrow.functions.ts:132` → `:155` | Giữ chỗ trước, gọi ngoài sau |
| Rơi về cấu hình nền tảng | #461: `gateway.server.ts:107,123` | Cấu hình tenant thiếu thì từ chối, không fallback |
| Bí mật dạng rõ | #465: `metadata.revealPassword` | Link đặt mật khẩu dùng 1 lần |
| UUID tenant trong URL công khai | #466: `bank-payment.ts:392`, `bank-feed.$tenantId.ts` | Token ngẫu nhiên 128 bit, lưu bản băm |
| Nhận trả dư im lặng | `bank-payment.ts:265` | Khớp chính xác, ghi phần dư |
| Rate limit fail-open | `rate-limit.server.ts` | Bucket nhạy cảm phải fail-closed |
| `ilike` với input thô | `guest-order-lookup.functions.ts:38` | Escape `%` và `_` |
| Chạy mã từ chuỗi | `native-collection-detector.ts:487` | Dùng parser, không `new Function` |

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Đọc ADR-007, `docs/ARCHITECTURE.md` §3 và §6.
  - Đọc kỹ `gateway.server.ts` và `fulfill.server.ts`.
  - Viết test hỏng trước cho một lỗi.
  - Học RLS và claim nguyên tử.
- **60 ngày:**
  - Rà 10 file trong P1-3 hoặc 20 hàm SECURITY DEFINER (P1-4).
  - Viết test hợp đồng cho `PaymentProvider`.
- **90 ngày:**
  - Dẫn dự án kiểu tiền thống nhất (P1-1).
  - Giảm service role ở một module.
  - Viết DRAFT migration theo đúng quy trình.

## 7. Tài liệu (đã kiểm link)

- https://supabase.com/docs/guides/database/postgres/row-level-security
- https://supabase.com/docs/guides/database/functions
- https://www.postgresql.org/docs/current/
- https://use-the-index-luke.com/
- https://developers.cloudflare.com/workers/
- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/r2/
- https://tanstack.com/start/latest
- https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Payment_Gateway_Integration_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
- https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- https://microservices.io/patterns/data/saga.html
- https://stripe.com/docs/webhooks
- https://sandbox.vnpayment.vn/apis/docs/thanh-toan-pay/pay.html
- https://payos.vn/docs/
- https://roadmap.sh/backend
