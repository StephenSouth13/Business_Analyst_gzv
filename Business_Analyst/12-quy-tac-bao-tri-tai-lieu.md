# 12 — Quy tắc giữ tài liệu

## Nguồn sự thật

| Câu hỏi | Đọc |
| --- | --- |
| Module nào hiện với ngành nào | `src/lib/workspace/modules.ts` |
| Ai được mở mục nhà hàng | `src/modules/fnb/access.ts` |
| Key quyền | `src/lib/rbac/permissions.ts` |
| Một tích hợp đã gọi đi chưa | File ghi trong [05](./05-ma-tran-tich-hop.md), rồi đối chiếu mã |
| F&B từng màn | `docs/fnb/FEATURE_STATUS.md` |
| Kiến trúc bảng và RLS | `docs/architecture/` |
| Sản phẩm để lập sprint | Thư mục này |

Theme trong `docs/theme/` là sản phẩm giao diện, không phải tài liệu BA. Không chuyển, không xoá khi dọn docs.

## Khi nào sửa

- Đổi trạng thái một tích hợp: sửa [05](./05-ma-tran-tich-hop.md) trong cùng thay đổi.
- Thêm vertical hoặc preset: sửa [02](./02-persona-vai-tro.md), [03](./03-quy-trinh-nghiep-vu.md), [04](./04-boi-canh-he-thong.md).
- Story xong hoặc bị huỷ: sửa [07](./07-product-backlog.md) và lát cắt trong [08](./08-lo-trinh-phat-hanh.md).
- Ghi ngày và commit gốc ở đầu [README](./README.md) khi rà lại toàn bộ ma trận.

## Khi dọn file cũ

1. Tìm chuỗi đường dẫn trong repo, kể cả `scripts/` và test.
2. File được mã hoặc script nhắc thì để nguyên.
3. File lỗi thời: gộp sự thật còn đúng vào tài liệu hiện hành, rồi xoá file. Lịch sử git giữ bản cũ. Không tạo lại `docs/_archive/`.
4. Sửa link còn trỏ đường cũ. Changelog lịch sử cũng bỏ đường dẫn đã xoá, không viết lại nội dung sự kiện.
5. Không xoá `docs/theme/`.

## Cấm trong docs

- Không dán khóa, chuỗi kết nối, nội dung `.env`.
- Không ghi số tài khoản đầy đủ. Nếu cần ví dụ, bốn số cuối.
- Không ghi mã học viên, số CCCD.
- Không bịa trạng thái “đã deploy” hoặc “đã áp migration”. Viết **không rõ** khi chưa chạy kiểm tra.
- Không hứa hãng vận chuyển hoặc sàn chỉ vì landing có logo.

## Kiểm tra trước khi merge tài liệu

- Khối mermaid phân tích được.
- Link tương đối trong file vừa sửa mở được.
- PR docs không kèm sửa ứng dụng, trừ khi story yêu cầu cả hai và khi đó không giấu phần mã.

Bộ này viết ngày 2026-12-04. Lần sửa sau ghi thêm một dòng ngày ở README, đừng để ngày cũ đứng một mình như thể vừa rà lại.
