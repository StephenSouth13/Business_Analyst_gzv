# 15 — Ma trận truy vết

Cột test là file đang có trong repo. “Chưa có test riêng” nghĩa là chưa thấy file test cho đúng tiêu chí, không phải test chung của cả app.

| Story | Route hoặc file | Test |
| --- | --- | --- |
| E1-S1 đến E1-S4 | Không có adapter sàn | Chưa có test riêng |
| E2-S1 | `src/features/market/ghtk.server.ts`, `carrier.functions.ts` | `src/features/market/ghtk.server.test.ts` |
| E2-S2 | `carriers.ts`, `PlatformAssistant.tsx`, theme market và mỹ phẩm | `gzv-market-theme.test.ts`, `beauty-cosmetics-theme.test.ts` |
| E2-S3 | `carrier-webhook.ts`, `LiveDeliveryMapCard.tsx` | `src/features/market/p5/shipping/simulated.test.ts` chỉ cho adapter giả, không cho GPS |
| E2-S4 | Không có | Chưa có |
| E3-S1 E3-S2 | `src/modules/fnb/einvoice.ts` | `src/modules/fnb/einvoice.test.ts` |
| E3-S3 | Không có sổ MISA | Chưa có |
| E3-S4 | `src/features/market/p5/einvoice.ts` | `src/features/market/p5/p5.test.ts` |
| E4-S1 | `src/components/fnb/pos/receipt.ts`, `printing.functions.ts` | `src/lib/fnb/escpos.test.ts` cho byte in, chưa thấy test POS gọi agent lúc thu |
| E4-S2 | `PosScreen.tsx` | Chưa có test barcode POS |
| E4-S3 | Chưa có route POS bán lẻ | Chưa có |
| E4-S4 đến E4-S6 | `escpos.ts`, `AddItemDialog`, `PaymentDialog.tsx` | Chưa có test thiết bị |
| E4-S7 | `attendance-import.ts` | `src/modules/fnb/live-ops.test.ts` gọi `parseAttendanceCsv` |
| E5-S1 | `providers.ts` ghi chưa có API | `live-providers.test.ts` nếu có quy tắc provider |
| E5-S2 | `routes/market/live.$id.tsx`, `public.functions.ts` | Chưa có test thu trong player |
| E6-S1 | `pos-live.ts`, `pos-webhook.ts` | `src/modules/fnb/integrations.test.ts` |
| E6-S2 | `delivery-live.ts` | `src/modules/fnb/coverage.test.ts` cho file nhập |
| E7-S1 | `src/routes/workspace/$tenantId/staff.index.tsx` | Chưa có test câu chữ HRIS |
| E8-S1 | `theme_store_products`, `scripts/register-theme-product.mjs` | Test theme từng slug dưới `src/lib/theme-store/` |
| E8-S2 | `ThemeScanner.tsx` | `gzv-market-theme.test.ts`, `beauty-cosmetics-theme.test.ts`, `gzv-beauty-commerce-theme.test.ts` |
| E9-S1 | `vercel-deploy.functions.ts` `connectDomainCore`, `serve-site.server.ts` `resolveActiveSiteByHost` | `src/lib/theme-store/platform-host-resolve.test.ts` |
| E10-S1 | `src/lib/forms/integrations.server.ts`, CRM routes | `src/lib/forms/integrations.server.test.ts` |
| E11-S1 | `src/routes/api/public/fnb/attendance-push.ts` | `src/modules/fnb/attendance-push.test.ts` |
| E12-S1 | `src/features/ai-platform/gateway.server.ts` | `gateway.server.test.ts`, `local-ai-builder.test.ts` |
| E13-S1 | `src/modules/automations/engine.server.ts`, `src/modules/fnb/campaigns.ts` | `engine.server.test.ts` |
| E14-S1 | `src/routes/admin/index.tsx`, `hq-flag` | `src/features/admin/hq/hq-live.test.ts` |
| E15-S1 | `tai-khoan.$tenantId.*`, `guest-order-lookup.ts` | `src/lib/customer-accounts/guest-order-lookup.test.ts` |
| E15-S2 | `docs/theme/gzv-market/script.js` | `gzv-market-theme.test.ts` chưa cấm redirect `/profile` |

Đường F&B POS và KDS không có mã story “làm mới” vì đã có. Truy vết vận hành: `/pos/$tenantId` → `PosScreen.tsx` → `PosScreen.test.tsx`. `/kds/$tenantId` → `KitchenDisplay.tsx`.
