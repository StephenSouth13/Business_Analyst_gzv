# MASTER BUSINESS SPECIFICATION v1.0 — Sales Discovery & Website Health Check

**Vai trò của tài liệu này:** đây không phải một biểu mẫu thu thập dữ
liệu nội bộ đơn thuần — đây là công cụ Sale dùng **tại chỗ, khi gặp
khách hàng**, đóng vai trò như một Business Analyst / Project Manager
thật sự: khai thác đủ thông tin để hệ thống/IT có thể **quyết định đúng
hướng dựng site** thay vì đoán hoặc ép khách vào một khuôn có sẵn không
hợp.

**Mục tiêu:** Sale hoàn thành trong **10–30 phút**, thu đủ dữ liệu để
Team IT hiểu khách hàng, research bổ sung, và để hệ thống tự trả ra
**Readiness** (site đang ở giai đoạn nào) + **Build Strategy** (dựng
bằng cách nào) — xem "Bộ máy quyết định" ở cuối — mà hạn chế phải hỏi
lại khách.

**47 câu hỏi giữ nguyên nội dung** — đây là Master Schema, đủ rộng cho
nhiều loại khách hàng. Việc còn lại là biến 47 câu này thành **logic hệ
thống** (ẩn/hiện theo điều kiện, tự tính Readiness/Build Strategy), không
phải kéo dài thêm form.

> **Quy ước:** `(*)` = bắt buộc trong mọi trường hợp. Các câu khác chỉ
> hiện khi điều kiện phù hợp — xem bảng **"Conditional Logic — toàn bộ 47
> câu"** ngay sau phần câu hỏi để biết chính xác câu nào luôn hiện, câu
> nào ẩn/hiện theo câu trả lời trước đó.
>
> **v1.0 so với bản nháp trước:** (1) gộp mục *Thương hiệu & tư liệu*
> (mục 5) từ 3 mục rời thành 1 khối. (2) Tách **Readiness** (tiến trình
> discovery) ra khỏi **Build Strategy** (cách dựng site) thành 2 biến độc
> lập — không còn gộp chung thành "1 trong 3 khuyến nghị" như bản trước.
> (3) Tách **Theme Match** (có theme trung tính khớp không) ra khỏi
> **Feature Match** (có đủ khối/tính năng không) — thiếu 1 tính năng
> không còn ép phải xây theme mới. (4) Chuẩn hóa thuật ngữ: *Client-specific
> Theme* / *Neutral-Reusable Theme* / *Reusable Blocks & Components* —
> 3 khái niệm khác nhau, dùng lại được cho Theme Store sau này. (5) Định
> nghĩa rõ `show_if` cho toàn bộ 47 câu thay vì chỉ ghi chú "Nếu có".

---

## THUẬT NGỮ CHUẨN HÓA

| Thuật ngữ | Định nghĩa | Tái sử dụng được? |
|---|---|---|
| **Client-specific Theme** (Theme đóng riêng) | Theme đã gắn tên/nội dung/thương hiệu của 1 khách cụ thể — ví dụ Tung Jazz, SHM, Hotel School, Lolovi. | **Không** — kể cả khách mới cùng ngành. |
| **Neutral / Reusable Theme** (Theme trung tính) | Theme không gắn thương hiệu ai, thiết kế để dùng lại nhiều lần — ví dụ họ Portfolio (25 mẫu). | **Có** — nếu khớp phong cách/mục đích khách mới. |
| **Reusable Blocks / Components** (Khối dùng lại được) | Khối chức năng độc lập (booking, services.grid, gallery, membership.tiers…) — tồn tại độc lập với theme. | **Có** — dùng được trong bất kỳ theme nào, kể cả khi build theme mới hoặc lắp ráp từ khối rời. |

---

## NGUYÊN TẮC CHO SALE

**Sale không cần tự làm Technical Audit.**

Sale tập trung trả lời 5 câu hỏi:

