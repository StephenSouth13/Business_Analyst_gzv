# 01 — Tầm nhìn và mục tiêu

## Tầm nhìn

Một tenant trên GZV Web Service vận hành được cửa hàng của mình — website, bán hàng, khách hàng, nhân sự và thu tiền — mà không phải tách sang một phần mềm cho từng ngành. Ngành nào được bật thì workspace hiện đúng module của ngành đó. Hành vi riêng của một khách hàng nằm trong dữ liệu (loại hình, theme, cờ module), không nằm trong mã gắn tên một cửa hàng.

Câu này bám `VERTICAL_MODULE_PROFILES` trong `src/lib/workspace/modules.ts` và quy tắc đa tenant trong `AGENTS.md`.

## Sản phẩm đang là gì

| Bề mặt | Ai dùng | Bằng chứng |
| --- | --- | --- |
| Workspace tenant | Chủ cửa hàng và nhân viên | `src/routes/workspace/$tenantId/` |
| POS và KDS nhà hàng | Thu ngân, bếp, bar | `src/routes/pos.$tenantId.tsx`, `src/routes/kds.$tenantId.tsx` |
| Website công khai | Khách cuối | Theme trên R2, preview `src/routes/store/preview.$slug.$.tsx` |
| Đặt chỗ công khai | Khách cuối | `src/routes/book.$tenantId.*` |
| Cổng học tập | Học viên | `src/routes/hoc-tap.$tenantId.*` |
| GZV Market | Người mua và shop | `src/routes/market/` |
| Admin nền tảng | Đội GZV | `src/routes/admin/` |

Site đang giới thiệu: `webservice.gzv.one`. Đợt này không mở site để đối chiếu từng màn hình.

## Mục tiêu sản phẩm

1. **Một workspace, nhiều ngành.** Loại hình trong mã: beauty, salon, wellness, clinic, fitness, service, automotive, hospitality, events, travel, cafe, restaurant, retail, education, real-estate, professional-services, instructor, generic.
2. **Website sửa được trên editor.** Chữ, ảnh, link, menu, chân trang, SEO đi qua biên editor (`data-edit-id` và các mốc cùng họ). Không có đường “sửa nguồn rồi khách không sửa được”.
3. **Bán và thu trên dữ liệu thật.** POS nhà hàng, đặt chỗ, học phí, đơn Market. Không có số liệu mẫu khi thiếu khóa đối tác (`src/modules/fnb/connectors.ts`).
4. **Nối dịch vụ Việt Nam khi có khóa của chính cửa hàng.** Ngân hàng (SePay, Casso), vận chuyển, hoá đơn điện tử, POS đối tác. Thiếu khóa thì màn hình nói thiếu khóa.
5. **Phân quyền theo vai, không theo tên người.** `tenant_members` đổi qua RPC. F&B thêm lớp mục được mở (`src/modules/fnb/access.ts`).

## Ngoài tầm nhìn của lát cắt này

- Không đề xuất gói Supabase trả phí. Chủ đã chốt Free plan (2026-11-06). File công khai đi R2.
- Không gắn mã một khách (id tenant, tên thương hiệu) vào `src/`.
- Lounge không phải một `WorkspaceVertical`. Bar là vai và trạm bếp trong F&B. Xem [quy trình](./03-quy-trinh-nghiep-vu.md).

## Thành công nhìn từ nghiệp vụ

| Tín hiệu | Đo ở đâu trong mã | Giới hạn |
| --- | --- | --- |
| Đơn nhà hàng đóng và có dòng thanh toán | `fnb_orders`, `fnb_payments` | Không đếm số đơn production trong đợt này |
| Khách đặt chỗ xong trên web | luồng `book.$tenantId` | Không đo tỷ lệ hoàn tất |
| Tồn kho không bán âm trên storefront đã bật | module `inventory` | POS bán lẻ ngoài F&B chưa có màn hình riêng |
| Đơn sàn ngoài về cùng một sổ | chưa có adapter TikTok Shop, Shopee, Lazada | Đây là khoảng trống, xem backlog |
| Hoá đơn điện tử có số từ nhà cung cấp | Viettel S-Invoice trong `src/modules/fnb/einvoice.ts` | MISA và VNPT trên F&B chưa gửi |

## Không rõ

- Giá gói tái cơ cấu F&B vẫn là “Liên hệ” (`src/modules/fnb/plans.ts`, theo `FEATURE_STATUS.md`). Chủ chưa chốt số trong mã.
- Theme `gzv-fnb` đang ở phiên bản nào trên store: không rõ.
- Migration F&B liệt kê trong `FEATURE_STATUS.md` đã lên database live hay chưa: không rõ.
