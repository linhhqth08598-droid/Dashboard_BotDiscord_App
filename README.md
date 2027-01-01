<p align="center">
  <img src="docs/banner.png" alt="Discord Bot Dashboard" width="100%">
</p>

<h1 align="center">Discord Bot Dashboard</h1>

<p align="center">
  Ứng dụng Windows và Android cho dashboard quản lý bot Discord, viết bằng Tauri.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/linhhqth08598-droid/Dashboard_BotDiscord_App?label=T%E1%BA%A3i%20b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <img alt="Android" src="https://img.shields.io/badge/Android-7.0%2B-3DDC84">
  <img alt="Tauri" src="https://img.shields.io/badge/Tauri-2-orange">
</p>

## Tính năng

Ứng dụng mở thẳng dashboard web, nên giao diện, đăng nhập Discord và chọn server giống hệt bản web.

**Trên Windows**

- Bấm **✕** chỉ ẩn xuống khay hệ thống, nhạc vẫn phát. Thoát hẳn bằng menu khay.
- Mở app lần hai sẽ đưa cửa sổ đang chạy lên, không mở thêm cửa sổ mới.
- Tự kiểm tra bản mới lúc mở app và mỗi 4 giờ, hỏi trước khi cập nhật.
- Điều khiển nhạc bằng phím media và bảng media của Windows.
- `F11` bật, tắt toàn màn hình.

**Trên Android**

- Điều khiển nhạc ngay trên thông báo.
- Mỗi lần mở app sẽ kiểm tra bản mới và dẫn tới trang tải.

**Cả hai**

- Liên kết ngoài (mời bot, Discord hỗ trợ...) mở bằng trình duyệt mặc định.

## Cài đặt nhanh trên Windows (qua Terminal)

Mở **PowerShell** và chạy một trong hai lệnh sau để tự động tải và cài đặt phiên bản mới nhất:

- **Cách 1: Cài nhanh 1 dòng lệnh (PowerShell Script)**

  ```powershell
  irm https://urlvn.net/install-ddb | iex
  ```

- **Cách 2: Cài qua Windows Package Manager (Winget)**
  ```powershell
  winget install Linhhq.DiscordBotDashboard
  ```

## Chạy

    npm install
    npx tauri dev

## Đóng gói bản cài đặt

    npx tauri build

## Đổi địa chỉ dashboard

Sửa hằng số `DASHBOARD_URL` trong `app-shell/index.html`.

## Bản Android (APK)

Cần: Android Studio (SDK + NDK), JDK 17, và các biến môi trường `JAVA_HOME`, `ANDROID_HOME`, `NDK_HOME`.

    rustup target add aarch64-linux-android armv7-linux-androideabi
    npx tauri android init          # chỉ chạy 1 lần, tạo src-tauri/gen/android
    npx tauri android build --apk --debug --target aarch64   # APK thử nghiệm (tự ký debug)

APK thử nằm ở `src-tauri/gen/android/app/build/outputs/apk/`. Bản phát hành chính thức do GitHub Actions
build và ký khi push tag `v*` (cần 4 secret `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`,
`ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`). Bản Android không tự cài được bản mới, nhưng mỗi lần mở app sẽ đọc `latest.json` trên GitHub:
nếu có bản mới hơn thì hiện hộp thoại **Cập nhật** / **Để sau**. Bấm _Cập nhật_ sẽ mở trang tải
(Release mới nhất) để tải APK và cài đè; bấm _Để sau_ thì lần mở app sau sẽ hỏi lại.
Khi phát hành, nhớ nâng `version` ở `package.json`, `src-tauri/tauri.conf.json` và `src-tauri/Cargo.toml`
cho khớp tag, vì app so sánh phiên bản đang chạy với `latest.json`.
