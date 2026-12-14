# Thư viện kiến thức theo vai trò

Dành cho cả đội GZV: người, và cả bot làm vai trò đó. Mọi file đều tập trung vào **nền tảng của ta và công cụ ta dùng thật**, không phải kiến thức chung chung.

Công cụ chính:

- Giao diện: TanStack Start / Router / Query, Vite, React 19, Tailwind, shadcn/Radix.
- Hạ tầng: Cloudflare Workers / R2 / wrangler.
- Dữ liệu: Supabase Postgres + RLS.
- Bộ chỉnh sửa: GrapesJS (GZV Studio).
- Thanh toán: VNPay / MoMo / SePay, PayOS đang lên kế hoạch.
- Vận hành: cờ tính năng `/admin/features`, `scripts/deploy/gzv-deploy.ps1`, vitest, Figma, GitHub.

Mỗi file có 7 phần:

1. Vai trò ở GZV
2. Kiến thức phải nắm
3. Trong gzv-suite làm thế nào (đường dẫn file thật)
4. Trách nhiệm bảo mật
5. Lỗi thường gặp trong mã của ta
6. Lộ trình 30/60/90 ngày
7. Tài liệu đã kiểm link

| # | Vai trò | File |
| --- | --- | --- |
| 1 | UI/UX Design | [01-ui-ux.md](./01-ui-ux.md) |
| 2 | Frontend | [02-frontend.md](./02-frontend.md) |
| 3 | Backend | [03-backend.md](./03-backend.md) |
| 4 | Solution Architect | [04-solution-architect.md](./04-solution-architect.md) |
| 5 | Business Analyst | [05-business-analyst.md](./05-business-analyst.md) |
| 6 | QA / Tester | [06-qa-tester.md](./06-qa-tester.md) |
| 7 | DevOps / SRE | [07-devops-sre.md](./07-devops-sre.md) |
| 8 | Security | [08-security.md](./08-security.md) |
| 9 | Product / Project Manager | [09-product-project-manager.md](./09-product-project-manager.md) |
| 10 | Data / AI Engineer | [10-data-ai.md](./10-data-ai.md) |
| 11 | CSKH / Sales / Onboarding (không cần kỹ thuật) | [11-cskh-sales-onboarding.md](./11-cskh-sales-onboarding.md) |
| 12 | FDE: Forward Deployed Engineer, kỹ sư triển khai gzv-suite tại khách (mới, 14/12) | [12-fde.md](./12-fde.md) |

## Điều ai cũng phải biết (đọc trước file vai trò)

1. **Một sản phẩm, nhiều tenant.** Workspace là tenant. Không gắn cứng tên hay mã tenant trong `src/`; test `src/lib/workspace/tenant-agnostic-code.test.ts` sẽ chặn.
2. **Tenant A không bao giờ đọc được dữ liệu của tenant B.** Mọi tính năng phải trả lời được câu "ai được thấy cái này, kiểm ở đâu".
3. **Tiền là bất biến số 1.** Hôm nay ta có 7 lỗi tiền (#458–#467). Ai chạm tiền phải đọc `docs/payments/ADR-007-payments-tax.md`.
4. **Tính năng mới mặc định ẩn** sau `/admin/features` (`src/lib/features/catalog.ts`).
5. **Một bộ chỉnh sửa:** GZV Studio. Mọi trang khách thấy phải sửa được bằng editor, không làm trang cứng.
6. **Bí mật không bao giờ ra khỏi `.env`**: không dán vào chat, tài liệu, log hay ảnh chụp.
7. **Không bịa kết quả.** Báo SHA, lệnh đã chạy và số pass/fail thật.

## Ma trận trách nhiệm bảo mật (tóm tắt)

| Việc | UI/UX | FE | BE | SA | BA | QA | DevOps | Sec | PM | Data/AI | CSKH | FDE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kiểm quyền ở server | | C | **R** | A | C | V | | V | | C | | |
| Làm sạch HTML / theme | C | **R** | R | A | | V | | V | | | | C |
| Toàn vẹn tiền | C | C | **R** | A | R | V | | V | I | | I | V |
| Bí mật và khóa | | | R | C | | | **R** | A | | R | | R |
| Backup / DR | | | C | A | | V | **R** | C | I | | | |
| Dữ liệu cá nhân (Luật 91/2025) | R | R | R | C | **R** | V | | A | R | R | R | R |
| AI / agent | C | C | R | A | C | V | | V | C | **R** | I | C |
| Phishing / xác minh khách | | | | | | | | C | | | **R** | R |
| Triển khai tại khách, tích hợp, bàn giao | C | C | C | A | C | V | C | C | I | C | R | **R** |

R = làm, A = chịu trách nhiệm cuối, C = góp ý, V = kiểm chứng, I = được báo.
