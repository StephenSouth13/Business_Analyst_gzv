# Frontend

## 1. Vai trò ở GZV

Xây giao diện cho các phần sau:

- `/admin` và `/workspace/$tenantId`: client-only, `ssr:false`.
- Storefront có SSR.
- Website tenant chạy từ R2.
- GZV Studio, bộ chỉnh sửa dựa trên GrapesJS.

Đồng thời giữ bundle Worker dưới 7 MB gzip.

## 2. Kiến thức phải nắm

- React 19: hooks, Suspense, `lazy`. TypeScript chặt.
- TanStack Router: file-based route, loader, `params`. TanStack Query: cache, invalidation. TanStack Start: server function (`createServerFn`), SSR.
- Vite: build, code splitting, `import.meta.env.SSR`.
- Tailwind + shadcn/Radix.
- GrapesJS: component, trait, block, storage manager.
- Bảo mật phía client:
  - XSS và React (`dangerouslySetInnerHTML`).
  - CSP.
  - Không để bí mật trong bundle (mọi biến `VITE_*` đều công khai).
  - Không tin dữ liệu ở client cho phân quyền.
- Hiệu năng: Core Web Vitals, kích thước JS ban đầu (đang khoảng 303 KB gzip, theo `docs/audit/09-final-remediation-summary.md`).

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Route (227 mục trong workspace, 63 trong admin) | `src/routes/`, gốc `src/routes/__root.tsx`, `src/routes/workspace/$tenantId/`, `src/routes/admin/` |
| Chặn thư viện chỉ chạy trên trình duyệt khỏi server bundle | `src/lib/client-only.tsx`, `src/lib/client-libs.ts`. Mẫu: `lazy(() => import.meta.env.SSR ? ssrNull() : import("./Heavy"))` |
| Stub route admin/workspace khỏi server build | `src/lib/bundle/ssr-route-stubs.ts`, `vite.config.ts` |
| Component | `src/components/ui/` |
| GZV Studio | `src/features/theme-store/components/studio/`, `src/lib/theme-store/gzv-studio-schema.ts`, làm sạch `src/lib/theme-store/gzv-studio-sanitize.ts` |
| Cờ tính năng ở UI | `src/lib/features/catalog.ts` (mặc định `hidden`) |
| i18n | `src/lib/i18n.tsx`, `src/lib/i18n-dict-*.ts` |
| Test UI | vitest + happy-dom (`vitest.config.ts`), file `*.test.tsx` cạnh component |
| Lint | `eslint.config.js`. Prettier chỉ trên file đã đổi, **không chạy cho cả repo** |

Lệnh kiểm trước PR (`AGENTS.md`, Definition of done):

    npx tsc --noEmit
    npx eslint <file đã đổi>
    npx prettier --check <file đã đổi>
    npx vitest run --reporter=dot <thư mục đã đổi>
    npm run build   # đo server gzip, so với 7 MB

## 4. Trách nhiệm bảo mật

- Mọi HTML do tenant, AI hoặc import cung cấp phải qua sanitizer trước khi render. Không thêm `dangerouslySetInnerHTML` mới khi không có test sanitizer.
- Ẩn nút ở UI **không phải** phân quyền. Server phải kiểm lại.
- Không đưa khóa bí mật vào biến `VITE_*`. Chỉ khóa publishable của Supabase được công khai.
- Không dùng `eval` hay `new Function`. Tránh làm CSP phải nới thêm.
- Số tiền: dùng một hàm định dạng chung, ghi rõ đơn vị nguồn là đồng hay đồng×100.
- Link do người dùng nhập: chặn `javascript:` (xem `src/lib/security/public-url.ts`).

## 5. Lỗi thường gặp trong mã của ta

- Import tĩnh thư viện nặng từ module SSR chạm tới. Đã từng làm Worker phình lên khoảng 8,9 MB, trước GDL-41 (`docs/ARCHITECTURE.md` §5).
- Hiển thị tiền thấp hoặc cao gấp 100 lần do nhầm đơn vị: #460 (CSV thanh toán, phí gia hạn).
- Sửa tay `routeTree.gen.ts`. PR #461 có 22 dòng sửa tay, cần xem kỹ diff.
- Trang tính năng đã tắt vẫn vào được: dead-end.
- `href` tương đối lưu ở khóa `global:` hay `__site:` làm hỏng link trên mọi trang.

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - TanStack Router và Start docs.
  - Đọc `AGENTS.md` mục Worker bundle.
  - Sửa 3 lỗi nhỏ có test.
  - Chạy build và đọc báo cáo gzip.
- **60 ngày:**
  - Làm một tính năng sau cờ, từ hidden lên beta.
  - Viết test cho một sanitizer.
  - Học CSP và thử bỏ `'unsafe-eval'` ở chế độ report-only (P1-6).
- **90 ngày:**
  - Làm chủ GZV Studio: thêm một widget `data-gzv-widget` có sanitizer và test render.
  - Giảm JS ban đầu về gần 200 KB.

## 7. Tài liệu (đã kiểm link)

- https://react.dev/learn
- https://tanstack.com/start/latest
- https://tanstack.com/router/latest
- https://tanstack.com/query/latest
- https://vite.dev/guide/
- https://www.typescriptlang.org/docs/handbook/intro.html
- https://tailwindcss.com/docs
- https://ui.shadcn.com/docs
- https://grapesjs.com/docs/
- https://vitest.dev/guide/
- https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html
- https://web.dev/articles/vitals
- https://roadmap.sh/frontend
