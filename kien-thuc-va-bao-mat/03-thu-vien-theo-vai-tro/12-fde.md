# FDE — Forward Deployed Engineer (kỹ sư triển khai tại khách hàng)

Bổ sung ngày 2026-12-14 theo yêu cầu của anh Long. Nguồn chính là video [“FDE - nghề hot thời AI - những thông tin từ Anthropic và Gartner”](https://www.youtube.com/watch?v=1auRP7Q3NN4) của kênh Study with Tiến (46 phút, đăng 09/12/2026).

Bot không xem video. Bot đọc **phụ đề tiếng Việt** của video (tải bằng yt-dlp) cùng phần mô tả. Các con số trong video là của tác giả, ông diễn giải lại từ Gartner và tin tuyển dụng của Anthropic. Bot **chưa đối chiếu** với báo cáo gốc của Gartner: trang Gartner trả 403 và cần tài khoản trả phí.

## 1. FDE là gì, khác các vai khác thế nào

**Định nghĩa** (theo Gartner, video phút 3:17): kỹ sư của bên cung cấp công nghệ được **gắn thẳng vào đội của khách hàng**, thường ngồi tại chỗ, để đưa một ứng dụng (thường là AI) **từ bản thử (POC) lên vận hành thật**. Họ làm giải pháp may đo theo dữ liệu, quy trình, quy định và hệ thống sẵn có của khách. Video ví FDE như "người thợ may đến tận nhà".

**Nguồn gốc.**

- Palantir khởi xướng mô hình này từ những năm 2000 (video phút 6:32).
- Palantir chia làm 2 vai: **Strategist ("Echo")** định hình bài toán và kiến trúc tích hợp; **Engineer ("Delta")** ngồi cạnh chuyên gia nghiệp vụ và viết mã trên hệ thống thật.
- Chọn sai vai so với mức sẵn sàng của khách thì rất tốn kém (phút 7:05–8:59).

| Vai | Làm gì | Đo bằng gì |
| --- | --- | --- |
| **FDE** | Sở hữu kết quả từ thiết kế tới production, ngồi cùng khách, sửa tại chỗ, đưa bài học về sản phẩm lõi | **Kết quả kinh doanh của khách**, và khách có tự vận hành được không |
| Sales Engineer / Solutions Engineer | Demo, chứng minh kỹ thuật trước bán, trả lời câu hỏi kỹ thuật | Hợp đồng ký được |
| Tư vấn (consultant) / dịch vụ truyền thống | Làm theo SOW, milestone, tính giờ hoặc trọn gói, thay đổi qua change request | Bàn giao đúng milestone |
| CSKH / Onboarding | Hướng dẫn dùng sản phẩm có sẵn, xử lý phản ánh | Hài lòng, giữ chân |

**Ba nguyên tắc của "FDE thật"** (video phút 12:13):

1. Chịu trách nhiệm về **kết quả đo được** cho khách, không dừng ở bàn giao.
2. **Gắn chặt với đội của khách**, sửa tại chỗ thay vì đi vòng qua ticket.
3. Đo bằng **outcome**, không đo bằng số giờ hay số license bán thêm.

**"FDE washing"** là gắn nhãn FDE cho dịch vụ tư vấn thường. Phép thử: sau dự án, bài học có quay về làm sản phẩm lõi tốt hơn không, hay khách sau lại làm từ đầu. Video dẫn dự báo của Gartner: tới 2028, dưới 20% dự án FDE biến được nhu cầu lặp lại thành tính năng lõi (phút 13:41–14:04).

**Một số con số trong video (diễn giải lại):**

- Tin tuyển FDE tăng hơn 800% trong 9 tháng đầu 2025 (theo Financial Times).
- Gartner dự báo khoảng 70% doanh nghiệp sẽ bỏ hệ agentic AI do FDE của nhà cung cấp xây, tới 2028. Lý do: chi phí leo thang và khách không tự phát triển tiếp được.
- 59% prototype GenAI không lên được production (Gartner 2024).
- Phân bổ công sức: khám phá 40–60 %, đánh giá chất lượng 15–20 %, **viết mã chỉ khoảng 15 %** (phút 22:12).

## 2. Vì sao GZV cần vai FDE

gzv-suite là một nền tảng chung, nhưng mỗi khách có "dáng người" riêng:

- Nhà hàng có menu, máy in bếp, VietQR, hóa đơn máy tính tiền.
- Khách sạn có phòng, cọc, OTA.
- Trường học có lớp, học viên.
- Sự kiện có vé, check-in.
- Thêm theme may đo, App Builder, chatbot AI huấn luyện theo dữ liệu của khách.

"Chặng cuối" (last mile, phút 20:16) là đưa nền tảng vào đúng dữ liệu, quy trình và hệ thống cũ của **từng tenant**. Đó là việc của FDE ở GZV.

Ràng buộc đặc thù của GZV, để FDE không thành người làm gia công:

- **Không gắn cứng tenant trong mã**: test `src/lib/workspace/tenant-agnostic-code.test.ts` sẽ chặn. Nhu cầu riêng của khách đi vào **dữ liệu và cấu hình**: `tenant_module_feature_overrides`, theme vertical, settings.
- **Không dựng trang cứng.** Mọi thứ phải sửa được bằng bộ chỉnh sửa (GZV Studio / overrides).
- **Nhu cầu lặp lại ở 2–3 khách** thì đưa về sản phẩm lõi: một module, một widget `data-gzv-widget` hay một preset ngành, qua cờ tính năng. Đây là phép thử chống "FDE washing" áp vào GZV.

## 3. Kỹ năng cần có

Theo 6 nhóm kỹ năng Gartner nêu trong video (phút 16:44), áp vào GZV:

| Nhóm | Ở GZV nghĩa là |
| --- | --- |
| 1. Kỹ thuật sâu, full-stack, có AI | TanStack/React, server function, Supabase + RLS, Cloudflare Worker/R2, GZV Studio. Cấu hình chatbot và agent (`docs/GZV_AI_GUARDRAILS.md`) |
| 2. Xử lý dữ liệu (data wrangling, ETL) | Nhập menu, sản phẩm, khách hàng, học viên từ Excel / Google Sheets / hệ cũ (`src/lib/sheet-sync`, `docs/google-sheets-sync`). Làm sạch trước khi nhập. Context cho chatbot |
| 3. Giải quyết vấn đề | Biến "tôi muốn khách đặt bàn qua Zalo rồi tự in bếp" thành lộ trình kỹ thuật và một bản chạy được |
| 4. Giao tiếp với các bên | Chủ quán, kế toán, quản lý ca, IT thuê ngoài của khách. Nói được tiền, thuế và quy trình, không chỉ nói kỹ thuật |
| 5. Ownership | Sở hữu kết quả từ khảo sát tới go-live và tới khi khách tự vận hành |
| 6. Học nhanh, thích nghi | Mỗi ngành một luật chơi ([Tầng 4](../02-lo-trinh-kien-thuc/04-theo-nganh.md)) |

**Kỹ năng thời AI.**

- Tin tuyển FDE của Anthropic nhấn mạnh **MCP server** (ổ cắm chuẩn nối AI với hệ thống của khách), **sub-agent** và **agent skill** (sổ tay quy trình cho AI) (phút 15:01).
- Ở GZV, tương đương là: router AI và node local, platform agent có skill và tool (`src/features/platform-agent/skills.ts`), chatbot theo tier.
- **Mức tự chủ của AI agent** (phút 34:28): chọn bậc cho **từng loại việc**, không chọn một bậc cho cả hệ thống.
  1. Chỉ gợi ý.
  2. Soạn sẵn, chờ duyệt.
  3. Tự làm, báo cáo lại, có nút hoàn tác.
  4. Tự chủ, kiểm ngẫu nhiên.
- Ví dụ GZV:
  - Tóm tắt đánh giá khách: bậc 4.
  - Soạn tin nhắn nhắc khách: bậc 2.
  - Hoàn tiền, đổi tài khoản nhận tiền: bậc 1, người quyết.
- Mức này khớp với `src/features/ai-platform/assist-safety.ts` và tool ghi chỉ là đề xuất trong `orchestrator.ts`.

## 4. FDE làm việc trên gzv-suite thế nào (đường dẫn thật, commit `96dd232e`)

| Giai đoạn | Việc | Ở đâu |
| --- | --- | --- |
| Trước khi nhận việc | Khảo sát nhu cầu, chấm "sức khỏe" doanh nghiệp | `Business_Analyst/sales-discovery-health-check-form.vi.md` (repo này), `src/features/health-check/` |
| Kiểm tích hợp trước (integration burn test, phút 26:44) | Liệt kê hệ cần nối (ngân hàng, cổng thanh toán, Zalo, Google, máy in, OTA). Ước thời gian xin quyền và khóa. Quá nửa dự án thì thu hẹp phạm vi | `docs/clients/conglang-can-cung-cap.md` (mẫu "khách cần cung cấp gì"), `Business_Analyst/05-ma-tran-tich-hop.md` |
| Mở tenant | Tạo workspace, chọn ngành (vertical), module | `src/lib/admin/tenant-provisioning.functions.ts` (có rate limit `admin_tenant_provision`), `src/routes/admin/tenants.tsx`, `src/lib/workspace/modules.ts` (`VERTICAL_MODULE_PROFILES`) |
| Thành viên và quyền | Mời chủ, quản lý, nhân viên. Chỉ cấp đúng quyền | `src/routes/workspace/$tenantId/settings.members.tsx`, `settings.roles.tsx`, `src/lib/rbac/permissions.ts` (thành viên chỉ qua `set_tenant_member`) |
| Checklist theo ngành | Nhà hàng: menu, bàn, QR, máy in, ca | `docs/onboarding/restaurant-checklist.md`, `docs/fnb/FEATURE_STATUS.md` |
| Website / theme | Chọn theme, sửa bằng editor (Dễ dùng / Nâng cao). Đưa site cũ vào bằng Scanner | GZV Studio `src/features/theme-store/components/studio/`, `src/features/theme-store/lib/theme-scanner-io.ts`, `src/lib/theme-import/`. Nội dung live của tenant lưu ở `theme_store_tenant_customizations` (`AGENTS.md`) |
| Tên miền | Gắn tên miền riêng, routing | `src/lib/site-routing` |
| Tích hợp | Khóa API của tenant (mã hóa), tích hợp bên ngoài | `src/routes/workspace/$tenantId/settings.keys.tsx`, `settings.integrations.tsx`, `src/lib/tenant-keys/providers.ts`, `src/lib/integrations-hub` |
| Thanh toán: 2 chế độ thu tiền | **(a) direct**: tiền về thẳng cổng VNPay/MoMo của tenant. Phải nhập khóa, bấm Test thành công, đăng ký IPN URL ở cổng. **(b) pooled**: thu về merchant GZV, ghi `tenant_id`, đối soát rồi chi trả. Mặc định là pooled. Chỉ chủ (owner) đổi được, và chế độ mới chỉ áp cho đơn tạo sau lúc đổi | `docs/payments/ADR-007-payments-tax.md` §3.9. **[Từ PR #461, chưa merge ngày 14/12]**: trang `/workspace/<id>/settings/payments`, cờ `payments.tenant-collection` và `payments.settings-page` (đều ẩn), chế độ lưu ở `tenant_settings` key `payments.collection`, khóa ở `fnb_integration_credentials` |
| Cờ tính năng | Bật beta cho đúng tenant pilot. Không bật cho mọi người | `/admin/features` (`src/routes/admin/features.tsx`, `src/lib/features/catalog.ts`, nấc hidden → admin_only → beta → everyone) |
| App Builder | Cấu hình app di động. Khóa Apple/Google nhập ở form riêng | `src/routes/workspace/$tenantId/app-builder.*.tsx`, `src/lib/app-builder`, `docs/app-builder` |
| Chatbot / AI | Huấn luyện theo nội dung của khách, chọn tier, đặt hạn mức | `src/features/ai-platform/chatbot.functions.ts`, `docs/CHATBOT_AI_TIERS.md`, `docs/GZV_AI_GUARDRAILS.md` |
| Theme riêng cho khách | Đăng theme lên store hoặc R2 **chỉ khi anh Long cho phép** | `scripts/register-theme-product.mjs`, `scripts/sync-theme-source-to-r2.mjs` |
| Ghi chép khách | Ghi những gì khách cần cung cấp và quyết định riêng | `docs/clients/` |

**Nhịp làm việc** (theo video phút 31:40–34:01):

- Ngồi cạnh người làm thật: thu ngân, bếp, lễ tân, giáo vụ.
- **Mỗi tuần có một bản chạy trên dữ liệu thật** của tenant, ở chế độ beta.
- Tài liệu yêu cầu (PRD) cập nhật theo phát hiện mới.
- Trượt tuần thì đổi hướng ở sprint sau. Nhiều tuần liền không có gì chạy được là dự án đã trôi thành tư vấn.

**Bàn giao** (phút 38:28–41:40):

- Mỗi FDE đi kèm một **người phía khách** (shadow), ví dụ quản lý cửa hàng, ngay từ tuần đầu.
- Tiêu chí rút người ghi rõ: khách tự sửa website bằng editor, tự thêm sản phẩm và nhân viên, tự xử lý một sự cố go-live.
- Tài liệu vận hành là sản phẩm bàn giao bắt buộc.

**Sở hữu trí tuệ** (phút 29:30):

- Phần chung (kết nối cổng, chuẩn đăng nhập, widget) đưa về sản phẩm lõi GZV.
- Phần tạo khác biệt của khách (quy trình riêng, nội dung, bộ tiêu chí) thuộc về khách. Ghi rõ trong hợp đồng.

## 5. Trách nhiệm bảo mật với dữ liệu khách

- **Dữ liệu cá nhân** của khách cuối (số điện thoại, đơn hàng, học viên, khách lưu trú) chịu Luật 91/2025/QH15 và NĐ 356/2025.
  - Chỉ nhập trường cần dùng.
  - Không giữ file Excel của khách trên máy cá nhân sau khi nhập.
  - Không gửi dữ liệu qua Zalo hay email cá nhân.
- **Khóa và mật khẩu của khách** (cổng thanh toán, Apple, Google, Zalo):
  - Khách tự nhập vào form khóa của tenant. FDE **không nhận qua chat**.
  - Không ghi vào `docs/clients` hay ghi chú.
  - Khóa được mã hóa AES-GCM (`src/lib/tenant-keys`).
- **Không dùng tài khoản admin nền tảng để làm thay khách** khi một vai trò trong workspace đủ dùng. Quyền tối thiểu.
- **Thanh toán:**
  - Trước go-live, test một giao dịch thật nhỏ.
  - Kiểm **số tiền khách bị trừ khớp giá đơn**: bài học #467, thu gấp 100 lần.
  - Kiểm tiền về đúng merchant: bài học #461.
  - Chế độ direct phải Test cổng thành công.
- **Không bỏ qua quy trình bảo mật hay mua sắm của khách** cho nhanh (phút 37:02). Đi tắt hôm nay thành vấn đề khi kiểm toán sau này.
- **AI:**
  - Nội dung của khách đưa vào chatbot là dữ liệu không tin cậy (prompt injection).
  - Không bật agent ghi dữ liệu khi chưa chọn bậc tự chủ.
  - Không dùng "AI ngoài luồng" (shadow AI) không được duyệt.
- Mọi thay đổi theo yêu cầu riêng của khách **không được** thành `if (tenantId === …)` trong mã.

## 6. Lỗi thường gặp

Ghép từ video và từ lịch sử của chính GZV:

| Lỗi | Nguồn |
| --- | --- |
| Chọn sai bài toán: làm thứ đẹp nhưng không phải nỗi đau lớn nhất của khách | Video phút 23:48 |
| Kẹt ở khâu xin quyền và khóa (cổng thanh toán, tên miền, Apple), hết thời gian mà chưa chạy được gì | Video, và thực tế: sandbox PayOS và HĐĐT vẫn đang chờ |
| Làm nhanh mà thiếu kỷ luật: script dùng một lần, chỉ người làm mới bảo trì được | Video phút 24:01 |
| Bỏ ngỏ bàn giao: FDE rời đi thì khách không tự vận hành được | Video phút 24:01, 38:28 |
| Trang cứng hoặc theme mockup không sửa được bằng editor | Gần 50 theme Reeni đã phải xóa |
| Gắn mã tenant vào URL hoặc vào mã | Quy tắc của anh Long; #466 |
| Bật tính năng cho mọi tenant thay vì beta cho tenant pilot | `AGENTS.md` Roles & features |
| Hứa với khách tính năng đang beta hoặc chưa có | Bộ sàn, rủi ro R14/R17 |
| Không kiểm số tiền thật ở bước cuối | #467, #460 |
| FDE thành "người duy nhất hiểu hệ thống" của khách | Video phút 38:28 |

## 7. Lộ trình 30/60/90

- **30 ngày:**
  - Đọc `AGENTS.md`, `docs/ARCHITECTURE.md`, ADR-007, `docs/onboarding/restaurant-checklist.md`.
  - Tự mở một workspace demo cho 2 ngành.
  - Sửa website bằng GZV Studio.
  - Bật một cờ beta cho workspace demo.
  - Đọc phụ đề hoặc xem video nguồn.
  - Học khóa MCP và Agent Skills của Claude Academy.
- **60 ngày:**
  - Kèm một khách thật, có shadow phía khách.
  - Làm integration burn test.
  - Mỗi tuần một bản chạy trên dữ liệu thật.
  - Cấu hình thanh toán ở cả 2 chế độ trên tenant thử, khi #461 đã merge.
  - Viết tài liệu vận hành cho khách.
- **90 ngày:**
  - Bàn giao đạt tiêu chí rút người.
  - Đưa 1–2 nhu cầu lặp lại về sản phẩm lõi (module, widget, preset) qua PR và cờ.
  - Viết "mẫu triển khai" (playbook) cho ngành đó vào repo này.

## 8. Tài liệu (đã kiểm link 14/12/2026)

- Video nguồn (có mục lục theo phút trong phần mô tả): https://www.youtube.com/watch?v=1auRP7Q3NN4
- Tin tuyển FDE của Anthropic: https://job-boards.greenhouse.io/anthropic/jobs/5302966008
- FDE tại OpenAI: https://openai.com/careers/search/?team=forward-deployed-engineering
- https://openai.com/careers/forward-deployed-engineer-london-london-uk/
- Palantir careers: https://www.palantir.com/careers/
- a16z, "Trading Margin for Moat": https://a16z.com/services-led-growth/
- a16z, "The Palantirization of everything": https://a16z.com/the-palantirization-of-everything/
- The Pragmatic Engineer, FDE: https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers
- Model Context Protocol: https://modelcontextprotocol.io/
- MCP architecture: https://modelcontextprotocol.io/docs/learn/architecture
- Claude Agent Skills: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- Claude Academy, Introduction to MCP: https://academy.claude.com/courses/introduction-to-model-context-protocol
- Claude Academy, Introduction to agent skills: https://academy.claude.com/courses/introduction-to-agent-skills
- OWASP Agentic AI threats: https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/
- Luật Bảo vệ dữ liệu cá nhân: https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578.htm

Không đưa vào vì lúc kiểm không mở được:

- Báo cáo Gartner "Forward-Deployed Engineering Playbook" (403, cần tài khoản).
- Hai bài blog của Palantir trên `blog.palantir.com` (403).
