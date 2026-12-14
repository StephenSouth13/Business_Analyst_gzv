# 03 — Những gì chưa kiểm được

Không tô hồng: các mục dưới đây bot **không xác minh được** ngày 14/12/2026. Mỗi mục kèm cách xác minh.

| # | Điều chưa kiểm | Lý do | Cách xác minh | Ai |
| --- | --- | --- | --- | --- |
| U1 | Production đã thu ×100 khách nào chưa | Connector Supabase không vào được project gzv-suite | Chạy SQL **chỉ đọc**: so `gateway_payments.amount_cents` với `total_cents` / `tuition_fee_cents` của đơn liên quan | Anh Long hoặc người có quyền DB |
| U2 | Migration Session 2 RLS đã áp live chưa. 67 hàm SECURITY DEFINER đang có quyền gì | Không có quyền DB | `npm run db:check`, `npm run test:rls`, truy vấn `pg_proc` / `information_schema.routine_privileges` | Backend, có duyệt |
| U3 | `REQUIRE_ADMIN_MFA`, `FORM_FILL_SECRET`, `EXTERNAL_DB_ENCRYPTION_KEY` trên prod | Không đọc secret (đúng quy tắc) | Xem tên biến (không xem giá trị) bằng `wrangler secret list` | Anh Long |
| U4 | WAF và rate limiting rule của Cloudflare | Không có quyền zone | Dashboard Cloudflare → Security → WAF | Anh Long / DevOps |
| U5 | Rate limit của Supabase Auth, cấu hình MFA | Không có quyền project | Supabase Dashboard → Auth → Rate Limits | Anh Long |
| U6 | Có bản dump thủ công nào sau 07/12 không | Nằm trên máy cá nhân | Kiểm `D:/CRM/backups` hoặc bucket `gzv-db-backups` | Anh Long |
| U7 | Node AI local có xác thực đúng không. App Builder có chạy mã AI sinh ở server không | Chưa đọc hết, không truy cập node | Đọc `src/features/ai-platform/gzv-local.server.ts`, `docs/LOCAL_AI_DEPLOYMENT.md`. Thử gọi node không kèm token | Data/AI |
| U8 | `new Function` trong `native-collection-detector.ts` có chạy được trên Workers không | Chưa chạy thử | Test trong `wrangler dev` với literal có IIFE | Backend |
| U9 | Dung lượng DB, số kết nối, nhật ký chậm | Không có quyền project | Supabase Dashboard → Reports | DevOps |
| U10 | Lỗ hổng thư viện cụ thể | Dependabot tắt; `pnpm audit` chạy trên box lỗi vì workspace | Bật Dependabot alerts, chạy `osv-scanner --lockfile pnpm-lock.yaml` | DevOps |
| U11 | Tuân thủ Luật 91/2025, NĐ 356/2025, NĐ 70/2025, thu hộ | Cần pháp chế | Tư vấn luật | Anh Long |
| U12 | Toàn bộ 345 file `createServerFn` | Chỉ quét heuristic và đọc mẫu | Rà theo P1-3, P1-5 | Backend + Security |
