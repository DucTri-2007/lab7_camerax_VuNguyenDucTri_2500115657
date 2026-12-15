# Lab 7 – CameraX, Runtime Permissions & ImageCapture

- **Sinh viên:** Vũ Nguyễn Đức Trí – MSSV: 2500115657
- **Lớp:** CNTT – VLSC
- **Môn:** Phát triển Ứng dụng Di động Tích hợp AI

## Mô tả ứng dụng
Ứng dụng Android (package `vn.edu.vlsc.lab7`) thực hành quản lý Camera thời gian thực bằng Jetpack CameraX theo đúng hướng dẫn Lab 7:
- **Xin quyền Runtime Permission an toàn:** Khai báo `android.hardware.camera.any` và `android.permission.CAMERA` trong `AndroidManifest.xml`; kiểm tra quyền với `ContextCompat.checkSelfPermission` và xin quyền bằng `ActivityResultContracts.RequestPermission()`. Khi bị từ chối quyền, hiển thị `Toast` hướng dẫn vào *Cài đặt > Ứng dụng > Lab7 CameraX > Quyền* để cấp lại và không chạm vào Camera hay làm crash app.
- **Hiển thị Preview thời gian thực:** Sử dụng `ProcessCameraProvider` gắn `Preview` và `ImageCapture` vào `LifecycleOwner` (`bindToLifecycle`) hiển thị lên `PreviewView`.
- **Chụp ảnh & chuyển đổi `Bitmap`:** Dùng `ImageCapture.takePicture` nhận `ImageProxy`, đọc byte JPEG từ `planes[0].buffer`, giảm mẫu (`inSampleSize = 2`) để tránh `OutOfMemoryError`, xoay đúng chiều theo `image.imageInfo.rotationDegrees`, hiển thị ảnh xem trước ở `imgThumbnail`, thông báo kích thước qua `Toast` và luôn gọi `image.close()` trong khối `finally`.
- **Đổi Camera (Trước/Sau):** Chuyển đổi qua lại giữa `DEFAULT_BACK_CAMERA` và `DEFAULT_FRONT_CAMERA` (kiểm tra `cameraProvider.hasCamera(...)`).
- **Quyền riêng tư:** Ảnh chụp chỉ giữ tạm trong bộ nhớ để hiển thị xem trước, không tự động lưu ra bộ nhớ ngoài hay gửi đi đâu.

## Công nghệ sử dụng
- Kotlin, Kotlin DSL (`libs.versions.toml`), AGP `9.4.1`, ViewBinding, `ConstraintLayout`, Material 3.
- Jetpack CameraX `1.4.1` (`camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view`).
- `minSdk = 24`, `targetSdk = 35`.

## Ảnh chụp màn hình chạy thực tế

### 1. Preview CameraX thời gian thực
![Preview CameraX](docs/screen_preview.png)

### 2. Sau khi chụp ảnh (hiển thị thumbnail Bitmap đúng chiều)
![Sau khi chụp ảnh](docs/screen_captured.png)

### 3. Thông báo khi từ chối quyền Camera (app không crash)
![Thông báo từ chối quyền Camera](docs/screen_permission_denied.png)

## Cách chạy
1. Clone repository:
   ```bash
   git clone https://github.com/DucTri-2007/lab7_camerax_VuNguyenDucTri_2500115657.git
   ```
2. Mở thư mục dự án bằng **Android Studio** → **Sync Project with Gradle Files** → chạy trên thiết bị thật hoặc Emulator (cấu hình Camera Back/Front: `VirtualScene` / `Emulated`).
3. Hoặc build APK debug bằng Gradle Wrapper:
   ```powershell
   .\gradlew.bat assembleDebug
   ```