> **Khách hàng là ai?**
> **Khách hàng muốn bán gì?**
> **Website phục vụ ai?**
> **Website cần khiến người dùng làm gì?**
> **IT có đủ dữ liệu để dựng website chưa?**

Các phần **Performance, Core Web Vitals, SEO Technical, Responsive,
Tracking, Security, CMS, Domain, SSL…** sẽ do hệ thống hoặc Team IT kiểm
tra sau — Sale không cần tự đánh giá.

---

## LUỒNG HIỂN THỊ (khi số hóa thành UI)

Sale không nhìn thấy 47 câu cùng lúc — UI mở dần theo 7 bước, mỗi bước
xong mới hiện bước sau. Câu nào ẩn/hiện thêm bên trong 1 bước thì theo
đúng bảng Conditional Logic bên dưới.

| Bước | Tên | Câu | Ghi chú |
|---|---|---|---|
| 1 | Basic | 1–5 | Luôn đủ 5 câu |
| 2 | Goal | 6–8 | Luôn đủ 3 câu |
| 3 | Customer | 9–13 | Luôn đủ 5 câu |
| 4 | Product | 14–18 | Luôn đủ 5 câu |
| 5 | Brand | 19–22 | Luôn đủ 4 câu |
| 6 | Website | 23–32 | 25–26 chỉ hiện nếu đã có website (xem bảng) |
| 7 | Vận hành & Bàn giao | 33–47 | 36 chỉ hiện nếu cần SEO (xem bảng) |

Sau bước 7: hệ thống tự sinh **Mục 16 (Tóm tắt)**, **Mục 17 (Readiness +
Build Strategy)**, **Mục 18 (Trạng thái bàn giao)** — Sale không tự điền.

---

## 1. THÔNG TIN CƠ BẢN

**1. Tên khách hàng / thương hiệu (\*)**
............................................................

**2. Loại khách hàng (\*)**

* [ ] Personal Branding
* [ ] Doanh nghiệp / Company
* [ ] Sản phẩm / Brand
* [ ] Dịch vụ
* [ ] Dự án
* [ ] Tổ chức / Cộng đồng
* [ ] Khác: ............................

**3. Lĩnh vực hoạt động (\*)**
............................................................

**4. Người làm việc trực tiếp (\*)**

* Họ tên:
* Chức vụ:
* SĐT / Zalo:
* Email:

**5. Người quyết định / duyệt cuối cùng**

* [ ] Chính người đang làm việc
* [ ] Người khác: ............................

---

## 2. MỤC TIÊU WEBSITE

**6. Tại sao khách hàng cần website? (\*)**

* [ ] Xây dựng thương hiệu
* [ ] Personal Branding
* [ ] Giới thiệu doanh nghiệp
* [ ] Giới thiệu sản phẩm / dịch vụ
* [ ] Tăng độ uy tín
* [ ] Thu Lead
* [ ] Tăng doanh số
* [ ] Booking / đặt lịch
* [ ] Bán hàng online
* [ ] Tuyển dụng
* [ ] SEO Google
* [ ] Chạy quảng cáo
* [ ] Làm hồ sơ năng lực online
* [ ] Thay website hiện tại
* [ ] Khác: ............................

**7. Mục tiêu quan trọng nhất của website (\*)**

> Nếu website chỉ được giải quyết **01 vấn đề**, đó là gì?
> ⚠️ *Câu này là căn cứ chính để quyết định hướng dựng site — không được bỏ trống.*

............................................................

**8. Hành động quan trọng nhất muốn khách thực hiện (\*)**

* [ ] Gọi điện
* [ ] Nhắn Zalo
* [ ] Điền Form
* [ ] Đặt lịch
* [ ] Booking
* [ ] Mua hàng
* [ ] Đăng ký
* [ ] Tải tài liệu
* [ ] Xem Profile
* [ ] Liên hệ Sale
* [ ] Khác: ............................

### CTA chính:

............................................................

---

## 3. KHÁCH HÀNG MỤC TIÊU

**9. Ai là khách hàng chính? (\*)**

