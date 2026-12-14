# Tầng 2 — Kiến trúc SaaS

## 2.1 Đa tenant

**Cần nắm.**

- Ba mô hình: silo, bridge, pool. gzv-suite là **pool**: chung bảng, tách bằng `tenant_id` và RLS.
- "Noisy neighbor": một tenant dùng quá nhiều làm chậm các tenant khác.
- Hạn mức theo gói.
- Không gắn cứng tenant trong mã.
- Dữ liệu cấu hình theo tenant.

**Gắn với gzv-suite.**

- `docs/decisions/ADR-001-workspace-model.md`
- `src/lib/workspace/modules.ts` (`VERTICAL_MODULE_PROFILES`)
- `tenant_module_feature_overrides`
- `src/lib/workspace/tenant-agnostic-code.test.ts`

**Học ở đâu.**

- https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html
- https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview
- https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/approaches/overview
- https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html

## 2.2 Billing, thanh toán, thuế

**Cần nắm.**

- Ledger kép, append-only.
- Idempotency key.
- Đối soát với sao kê.
- Saga có bù trừ.
- Tiền lưu số nguyên, **một đơn vị**.
- Hóa đơn điện tử.
- PCI DSS: không bao giờ chạm số thẻ. Dùng trang của cổng để giảm phạm vi.

**Gắn với gzv-suite.**

- `docs/payments/ADR-007-payments-tax.md`
- `src/lib/payments/`
- `src/features/billing/`
- `src/lib/tax`
- `docs/ARCHITECTURE.md` §3 (saga, `PaymentProvider`)

**Học ở đâu.**

- https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Payment_Gateway_Integration_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Transaction_Authorization_Cheat_Sheet.html
- https://microservices.io/patterns/data/saga.html
- https://stripe.com/docs/webhooks (mô hình webhook tham chiếu tốt)
- https://www.pcisecuritystandards.org/standards/pci-dss/
- VNPay: https://sandbox.vnpayment.vn/apis/docs/thanh-toan-pay/pay.html
- PayOS: https://payos.vn/docs/

## 2.3 SLO, SLA, quan sát hệ thống

**Cần nắm.**

- SLI, SLO, error budget.
- Ba trụ quan sát: log, metric, trace.
- Cảnh báo theo triệu chứng (khách bị ảnh hưởng), không theo nguyên nhân.
- Status page.

**Gắn với gzv-suite.** `/api/health` và Workers Logs đã có. Chưa có SLO, gom lỗi hay uptime (P1-7).

**Học ở đâu.**

- https://sre.google/sre-book/table-of-contents/
- https://sre.google/workbook/implementing-slos/
- https://developers.cloudflare.com/workers/observability/logs/workers-logs/
- https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html

## 2.4 Sao lưu, khôi phục (DR), ứng phó sự cố

**Cần nắm.**

- RPO (mất tối đa bao nhiêu dữ liệu) và RTO (mất bao lâu để chạy lại).
- Quy tắc 3-2-1: 3 bản, 2 loại phương tiện, 1 bản ngoài hệ thống chính.
- Backup chưa thử khôi phục thì **coi như chưa có**.
- Vòng đời sự cố theo NIST SP 800-61r3.

**Gắn với gzv-suite.**

- `docs/infra/db-backup.md`
- `docs/security/production-security-runbook.md`
- Backup đã dừng từ 07/12 (P0-1).

**Học ở đâu.**

- https://csrc.nist.gov/pubs/sp/800/61/r3/final
- https://12factor.net/

## 2.5 Edge và giới hạn nền tảng

**Cần nắm.**

- Giới hạn của Worker: CPU, bộ nhớ, kích thước bundle.
- R2.
- Queues, Durable Objects, Hyperdrive.
- WAF và rate limiting rule.

**Gắn với gzv-suite.** Bundle dưới 7 MB, `ssr:false` cho admin/workspace, Go worker cho việc nặng.

**Học ở đâu.**

- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/workers/
- https://developers.cloudflare.com/r2/
- https://developers.cloudflare.com/queues/
- https://developers.cloudflare.com/hyperdrive/
- https://developers.cloudflare.com/waf/rate-limiting-rules/

## 2.6 Tuân thủ pháp luật Việt Nam và quốc tế

Thông tin pháp luật đã đối chiếu ngày 14/12/2026 trên cổng chính phủ. **Không thay cho tư vấn luật.**

| Văn bản | Hiệu lực | Liên quan gzv-suite | Link |
| --- | --- | --- | --- |
| Luật Bảo vệ dữ liệu cá nhân **91/2025/QH15** | 01/01/2026 | Toàn bộ dữ liệu khách cuối của mọi tenant. Đồng ý, quyền chủ thể, thông báo vi phạm | https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578.htm |
| **NĐ 356/2025/NĐ-CP** (thay NĐ 13/2023) | 01/01/2026 | Danh mục dữ liệu nhạy cảm (tài chính, sức khỏe, trẻ em…). Có quy định về AI và điện toán đám mây | https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-356-2025-nd-cp-468371.htm |
| Luật An ninh mạng **116/2025/QH15** (thay Luật ANM 2018 và Luật ATTT mạng 2015) | 01/07/2026 | Nghĩa vụ của doanh nghiệp cung cấp dịch vụ trên không gian mạng | https://vanban.chinhphu.vn/?docid=216499&pageid=27160 |
| Luật Thương mại điện tử **122/2025/QH15** | 01/07/2026 | Sàn GZV Market, website bán hàng của tenant | https://vanban.chinhphu.vn/?docid=216503&pageid=27160 |
| **NĐ 70/2025/NĐ-CP** sửa NĐ 123/2020 về hóa đơn | 01/06/2025 | Hóa đơn điện tử khởi tạo từ máy tính tiền cho bán lẻ, ăn uống, khách sạn, giải trí… (POS/F&B) | https://baochinhphu.vn/nhung-noi-dung-moi-cua-nghi-dinh-so-70-2025-nd-cp-ve-hoa-don-chung-tu-102250903091616929.htm |
| Luật Bảo vệ quyền lợi người tiêu dùng **19/2023/QH15** | 01/07/2024 | Trách nhiệm của nền tảng số trung gian, hợp đồng mẫu | https://congbaocdn.chinhphu.vn/CongBaoCP/VanBan/2023/6/39843/45917-1-2023865-86619-2023-qh15.pdf |
| PCI DSS v4 | Chuẩn ngành thẻ | Không lưu số thẻ. Dùng trang của cổng | https://www.pcisecuritystandards.org/standards/pci-dss/ |

Nguồn tra cứu văn bản: https://thuvienphapluat.vn/
