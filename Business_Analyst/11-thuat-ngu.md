# 11 — Thuật ngữ

| Từ | Nghĩa trong GZV |
| --- | --- |
| Tenant | Một khách hàng của nền tảng. Dữ liệu gắn `tenant_id`. |
| Chủ | `tenant_owner`. Người chịu cửa hàng. |
| Platform admin | Nhân viên GZV vận hành mọi tenant. Không phải quản lý một quán. |
| Vertical | Loại hình trong `WorkspaceVertical`. Quyết định module được hiện. |
| Module | Một mục workspace (`inventory`, `restaurant`, `education`…). |
| Preset F&B | Gói mục màn hình: chủ, quản lý, thu ngân, bếp, bar, phục vụ, lễ tân, marketing, kế toán. |
| Theme | Giao diện website bán trong Theme Store. Sửa bằng editor, phát hành bằng script register hoặc sync. |
| License | Giấy phép theme của một tenant. Một tenant có thể có nhiều site. |
| R2 | Kho tệp Cloudflare. Thay Supabase Storage. |
| RLS | Policy trên Postgres. Cửa cuối của phân quyền. |
| Cần key | Mã gọi đối tác đã có và từ chối chạy khi chưa có khóa của tenant. |
| POS GZV | Màn `PosScreen` của nhà hàng. |
| POS đối tác | CukCuk, KiotViet, Sapo, iPOS. Kéo đơn vào, không thay quầy. |
| KDS | Màn bếp trên trình duyệt. Trần 600 phiếu. |
| Agent in | Chương trình `tools/fnb-print-agent` gửi ESC/POS qua cổng 9100. |
| VietQR | Ảnh chuyển khoản từ BIN và số tài khoản của quán. Không phải cổng thẻ. |
| SePay, Casso | Dịch vụ báo biến động số dư. Webhook vào `bank-feed`. |
| HĐĐT | Hoá đơn điện tử. F&B gửi được Viettel S-Invoice. MISA và VNPT chưa gửi. |
| Market | Sàn trong GZV, khác website theme của tenant và khác Shopee. |
| Content Studio | Đăng bài mạng xã hội. Không đồng bộ đơn sàn. |
| Livestream Market | Phát hoặc nhúng video và ghim món. |
| Live event F&B | Đêm nhạc, giữ ghế, thu tiền. Không phát video. |
| Escrow Market | Trạng thái tiền đang ở cổng thanh toán được phép. Không phải ví nội bộ tự bịa số dư. |
| MoSCoW | Must, Should, Could, Won't của backlog. |
| Không rõ | Chưa kiểm tra được từ mã hoặc chưa ai xác nhận production. |
| Swimlane | Sơ đồ một hàng mỗi vai. Trong bộ này là mermaid `flowchart` có `subgraph`. |
| Wireframe | Khung màn hình vẽ bằng chữ hoặc mermaid, ghi đúng câu “wireframe — cần đăng nhập”. Không phải ảnh chụp. |
| IPN | Instant Payment Notification. Máy chủ cổng gọi ngược khi khách đã trả tiền. |
| Bank-feed | Webhook SePay, Casso hoặc HMAC báo tiền vào. |
| Scanner theme | `ThemeScanner` trong Theme Store admin. Đọc theme và báo lỗi QA. |
| GZV AI local | Node mô hình trên hạ tầng GZV, gateway thử trước khi gọi API mây. |
| HQ | Cảnh văn phòng 3D của platform admin, sau cờ `admin.hq-office`. |

Đừng dùng “đồng bộ sàn” khi chỉ mới có nhãn trong portfolio agency. Đừng dùng “đã live” khi mới có file trong repo.
