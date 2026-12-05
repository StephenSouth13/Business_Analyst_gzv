# AI và automation

AI gateway: `src/features/ai-platform/gateway.server.ts`. Node local được thử trước khi gọi mây. Automation: `src/modules/automations/`. F&B còn hàng đợi `fnb_jobs` cho ZNS, email, SMS, Telegram.

## Hành trình người hỏi AI

1. Mở trợ lý trong workspace hoặc chatbot website.
2. Gateway xem khóa tenant và sức khỏe node GZV AI local.
3. Có đường thì trả lời. Không có thì báo thiếu cấu hình, không bịa đoạn mẫu.
4. Content Studio đăng bài là việc khác, cần OAuth mạng xã hội.

## Hành trình automation

1. Chủ hoặc marketing tạo rule (form mới, đơn, lịch).
2. Engine xếp việc.
3. Kênh gửi chỉ chạy khi khóa của kênh đó có.
4. Thiếu khóa: trạng thái chưa cấu hình. Chiến dịch CSKH F&B hôm nay vẫn một phần ở bước gửi.

## Swimlane

```mermaid
flowchart TB
  subgraph user [Nhan vien]
    hoi["Hoi tro ly"]
    rule["Bat rule"]
  end
  subgraph gw [Gateway]
    local["Thu node local"]
    may["Goi khoa tenant"]
  end
  subgraph kenh [Kenh]
    gui["Zalo email SMS"]
  end
  hoi --> local --> may
  rule --> gui
```

## Wireframe — cần đăng nhập

```text
wireframe — cần đăng nhập
+--------------------------------------------------+
| AI    Nguon: node local | khoa tenant | chua co  |
| [ o nhap cau hoi ]                    [Gui]      |
+--------------------------------------------------+
| Automation   Ten rule    Kenh    Lan chay       |
| Don moi      ZNS          thieu khoa            |
+--------------------------------------------------+
```
