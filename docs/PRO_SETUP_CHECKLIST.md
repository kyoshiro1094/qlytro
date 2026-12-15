# Checklist để phát hành APK PRO

- [ ] Chốt Android applicationId/package name.
- [ ] Tạo Google Cloud project, bật Google Identity/OAuth và Drive API.
- [ ] Tạo OAuth Android client theo SHA-1/SHA-256 của keystore.
- [ ] Tạo Supabase project, schema cloud có owner_id và UUID.
- [ ] Bật Row Level Security (RLS) cho mọi bảng.
- [ ] Xây hàng đợi đồng bộ offline và xử lý xung đột.
- [ ] Tích hợp Google Sign-In, không dùng mật khẩu Gmail.
- [ ] Tích hợp Drive backup/restore qua OAuth.
- [ ] Tích hợp Zalo qua Android Sharesheet (chủ nhà xác nhận gửi).
- [ ] Tạo upload/restore backup có kiểm tra checksum.
- [ ] Kiểm thử trên ít nhất hai điện thoại Android.
- [ ] Tạo keystore release và lưu riêng an toàn.
- [ ] Build `flutter build apk --release`.
- [ ] Cài thử APK trên máy sạch và kiểm tra nâng cấp dữ liệu.

Không đưa Supabase service_role key, OAuth client secret hoặc keystore password vào mã nguồn/APK.
