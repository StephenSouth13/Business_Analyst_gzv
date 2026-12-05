# 14 — Definition of Ready theo epic

Cửa chung nằm ở [09](./09-definition-of-ready-done.md). Một story chỉ vào sprint khi cửa chung đạt và dòng epic của nó đạt.

| Epic | Thêm vào Ready |
| --- | --- |
| E1 | Có tên sàn, chiều đồng bộ (ai là sổ chính), và sandbox. Không có sandbox thì story chỉ nhận nhánh “thiếu khóa”. |
| E2 | Có hãng trong `CARRIER_IDS` hoặc story ghi là gỡ lời hứa, không thêm hãng giả. |
| E3 | Có nhà cung cấp (Viettel đã có, MISA hoặc VNPT) và bộ trường khóa. Không xuất số hoá đơn giả. |
| E4 | Có tên thiết bị hoặc ghi “chưa chọn hãng”. POS bán lẻ nói rõ tái sử dụng POS nhà hàng hay màn mới. |
| E5 | Provider nằm trong `LIVE_PROVIDERS`. TikTok Live không vào sprint. |
| E6 | Nói rõ đơn đối tác có thành đơn bàn GZV hay chỉ dòng báo cáo. |
| E7 | Có câu chữ hiện tại trên `staff.index.tsx` và câu chữ thay thế. |
| E8 | Có slug theme và danh sách file. Scanner là một tiêu chí, không phải việc sau. |
| E9 | Có license id cách thử, không có tên miền thật của khách trong tài liệu. |
| E10 | Có form nguồn và tenant đích. Cấm ghi lead sang tenant khác. |
| E11 | Phân biệt ATTLOG nhà hàng và điểm danh lớp. |
| E12 | Nói nguồn trả lời (node local hoặc khóa). Cấm câu mẫu. |
| E13 | Có kênh và trạng thái khi thiếu khóa. |
| E14 | Có tên cờ. Việc sửa dữ liệu không được chỉ tồn tại trong cảnh 3D. |
| E15 | Đã có mã. Ready của việc còn lại chỉ là deploy hoặc resync, ghi rõ chưa làm. |
| E16 | Có file `docs/theme/gzv-market/script.js` và path `/tai-khoan.html`. Không sửa hành vi `/profile` của người đã đăng nhập nếu story không nói. |

Done của mọi epic vẫn là Done chung: test của đường đó xanh, không secret, ma trận 05 cập nhật nếu trạng thái đổi, và nói rõ đã deploy hay chưa.