............................................................

**10. Khách hàng là:**

* [ ] B2C
* [ ] B2B
* [ ] Cả hai

**11. Đặc điểm khách hàng**

* Độ tuổi:
* Khu vực:
* Nghề nghiệp / Nhóm khách:
* Khả năng chi trả:
* Nhu cầu chính:

**12. Khách hàng đang gặp vấn đề gì?**

............................................................

**13. Điều gì khiến họ chọn thương hiệu này thay vì đối thủ? (\*)**

............................................................

---

## 4. SẢN PHẨM / DỊCH VỤ

**14. Sản phẩm / dịch vụ chính (\*)**

............................................................

**15. Sản phẩm / dịch vụ ưu tiên muốn đẩy mạnh (\*)**

............................................................

**16. Khoảng giá**

* [ ] Có thể công khai
* [ ] Liên hệ để báo giá
* [ ] Theo từng trường hợp

Thông tin giá nếu có:
............................................................

**17. Điểm mạnh / USP (\*)**

> 3 lý do khách hàng nên chọn thương hiệu này.
> ⚠️ *Căn cứ chính để quyết định hướng dựng site — không được bỏ trống.*

1. ........................................................
2. ........................................................
3. ........................................................

**18. Có chương trình / ưu đãi cần đưa lên website không?**

............................................................

---

## 5. THƯƠNG HIỆU & TƯ LIỆU *(mục đã gộp)*

**19. Khách hàng hiện đã có những gì? (\*)**

*Thương hiệu:*

* [ ] Logo
* [ ] Brand Guideline
* [ ] Bộ màu thương hiệu
* [ ] Font thương hiệu

*Hồ sơ / nội dung:*

* [ ] Profile công ty
* [ ] CV / Profile cá nhân
* [ ] Brochure / Catalogue / Menu / Bảng giá
* [ ] Nội dung đã viết sẵn (đầy đủ hoặc một phần)
* [ ] Website cũ để lấy lại nội dung
* [ ] Case Study / Testimonials / Chứng nhận / Giải thưởng
* [ ] Chưa có nội dung, cần hỗ trợ viết lại

*Hình ảnh & video:*

* [ ] Ảnh chuyên nghiệp đã có
* [ ] Có ảnh nhưng cần chọn lọc
* [ ] Cần chụp mới / có thể dùng ảnh Stock tạm
* [ ] Video đã có
* [ ] Video cần sản xuất
* [ ] Chưa có nhiều tư liệu

**20. Phong cách website mong muốn (\*)**

* [ ] Modern
* [ ] Minimal
* [ ] Luxury
* [ ] Corporate
* [ ] Premium
* [ ] Trẻ / Gen Z
* [ ] Technology
* [ ] Hospitality
* [ ] Friendly
* [ ] Creative
* [ ] Elegant
* [ ] Chưa xác định
* [ ] Khác: ............................

**21. Màu sắc mong muốn**
............................................................

**22. Màu / phong cách không muốn sử dụng**
............................................................

---

## 6. WEBSITE & KÊNH HIỆN TẠI

**23. Website hiện tại**
............................................................

Nếu chưa có:

* [ ] Chưa từng có website
* [ ] Đang chuẩn bị làm website đầu tiên

**24. Các kênh đang sử dụng**

* Facebook:
* TikTok:
* Instagram:
* LinkedIn:
* YouTube:
* Google Business:
* Shopee / E-commerce:
* OTA:
* Khác:

### Nếu đã có website

**25. Khách hàng đang không hài lòng điều gì?**

* [ ] Giao diện cũ
* [ ] Không đẹp trên Mobile
* [ ] Website chậm
* [ ] Khó chỉnh sửa
* [ ] Không có CMS
* [ ] Nội dung cũ
* [ ] Không ra Lead
* [ ] Không có SEO
* [ ] Khó tìm trên Google
* [ ] Không có Tracking
* [ ] Khó mở rộng
* [ ] Website lỗi
* [ ] Không có người quản trị
* [ ] Khác: ............................

