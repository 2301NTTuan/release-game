# Lịch sử phát hành

Chỉ liệt kê các APK đã được owner duyệt và phát hành.

## 0.1.0-playtest.8 — playtest

Offline Playtest — chưa nghiệm thu trên điện thoại.

- Giữ tỉ lệ BODY nhất quán khi RUN/FLY/CAST; thao tác skill bị từ chối do hồi chiêu hoặc KI không còn ép nhân vật đang di chuyển sang pose HURT.
- Sửa rider dùng nhầm tộc, che BODY khi cast/hurt/chết, phóng to 52% và hở chân trên ván; kiểm tra bốn tộc, năm ván và hai hướng.
- Tách tiếp cận mục tiêu trên không cho cận chiến/tầm xa, giữ thao tác hủy bằng joystick; làm nóng cache âm thanh theo từng frame và nối vòng gió bay để tránh hụt âm ở đường nối.
- Menu gọn hơn, giữ HP/KI và tab dễ thấy; cuộn lồng nhau, tách tap/swipe và hai ngón. Khung nhiệm vụ nguyên bản từ Business được xử lý alpha bằng Sprite Forge local, kiểm tra 16 capture desktop ở hai tỉ lệ màn hình.
- Knowledge base đã sàng lọc trực quan 200/200 video thuộc 24 nhóm; 7 video được phân tích đoạn chọn lọc. Không đóng gói hoặc sao chép tài nguyên NRO.

Giới hạn còn mở: artwork BODY/RUN/FLY chưa nghiệm thu hoàn chỉnh; revision RUN qua Business đang bị ImageGen HTTP403 (quyền generation của group). Không đưa candidate lỗi vào bản này. Chưa xác nhận cảm giác điều khiển, nghe âm thanh, 60 FPS hoặc độ ổn định trên Android thật. Bản này dùng cho kiểm thử thiết bị, không phải production hay MMORPG online.

Đo desktop còn ghi nhận một spike 56 ms và khởi tạo màn khoảng 5,25 giây; không cam kết đã hết khựng hoặc đạt 60 FPS trên điện thoại.

