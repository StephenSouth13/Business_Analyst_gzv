# QA / Tester

## 1. Vai trò ở GZV

Chứng minh bằng số thật rằng một thay đổi đúng, kể cả thay đổi do bot AI viết. Với tình hình hiện tại (GitHub Actions không chạy, CI chạy tay), QA là **cổng kiểm cuối cùng** trước merge.

## 2. Kiến thức phải nắm

- Kim tự tháp test: unit → tích hợp → E2E. Test hồi quy. Test dựa trên rủi ro.
- **Test âm và test trái quyền:** tenant A gọi API của tenant B, nhân viên gọi API của chủ, khách chưa đăng nhập.
- **Test tiền:**
  - Biên: 0, âm, rất lớn.
  - Đơn vị.
  - Làm tròn.
  - Gọi 2 lần (idempotency).
  - 2 IPN đồng thời (race).
  - Timeout cổng.
- **Test bảo mật cơ bản:** XSS trong trường theme, IDOR bằng cách đổi ID trong URL, rate limit, upload file lạ.
- Công cụ:
  - vitest (đang dùng).
  - Playwright cho E2E trình duyệt (đề xuất).
  - k6 cho tải.
- Kiến thức ISTQB Foundation.

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu / lệnh |
| --- | --- |
| Unit và tích hợp (774 file test) | `vitest.config.ts` (happy-dom, `src/**/*.test.{ts,tsx}`). Lệnh `npx vitest run --reporter=dot <dirs>` |
| Type check | `NODE_OPTIONS=--max-old-space-size=8192 npx tsc --noEmit` |
| Build và bundle | `npm run build`, đo gzip `.output/server` (mục tiêu dưới 7 MB) |
| RLS và ma trận quyền | `npm run test:rls` (`scripts/rls-matrix-check.mjs`), `RBAC_WRITE=1 npx vitest run src/lib/rbac/role-permission-matrix.test.ts` |
| E2E qua HTTP / DB | `scripts/*-e2e.mjs` (fnb, ai-platform, conglang…), `npm run test:e2e:*` |
| SSR | `npm run check:ssr` (`scripts/check-ssr-render.mjs`) |
| Test website | `docs/testing/website` |
| Lỗi baseline đã biết (không phải hồi quy) | workspace-sub-items, WorkspaceSidebar calm hint, app-assets timeout |
| Kiểm sau deploy (`AGENTS.md`) | HTTP 200 cho `/`, `/store`, `/admin`, `/auth`, `/api/manifest`, `/guide`; `/api/health` trả đúng release |

**Mẫu báo cáo CI chuẩn** (bot CI đang dùng):

- Head SHA.
- Đã merge với `origin/main` SHA nào.
- Kết quả install, tsc, vitest (pass/fail, chỉ rõ fail nào là baseline), build, Worker gzip.

## 4. Trách nhiệm bảo mật

- Không chấp nhận "đã test" khi không có lệnh và số liệu.
- PR chạm tiền, auth, RLS hoặc migration phải có test âm, test trái quyền và test race.
- Giữ danh sách baseline fail. Fail mới phải chặn merge.
- Kiểm trên live sau deploy. Nếu chưa kiểm thì nói rõ là chưa kiểm.

## 5. Lỗi thường gặp mà test đã bỏ sót

- ×100: không có test so số tiền gửi sang cổng với giá đơn (#467). Bot Thanh toán đã viết 11 test hỏng trước khi sửa. Đó là mẫu nên theo.
- Fulfil 2 lần: không có test gọi IPN đồng thời (#464).
- Lỗi chỉ lộ khi chạy thật: tsc bị TS2307 vì junction `node_modules` cũ. Bài học: mỗi worktree tự `pnpm install --frozen-lockfile`.
- E2E dev-store mới qua HTTP và DB, chưa qua trình duyệt thật (README bộ sàn).

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Chạy được toàn bộ quy trình CI tay trong worktree riêng.
  - Viết 5 test trái quyền cho API `/api/workspace/$tenantId/*`.
- **60 ngày:**
  - Dựng Playwright cho checkout storefront và luồng đặt lịch.
  - Viết test race cho IPN.
- **90 ngày:**
  - k6 cho storefront và checkout.
  - Bộ test hợp đồng cổng thanh toán.
  - Test diễn tập khôi phục backup (khôi phục rồi chạy smoke test).

## 7. Tài liệu (đã kiểm link)

- https://vitest.dev/guide/
- https://playwright.dev/docs/intro
- https://grafana.com/docs/k6/latest/
- https://www.istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/
- https://portswigger.net/web-security
- https://owasp.org/www-project-application-security-verification-standard/
- https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- https://roadmap.sh/qa
