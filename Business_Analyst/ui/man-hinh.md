# Ảnh giao diện

Chụp ngày 2026-12-04 bằng Playwright (Chromium hệ thống) trên `pnpm exec vite dev` cổng 8080. Máy không có `.env`. Biến Supabase chỉ là URL mẫu `https://example.supabase.co` và một chuỗi placeholder để client khỏi ném lỗi “thiếu biến”. Không có khóa production, không có dữ liệu tenant.

Ảnh WebP, mỗi file dưới 300 KB, nằm trong [assets](../assets/).

Trang workspace, POS, KDS, editor và HQ không mở được không cần đăng nhập. Khung của chúng là wireframe trong [flows](../flows/README.md), mỗi khung có dòng **wireframe — cần đăng nhập**.

## App local

### Đăng nhập

`/auth` trả 200. Form email và mật khẩu. Sau khi đăng nhập, app định tuyến về Store, Workspace hoặc Admin.

![Trang đăng nhập, rộng 1280](../assets/auth.webp)

Bước: khách hoặc nhân viên mở `/auth`, chọn Sign in hoặc Create account, gửi form. Không có phiên thì không vào workspace.

![Cùng form trên rộng 390](../assets/auth-mobile.webp)

### Theme Store

`/store` trả 200. Bộ lọc hiện “0 results” vì không có database thật.

![Theme Store trống catalog](../assets/store.webp)

Bước: duyệt theme đã published, lọc giá và loại, thêm giỏ. Catalog rỗng ở ảnh này là do thiếu dữ liệu, không phải store production trống.

### Cẩm nang

`/guide` trả 200. Ô tìm “payments, domain, Zalo, CSV”.

![Trang cẩm nang](../assets/guide.webp)

### Đặt chỗ không có tenant

`/book` trả 200 và nói phải mở `/book/<tenant-id>`. Không có wizard dịch vụ khi thiếu id.

![Trang book gốc](../assets/book.webp)

### Trang chủ

`/` đứng ở khung chờ. Catalog theme không về vì không có database. Không có ảnh trang chủ đã đủ khối.

### Market và livestream

`/market` và `/market/live` rơi vào biên lỗi của app (HTTP 500) khi server không nối được Supabase. Ảnh dưới là màn lỗi thật, không phải sàn hàng.

![Market khi thiếu database](../assets/market-error.webp)

## Theme tĩnh

Các file HTML trong `docs/theme/` mở bằng máy chủ tĩnh cổng 8099. Đây là nguồn theme, chưa qua Worker và chưa resync.

### GZV Store

`docs/theme/gzv-market/index.html`. Banner nói giá và tồn được kiểm khi đặt. Ô mã ưu đãi nói mã do cửa hàng cấp.

![Trang chủ GZV Store tĩnh](../assets/theme-market.webp)

### Tài khoản theme

`docs/theme/gzv-market/tai-khoan.html`. Form lưu điện thoại và tên trên trình duyệt này, chưa phải đăng nhập nền tảng. Tra cứu đơn của app nằm ở `/tai-khoan/$tenantId`, không hiện trong file tĩnh này.

![Form lưu nhận hàng trên theme](../assets/theme-account.webp)

### Mỹ phẩm

`docs/theme/beauty-01-cosmetics/index.html`. PR #238 đã bỏ tổng tiền cứng và toast GZV Express ở bước thanh toán. Ảnh trang chủ vẫn còn dải “giao nhanh 2 giờ” và mã banner. Đó là chữ landing còn trong file, không phải adapter vận chuyển.

![Trang chủ mỹ phẩm tĩnh](../assets/theme-beauty.webp)
