<p align="center">
  <img src="assets/bil-gaming-banner.jpg" alt="Bil Gaming — logo tay cầm neon RGB và góc máy chơi game" width="100%">
</p>

<h1 align="center">BIL GAMING</h1>

<p align="center">
  <strong>Quản lý game • Mở game nhanh • Tự động cập nhật</strong><br>
  Game launcher tiếng Việt dành cho Windows 10/11 (64-bit).
</p>

<p align="center">
  <a href="https://github.com/bilnapi/bil-gaming/releases/latest"><strong>⬇ TẢI BẢN MỚI NHẤT</strong></a>
  &nbsp; | &nbsp;
  <a href="https://github.com/bilnapi/bil-gaming/releases">Lịch sử phiên bản</a>
</p>

---

## 🎮 Giới thiệu

**Bil Gaming** tập hợp những game đã cài trên máy vào một thư viện riêng. Mở game từ một nơi, theo dõi phiên chơi và quản lý các game đang chạy ngay trong giao diện neon RGB.

Ứng dụng được thiết kế để sử dụng đơn giản: không cần đăng ký tài khoản, không yêu cầu key bản quyền và không giới hạn thời gian sử dụng.

## ✨ Tính năng nổi bật

| Tính năng | Mô tả |
| :--- | :--- |
| 🎮 **Thư viện game** | Quét game từ Steam, Epic, GOG và thư mục/lối tắt trên máy. Thêm, tìm kiếm, lọc, đổi tên, gắn icon, ảnh bìa và đánh dấu yêu thích. |
| ▶️ **Mở và đóng game** | Mở game nhanh, nhận diện tiến trình đã xác minh, đóng từng game hoặc đóng tất cả game đang chơi với hộp xác nhận. |
| ⚡ **Chế độ Gaming** | Ưu tiên tiến trình game đã nhận diện khi Windows cho phép; có tùy chọn tự bật lúc mở ứng dụng. |
| 📊 **Hiệu năng** | Theo dõi CPU, RAM, GPU, ping; FPS khi có nguồn CSV tương thích. Hỗ trợ overlay và cảnh báo nhiệt GPU NVIDIA nếu đọc được dữ liệu. |
| 🌈 **Neon RGB** | Giao diện tối, logo tay cầm neon, hiệu ứng và nhiều chủ đề màu để tùy chỉnh. |
| 🪟 **Mini launcher** | Mở game từ giao diện nhỏ gọn, thu nhỏ xuống taskbar và tùy chọn luôn nổi. |
| 🕒 **Lịch sử chơi** | Ghi lại lượt mở game và thời lượng theo dõi; cho phép xem thống kê và xuất/nhập thư viện JSON. |
| 🚀 **Khởi động & Auto Update** | Có tùy chọn mở cùng Windows, tự kiểm tra bản mới từ GitHub và cập nhật khi không còn game đang được theo dõi. |

## 📥 Tải và cài đặt

**Phiên bản 2.4.9** đã được phát hành trên GitHub.

- [Tải Bil Gaming 2.4.9 cho Windows x64](https://github.com/bilnapi/bil-gaming/releases/download/v2.4.9/BilGaming_2.4.9_Setup.exe)
- [Xem bản phát hành mới nhất](https://github.com/bilnapi/bil-gaming/releases/latest)

1. Tải file có tên `BilGaming_X.Y.Z_Setup.exe` từ mục **Assets** của Release.
2. Nếu đang dùng phiên bản cũ, hãy chọn **Thoát hẳn** trước khi cài thủ công.
3. Mở file EXE, chờ Bil Gaming tạo shortcut và mở thư viện.
4. Bấm **Quét game** hoặc **Thêm game** để bắt đầu.

> Cần Windows 10/11 64-bit. Ứng dụng không yêu cầu tài khoản và không tự nâng quyền quản trị. Bộ cài hiện chưa có chữ ký số thương mại; chỉ tải từ kho GitHub chính thức.

## 🔄 Cập nhật tự động

Từ bản **2.4.8**, Bil Gaming có sẵn kênh cập nhật GitHub chính thức.

- Vào **Cài đặt > Cập nhật ứng dụng** và bật **Tự kiểm tra và cài bản mới khi mở ứng dụng**.
- Có thể bấm **Kiểm tra & cập nhật** để kiểm tra ngay.
- App kiểm tra phiên bản, đúng asset, dung lượng và SHA-256 do GitHub cung cấp trước khi cài. Chế độ mặc định tin cậy kho GitHub này; không dùng chữ ký RSA riêng.
- Khi còn game đang được theo dõi, app chờ đến lúc không còn game rồi mới cập nhật và tự mở lại.
- Danh sách game, icon, ảnh bìa, lịch sử và cài đặt cục bộ được giữ nguyên.

Máy đang dùng bản **2.4.7 hoặc cũ hơn** có thể cần cài lại một lần lên bản hiện tại. Nếu đã kết nối một kênh RSA cũ, ứng dụng giữ kênh đó; chọn **Dùng GitHub mặc định** trong Cài đặt để chuyển sang cách mới.

## 📋 Một vài lưu ý

- Bil Gaming là launcher, không bao gồm file game và không thay thế nền tảng hoặc tài khoản của từng game.
- Chỉ đóng game đã được xác minh/nhận diện trong thư viện. Game chạy qua launcher trung gian có thể cần chọn EXE thật.
- Buộc đóng có thể làm mất dữ liệu chưa lưu. Không tự đóng các tiến trình Windows khác.
- Chế độ Gaming không bảo đảm tăng FPS; kết quả phụ thuộc máy, game và quyền mà Windows cấp.
- Dữ liệu được lưu trên máy tại `%LOCALAPPDATA%\BilGameZone`. Không xóa thư mục này khi nâng cấp nếu muốn giữ thư viện.

## 🛠️ Hỗ trợ

Nếu gặp lỗi, gửi mô tả, phiên bản ứng dụng và ảnh màn hình tại [Issues](https://github.com/bilnapi/bil-gaming/issues).

- Nhật ký ứng dụng: `%LOCALAPPDATA%\BilGameZone\error.log`
- Nhật ký cập nhật: `%LOCALAPPDATA%\BilGameZone\update.log`

---

<p align="center">
  <strong>Phát triển bởi Tuấn Bil</strong><br>
  Bil ♥ Napi
</p>
