# Tầng 3 — Thời đại AI: bảo mật LLM, quản trị agent, con người trong vòng lặp

## 3.1 Kẻ tấn công dùng AI

**Thay đổi chính.**

- AI giúp quét lỗ hổng tự động, nhanh hơn và rẻ hơn. Lỗ nhỏ như CSP lỏng, endpoint quên kiểm quyền hay tenant UUID trong URL bị tìm ra trong vài giờ chứ không còn vài tháng.
- Credential stuffing tự động.
- Phishing tiếng Việt viết bằng LLM rất trơn tru, nhắm vào chủ shop và nhân viên CSKH: giả cổng thanh toán, giả "GZV hỗ trợ".
- Deepfake giọng nói để lừa chuyển tiền.

**Phòng thủ tương ứng.**

- Giảm bề mặt tấn công.
- Rate limit và WAF.
- MFA cho admin.
- Cảnh báo bất thường.
- Đào tạo nhận diện phishing cho đội CSKH.
- Quy trình "gọi lại xác nhận" khi đổi tài khoản nhận tiền.

**Học ở đâu.**

- https://phishingquiz.withgoogle.com/
- https://www.cisa.gov/secure-our-world
- https://haveibeenpwned.com/

## 3.2 Bảo mật ứng dụng LLM (OWASP LLM Top 10 2025)

**Cần nắm.**

- LLM01 Prompt Injection, cả trực tiếp và gián tiếp qua nội dung web hay tài liệu huấn luyện.
- LLM02 Sensitive Information Disclosure.
- LLM05 Improper Output Handling: đầu ra của model là dữ liệu không tin cậy, phải làm sạch như input.
- LLM06 Excessive Agency.
- LLM10 Unbounded Consumption.

**Gắn với gzv-suite.**

- Đã tốt:
  - Chatbot chỉ trả lời, không có tool (`assist-safety.ts`).
  - Có ngân sách token (`docs/GZV_AI_GUARDRAILS.md`).
  - Lọc bí mật (`redact.ts`).
- Còn thiếu:
  - Lọc injection cho dữ liệu huấn luyện từ website tenant (P1-12).
  - `new Function` trên đầu ra AI (P1-11): đây là LLM05.

**Học ở đâu.**

- https://genai.owasp.org/llm-top-10/
- https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
- https://simonwillison.net/tags/prompt-injection/
- https://atlas.mitre.org/

## 3.3 Quản trị agent (cả bot code lẫn agent trong sản phẩm)

**Cần nắm.**

- Quyền tối thiểu.
- Hành động ghi phải có người duyệt.
- Nhật ký đầy đủ.
- Giới hạn bước và chi phí.
- Tách môi trường.
- Không để agent cầm khóa production.

**Gắn với gzv-suite.**

- Platform agent: tool ghi chỉ là đề xuất (`orchestrator.ts`).
- Đội bot code làm việc trong worktree.
- Còn thiếu: cổng merge (P0-3). Hiện bot có quyền merge mà không có kiểm tự động.

**Học ở đâu.**

- https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/
- https://www.nist.gov/itl/ai-risk-management-framework
- https://saif.google/
- https://platform.openai.com/docs/guides/safety-best-practices
- https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview

## 3.4 Con người trong vòng lặp (human-in-the-loop)

Anh Long đã nói rõ: không gạt con người ra ngoài. Nguyên tắc vận hành đề xuất cho GZV:

1. **AI đề xuất, người quyết** với những gì không đảo ngược được: tiền, xóa dữ liệu, migration, deploy production, gửi tin cho khách.
2. **Hai người** cho thay đổi quyền, tài khoản nhận tiền, lô chi trả (ADR-007 đã có duyệt 2 người cho payout).
3. **Báo cáo có số thật.** Agent phải nêu SHA, lệnh đã chạy và kết quả. Không chấp nhận "đã test" chung chung.
4. **Mọi agent chịu cùng cổng kiểm** như người: CI, review, cờ tính năng.
5. **Rà định kỳ** việc agent đã làm, theo skill `ra-soat-bot-30-ngay`.

## 3.5 AI local và dữ liệu khách

- Chạy model local (Ollama) giúp dữ liệu không rời hạ tầng. Đổi lại phải tự lo xác thực, cập nhật và giới hạn mạng.
- Học ở đâu:
  - https://ollama.com/
  - https://huggingface.co/learn
  - https://www.deeplearning.ai/short-courses/
