# CSKH / Sales / Onboarding — tài liệu nhập môn (không cần kỹ thuật)

## 1. Vai trò ở GZV

Là người đầu tiên khách gặp: tư vấn, mở workspace, hướng dẫn dùng, nhận phản ánh. **Đây cũng là mục tiêu số 1 của kẻ lừa đảo dùng AI.**

## 2. Phải hiểu về nền tảng (5 phút)

- **webservice.gzv.one** là một nền tảng chung cho nhiều ngành: F&B, spa, bán lẻ, sự kiện, giáo dục, lưu trú, sàn.
- Mỗi khách hàng doanh nghiệp có một **workspace** (tenant), quản lý ở `webservice.gzv.one/workspace/<id>`.
- **Khách của khách** (người mua, học viên, khách đặt phòng) dùng website hoặc store, ví dụ `store.gzv.one` hay tên miền riêng. Họ **không bao giờ** vào `/workspace`.
- Website sửa bằng **bộ chỉnh sửa theme**, có hai chế độ Dễ dùng và Nâng cao. Không cần lập trình.
- Tính năng mới có thể đang ở chế độ **beta**: chỉ một số khách thấy. Đừng hứa với khách tính năng chưa mở cho họ.
- Thanh toán:
  - Khách có thể nhận tiền qua VietQR hoặc chuyển khoản, VNPay, MoMo. PayOS đang được lên kế hoạch.
  - Sắp có 2 chế độ: tiền về thẳng cổng của khách, hoặc gom về GZV rồi chi trả lại.
  - Phần cài đặt này đang được hoàn thiện. Hỏi đội kỹ thuật trước khi hứa.

Hướng dẫn chi tiết cho chủ shop:

- `docs/guides/GZV_STORE_HUONG_DAN_QUAN_LY_A_Z.md`
- `docs/guides/GZV_STORE_QUAN_LY_KHO_VA_HE_THONG_A_Z.md`
- Thư mục `docs/onboarding/` (repo gzv-suite)
- Mẫu khảo sát khi đi bán: `Business_Analyst/sales-discovery-health-check-form.vi.md` (repo này)

## 3. 10 quy tắc an toàn bắt buộc

1. **Không bao giờ** hỏi hay nhận mật khẩu, mã OTP hay khóa API của khách qua chat, điện thoại hay email. GZV không cần những thứ đó để hỗ trợ.
2. **Không bao giờ** gửi mật khẩu, khóa hay file `.env` cho ai, kể cả người tự xưng "anh Long" hoặc "kỹ thuật GZV" qua kênh lạ.
3. **Đổi tài khoản nhận tiền** hay đổi chủ workspace phải **gọi lại** số đã đăng ký trước đó để xác nhận. Không làm chỉ vì một tin nhắn.
4. Cảnh giác tin nhắn "khẩn" hay "sếp cần gấp" đòi chuyển tiền hoặc đổi thông tin. AI ngày nay viết tiếng Việt rất trơn và giả được cả giọng nói.
5. Link lạ giả trang đăng nhập GZV: luôn kiểm tên miền chính xác là `gzv.one`.
6. Không chụp màn hình có số điện thoại, đơn hàng hay dữ liệu khách để gửi vào nhóm chat công khai. Nếu cần, che chỉ còn 4 số cuối.
7. Khách yêu cầu xóa dữ liệu cá nhân: ghi nhận và chuyển đúng quy trình (trang `/data-deletion`). Luật Bảo vệ dữ liệu cá nhân 91/2025 có hiệu lực từ 01/01/2026.
8. Khách báo "bị trừ tiền sai" hay "bị trừ gấp nhiều lần": **báo ngay** cho đội kỹ thuật, kèm mã đơn và thời gian. Đây là sự cố ưu tiên cao nhất.
9. Bật xác thực 2 lớp cho email và tài khoản GZV của chính mình.
10. Nghi ngờ mình đã bấm vào link xấu: báo ngay. Không xấu hổ. Báo sớm thì xử lý được.

## 4. Mẫu chuyển sự cố cho đội kỹ thuật

- Workspace (tên, không cần mã).
- Thời gian (giờ Việt Nam).
- Khách thấy gì: ảnh chụp đã che dữ liệu cá nhân.
- Mã đơn / mã giao dịch.
- Mức độ: tiền / không vào được / hiển thị sai / góp ý.

## 5. Lỗi thường gặp

- Hứa tính năng đang beta.
- Nhận mật khẩu khách "để làm hộ".
- Gửi dữ liệu khách qua Zalo cá nhân.
- Tự đổi tài khoản ngân hàng nhận tiền cho khách theo tin nhắn.

## 6. Lộ trình 30/60/90

- **30 ngày:**
  - Học 10 quy tắc trên.
  - Làm bài trắc nghiệm phishing của Google.
  - Đi hết hướng dẫn quản lý store A–Z trên một workspace demo.
- **60 ngày:**
  - Tự mở và cấu hình một workspace demo cho 2 ngành.
  - Nắm phần sửa website bằng editor.
- **90 ngày:**
  - Hướng dẫn được khách cài thanh toán.
  - Nắm khái niệm hóa đơn điện tử máy tính tiền (NĐ 70/2025) cho khách F&B và bán lẻ.

## 7. Tài liệu (đã kiểm link)

- Trắc nghiệm nhận diện phishing: https://phishingquiz.withgoogle.com/
- Kiểm email đã bị lộ: https://haveibeenpwned.com/
- An toàn cơ bản: https://www.cisa.gov/secure-our-world
- Luật Bảo vệ dữ liệu cá nhân: https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578.htm
- Hóa đơn từ máy tính tiền: https://xaydungchinhsach.chinhphu.vn/tu-1-6-ca-nhan-kinh-doanh-doanh-nghiep-nao-se-phai-su-dung-hoa-don-dien-tu-khoi-tao-tu-may-tinh-tien-119250402153802661.htm
