# Tầng 1 — Nền tảng

Áp dụng cho mọi người viết hoặc duyệt mã, kể cả mã do AI sinh. Mỗi mục có 3 phần: **cần nắm**, **gắn với gzv-suite**, **học ở đâu**.

## 1.1 Bảo mật web căn bản

**Cần nắm.** 10 nhóm lỗi của OWASP Top 10:2025:

1. Broken Access Control
2. Security Misconfiguration
3. Software Supply Chain Failures
4. Cryptographic Failures
5. Injection
6. Insecure Design
7. Authentication Failures
8. Software or Data Integrity Failures
9. Security Logging & Alerting Failures
10. Mishandling of Exceptional Conditions

Ngoài ra cần biết thêm về XSS, CSRF, SSRF, IDOR và API Top 10:2023, nhất là API1 (BOLA) và API6 (luồng nghiệp vụ nhạy cảm).

**Gắn với gzv-suite.**

- IDOR / BOLA: mọi server function nhận `tenantId` đều phải kiểm thành viên (xem `requireTenantPermission`).
- XSS: HTML của theme đi qua `gzv-studio-sanitize.ts`.
- SSRF: `url-guard.ts`.
- Luồng nghiệp vụ: thu tiền ×100 (#467) thuộc nhóm "Insecure Design" chứ không phải lỗi gõ nhầm.

**Học ở đâu.**

- OWASP Top 10:2025: https://owasp.org/Top10/2025/
- Bản 2021: https://owasp.org/Top10/
- OWASP API Security Top 10:2023: https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- PortSwigger Web Security Academy (miễn phí, có lab thực hành): https://portswigger.net/web-security
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/

## 1.2 Mô hình hóa mối đe dọa (STRIDE)

**Cần nắm.**

- STRIDE gồm: giả mạo (Spoofing), sửa trái phép (Tampering), chối bỏ (Repudiation), lộ thông tin (Information disclosure), từ chối dịch vụ (Denial of service), leo quyền (Elevation of privilege).
- Bốn câu hỏi của Threat Modeling Manifesto:
  1. Ta đang làm gì?
  2. Cái gì có thể hỏng?
  3. Ta làm gì với nó?
  4. Ta làm đủ tốt chưa?

**Gắn với gzv-suite.** Mỗi luồng tiền (checkout → cổng → IPN → fulfil → hoàn tiền) cần một sơ đồ luồng dữ liệu 1 trang với ranh giới tin cậy: trình duyệt, Worker, Supabase, cổng thanh toán. ADR-007 là điểm bắt đầu tốt.

**Học ở đâu.**

- https://www.threatmodelingmanifesto.org/
- https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
- https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats
- https://owasp.org/www-community/Threat_Modeling

## 1.3 Xác thực, phiên, MFA

**Cần nắm.**

- Mật khẩu: băm chậm (argon2id / bcrypt), không bao giờ lưu rõ.
- MFA và mức AAL2.
- Cookie phiên: `HttpOnly`, `Secure`, `SameSite`.
- JWT: hết hạn, không tin claim do client sửa.
- Chống credential stuffing (thường do bot và AI tự động hóa).

**Gắn với gzv-suite.**

- Supabase Auth.
- `REQUIRE_ADMIN_MFA` (`src/lib/admin/require-platform-admin.server.ts`).
- OTP khách có giới hạn 5 lần (`phone-otp.functions.ts`).
- Turnstile (`turnstile.server.ts`).
- #465 là ví dụ ngược: mật khẩu khóa học lưu dạng rõ.

**Học ở đâu.**

- https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html
- https://supabase.com/docs/guides/auth

## 1.4 Mật mã cơ bản (đủ dùng, không tự chế)

**Cần nắm.**

- Băm và mã hóa khác nhau.
- HMAC dùng để ký webhook.
- AES-GCM có nonce và AAD.
- So sánh hằng thời gian.
- Xoay khóa. Mỗi mục đích một khóa riêng.

**Gắn với gzv-suite.**

- `src/lib/payments/hmac.ts`, `timingSafeEqual` trong `bank-payment.ts`.
- Khóa tenant mã hóa AES-GCM (`src/lib/tenant-keys`).
- Backup mã hóa bằng age (`db-dump-crypto.ts`).
- Ví dụ ngược: `FORM_FILL_SECRET` dùng lại khóa service role.

**Học ở đâu.**

- https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html

## 1.5 Postgres và RLS

**Cần nắm.**

- Policy `USING` dùng cho đọc, `WITH CHECK` dùng cho ghi.
- `SECURITY DEFINER` phải kèm `SET search_path` và kiểm `auth.uid()`.
- Service role bỏ qua RLS.
- Index cho cột `tenant_id`.
- Migration chỉ thêm, idempotent.

**Gắn với gzv-suite.**

- `supabase/migrations/` (446 file).
- `has_tenant_permission`.
- `scripts/rls-matrix-check.mjs`.
- 67 hàm SECURITY DEFINER còn chờ rà.

**Học ở đâu.**

- https://supabase.com/docs/guides/database/postgres/row-level-security
- https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- https://supabase.com/docs/guides/database/database-advisors
- https://supabase.com/docs/guides/deployment/going-into-prod
- https://use-the-index-luke.com/

## 1.6 SDLC an toàn khi code cùng AI (vibe code)

**Cần nắm.**

- AI sinh mã "chạy được", nhưng hay thiếu kiểm quyền, thiếu idempotency, lẫn đơn vị và bịa tên gói (*slopsquatting*).
- Quy tắc duyệt mã AI:
  - Đọc từng dòng chạm tiền, quyền hoặc dữ liệu.
  - Viết test hỏng trước (như bot Thanh toán đã làm cho #467).
  - Không cài gói lạ khi chưa kiểm người đăng và số lượt tải.
  - Không để agent tự merge khi không có cổng kiểm.
- Công cụ:
  - SAST: Semgrep.
  - SCA: osv-scanner, Dependabot.
  - Quét bí mật: gitleaks.
  - Theo dõi sức khỏe repo: OpenSSF Scorecard.
  - Khung chuẩn: NIST SSDF, SLSA.

**Gắn với gzv-suite.**

- `AGENTS.md` đã có "Definition of done".
- Còn thiếu cổng tự động (xem [scorecard](../01-danh-gia-saas-bao-mat/01-scorecard.md) mục 3–4).

**Học ở đâu.**

- OpenSSF, hướng dẫn chỉ dẫn an toàn cho trợ lý code AI: https://best.openssf.org/Security-Focused-Guide-for-AI-Code-Assistant-Instructions
- https://csrc.nist.gov/projects/ssdf
- https://slsa.dev/
- https://scorecard.dev/
- https://semgrep.dev/docs/
- https://github.com/gitleaks/gitleaks
- https://google.github.io/osv-scanner/
- Slopsquatting: https://www.aikido.dev/blog/slopsquatting-ai-package-hallucination-attacks
- https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html
- https://docs.github.com/en/code-security