[Tải APK](https://github.com/2301NTTuan/release-game/releases/download/playtest-vc8/linh-an-playtest-vc8.apk) · SHA256 `4e800c63d79dd77b7e8e2b199bfc746f8e3df01ad7af8bbafeeee72f161ce6e8`

## 0.1.0-playtest.7 — playtest

OFFLINE PLAYTEST — CHƯA NGHIỆM THU TRÊN ĐIỆN THOẠI

Linh Ấn Online 0.1.0-playtest.7 — Gameplay & Combat Polish Phase 2

Cải tiến có thể chơi thử:
- Joystick đạt ngưỡng chạy 100 px/s sau 16,7 ms thay vì 33,3 ms trong phép đo Windows; giữ nhịp dừng và đổi hướng đã có. Đây không phải số đo độ trễ cảm ứng Android.
- Skill 2 tăng tốc đạn cơ bản từ 600 lên 700 px/s. Chưởng Chiến/Linh/Cơ/Ảnh xuất phát theo bàn tay thật, có dáng đạn riêng từ artwork từng tộc, trail theo quỹ đạo và flash giữ tại điểm phóng.
- BODY thi triển bám thời điểm release của payload, giữ động tác tụ lực/ra đòn/hồi phục rõ hơn ở rank cao. Giữ nguyên vai trò, sát thương, KI và cooldown hiện có.
- Cụm bốn skill hạ thành hai hàng thấp bên phải; joystick bên trái, không thêm nút đánh thường. VFX hỗ trợ trong hơn, impact tan nhanh hơn để đọc nhân vật/quái.
- Camera phóng thêm 8%, giữ bám mượt và look-ahead nhẹ. Rank trung gian có thêm lớp artwork phụ với đường bay/nhịp xuất hiện khác nhau.
- Local hit-stop dừng riêng vật lý và đồng hồ tấn công của quái, không đóng băng joystick hoặc toàn game.
- Nối âm thanh cast/release Chiến/Cơ/Ảnh vào sự kiện thật, thống nhất charge tại World và giữ giới hạn số voice; Linh giữ bộ WAV rừng riêng.
- Settings Playtest: Unlimited HP/KI mặc định OFF, Reset hồi chiêu và Đặt lại quái/trạng thái chiến đấu. Quái reset vẫn tôn trọng Settings/Pause.

Phạm vi còn PARTIAL / cần feedback:
- Skill 3–4 và rank 1–7 mới được cải tiến từng phần về trình bày; chưa hoàn thành toàn bộ đợt vẽ lại artwork hay nghiệm thu mỹ thuật. Các tier atlas gốc vẫn được giữ.
- Cơ chế bay/né vật cản kế thừa v6; AI nâng cao, cân âm thanh tổng thể và tối ưu spike dài hạn còn cần tiếp tục đánh giá.
- Một số NPC/world art hình học hoặc pha trộn cũ vẫn tồn tại. Đây là nợ nội dung production; không coi là artwork đã được duyệt.
- Android physical-device: NOT_TESTED. Cần thử cài/cập nhật, startup offline, hai ngón tay, camera, HP/KI/reset, âm thanh và FPS/nhiệt/bộ nhớ khi chơi lâu trên điện thoại.

Chỉ dành cho Offline Playtest, vào thẳng map, không cần backend. Không phải Beta/Production và không phải nghiệm thu trên điện thoại.

[Tải APK](https://github.com/2301NTTuan/release-game/releases/download/playtest-vc7/linh-an-playtest-vc7.apk) · SHA256 `b28281876c72dd35c9ba85616eeda46de89774513944e06177a4b9a9175be441`

## 0.1.0-playtest.6 — playtest

Offline Playtest 0.1.0-playtest.6 — Gameplay & Combat Polish

- Sửa auto approach hai trục: tiếp cận theo hurtbox, tự điều chỉnh độ cao khi bị vật cản và hủy intent đúng trạng thái.
- Giữ deadzone joystick thủ công, cho phép trục tự động nhỏ vẫn vượt mép vật cản và thi triển khi đủ tầm.
- Skill 2 và 16 skill của bốn tộc được kiểm tra theo 7 rank, hai hướng, mặt đất/trên không, mục tiêu đứng yên/di chuyển.
- Kiểm tra startup offline, BODY bốn tộc, HUD/world ở 1280×720 và 2340×1080.

OFFLINE PLAYTEST — CHƯA NGHIỆM THU TRÊN ĐIỆN THOẠI
Thiết bị Android vật lý: NOT_TESTED.
Nhân vật/art trên thiết bị: PENDING_PHYSICAL_DEVICE.

[Tải APK](https://github.com/2301NTTuan/release-game/releases/download/playtest-vc6/linh-an-playtest-vc6.apk) · SHA256 `e3a784c0a648014a65bdf45c87a5fe1fe4d81a6acff49e3f756d545496c4f0b9`

## 0.1.0-playtest.2 — playtest

OFFLINE PLAYTEST — CHƯA NGHIỆM THU TRÊN ĐIỆN THOẠI.

Owner cho phép phát hành để tải về kiểm thử thực tế, không phải bản Production.

- Phiên bản 0.1.0-playtest.2, versionCode 2; mở ứng dụng Linh An Playtest.
- Vào thẳng map thử nghiệm, không cần đăng nhập/tạo tài khoản/backend.
- Settings đổi trực tiếp bốn tộc Chiến, Linh, Cơ, Ảnh; chọn rank kỹ năng 1–7;
  hồi đầy HP/KI và reset cooldown, dọn hiệu ứng/đạn của tộc cũ.
- Đóng gói BODY/animation và artwork kỹ năng; HUD có nhãn PLAYTEST • v2 • OFFLINE.
- Package Playtest riêng, giữ certificate cũ, không ảnh hưởng app Player Alpha.

Gate kỹ thuật trên Windows và tài nguyên đóng gói trong APK đã đạt. Khả năng
cài đặt, chơi offline và hiển thị nhân vật trên điện thoại thật vẫn chờ owner
kiểm tra. Cài APK, mở đúng Linh An Playtest và thử bốn tộc trong Settings.

[Tải APK](https://github.com/2301NTTuan/release-game/releases/download/playtest-vc2/linh-an-playtest-vc2.apk) · SHA256 `2065266b4ad96eccbbf089f84a48cce7a1607f3e3fb6c983c91bc6851e243ecc`
