# QUẢN LÝ NHÀ TRỌ PRO – Kiến trúc triển khai

## Cấu hình đã chốt
- Chỉ chủ nhà sử dụng ứng dụng.
- Zalo cá nhân: tạo nội dung hóa đơn, mở bảng chia sẻ Android để chủ nhà chọn Zalo và nhấn gửi.
- Đăng nhập bằng Google Sign-In (tài khoản Google/Gmail).
- Supabase là nguồn dữ liệu đồng bộ nhiều thiết bị.
- Google Drive dùng sao lưu/khôi phục bản dữ liệu; không dùng Drive làm cơ sở dữ liệu đồng bộ trực tiếp.
- SQLite là dữ liệu cục bộ, hỗ trợ offline-first.

## Kiến trúc
Flutter UI -> Repository -> SQLite (local) + Sync Queue -> Supabase (cloud).
Google Sign-In cấp danh tính chủ nhà. Backend/RLS chỉ cho phép UID chủ nhà truy cập dữ liệu thuộc owner_id của mình.
Google Drive API lưu file backup có phiên bản và metadata kỳ sao lưu.
Zalo không có API gửi tin nhắn cá nhân tùy ý được bật sẵn cho ứng dụng thông thường. MVP dùng Android Sharesheet: soạn nội dung, mở chia sẻ, chủ nhà chọn Zalo và xác nhận gửi.

## Quy tắc nghiệp vụ
- Một phòng có nhiều người thuê.
- Một hóa đơn/tháng/phòng.
- Điện = (chỉ số cuối - đầu) x đơn giá điện riêng phòng.
- Nước = (chỉ số cuối - đầu) x đơn giá nước riêng phòng.
- Rác, WiFi, dịch vụ khác: mức cố định theo phòng/tháng.
- Tiền thuê: theo tháng.
- Chặn lập hóa đơn nếu thiếu chỉ số hoặc chỉ số cuối nhỏ hơn đầu.
- Không tự ghi đè hóa đơn đã thu; cần quy trình điều chỉnh có nhật ký.

## Đồng bộ an toàn
1. Ghi thay đổi vào SQLite và bảng sync_queue trong cùng transaction.
2. Khi có mạng, gửi các thay đổi chưa đồng bộ lên Supabase.
3. Dùng UUID ổn định cho bản ghi, owner_id, updated_at, deleted_at và version.
4. Khi có xung đột, không âm thầm ghi đè: ưu tiên phiên bản mới hơn chỉ khi không xung đột nghiệp vụ; nếu xung đột hóa đơn/thu tiền, yêu cầu chủ nhà chọn bản đúng.
5. Sau khi tải dữ liệu cloud, cập nhật SQLite transactionally.
6. Sao lưu Drive có timestamp, kiểm tra checksum và giữ nhiều bản gần nhất.

## Dịch vụ cần cấu hình trước khi có bản APK phát hành
- Firebase/Supabase project và Android package name.
- Google OAuth Android client ID (SHA-1/SHA-256 ký debug/release), consent screen và redirect cấu hình.
- Supabase URL, anon key; bật RLS cho tất cả bảng và policy theo auth.uid() = owner_id.
- Google Drive API và OAuth scope tối thiểu. Chỉ xin quyền file do ứng dụng tạo nếu phù hợp.
- Android signing keystore do chủ ứng dụng giữ an toàn.
- Kiểm thử trên thiết bị thật: mất mạng, đổi máy, đăng nhập lại, xung đột đồng bộ, backup/restore, chia sẻ Zalo.

## Lưu ý bảo mật
- Không nhúng service-role key của Supabase trong APK.
- Không yêu cầu hoặc lưu mật khẩu Gmail. Dùng OAuth.
- Không đưa dữ liệu cá nhân người thuê vào nội dung thông báo ngoài mức cần thiết.
- Sao lưu có mã hóa, không ghi token OAuth vào log.
- Keystore và mật khẩu ký APK không được chia sẻ công khai.

## Trạng thái hiện tại
Gói này gồm mã nguồn Flutter MVP 1.1 hiện có và tài liệu kiến trúc PRO. Google Sign-In, Supabase sync, Google Drive backup và Zalo sharing chưa được tích hợp hoàn chỉnh. Chưa có APK đã build/kiểm thử. Cần cấu hình các dự án và build Android release trước khi cài đặt sử dụng thật.
