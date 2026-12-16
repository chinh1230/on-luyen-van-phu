# Đấu Trường Tri Thức — Lớp 5 (Trường Tiểu học Văn Phú)

Trang web ôn tập, thi thử, tài khoản tích điểm, bảng xếp hạng tự động, góc giao lưu trực tuyến và gọi thoại/video dành cho học sinh **lớp 5** (5A1–5A4), Trường Tiểu học Văn Phú, xã Hồng Sơn, tỉnh Tuyên Quang, bám sát bộ sách **Kết nối tri thức với cuộc sống** (GDPT 2018) và ma trận kiểm tra cuối kì 1 của Sở GDĐT Tuyên Quang.

## Nội dung gói tệp
- `index.html`: Toàn bộ ứng dụng web (đã nhúng sẵn hình ảnh và cấu hình Firebase).
- `.nojekyll`: Tắt xử lý Jekyll để GitHub Pages phục vụ tệp tĩnh trực tiếp.
- `README.md`: Hướng dẫn triển khai và bật đồng bộ cả lớp.

## Tính năng nổi bật (v74)
- **Gọi nhóm nhiều người (tối đa 6 bạn):** Hỗ trợ cả gọi thoại nhóm và video nhóm trực tiếp trong Góc Giao lưu.
- **Tin nhắn lớp & Chuông thông báo tổng hợp (🔔):** Phát chuông riêng cho cuộc gọi và tin nhắn; tự động báo khi có bài đăng mới, bình luận, trả lời, lượt thích và thả cảm xúc.
- **Sửa lỗi gọi điện không nghe thấy tiếng (v73):** Đệm tín hiệu kết nối ICE của người gọi trước khi ghi lên Firebase để không bị loại sớm, loại bỏ thuộc tính ẩn trên thẻ phát âm thanh, tự mở khóa phát loa khi bấm nghe máy, chống vọng tiếng ở cuộc gọi video, bổ sung nút **🔊 Bật loa** / **🔄 Gọi lại** và hiển thị trạng thái kết nối trực tiếp.
- **Bắt buộc tạo tài khoản khi làm bài & giao lưu:** Học sinh đăng ký nhanh bằng tên đăng nhập, họ tên, lớp (`5A1–5A4`) và mật khẩu (lưu dạng băm an toàn, không cần email/SĐT). Giáo viên mở khóa PIN được bỏ qua giới hạn.
- **Hiển thị trực tuyến & trạng thái làm bài:** Theo dõi tức thì bạn nào đang online, đang ôn tập, đang thi thử, xem quy tắc hay ở Góc Giao lưu; tự động ẩn nút gọi khi bạn đang thi.
- **Tích điểm đổi tên & nâng cấp tần suất đăng bài:** Điểm khả dụng (dùng mua) tách riêng khỏi tổng điểm xếp hạng (không bị tụt hạng khi đổi quà). Đổi tên hiển thị tốn **50 điểm**; nâng cấp hạn mức đăng bài qua 4 cấp (**0đ / 60đ / 150đ / 300đ** từ `2 bài/ngày · chờ 10 phút` lên tới `15 bài/ngày · chờ 1 phút`).
- **Bảng xếp hạng tự động luôn hiển thị:** Thanh trạng thái trực tuyến + Top 3 luôn hiện trên mọi màn hình (tự ẩn khi đang thi thử), kèm bảng xếp hạng chi tiết lọc theo lớp trên Trang chủ và Góc Giao lưu.

## Cách đưa lên GitHub Pages
1. Mở repository `chinh1230/on-luyen-van-phu` (chế độ **Public**).
2. Chọn **Add file → Upload files**, kéo thả 3 tệp (`index.html`, `.nojekyll`, `README.md`) để tải đè rồi bấm **Commit changes**.
3. Vào **Settings → Pages → Build and deployment** → chọn `Deploy from a branch` (`main`, `/ (root)`) → **Save** (chỉ cần làm 1 lần đầu).

## Đồng bộ tức thì & gọi điện (Firebase)
> **Trạng thái:** Tệp `index.html` đã được gắn sẵn cấu hình Firebase (`dau-truong-tri-thuc-aef3e`, vùng Singapore).
> **Quan trọng cho bản v72:** Thầy cần vào Firebase Console → **Realtime Database → Rules**, dán khối Rules mới (thêm nhánh `dttt_accounts` và `dttt_leaderboard`) từ tệp `Huong_Dan_Cai_Firebase.txt` hoặc bấm nút **Chép Rules Firebase mới** trong mục **Giáo viên**, rồi bấm **Publish**.

## Cách 1 (Khuyên dùng): Quản lý Firebase
1. Xem chi tiết 5 bước trong tệp `Huong_Dan_Cai_Firebase.txt` (dùng **Realtime Database** gói Spark miễn phí 0đ, không cần thẻ).
2. Nếu cần đổi sang dự án Firebase khác: mở mục **Giáo viên** → dán `firebaseConfig` → **Lưu Firebase** → **Kiểm tra Firebase** → **Chép link gửi HS** gửi lên nhóm Zalo.
3. Nếu dùng gói Spark miễn phí, ảnh nén nhẹ và 6 bản nhạc nền sẵn chạy trực tiếp. Để học sinh tải thêm video/nhạc MP3, có thể dán thêm URL Google Apps Script (Cách 2) hoặc bật tùy chọn Firebase Storage (gói Blaze).
4. Trong mục **Giáo viên** có nút bật/tắt quyền gọi điện, quản lý tài khoản (cộng +20 điểm thưởng, xóa tài khoản) và chép nhanh Rules Firebase mới.

## Cách 2 (Tùy chọn / Kết hợp): Google Apps Script + Drive 15 GB
1. Tạo 1 Google Sheets mới → vào **Tiện ích mở rộng → Apps Script**, dán mã trong `Code_Google_Apps_Script.txt` và lưu lại.
2. Chọn **Triển khai → Tùy chọn triển khai mới → Ứng dụng web** (*Thực thi dưới dạng*: **Tôi**; *Người có quyền truy cập*: **Bất kỳ ai**).
3. Dán link `https://script.google.com/macros/s/.../exec` vào mục **Giáo viên** → **Lưu** → **Chép link gửi HS**.