**26. 3 vấn đề lớn nhất của website hiện tại**

1. ........................................................
2. ........................................................
3. ........................................................

> **Lưu ý:** Sale chỉ ghi nhận vấn đề khách hàng phản ánh. Performance,
> SEO, Tracking, Security… sẽ được hệ thống/IT kiểm tra sau.

---

## 7. CẤU TRÚC WEBSITE

**27. Những trang khách hàng cần (\*)**

* [ ] Trang chủ
* [ ] Giới thiệu
* [ ] Sản phẩm
* [ ] Dịch vụ
* [ ] Chi tiết sản phẩm / dịch vụ
* [ ] Dự án
* [ ] Portfolio
* [ ] Case Study
* [ ] Đội ngũ
* [ ] Gallery
* [ ] Tin tức / Blog
* [ ] Tuyển dụng
* [ ] FAQ
* [ ] Booking
* [ ] Liên hệ
* [ ] Personal Profile
* [ ] Khác: ............................

**28. 3 trang quan trọng nhất (\*)**

1. ........................................................
2. ........................................................
3. ........................................................

---

## 8. TÍNH NĂNG

**29. Website cần những chức năng gì? (\*)**

* [ ] Form liên hệ
* [ ] Hotline
* [ ] Zalo
* [ ] Messenger
* [ ] WhatsApp
* [ ] Google Maps
* [ ] Booking
* [ ] Đặt lịch
* [ ] Đăng ký sự kiện
* [ ] Thanh toán
* [ ] Giỏ hàng
* [ ] Login / Account
* [ ] Search
* [ ] Blog
* [ ] Tuyển dụng
* [ ] Newsletter
* [ ] Download tài liệu
* [ ] Đa ngôn ngữ
* [ ] CRM / lưu Lead
* [ ] Chat
* [ ] CMS
* [ ] Khác: ............................

> `show_if` **"Thanh toán"** hoặc **"Giỏ hàng"** được chọn ở trên:
> **29a. Hình thức thanh toán mong muốn?** ☐ COD ☐ Chuyển khoản ☐ Cổng
> thanh toán online ☐ Khác: .......... — **Số lượng sản phẩm dự kiến?**
> ..........
>
> `show_if` **"Đa ngôn ngữ"** được chọn ở trên:
> **29b. Cần những ngôn ngữ nào?** ............................

**30. Có hệ thống nào cần kết nối không?**

* [ ] CRM
* [ ] POS
* [ ] Booking System
* [ ] Google Sheets
* [ ] API
* [ ] Payment Gateway
* [ ] Zalo
* [ ] Facebook
* [ ] Email
* [ ] Khác: ............................
* [ ] Không có

---

## 9. WEBSITE THAM KHẢO

**31. Website khách hàng thích**

### Website 1

Link: ........................................................
Thích điểm gì?
............................................................

### Website 2

Link: ........................................................
Thích điểm gì?
............................................................

### Website 3

Link: ........................................................
Thích điểm gì?
............................................................

**32. Website đối thủ / thương hiệu cùng ngành**

1. ........................................................
2. ........................................................
3. ........................................................

---

## 10. TÀI LIỆU SALE CẦN THU VỀ

* [ ] Logo
* [ ] Brand Guideline
* [ ] Profile
* [ ] CV
* [ ] Brochure
* [ ] Catalogue
* [ ] Menu
* [ ] Bảng giá
* [ ] Hình ảnh
* [ ] Video
* [ ] Danh sách sản phẩm
* [ ] Danh sách dịch vụ
* [ ] Nội dung giới thiệu
* [ ] Testimonials
* [ ] Case Study
* [ ] Chứng nhận
* [ ] Link Social
* [ ] Website cũ
* [ ] Website tham khảo
* [ ] Domain
* [ ] Các tài liệu khác

### Link Google Drive / Folder tư liệu

............................................................

---

## 11. DOMAIN & HẠ TẦNG

**33. Domain**

