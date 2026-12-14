# Data / AI Engineer

## 1. Vai trò ở GZV

Phụ trách các mảng AI và dữ liệu:

- ChatBot AI (các tier).
- GZV AI platform: router nhiều model, local AI node.
- Platform agent có skill và tool.
- AI theme generator, App Builder.
- Báo cáo và BI.
- Chuyển dữ liệu nặng khỏi Supabase.

## 2. Kiến thức phải nắm

- LLM:
  - Prompt, context window, token budget.
  - RAG: chunk, embedding, truy hồi.
  - Đánh giá chất lượng (eval).
  - Định tuyến model, fallback.
- **Bảo mật LLM** (OWASP LLM Top 10 2025):
  - Prompt injection trực tiếp và gián tiếp.
  - Lộ dữ liệu giữa các tenant qua ngữ cảnh.
  - Đầu ra là dữ liệu không tin cậy.
  - Agent quá quyền.
  - Chi phí không giới hạn.
- **Quản trị agent:** tool đọc và tool ghi tách riêng, người duyệt khi ghi, nhật ký, giới hạn bước.
- AI local: Ollama, lượng tử hóa, phần cứng GPU, xác thực endpoint.
- Dữ liệu: mô hình hóa cho phân tích, dữ liệu nóng và lạnh, R2 / Analytics Engine / D1, ẩn danh hóa.
- Pháp lý: NĐ 356/2025 có quy định về xử lý dữ liệu cá nhân bằng AI và dữ liệu lớn.

## 3. Trong gzv-suite làm thế nào

| Việc | Ở đâu |
| --- | --- |
| Guardrail (một đường gọi model, trần token, chống SSRF) | `docs/GZV_AI_GUARDRAILS.md`, `src/features/ai-platform/guardrails.ts`, `router.ts`, `gateway.server.ts`, `url-guard.ts` |
| Chatbot chỉ trả lời, danh sách hành động cấm | `src/features/ai-platform/assist-safety.ts`, `chatbot.functions.ts`, `chatbot-scope.ts` |
| Tier chatbot | `docs/CHATBOT_AI_TIERS.md`, `src/features/chatbot-tiers/` |
| Platform agent (tool ghi chỉ là đề xuất) | `src/features/platform-agent/orchestrator.ts`, `skills.ts`, `docs/GZV_AI_PLATFORM_AGENT.md`, cờ `ai.platform-agent` (ẩn) |
| Provider | `src/features/ai-core/providers.server.ts` |
| AI local | `src/features/ai-platform/gzv-local.server.ts`, `local-v2/`, `local-v3/` (lọc injection ở `local-v3/memory.ts:168`), `docs/LOCAL_AI_DEPLOYMENT.md`, `docs/GZV_AI_HARDWARE_GUIDE.md`, `docker-compose.local-ai.yml` |
| Lọc bí mật | `src/lib/ai/redact.ts` |
| AI theme generator | `src/lib/theme-store/ai-generator.functions.ts` (gọi `native-collection-detector.ts`) |
| Admin bỏ hạn mức | `src/features/ai-platform/admin-bypass.server.ts` (đọc `user_roles` bằng server) |
| Plugin dev AI (repo riêng) | `StephenSouth13/gzv-ai-dev` (theo `docs/GZV_AI_GUARDRAILS.md`) |

## 4. Trách nhiệm bảo mật

- Mọi nội dung từ website tenant, tài liệu upload hay email đưa vào prompt đều là **không tin cậy**. Phải gắn nhãn và lọc dòng điều khiển (P1-12).
- Đầu ra của model **không bao giờ** chạy như mã. Bỏ `new Function` ở `native-collection-detector.ts:487` (P1-11).
- Ngữ cảnh RAG phải lọc theo `tenant_id` trước khi truy hồi, không lọc sau.
- Không đưa dữ liệu cá nhân hay bí mật vào log `[ai-trace]`.
- Node AI local phải có xác thực, không mở công khai, có giới hạn tốc độ.
- Tool ghi mới cho agent phải qua `assertHumanConfirmed` và ghi nhật ký.

## 5. Lỗi thường gặp trong mã của ta

- Chạy mã từ văn bản do AI sinh (`new Function`).
- Lọc injection mới có ở một đường (local-v3), chưa có cho dữ liệu huấn luyện chatbot.
- Hai bản DRAFT migration khác nhau cho cùng một tính năng AI và payment khi nhiều bot cùng làm.

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Đọc toàn bộ guardrail docs và `assist-safety.ts`.
  - Học OWASP LLM Top 10 và cheat sheet Prompt Injection.
  - Sửa P1-11.
- **60 ngày:**
  - Lọc injection cho dữ liệu huấn luyện (P1-12).
  - Bộ eval 50 câu cho chatbot, có câu tấn công.
  - Kiểm xác thực node AI local.
- **90 ngày:**
  - Kế hoạch dữ liệu analytics khỏi Supabase (P2-7).
  - Chính sách agent (quyền, duyệt, nhật ký).
  - Đánh giá NIST AI RMF ở mức cơ bản.

## 7. Tài liệu (đã kiểm link)

- https://genai.owasp.org/llm-top-10/
- https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/
- https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
- https://simonwillison.net/tags/prompt-injection/
- https://www.nist.gov/itl/ai-risk-management-framework
- https://atlas.mitre.org/
- https://saif.google/
- https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview
- https://platform.openai.com/docs/guides/safety-best-practices
- https://ollama.com/
- https://huggingface.co/learn
- https://www.deeplearning.ai/short-courses/
- https://roadmap.sh/ai-engineer
- https://roadmap.sh/postgresql-dba
