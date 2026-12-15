# AI Disclosure – Lab 7

## Công cụ AI đã dùng
- Gemini (Antigravity)

## Câu lệnh (Prompt) chính đã sử dụng
- *"Thực hiện Phần 3: Thực hành Lab 7 (CameraX, Runtime Permissions & ImageCapture) trong file PDF `Session 09 – Lab 7 CameraX, Runtime Permissions & ImageCapture.pdf`, làm đúng theo hướng dẫn và yêu cầu của đề bài, kiểm tra chạy được, hoàn thiện README.md, ai-disclosure.md và đẩy lên GitHub."*

## Phân định phần AI gợi ý và phần tự kiểm tra / hiểu

| STT | Thành phần | Phần AI hỗ trợ / gợi ý | Phần sinh viên tự kiểm tra & hiểu |
|-----|------------|------------------------|----------------------------------|
| 1 | Cấu hình Gradle (`libs.versions.toml`, `app/build.gradle.kts`, `AndroidManifest.xml`) | Hỗ trợ thiết lập cấu trúc project Kotlin DSL tương thích AGP `9.4.1` và khai báo các thư viện CameraX `1.4.1`, quyền `CAMERA` theo đúng tài liệu Lab 7. | Đối chiếu lại từng dòng cấu hình với Phần 3.1 trong PDF, hiểu vai trò của `camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view` và `viewBinding`. |
| 2 | Giao diện (`activity_main.xml`, `strings.xml`, `themes.xml`) | Hỗ trợ tạo layout `ConstraintLayout` với `PreviewView`, `ImageView`, hai `Button` và toàn bộ chuỗi ký tự trong `strings.xml` theo đúng PDF. | Kiểm tra khớp ID view cho ViewBinding (`previewView`, `imgThumbnail`, `btnCapture`, `btnSwitchCamera`) và không hardcode chuỗi text trong XML/Kotlin. |
| 3 | Logic CameraX & Bitmap (`MainActivity.kt`) | Hỗ trợ triển khai code Kotlin đúng theo Phần 3.3 trong PDF. | Tự kiểm tra và giải thích được: khai báo `requestPermissionLauncher` ở mức thuộc tính Activity, gắn `ProcessCameraProvider` theo `LifecycleOwner`, gọi `image.close()` trong `finally` để không tràn bộ đệm khi chụp liên tiếp, và dùng `inSampleSize = 2` + `Matrix.postRotate` để xoay ảnh đúng chiều. |
| 4 | Kiểm thử & Tài liệu (`docs/*.png`, `README.md`, `ai-disclosure.md`) | Hỗ trợ chạy build Gradle, kiểm thử checklist trên Emulator `Pixel_7a`, chụp ảnh màn hình và soạn thảo tài liệu nộp bài. | Xác minh trực tiếp app chạy đủ 5 bước checklist (cấp quyền, preview, chụp liên tiếp 6 lần, đổi camera trước/sau, từ chối quyền không crash) và kiểm tra nội dung commit trước khi nộp. |

## Cam kết
Tôi cam kết đã đọc, hiểu và có thể giải thích toàn bộ mã nguồn trong bài nộp Lab 7 này.