* [ ] Đã có
* [ ] Chưa có
* [ ] Cần tư vấn

Domain hiện tại:
............................................................

**34. Hosting / hệ thống hiện tại**

* [ ] Có
* [ ] Không biết
* [ ] Chưa có

Thông tin nếu có:
............................................................

---

## 12. SEO – MARKETING – TRACKING

**35. Website có cần SEO không?**

* [ ] Có
* [ ] Không
* [ ] Chưa xác định

**36. Khách hàng muốn xuất hiện trên Google với từ khóa nào?**

1. ........................................................
2. ........................................................
3. ........................................................

**37. Hiện đang chạy quảng cáo không?**

* [ ] Google Ads
* [ ] Meta Ads
* [ ] TikTok Ads
* [ ] Khác
* [ ] Không

**38. Hiện đã có**

* [ ] Google Analytics
* [ ] Google Search Console
* [ ] Google Tag Manager
* [ ] Meta Pixel
* [ ] TikTok Pixel
* [ ] Không rõ
* [ ] Chưa có

> Phần kỹ thuật sẽ do IT kiểm tra sau.

---

## 13. QUẢN TRỊ SAU BÀN GIAO

**39. Khách hàng muốn tự chỉnh sửa gì?**

* [ ] Text
* [ ] Hình ảnh
* [ ] Banner
* [ ] Sản phẩm
* [ ] Dịch vụ
* [ ] Giá
* [ ] Bài viết
* [ ] Booking
* [ ] Nhân sự
* [ ] Portfolio
* [ ] Không cần tự chỉnh
* [ ] Khác: ............................

**40. Ai sẽ quản trị website sau khi bàn giao?**
............................................................

---

## 14. DEADLINE & DỰ ÁN

**41. Deadline mong muốn (\*)**
............................................................

**42. Lý do có deadline**

* [ ] Khai trương
* [ ] Campaign
* [ ] Event
* [ ] Chạy Ads
* [ ] Ra mắt sản phẩm
* [ ] Yêu cầu nội bộ
* [ ] Không có deadline cố định
* [ ] Khác: ............................

**43. Mức độ ưu tiên**

* [ ] Cao
* [ ] Trung bình
* [ ] Thấp

**44. Ngân sách dự kiến**

* [ ] Đã xác định
* [ ] Có khoảng ngân sách
* [ ] Chưa xác định
* [ ] Muốn được đề xuất

Khoảng ngân sách nếu có:
............................................................

---

## 15. DUYỆT & NGHIỆM THU

**45. Ai là người duyệt website cuối cùng? (\*)**
............................................................

**46. Điều gì khiến khách hàng xem website là "đạt"?**
............................................................

**47. Có yêu cầu đặc biệt / điều không được phép làm?**
............................................................

---

## 16. SALE TÓM TẮT SAU BUỔI DISCOVERY

* **Khách hàng là ai?** ....................................
* **Website cần giải quyết vấn đề gì?** ....................
* **CTA chính:** ...........................................
* **Đối tượng khách hàng:** ................................
* **Sản phẩm / dịch vụ ưu tiên:** ..........................
* **Style mong muốn:** .....................................
* **3 trang quan trọng nhất:**
  1. .......................................................
  2. .......................................................
  3. .......................................................
* **Tính năng quan trọng:** ................................
* **Tài liệu còn thiếu:** ..................................
* **Deadline:** .............................................
* **Ghi chú đặc biệt:** ....................................

---

## CONDITIONAL LOGIC — toàn bộ 47 câu

Mặc định **luôn hiện**, trừ những câu liệt kê `show_if` dưới đây:

