# PocketPilot

[![CI](https://github.com/flower290602-wq/PocketPilot/actions/workflows/ci.yml/badge.svg)](https://github.com/flower290602-wq/PocketPilot/actions/workflows/ci.yml)

Điều khiển máy tính từ xa bằng điện thoại hoặc máy tính bảng, qua giao diện web có khả năng cài đặt như ứng dụng (PWA).

[English](README.md) · [Lộ trình](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Danh sách kiểm thử thủ công](docs/MANUAL_TEST_CHECKLIST.md) · [Các issue đang mở](https://github.com/flower290602-wq/PocketPilot/issues)

> **Trạng thái dự án:** PocketPilot hiện là một nguyên mẫu mã nguồn mở đang được phát triển tích cực. Dự án **chưa sẵn sàng cho môi trường production**, chưa được kiểm toán bảo mật độc lập và chưa được kiểm thử trên nhiều thiết bị thật. Chỉ dùng trên mạng mà bạn tin tưởng, đồng thời tự cân nhắc rủi ro.

## Tính năng

- Điều khiển chuột từ xa: di chuyển, nhấp, nhấp đúp, nhấp chuột phải và cuộn.
- Nhập liệu từ bàn phím ảo và dán văn bản vào máy chủ (host).
- Ghép nối (pairing) bằng mã PIN dùng một lần, kèm phiên (session) có thời hạn.
- Xác thực (authentication) và cơ chế giới hạn tốc độ (rate limiting) để giảm nguy cơ bị lạm dụng trong mạng nội bộ (LAN).
- Truyền hình ảnh màn hình theo thời gian thực bằng JPEG qua WebSocket.
- Giao diện web có thể cài đặt như ứng dụng (PWA).

## Bắt đầu trên Windows

Yêu cầu: Python 3.10 trở lên và Windows. Khuyến nghị dùng môi trường ảo (virtual environment).

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python make_cert.py
python pocketpilot.py
```

Mở địa chỉ máy chủ hiển thị trên cửa sổ console, rồi nhập mã PIN dùng một lần mà máy chủ in ra để ghép nối. Máy chủ tự tạo chứng chỉ tự ký (self-signed certificate) cho mạng nội bộ, vì vậy trình duyệt sẽ cảnh báo khi kết nối lần đầu. Hãy kiểm tra địa chỉ máy chủ và chỉ tiếp tục nếu bạn nhận ra máy của mình. **Tuyệt đối không chấp nhận một cách mù quáng các chứng chỉ không xác định khi dùng mạng công cộng.**

Để máy tính bảng hoặc điện thoại truy cập được, hãy cho phép Python qua Windows Firewall trên mạng riêng (private network). **Đừng mở cổng trên router (port forwarding) và đừng dùng PocketPilot trên mạng công cộng.** Dự án được thiết kế cho mạng nội bộ tin cậy (trusted LAN), không dành cho việc điều khiển không có người giám sát (unattended access) hay công khai ra Internet.

Nếu PowerShell chặn việc kích hoạt môi trường ảo, hãy mở PowerShell với quyền người dùng hiện tại rồi chạy:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Sau đó kích hoạt lại môi trường ảo. Không cần quyền quản trị viên (administrator) cho bước này.

Trên macOS hoặc Linux, giao diện web và máy chủ vẫn có thể chạy để phát triển, nhưng việc điều khiển chuột/bàn phím hiện phụ thuộc vào các API của Windows. Hãy dùng Windows nếu muốn điều khiển máy chủ thật.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python make_cert.py
python pocketpilot.py
```

## Kiểm thử

```sh
python -m unittest discover -s tests -v
```

Các kiểm thử tự động bao phủ việc ghép nối, phiên, giới hạn tốc độ và một số tình huống biên của xác thực. Việc điều khiển màn hình, chuột và bàn phím thật vẫn cần kiểm thử thủ công trên thiết bị thật — xem [danh sách kiểm thử thủ công](docs/MANUAL_TEST_CHECKLIST.md).

## Trạng thái và giới hạn

- Chỉ hỗ trợ điều khiển máy chủ Windows.
- Chưa có ứng dụng di động gốc (native app); điện thoại dùng giao diện web/PWA.
- Chứng chỉ tự ký sẽ gây cảnh báo trên trình duyệt.
- Chưa có kiểm toán bảo mật độc lập và chưa kiểm thử trên nhiều thiết bị thật.
- Không dùng để điều khiển không người giám sát và không công khai máy chủ ra Internet.

## Lộ trình

Xem [ROADMAP.md](ROADMAP.md) để biết các tính năng dự kiến và [các issue đang mở](https://github.com/flower290602-wq/PocketPilot/issues) để tìm việc có thể đóng góp.

## Giấy phép

MIT. Xem [LICENSE](LICENSE).
