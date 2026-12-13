# GZV Web Service — bộ tài liệu Business Analyst

Bộ này mô tả sản phẩm **all-in-one** đang có trong mã `gzv-suite` (F&B, bán lẻ, spa, giáo dục, đặt chỗ, sự kiện, CRM, website, sàn GZV Market). Đọc mã ngày **2026-12-04**, gốc `origin/main` commit `7db52228` (sau PR #236–#240). Không đọc `.env`, không gọi API đối tác, không hỏi database live.

**Không rõ trên production:** migration nào đã áp, Worker nào đang chạy, theme nào đã resync. `docs/fnb/FEATURE_STATUS.md` cũng ghi mã trên `main` chưa được khẳng định đã deploy. Mọi hàng “đã có trong mã” nghĩa là có đường gọi thật, chưa phải “đang chạy tại cửa hàng khách”.

## Cách đọc trạng thái

| Nhãn | Nghĩa |
| --- | --- |
| Đã có trong mã | Có HTTP, RPC hoặc ghi database. Cần khóa hoặc thiết bị của tenant thì ghi thêm “cần key”. |
| Một phần | Có một đoạn đường, thiếu đoạn khác. |
| Chỉ giao diện hoặc cần key | Có màn hình hoặc chỗ lưu khóa, adapter không gửi đi hoặc trả chưa hỗ trợ. |
| Chưa có | Không có trong `src/`. Lời trên theme hoặc landing không tính. |
| Không rõ | Không suy được từ mã trong đợt này. |

## Mục lục

| # | Tài liệu | Dùng khi |
| --- | --- | --- |
| 01 | [Tầm nhìn và mục tiêu](./01-tam-nhin-san-pham.md) | Chốt sản phẩm đang hướng tới |
| 02 | [Persona và vai trò](./02-persona-vai-tro.md) | Viết story theo người dùng |
| 03 | [Quy trình nghiệp vụ](./03-quy-trinh-nghiep-vu.md) | F&B, bán lẻ, spa, giáo dục, đặt chỗ, sự kiện |
| 04 | [Bối cảnh hệ thống và bản đồ module](./04-boi-canh-he-thong.md) | Nhìn ranh giới nền tảng |
| 05 | [Ma trận tích hợp](./05-ma-tran-tich-hop.md) | Kết quả audit Phần 1 |
| 06 | [Dữ liệu và phân quyền](./06-ma-tran-du-lieu-phan-quyen.md) | Ai được thấy số tiền, bếp, học vụ |
| 07 | [Product backlog](./07-product-backlog.md) | Epic, story, tiêu chí nghiệm thu, MoSCoW |
| 08 | [Lộ trình phát hành](./08-lo-trinh-phat-hanh.md) | Thứ tự lát cắt, không hẹn ngày |
| 09 | [Definition of Ready / Done](./09-definition-of-ready-done.md) | Cửa vào và cửa ra của story |
| 10 | [Mẫu nghi thức sprint](./10-mau-nghi-thuc-sprint.md) | Planning, daily, review, retro |
| 11 | [Thuật ngữ](./11-thuat-ngu.md) | Từ dùng chung |
| 12 | [Quy tắc giữ tài liệu](./12-quy-tac-bao-tri-tai-lieu.md) | Sửa docs mà không làm lệch mã |
| 13 | [RACI](./13-raci.md) | Ai chịu trách nhiệm từng epic |
| 14 | [Definition of Ready theo epic](./14-dor-theo-epic.md) | Cửa vào riêng, cộng cửa chung ở 09 |
| 15 | [Ma trận truy vết](./15-truy-vet.md) | Story → route hoặc file → test |

Luồng, sơ đồ và ảnh màn hình:

| Tài liệu | Nội dung |
| --- | --- |
| [Hành trình và swimlane](./flows/README.md) | Từng module: hành trình, BPMN dạng swimlane, wireframe chỗ cần đăng nhập |
| [Sequence API](./diagrams/sequences.md) | Checkout, IPN, khớp sao kê, vận đơn, publish theme, nối tên miền |
| [Trạng thái](./diagrams/states.md) | Đơn, đặt chỗ, vòng đời theme |
| [ERD](./diagrams/erd.md) | Bảng chính, lấy từ migration |
| [C4](./diagrams/c4.md) | Bối cảnh và container |
| [Ảnh giao diện](./ui/man-hinh.md) | Ảnh Playwright của trang công khai, hoặc wireframe |

Tài liệu đã có, giữ nguyên:

- [Biểu mẫu discovery bán hàng](./sales-discovery-health-check-form.vi.md)
- Sơ đồ CSDL BeautyOS: [PNG](./db_diagram/BeautyOS.png), [PDF](./db_diagram/BeautyOS.pdf) — sơ đồ cũ của lõi làm đẹp, không phải toàn bộ schema hiện tại.

Chi tiết vận hành F&B theo từng màn hình: [docs/fnb/FEATURE_STATUS.md](../fnb/FEATURE_STATUS.md). Kiến trúc kỹ thuật: [docs/architecture](../architecture/system-overview.md).

```mermaid
flowchart LR
  vision["01 Tam nhin"] --> persona["02 Vai tro"]
  persona --> flow["03 Quy trinh"]
  flow --> context["04 Boi canh"]
  context --> integ["05 Tich hop"]
  integ --> access["06 Phan quyen"]
  access --> backlog["07 Backlog"]
  backlog --> release["08 Lo trinh"]
  release --> gates["09 Ready va Done"]
```

## Bộ tài liệu sàn thương mại điện tử

Đặc tả đích cho sàn (theme sàn thuộc một workspace, pilot GZV Dev Market, `dev-store.gzv.one`) nằm ở thư mục riêng, viết 2026-12-14: [san-thuong-mai-dien-tu](../san-thuong-mai-dien-tu/README.md). Gồm mô hình kinh doanh, vai trò và phân quyền, sitemap và wireframe, luồng nghiệp vụ, kiến trúc dữ liệu mục tiêu, tổ chức và Agile/Scrum, KPI và rủi ro. Phần mô tả mã hiện có của sàn vẫn ở [flows/marketplace.md](./flows/marketplace.md) và epic E1, E4 của [07](./07-product-backlog.md).