| Câu | show_if (điều kiện hiện) |
|---|---|
| 16 (sub) "Thông tin giá nếu có" | Câu 16 ≠ "Liên hệ để báo giá" |
| 23 (sub) "Chưa từng có / đang chuẩn bị" | Câu 23 không nhập link |
| **25, 26** (Không hài lòng gì / 3 vấn đề lớn nhất) | Câu 23 đã có website (có link hoặc không tick "Chưa từng có") |
| 29a (Hình thức thanh toán, số SP) | Câu 29 chọn "Thanh toán" hoặc "Giỏ hàng" |
| 29b (Ngôn ngữ cụ thể) | Câu 29 chọn "Đa ngôn ngữ" |
| 33 (sub) "Domain hiện tại" | Câu 33 = "Đã có" |
| 34 (sub) "Thông tin nếu có" | Câu 34 = "Có" |
| **36** (Từ khóa Google) | Câu 35 = "Có" |
| 44 (sub) "Khoảng ngân sách nếu có" | Câu 44 = "Đã xác định" hoặc "Có khoảng ngân sách" |

Tất cả câu khác (1–15, 17–22, 24, 27–28, 29 gốc, 30–32, 33–35, 37–43,
45–47) **luôn hiện**, không điều kiện.

---

## 17. READINESS & BUILD STRATEGY *(mục mới — 2 biến độc lập, hệ thống tự sinh)*

Đây là điểm sửa quan trọng nhất so với bản nháp trước: **Readiness**
(site đang sẵn sàng tới đâu) và **Build Strategy** (dựng bằng cách nào)
là **2 biến độc lập**, không gộp thành 1 khuyến nghị duy nhất — 1 khách
hoàn toàn có thể vừa `DEMO_READY` vừa `NEW_THEME`, hoặc vừa `DEMO_READY`
vừa `REUSE_THEME_BUILD_FEATURE`. Hai thông tin này không mâu thuẫn nhau.

**Input đọc từ:** câu 2 (loại KH), câu 3 (lĩnh vực), câu 7 (mục tiêu),
câu 8 (CTA), câu 14 (SP/DV chính), câu 17 (USP), câu 20 (phong cách),
câu 21/22 (màu muốn/tránh), câu 27/29 (trang/tính năng cần), câu 31
(website tham khảo).

### Readiness *(tiến trình, tăng dần)*

* [ ] `DISCOVERY_INCOMPLETE` — thiếu câu bắt buộc, hoặc thiếu Goal(7)/CTA(8)/USP(17)
* [ ] `DISCOVERY_READY` — đủ dữ liệu bắt buộc + Goal/CTA/USP, nhưng tư
  liệu (câu 19) chưa đủ dựng demo
* [ ] `DEMO_READY` — đủ dữ liệu + tư liệu tối thiểu để dựng bản demo cho
  khách xem (dù nội dung thật chưa hoàn thiện 100%)
* [ ] `PRODUCTION_READY` — đủ tư liệu thật + đã chốt domain/hosting +
  đã duyệt style, sẵn sàng lên thật

### Build Strategy *(cách dựng, độc lập với Readiness)*

* [ ] `REUSE_THEME` — dùng nguyên 1 Neutral/Reusable Theme, không thiếu tính năng
* [ ] `REUSE_THEME_BUILD_FEATURE` — dùng 1 Neutral/Reusable Theme làm nền, build thêm 1–2 khối còn thiếu
* [ ] `COMPOSE_FROM_BLOCKS` — không có theme trung tính khớp, nhưng đủ Reusable Blocks để lắp ráp site mới
* [ ] `NEW_THEME` — không có theme trung tính khớp VÀ thiếu khối quan trọng — cần thiết kế theme mới thật sự

→ Xem đúng logic 2 trục (Theme Match × Feature Match) ở phần "Bộ máy
quyết định" ngay dưới đây.

---

## 18. TRẠNG THÁI BÀN GIAO CHO IT *(tự động tính, Sale không tick tay)*

Hệ thống tự đánh dấu dựa trên những câu đã trả lời đầy đủ — không còn do
Sale tự tick, để tránh lệch giữa checklist và dữ liệu thật:

