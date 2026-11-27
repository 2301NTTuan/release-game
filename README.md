# Linh Ấn Online — tải game

Kho công khai chỉ dành cho bản phát hành đã được owner duyệt. Không chứa source
code game, tài khoản/dữ liệu người chơi, khóa ký hay token. APK được đính kèm
dưới dạng **GitHub Release asset**, không commit vào lịch sử Git.

- [Các phiên bản và APK](https://github.com/2301NTTuan/release-game/releases)
- [Hướng dẫn cài đặt/cập nhật](INSTALL.md)
- [Lịch sử cập nhật](CHANGELOG.md)
- [Metadata phiên bản](versions/index.json)
- Bot thông báo: [@lao_noti_bot](https://t.me/lao_noti_bot)
- Channel cập nhật: [@lao_updates](https://t.me/lao_updates) — tham gia để nhận thông báo phiên bản mới.

**Chỉ tải các APK có trong Releases.** Thông tin bản mới chỉ được thêm sau khi
xác minh chữ ký, checksum, provenance và owner duyệt APK đó. Metadata rỗng nghĩa
là chưa có bản phát hành đã được duyệt.

## Các kênh phát hành

| Kênh | Package ID ổn định | Mục đích |
| --- | --- | --- |
| Playtest | `com.linhannonline.game.playtest` | Kiểm thử ngoại tuyến, bỏ qua đăng nhập; tách biệt production |
| Player Alpha | `com.linhannonline.game.player` | Bản alpha cho người chơi |
| Closed Beta | `com.linhannonline.game.beta` | Chưa kích hoạt; chờ build và signing identity được duyệt |
| Production | `com.linhannonline.game` | Chưa kích hoạt; chờ nghiệm thu và signing identity được duyệt |

Tên game không khẳng định tính năng MMO đã hoàn tất. Phạm vi offline/online và
các giới hạn được ghi riêng trong changelog từng bản. Playtest không phải bản
production. Bot gửi nút tải trực tiếp đến GitHub Releases, không cần VPS.
