# 06.1 — Phòng ban và nhân sự

Số người là **[Đề xuất]**, tính theo FTE (một người làm toàn thời gian). Pilot (GZV Dev Market, vài chục shop thử) chạy gọn, một người đội nhiều mũ. Scale (hàng trăm đến hàng nghìn shop, hàng nghìn đơn mỗi ngày) tách phòng.

## Sơ đồ tổ chức

```mermaid
flowchart TB
  CEO["Chu workspace / Giam doc san"]
  CEO --> VH["Van hanh san"]
  CEO --> PTNB["Phat trien nha ban"]
  CEO --> NH["Nganh hang"]
  CEO --> MK["Marketing va Ads"]
  CEO --> CS["CSKH"]
  CEO --> TC["Tai chinh doi soat"]
  CEO --> PC["Phap che / Kiem duyet"]
  CEO --> KT["Ky thuat, Product, Data"]
  CEO --> LG["Logistics"]
```

## Nhân sự theo phòng

| Phòng | Nhiệm vụ | Pilot | Scale | Công cụ chính |
| --- | --- | --- | --- | --- |
| **Vận hành sàn** | Giám sát đơn, SLA, sự cố, chính sách, báo cáo hằng ngày | 1 | 6–10 (ca ngày, ca tối, trưởng ca) | Mục Sàn trong `/workspace` |
| **Phát triển nhà bán** (seller success, onboarding) | Tìm shop, hỗ trợ đăng ký, huấn luyện, chăm shop lớn | 1 | 8–15, chia theo ngành | Duyệt người bán, CRM |
| **Ngành hàng** | Cây danh mục, hoa hồng theo ngành, chương trình, tuyển shop chủ lực | 1 (kiêm) | 1 trưởng ngành + 1–2 chuyên viên mỗi ngành lớn | Danh mục, báo cáo |
| **Marketing và Ads** | Banner, voucher sàn, chiến dịch, affiliate, quảng cáo, nội dung | 1 | 6–12 (performance, content, affiliate, KOL) | Khuyến mãi, quảng cáo, affiliate |
| **CSKH** | Hỗ trợ buyer và seller, khiếu nại, đổi trả | 1–2 | 10–30, ca 7 ngày | Hàng đợi khiếu nại, chat |
| **Tài chính đối soát** | Đối soát, duyệt rút tiền, hoàn tiền, báo cáo thuế | 1 (kiêm kế toán) | 4–8 | Sổ cái, rút tiền |
| **Pháp chế và kiểm duyệt** | Duyệt Mall, bản quyền, hàng cấm, sản phẩm | 1 (bán thời gian pháp chế + 1 kiểm duyệt) | 2 pháp chế + 6–12 kiểm duyệt | Hàng chờ duyệt |
| **Kỹ thuật, Product, Data** | Xây và chạy sàn, bảo mật, dữ liệu | 4–6 (xem dưới) | 20–35 | Repo, CI, giám sát |
| **Logistics** | Quản lý hãng và đối tác kho, sự cố giao | 1 (kiêm) | 4–8 | Cổng đối tác, hãng |
| **Quản lý chung** | Giám đốc sàn, điều phối | 1 | 1 + 5 trưởng bộ phận | |
| **Tổng** | | **~12–16** | **~70–150** | |

Con số scale phụ thuộc tự động hóa (kiểm duyệt bán tự động, chatbot CSKH) và khối lượng đơn. Cách ước lượng: 1 CSKH cho khoảng 800–1.200 đơn/ngày khi có chatbot lọc; 1 kiểm duyệt cho 300–500 sản phẩm mới/ngày [Đề xuất, cần hiệu chỉnh theo dữ liệu thật].

## Đội kỹ thuật, product, data

| Vai trò | Pilot | Scale | Ghi chú |
| --- | --- | --- | --- |
| Product owner (chủ sản phẩm) | 1 (Long) | 2–3 theo mảng | Chịu trách nhiệm backlog |
| Business analyst | 1 | 2–3 | Duy trì bộ tài liệu này |
| Tech lead / kiến trúc sư | 1 | 2 | Quyết định kỹ thuật, review |
| Lập trình viên full-stack | 2 | 12–18 | Chia squad |
| QA / kiểm thử | 1 | 4–6 | Kiểm thử thật mọi luồng |
| Thiết kế UI/UX | 1 (hoặc thuê ngoài) | 3–4 | Thiết kế theme, bộ chỉnh sửa |
| Hạ tầng / bảo mật (DevSecOps) | 0,5–1 | 3–4 | Kho mã, bí mật, giám sát |
| Data / BI | 0,5 | 3–4 | Phân tích theo theme |

## Vai trò kiêm nhiệm trong pilot

- Chủ workspace kiêm Giám đốc sàn và duyệt Mall.
- Một người vận hành kiêm CSKH cấp 1.
- Tài chính đối soát ở pilot do kế toán hiện có làm, duyệt hai người bằng chủ workspace.

## Năng lực bắt buộc trước khi mở rộng

1. Quy trình duyệt người bán và sản phẩm có người chịu trách nhiệm, SLA.
2. Đường dây nóng sự cố (hàng giả, lừa đảo, rò dữ liệu) có người trực.
3. Người chịu trách nhiệm tuân thủ pháp lý thương mại điện tử và dữ liệu cá nhân (xem [rủi ro](../07-kpi-rui-ro/02-rui-ro.md)).

## Ánh xạ RACI mức cao

| Quy trình | Vận hành | PT nhà bán | Ngành hàng | CSKH | Tài chính | Pháp chế | Kỹ thuật |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Duyệt người bán | A | R | C | I | I | C | I |
| Duyệt sản phẩm | C | I | A | I | I | R khi nhạy cảm | I |
| Đối soát, rút tiền | I | I | I | I | A,R | I | C |
| Khiếu nại | C | I | I | A,R | R hoàn tiền | C | I |
| Chiến dịch | C | C | R | I | C ngân sách | I | I |
| Phát hành tính năng | C | I | I | I | I | C | A,R |

R = làm. A = một người chịu. C = hỏi. I = báo.
