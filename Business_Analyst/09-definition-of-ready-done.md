# 09 — Definition of Ready và Definition of Done

Áp cho story trong [backlog](./07-product-backlog.md). Cửa kỹ thuật đầy đủ hơn nằm ở `AGENTS.md`. File này là cửa mà Product Owner và đội dùng trong sprint.

## Definition of Ready

Story được kéo vào sprint khi đủ các ý sau.

1. Có một người dùng trong [02](./02-persona-vai-tro.md), một việc, một lý do.
2. Tiêu chí nghiệm thu viết được thành Given, When, Then và kiểm được.
3. Nêu trạng thái hiện tại bằng nhãn của [05](./05-ma-tran-tich-hop.md): mã, phần, UI, hoặc chưa có, kèm file.
4. Nếu cần khóa đối tác, story nói “cần key” và hành vi khi thiếu khóa là không có số liệu mẫu.
5. Nếu đụng bảng hoặc quyền, story nêu bảng và role. Không giao “làm phân quyền sau”.
6. Nếu đụng chữ trên theme, story yêu cầu biên editor, không sửa nguồn cho một khách.
7. Không chứa bí mật, số tài khoản đầy đủ, số CCCD, mã học viên.
8. Phụ thuộc story khác được ghi. Chưa Ready thì để ở backlog, không nhét vào sprint cho đủ chỗ.

## Definition of Done

Story xong khi đủ các ý dưới đây. Thiếu ý nào thì chưa demo là xong.

1. Mọi tiêu chí nghiệm thu của story đúng trên mã. Thiếu khóa thì kiểm nhánh thiếu khóa, không thay bằng dữ liệu giả.
2. `npx tsc --noEmit` và eslint trên file đã sửa.
3. Vitest cho luật mới hoặc cho hồi quy của đường vừa chạm.
4. Đổi schema: file migration mới, idempotent, người viết áp trong ngày, `npm run db:check` sau khi live. Không sửa migration đã áp.
5. Đổi quyền hoặc policy: `npm run test:rls` và sync ma trận RBAC nếu grant đổi.
6. Màn hình người dùng: xem trên site hoặc ghi rõ chưa xem được và vì sao.
7. Không commit khóa. Không special-case một tenant trong `src/`.
8. [05](./05-ma-tran-tich-hop.md) hoặc `FEATURE_STATUS.md` cập nhật nếu trạng thái tích hợp đổi.
9. `git push` không được ghi là đã deploy. Deploy là bước riêng, nói rõ đã chạy hay chưa.

## Done của riêng tài liệu

Một PR chỉ sửa docs xong khi:

- Mermaid trong PR phân tích được.
- Link tương đối trong `docs/` trỏ tới file còn tồn tại.
- Không đụng `src/` trừ khi story yêu cầu mã.
- Ghi trong commit phần chưa áp và chưa deploy.

## Không coi là Done

- Nút báo thành công khi chỉ ghi `localStorage`.
- Landing hứa hãng vận chuyển hoặc sàn mà `src/` chưa gọi.
- Ảnh chụp một màn hình mà không bấm được luồng chính.