* [ ] Đã hiểu mục tiêu website (câu 7)
* [ ] Đã xác định CTA chính (câu 8)
* [ ] Đã xác định khách hàng mục tiêu (câu 9)
* [ ] Đã có sản phẩm / dịch vụ (câu 14, 15)
* [ ] Đã có USP đầy đủ (câu 17) — *bổ sung so với bản trước, vì Readiness
  cần USP mới lên được `DISCOVERY_READY`*
* [ ] Đã xác định sitemap sơ bộ (câu 27, 28)
* [ ] Đã xác định tính năng (câu 29)
* [ ] Đã có style / reference (câu 20, 31)
* [ ] Đã thu thập tài liệu hiện có (câu 19)
* [ ] Đã xác định deadline (câu 41)
* [ ] Đã xác định người duyệt (câu 45)
* [ ] Đã ghi rõ phần còn thiếu

### Kết quả

Chính là giá trị **Readiness** ở Mục 17 (`DISCOVERY_INCOMPLETE` →
`DISCOVERY_READY` → `DEMO_READY` → `PRODUCTION_READY`) — không còn là 1
danh sách 4 lựa chọn không thứ tự như bản trước, mà là 1 tiến trình duy
nhất, dễ tự động hóa và phản ánh đúng giai đoạn dự án.

---

# BỘ MÁY QUYẾT ĐỊNH *(dành cho IT / BA review, không phải phần Sale điền)*

**Vì sao cần bộ máy này:** kho theme hiện có phần lớn là **Client-specific
Theme** (đã gắn tên/nội dung/thương hiệu của 1 khách cụ thể — Tung Jazz,
SHM, Hotel School, Lolovi…) — không thể gán cho khách mới dù cùng ngành.
Chỉ **Neutral/Reusable Theme** (ví dụ họ Portfolio) mới thật sự tái dùng
được. Nền tảng có sẵn nhiều theme không có nghĩa lúc nào cũng đủ — nếu
dựng không đúng ý khách, theme có sẵn cũng vô nghĩa.

**Theme Match** và **Feature Match** là 2 trục **độc lập** — thiếu 1
tính năng không còn ép phải xây theme mới:

- **Theme Match** = có 1 Neutral/Reusable Theme khớp phong cách/mục đích
  khách không (câu 2, 3, 20)?
- **Feature Match** = toàn bộ tính năng/trang khách cần (câu 27, 29) đã
  có Reusable Block tương ứng chưa?

| Theme Match | Feature Match | → Build Strategy |
|---|---|---|
| Có | Đủ | `REUSE_THEME` |
| Có | Thiếu 1 vài | `REUSE_THEME_BUILD_FEATURE` |
| Không | Đủ khối để lắp ráp | `COMPOSE_FROM_BLOCKS` |
| Không | Thiếu khối quan trọng | `NEW_THEME` |

Khi rơi vào `NEW_THEME`: gợi ý dùng **preset AI Website Generator** gần
đúng ngành/phong cách nhất (câu 3, câu 20) làm điểm khởi đầu — không
dựng từ số 0.

### Readiness — độc lập với Build Strategy, xét riêng:

- Thiếu câu bắt buộc, hoặc thiếu Goal(7)/CTA(8)/USP(17) →
  `DISCOVERY_INCOMPLETE`. **Không đoán Build Strategy khi ở trạng thái
  này** — quay lại hỏi thêm khách trước.
- Đủ Goal/CTA/USP + bắt buộc, thiếu tư liệu (19) → `DISCOVERY_READY`.
- Đủ tư liệu tối thiểu để dựng demo → `DEMO_READY`.
- Đủ tư liệu thật + domain/hosting + style đã duyệt → `PRODUCTION_READY`.

**Nguyên tắc chung:** không đoán khi thiếu dữ liệu cốt lõi (mục tiêu,
CTA, USP) — thà quay lại hỏi thêm khách còn hơn dựng sai hướng rồi phải
làm lại từ đầu. Build Strategy và Readiness luôn báo cáo **cùng lúc, độc
lập** — ví dụ `DEMO_READY` + `NEW_THEME` là kết quả hợp lệ và thường gặp.
