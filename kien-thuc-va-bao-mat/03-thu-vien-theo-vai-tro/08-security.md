# Security

## 1. Vai trò ở GZV

Chủ trì mô hình mối đe dọa, rà mã nhạy cảm, quản lý lỗ hổng, đào tạo đội và phối hợp ứng phó sự cố. Hiện chưa có người chuyên trách. Vai trò này nên giao rõ cho một người, có bot hỗ trợ.

## 2. Kiến thức phải nắm

- OWASP Top 10:2025, ASVS 5.0 (mức L2 là mục tiêu cho gzv-suite), API Top 10:2023, LLM Top 10 2025.
- Threat modeling theo STRIDE.
- Bảo mật đa tenant: RLS, IDOR/BOLA.
- Toàn vẹn thanh toán: chữ ký, idempotency, đối soát.
- Chuỗi cung ứng: SCA, SBOM, quét bí mật, slopsquatting.
- Mối đe dọa thời AI: kẻ tấn công dùng AI quét lỗ, credential stuffing, phishing do LLM viết.
- Pháp lý: Luật 91/2025, NĐ 356/2025, Luật ANM 116/2025. Nghĩa vụ thông báo vi phạm.

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Chính sách | `SECURITY.md` (cần sửa phần "run continuously") |
| Runbook | `docs/security/production-security-runbook.md` |
| Audit trước | `docs/audit/03-rls-policy-audit.md`, `05-api-storage-audit.md`, `06-api-rbac-worker-security.md`, `00-state.md` |
| Bộ thư viện bảo mật | `src/lib/security/` (rate limit, header/CSP, body limit, Turnstile, same-origin, public-url, private-host, redact, audit alerts) |
| Guardrail AI | `docs/GZV_AI_GUARDRAILS.md`, `src/features/ai-platform/assist-safety.ts`, `url-guard.ts` |
| Sanitizer | `src/lib/theme-store/gzv-studio-sanitize.ts`, `sanitize-*.server.ts`, `src/lib/theme-import/sanitize-imported-html.ts` |
| Kiểm tra SQL bảo mật | `scripts/security/tenant-security-guard.dryrun.sql`, `scripts/sql-checks/postmerge-security-fixes` |
| Đánh giá này | [01-scorecard.md](../01-danh-gia-saas-bao-mat/01-scorecard.md), [02-danh-sach-sua.md](../01-danh-gia-saas-bao-mat/02-danh-sach-sua.md) |

## 4. Trách nhiệm bảo mật (cốt lõi)

- Giữ danh sách P0/P1/P2 và báo tiến độ thật.
- Rà mọi PR chạm: tiền, auth, RLS, migration, sanitizer, khóa, AI tool.
- Duy trì "quy tắc duyệt mã AI" cho đội bot.
- Diễn tập phishing và hướng dẫn CSKH.
- Chủ trì postmortem khi có sự cố.

## 5. Mẫu lỗi hệ thống trong mã của ta (cần tìm thêm theo mẫu)

| Mẫu | Ví dụ đã thấy | Cách tìm thêm |
| --- | --- | --- |
| Tiền không có kiểu | #467, #460, #459 | Grep `_cents` đi vào hàm nhận đồng |
| Gọi ngoài trước khi khóa | #463, #464 | Grep chỗ gọi cổng hay email trước `update … status` |
| Tin URL hoặc input cho định danh | #466 | Route `$tenantId` trong `/api/public` |
| Bí mật rõ hoặc dùng chung | #465, `FORM_FILL_SECRET` | Grep `metadata` chứa password hay token |
| Fail-open | rate limit DB | Grep `catch` trả `allowed: true` |
| Chạy mã từ dữ liệu | `native-collection-detector.ts:487` | Grep `new Function`, `eval` |
| Service role không kiểm quyền | 17 file (P1-3) | Quét heuristic như trong scorecard |
| CSP lỏng | `'unsafe-eval'` | Header live |

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Làm chủ scorecard này.
  - Đẩy P0-3, P0-4, P0-5 xong.
  - Làm hết lab Access control, Business logic và XSS của PortSwigger.
- **60 ngày:**
  - Rà 67 hàm SECURITY DEFINER.
  - Threat model 3 luồng tiền.
  - CSP report-only.
  - Tài liệu ứng phó sự cố.
- **90 ngày:**
  - Tự chấm theo ASVS L2 (chọn các chương V1, V2, V6, V8, V13).
  - Diễn tập sự cố trên bàn (tabletop).
  - Báo cáo tuân thủ Luật 91/2025 cùng pháp chế.

## 7. Tài liệu (đã kiểm link)

- https://owasp.org/Top10/2025/
- https://owasp.org/www-project-application-security-verification-standard/
- https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- https://genai.owasp.org/llm-top-10/
- https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/
- https://cheatsheetseries.owasp.org/
- https://portswigger.net/web-security
- https://atlas.mitre.org/
- https://csrc.nist.gov/projects/ssdf
- https://csrc.nist.gov/pubs/sp/800/61/r3/final
- https://scorecard.dev/
- https://slsa.dev/
- https://semgrep.dev/docs/
- https://www.aikido.dev/blog/slopsquatting-ai-package-hallucination-attacks
- https://roadmap.sh/cyber-security
