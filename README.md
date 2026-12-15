# Quản lý nhà trọ – Flutter MVP 1.1

## Đã triển khai trong mã nguồn
- SQLite lưu dữ liệu cục bộ, dùng được khi offline.
- CRUD phòng và đơn giá từng phòng: tiền thuê tháng, điện/kWh, nước/m³, rác, WiFi, dịch vụ khác.
- Một phòng có nhiều người thuê; thêm và kết thúc trạng thái người thuê.
- Ghi chỉ số điện/nước đầu kỳ và cuối kỳ theo từng phòng, từng tháng.
- Lập hóa đơn theo công thức: tiền thuê tháng + (điện tiêu thụ × đơn giá điện) + (nước tiêu thụ × đơn giá nước) + rác + WiFi + dịch vụ khác.
- Đánh dấu đã thu/chưa thu; xuất bảng Excel và PDF.

## Chạy ứng dụng
1. Cài Flutter SDK và Android Studio.
2. Giải nén ZIP, mở thư mục dự án trong Android Studio hoặc VS Code.
3. Chạy `flutter pub get`, sau đó `flutter run`.
4. Tạo APK bằng `flutter build apk --release`.

## Quy tắc tính tiền đã chốt
- Điện: công tơ riêng từng phòng.
- Nước: công tơ riêng từng phòng.
- Rác, WiFi, dịch vụ khác: cố định theo phòng.
- Tiền thuê: theo tháng.

## Còn cần cấu hình trước khi phát hành/dùng nhiều thiết bị
- Đồng bộ cloud: tạo Supabase project, schema, Auth và RLS; triển khai hàng đợi đồng bộ và xử lý xung đột.
- Thông báo đẩy: tạo Firebase project, Android app, google-services.json và FCM handlers.
- Kiểm thử Android thật, quyền lưu/chia sẻ file, backup/restore và kiểm thử dữ liệu.

Lưu ý: Bản này là MVP chạy cục bộ. Đồng bộ trực tuyến và thông báo đẩy chưa được kích hoạt vì cần thông tin dự án Supabase/Firebase. Excel dùng hộp thoại chia sẻ Android; PDF dùng hộp thoại in/chia sẻ.
