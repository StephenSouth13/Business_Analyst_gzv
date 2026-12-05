# 10 — Mẫu nghi thức sprint

Sprint ở đây là một vòng story đã Ready. Độ dài do đội chốt. Mẫu không thêm ước lượng ngày vào backlog.

Người tham gia tối thiểu: chủ sản phẩm (Owner Long hoặc người được giao), người viết mã, người kiểm tra. Platform admin chỉ vào khi story đụng gói hoặc tenant của khách.

## Planning

Mục tiêu: chọn lát trong [08](./08-lo-trinh-phat-hanh.md) và các story Ready vừa sức vòng này.

1. Đọc lại nhãn hiện trạng của từng story trên [05](./05-ma-tran-tich-hop.md).
2. Bỏ story chưa Ready. Ghi vì sao, một dòng.
3. Với story cần key, ghi ai xin khóa và sandbox nào. Không có khóa thì story chỉ được nhận nếu tiêu chí gồm cả nhánh thiếu khóa.
4. Chốt “xong vòng này” bằng danh sách mã story, không bằng một câu chung.

Ghi lại:

| Story | Vào vòng | Chưa vào vì |
| --- | --- | --- |
| | | |

## Daily

Mười lăm phút. Mỗi người ba câu:

1. Story nào đã có tiêu chí xanh.
2. Story nào đang kẹt, kẹt ở khóa, schema, hay cách hiểu.
3. Hôm nay sẽ làm tiêu chí nào.

Không sửa tầm nhìn trong daily. Lệch phạm vi thì trả về planning.

## Review

Chạy story trên môi trường đã nói trong story.

1. Đọc tiêu chí. Làm đúng thao tác của persona.
2. Thử nhánh thiếu khóa nếu story có.
3. Ghi đạt hoặc chưa. Chưa thì story quay lại backlog, không đổi tiêu chí cho khớp bản demo.
4. Nếu có deploy, ghi lệnh đã chạy. Nếu chưa, ghi chưa.

| Story | Đạt | Chưa vì | Đã deploy |
| --- | --- | --- | --- |
| | | | Không, trừ khi ghi có |

## Retro

Ba cột, mỗi cột ít dòng.

| Giữ | Đổi | Thử vòng sau |
| --- | --- | --- |
| | | |

Câu hỏi có sẵn, trả lời bằng việc vừa xảy ra:

- Có chỗ nào báo thành công khi việc chưa tới máy chủ không.
- Có tài liệu nào vẫn mô tả trạng thái cũ sau khi mã đổi không.
- Có bí mật nào suýt vào commit hoặc vào docs không.

Việc “đổi” phải thành một hành động có người nhận, hoặc là một dòng trong [12](./12-quy-tac-bao-tri-tai-lieu.md).
