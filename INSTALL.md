# Cài đặt và cập nhật APK

1. Chọn đúng kênh tại [Releases](https://github.com/2301NTTuan/release-game/releases).
2. Đọc changelog và yêu cầu thiết bị của bản đó. Chỉ tải file `.apk` từ phần
   Assets; không tải nút tự động “Source code (zip/tar.gz)” của GitHub để cài game.
3. Có thể so SHA256 APK với `SHA256SUMS.txt` đính kèm. Trên Windows:
   `Get-FileHash .\ten-ban-phat-hanh.apk -Algorithm SHA256`.
4. Mở APK bằng trình duyệt/trình quản lý tệp trên Android. Khi Android yêu cầu,
   cho phép ứng dụng vừa tải APK cài ứng dụng từ nguồn này, rồi xác nhận cài đặt.
   Nút Telegram tải APK; người chơi vẫn phải xác nhận cài đặt trong Android.

## Cập nhật đè

Đúng **package ID + chứng chỉ ký tương thích + versionCode mới cao hơn** mới
có thể cập nhật đè. Các kênh dùng package khác nhau nên có thể cài song song.
Đừng gỡ bản cũ chỉ để vượt lỗi chữ ký: việc gỡ ứng dụng có thể mất dữ liệu local.
Nếu Android từ chối cập nhật, giữ nguyên dữ liệu và báo owner tên bản/package
đang dùng. Pipeline không tự đổi khóa ký để vượt lỗi.

Playtest có chức năng test và luồng ngoại tuyến riêng; không chuyển dữ liệu
hay chức năng bypass đăng nhập sang production. Bản debug ký bằng identity thử
nghiệm được ghi rõ trong metadata; không ngầm coi là chữ ký production.

## Báo lỗi

Gửi owner: phiên bản, hãng/model điện thoại, bản Android, các bước tái hiện và
ảnh/video nếu có. Không gửi mật khẩu, token hay dữ liệu tài khoản. Các lệnh bot
riêng `/feedback`, `/bug` chưa được bật ở Phase 1.
