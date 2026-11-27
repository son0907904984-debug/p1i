# Sony Ericsson P1i Launcher (WebView wrapper)

Đóng gói index.html (nằm trong app/src/main/assets/) thành APK launcher thật cho Android.

## Cách A - Có máy tính: Android Studio
File > Open thư mục này > đợi Gradle sync > Build > Build APK(s) > app/build/outputs/apk/debug/app-debug.apk

## Cách B - Không cài gì: GitHub Actions
1. Tạo repo mới trên GitHub, upload toàn bộ nội dung thư mục này (nhớ cả thư mục .github).
2. Tab Actions > Build APK > Run workflow (hoặc tự chạy sau khi push).
3. Chạy xong, tải artifact "P1i-Launcher-apk" > giải nén > cài app-debug.apk lên điện thoại.

## Đặt làm launcher mặc định
Cài đặt > Ứng dụng > Ứng dụng mặc định > Ứng dụng màn hình chính > Sony Ericsson P1i.
