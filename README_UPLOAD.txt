THU MUC ANDROID CHO DU AN QLYTRO

1. Giai nen file ZIP.
2. Mo repository GitHub qlytro.
3. Chon Add file > Upload files.
4. Tai len TOAN BO thu muc android va cac tep ben trong.
   Dam bao duong dan tren GitHub la android/settings.gradle,
   android/app/build.gradle, ... (khong duoc long thanh
   android/android/...).
5. Commit changes vao nhanh main.
6. Quay lai Codemagic, chay lai build Android APK Release.

Luu y:
- Thu muc nay duoc tao theo Flutter Gradle plugin template.
- Gradle wrapper JAR chuan khong duoc dong goi; gradlew fallback
  yeu cau may build co lenh gradle san. Neu Codemagic bao loi
  khong tim thay gradle, can tao wrapper chuan bang Flutter SDK:
  flutter create --platforms=android .
  (tai thu muc goc co pubspec.yaml), sau do cap nhat lai android/.
- Chua kiem thu build thuc te tren Codemagic.
- applicationId hien dat la com.example.quan_ly_nha_tro.
