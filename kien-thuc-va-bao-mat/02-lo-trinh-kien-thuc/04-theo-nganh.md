# Tầng 4 — Theo ngành nghề GZV phục vụ

Mỗi ngành có 4 phần:

- **Rủi ro miền:** những gì hay sai trong ngành đó.
- **Phải biết:** quy định và chuẩn cần nắm.
- **Trong gzv-suite:** module và tài liệu liên quan.
- **Kiểm tra trước go-live.**

Các văn bản đánh dấu **[cần pháp chế xác nhận]** là bot chưa đối chiếu nguyên văn ngày 14/12/2026.

## F&B (nhà hàng, quán, chuỗi)

**Rủi ro miền.**

- Đơn QR tại bàn bị giả hoặc spam.
- Máy in bếp bị chiếm quyền.
- Ví và điểm thưởng bị gian lận.
- Đối soát chuyển khoản theo memo nhầm đơn.
- Nhân viên xem doanh thu ngoài quyền.
- Hóa đơn từ máy tính tiền sai.

**Phải biết.**

- NĐ 70/2025/NĐ-CP: hóa đơn điện tử khởi tạo từ máy tính tiền bắt buộc cho ăn uống và nhà hàng thuộc diện từ 01/06/2025.
- Luật An toàn thực phẩm 2010 **[cần pháp chế xác nhận]**, phần nhãn món và dị ứng.
- Dữ liệu số điện thoại khách thân thiết là dữ liệu cá nhân theo Luật 91/2025.

**Trong gzv-suite.**

- `src/modules/fnb/`, `src/modules/fnb/access.ts`, `docs/fnb/FEATURE_STATUS.md`
- `src/routes/api/public/fnb/print-agent.ts` (token thiết bị băm SHA-256)
- `bank-feed.$tenantId.ts` (#466)
- `src/modules/fnb/einvoice.ts`
- Luồng BA: `Business_Analyst/flows/fnb.md`

**Kiểm tra trước go-live.**

- Thử đơn QR khi chưa đăng nhập: có rate limit không.
- Token máy in thu hồi được không.
- Đối soát nhận đúng số tiền, không nhận dư im lặng.

## Bán lẻ và thương mại điện tử (website tenant, GZV Market)

**Rủi ro miền.**

- Gian lận người bán.
- Hàng giả.
- Voucher bị lạm dụng.
- Bom hàng COD.
- Hoàn tiền trùng (#463).
- Lộ dữ liệu người mua giữa các shop.
- Thu hộ không phép.

**Phải biết.**

- Luật TMĐT 122/2025/QH15 (hiệu lực 01/07/2026).
- Luật Bảo vệ quyền lợi người tiêu dùng 19/2023/QH15.
- Luật 91/2025 về dữ liệu cá nhân.
- PCI DSS: không chạm số thẻ.
- Quy định trung gian thanh toán, khi chọn chế độ pooled **[cần pháp chế xác nhận]**.

**Trong gzv-suite.**

- `src/features/market/` (`p5/money.ts`, escrow)
- `src/lib/commerce/`
- `docs/market/`
- Bộ tài liệu [sàn TMĐT](../../san-thuong-mai-dien-tu/README.md), rủi ro R1–R20

**Kiểm tra trước go-live.**

- Test cô lập workspace và shop.
- Idempotency cho hoàn tiền.
- Giữ tiền trước khi cho người bán rút.

## Giáo dục (khóa học, lớp, học viên)

**Rủi ro miền.**

- Dữ liệu học viên chưa thành niên.
- Cấp quyền khóa học 2 lần.
- Lộ mật khẩu (#465).
- Chia sẻ tài khoản.
- Lộ nội dung trả phí.

**Phải biết.**

- NĐ 356/2025 xếp dữ liệu trẻ em vào nhóm cần bảo vệ đặc biệt, phải có sự đồng ý của cha mẹ hoặc người giám hộ **[cần pháp chế xác nhận chi tiết độ tuổi]**.
- Không lưu mã học viên hay số CCCD trong tài liệu (quy tắc trong `Business_Analyst/12-quy-tac-bao-tri-tai-lieu.md`).

**Trong gzv-suite.**

- `src/lib/education/`, `docs/education-lms.md`
- `course-checkout.server.ts`, `course-grant.server.ts`
- `src/lib/education/student-portal/sanitize-snapshot.ts`

**Kiểm tra trước go-live.**

- Đường cấp quyền idempotent.
- Link đặt mật khẩu dùng 1 lần thay cho gửi mật khẩu.
- Phân quyền giáo viên chỉ thấy lớp của mình.

## Sự kiện và vé

**Rủi ro miền.**

- Bot mua vé để phe vé.
- QR vé bị sao chép, check-in 2 lần.
- Thu ×100 (#467 ở `ticket.functions.ts:1160`).
- Hoàn tiền khi sự kiện hủy.
- Quá tải lúc mở bán.

**Phải biết.**

- Luật BVQLNTD 2023, phần hoàn tiền và điều khoản.
- Thuế và hóa đơn cho vé.
- Kiểm thử tải trước giờ mở bán.

**Trong gzv-suite.**

- `ticket.functions.ts`, bảng `ticket_orders` (có policy `anon` realtime: mục 6 trong `docs/audit/00-state.md`).

**Kiểm tra trước go-live.**

- Turnstile và rate limit ở bước giữ vé.
- Mã vé ký HMAC, check-in nguyên tử.
- k6 test với số người gấp 3 lần dự kiến.

## Lưu trú và khách sạn (hospitality, booking)

**Rủi ro miền.**

- Dữ liệu giấy tờ tùy thân của khách (dữ liệu nhạy cảm).
- Đặt phòng trùng.
- Cọc và hoàn cọc.
- OTA đồng bộ sai.
- Lừa đảo giả mạo khách sạn qua tin nhắn.

**Phải biết.**

- Nghĩa vụ khai báo lưu trú với công an theo Luật Cư trú và văn bản hướng dẫn **[cần pháp chế xác nhận]**.
- Luật 91/2025 về giấy tờ tùy thân.
- NĐ 70/2025: khách sạn thuộc diện hóa đơn từ máy tính tiền.

**Trong gzv-suite.**

- `docs/hospitality/`
- `src/routes/book.$tenantId.*`
- `src/lib/booking/` (`public-manage-booking.functions.ts` có rate limit)
- Bảng `room_bookings` (policy `anon` cần rà)

**Kiểm tra trước go-live.**

- Ràng buộc chống trùng phòng ở DB (exclusion constraint).
- Mã hóa hoặc không lưu ảnh giấy tờ.
- Link quản lý đặt phòng có hạn dùng.

## Spa, beauty, fitness (dịch vụ đặt lịch)

**Rủi ro miền.**

- Dữ liệu sức khỏe hoặc tình trạng da là dữ liệu nhạy cảm theo NĐ 356/2025.
- Thẻ thành viên bị lạm dụng.
- Nhân viên tự xuất danh sách khách.

**Trong gzv-suite.**

- `Business_Analyst/flows/crm-hr.md`
- `src/features/membership`, `src/features/loyalty`

**Kiểm tra trước go-live.**

- Phân quyền xuất dữ liệu.
- Nhật ký truy cập hồ sơ khách.
