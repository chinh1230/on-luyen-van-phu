# Đấu Trường Tri Thức — Lớp 5 (Trường Tiểu học Văn Phú)

Trang web ôn tập, thi thử, góc giao lưu trực tuyến và gọi thoại/video dành cho học sinh **lớp 5** (5A1–5A4), Trường Tiểu học Văn Phú, xã Hồng Sơn, tỉnh Tuyên Quang, bám sát bộ sách **Kết nối tri thức với cuộc sống** (GDPT 2018) và ma trận kiểm tra cuối kì 1 của Sở GDĐT Tuyên Quang.

## Nội dung gói tệp
- `index.html`: Toàn bộ ứng dụng web (đã nhúng sẵn hình ảnh).
- `.nojekyll`: Tắt xử lý Jekyll để GitHub Pages phục vụ tệp tĩnh trực tiếp.
- `README.md`: Hướng dẫn triển khai và bật đồng bộ cả lớp.

## Cách đưa lên GitHub Pages
1. Tạo repository mới (chế độ **Public**) hoặc mở repository hiện có trên GitHub.
2. Chọn **Add file → Upload files**, kéo thả 3 tệp (`index.html`, `.nojekyll`, `README.md`) rồi bấm **Commit changes**.
3. Vào **Settings → Pages → Build and deployment** → chọn `Deploy from a branch` (`main`, `/ (root)`) → **Save**.

## Đồng bộ tức thì & gọi điện (Firebase)
> **Trạng thái:** Tệp `index.html` đã được gắn sẵn cấu hình Firebase (`dau-truong-tri-thuc-aef3e`, vùng Singapore). Sau khi tải đè 3 tệp lên GitHub Pages, cả lớp mở link web là tự kết nối ngay, không cần cài thêm.

## Cách 1 (Khuyên dùng): Bật Firebase để đồng bộ tức thì & gọi điện cho nhau
1. Làm theo 5 bước trong tệp `Huong_Dan_Cai_Firebase.txt` (dùng **Realtime Database** gói Spark miễn phí 0đ, không cần thẻ).
2. Mở mục **Giáo viên** trên web → dán `firebaseConfig` vào khung Firebase → bấm **Lưu Firebase** → bấm **Chép link gửi HS** gửi lên nhóm Zalo (học sinh mở 1 lần là tự kết nối).
3. Nếu dùng gói Spark miễn phí, ảnh nén nhẹ và 6 bản nhạc nền sẵn chạy trực tiếp. Để học sinh tải thêm video/nhạc MP3, có thể dán thêm URL Google Apps Script (Cách 2) hoặc bật tùy chọn Firebase Storage (gói Blaze).
4. Trong mục **Giáo viên** có nút bật/tắt quyền gọi điện giữa học sinh; cuộc gọi tự ngắt khi học sinh vào phòng thi.

## Cách 2 (Tùy chọn / Kết hợp): Google Apps Script + Drive 15 GB
1. Tạo 1 Google Sheets mới → vào **Tiện ích mở rộng → Apps Script**, dán mã trong `Code_Google_Apps_Script.txt` và lưu lại.
2. Chọn **Triển khai → Tùy chọn triển khai mới → Ứng dụng web** (*Thực thi dưới dạng*: **Tôi**; *Người có quyền truy cập*: **Bất kỳ ai**).
3. Dán link `https://script.google.com/macros/s/.../exec` vào mục **Giáo viên** → **Lưu** → **Chép link gửi HS**.
