# DevOps / SRE

## 1. Vai trò ở GZV

Giữ cho các thứ sau chạy, có thể khôi phục và quan sát được:

- Deploy Worker
- Bí mật
- Backup
- Giám sát
- CI chạy tay
- DNS và Cloudflare
- Máy chạy AI local

## 2. Kiến thức phải nắm

- Cloudflare:
  - Workers, wrangler (deploy, `rollback`, `secret`).
  - R2, Queues, Durable Objects, Hyperdrive.
  - WAF và rate limiting rule.
  - Workers Logs.
- Supabase: kết nối, pooler, backup và khôi phục bằng `pg_dump` / `pg_restore`, giới hạn gói Free.
- SRE: SLI, SLO, error budget, cảnh báo theo triệu chứng, postmortem không đổ lỗi.
- DR: RPO, RTO, quy tắc 3-2-1, diễn tập khôi phục.
- CI/CD: lockfile, `--frozen-lockfile`, cache, quét bí mật và lỗ hổng thư viện.
- Ứng phó sự cố theo NIST SP 800-61r3.

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Deploy | `scripts/deploy/gzv-deploy.ps1 -Agent <tên> -ExpectSha <sha>`. Script tự: khóa, clone mới `origin/main`, dùng `.env` chỉ lúc build, kiểm `.output/server/wrangler.json`, deploy, kiểm `/auth` = 200, tự `wrangler rollback` nếu sai |
| Sau deploy | Ghi Worker version id và gzip. Kiểm 200 cho `/`, `/store`, `/admin`, `/auth`, `/api/manifest`, `/guide`. `/api/health` trả release |
| Cấu hình build Worker | `vite.config.ts` (compatibility_date, nodejs_compat) |
| Backup | `scripts/db-backup-to-r2.ts`, `.github/workflows/db-backup.yml`, `docs/infra/db-backup.md` |
| Runbook | `docs/security/production-security-runbook.md` (đổi khóa, rate limit, CSP, diễn tập khôi phục) |
| Workflow CI (đang không chạy vì billing) | `.github/workflows/quality.yml`, `security.yml`, `services.yml`, `db-backup.yml` |
| Quét lỗ hổng thư viện | `osv-scanner.toml` |
| AI local | `docker-compose.local-ai.yml`, `docs/LOCAL_AI_DEPLOYMENT.md` |
| Worker phụ | `services/gzv-live-chat/wrangler.jsonc`, `services/gzv-worker/Dockerfile` |

## 4. Trách nhiệm bảo mật

- **Backup đang dừng từ 07/12/2026** (P0-1). Việc số 1 của vai trò này.
- Giữ bí mật trong Worker secrets và `.env`. Không in ra log. Đổi khóa theo runbook khi có nghi ngờ.
- Một khóa cho một mục đích (P0-5: `FORM_FILL_SECRET` riêng).
- Bật Dependabot alerts. Chạy gitleaks và osv-scanner trong CI tay (P0-4).
- Xác nhận WAF và rate limiting rule trên Cloudflare (P1-9).
- Gom lỗi, giám sát uptime, cảnh báo (P1-7).
- Không để token Cloudflare hay GitHub có quyền rộng hơn cần.

## 5. Lỗi thường gặp trong vận hành của ta

- **Phụ thuộc một điểm:** GitHub Actions chết vì billing kéo theo cả backup, Quality và Security cùng chết.
- `SECURITY.md` ghi "run continuously" nhưng thực tế không chạy. Tài liệu lệch thực tế.
- OOM khi build có thể vẫn exit 0. Luôn kiểm `.output/server/wrangler.json` (`AGENTS.md`).
- Junction `node_modules` vào checkout gốc cũ, gây lỗi giả TS2307.
- Hai lockfile (`bun.lock`, `pnpm-lock.yaml`).
- Máy anh Long thiếu RAM khi nhiều bot cùng chạy tsc.

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Chạy backup tay thành công.
  - Diễn tập khôi phục vào project trống, ghi biên bản.
  - Đọc `gzv-deploy.ps1` từ đầu tới cuối.
  - Bật Dependabot alerts.
- **60 ngày:**
  - Chuyển lịch backup sang Cron Trigger hoặc `gzv-worker`.
  - Dựng uptime và gom lỗi.
  - Viết tài liệu ứng phó sự cố 1 trang.
- **90 ngày:**
  - SLO và error budget.
  - Chuyển log nặng sang R2 bằng Logpush.
  - Đo dung lượng Supabase hằng tháng và lập kế hoạch chuyển dữ liệu nặng ra ngoài.

## 7. Tài liệu (đã kiểm link)

- https://developers.cloudflare.com/workers/wrangler/
- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/workers/observability/logs/workers-logs/
- https://developers.cloudflare.com/waf/rate-limiting-rules/
- https://developers.cloudflare.com/queues/
- https://developers.cloudflare.com/hyperdrive/
- https://supabase.com/docs/guides/deployment/going-into-prod
- https://sre.google/sre-book/table-of-contents/
- https://sre.google/workbook/implementing-slos/
- https://csrc.nist.gov/pubs/sp/800/61/r3/final
- https://github.com/gitleaks/gitleaks
- https://google.github.io/osv-scanner/
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- https://12factor.net/
- https://roadmap.sh/devops
