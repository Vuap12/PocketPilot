# PocketPilot

[![Tests](https://github.com/flower290602-wq/PocketPilot/actions/workflows/tests.yml/badge.svg)](https://github.com/flower290602-wq/PocketPilot/actions/workflows/tests.yml)

[English](README.md) · [Lộ trình](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Danh sách kiểm thử thủ công](docs/MANUAL_TEST_CHECKLIST.md) · [Các issue đang mở](https://github.com/flower290602-wq/PocketPilot/issues)

**Trạng thái dự án:** bản xem trước v0.1.0 chưa phát hành. Các kiểm tra cốt lõi tự động đã đạt; việc kiểm chứng trên thiết bị Windows và di động thật, cũng như mức độ người dùng thực tế sử dụng, vẫn chưa được xác lập. Dự án chưa sẵn sàng cho môi trường production (not production-ready).

Một nguyên mẫu máy tính từ xa thử nghiệm, được triển khai độc lập, chạy trên mạng nội bộ (LAN) để điều khiển chính máy Windows của bạn từ trình duyệt điện thoại. Dự án không dùng mã nguồn của RustDesk, không dùng đám mây (cloud), tài khoản hay API trả phí.

## Tính năng

- Xem trước hình ảnh màn hình chính (primary-screen) dạng JPEG bằng cơ chế hỏi định kỳ (polling), không phải truyền video (video streaming).
- Điều khiển chuột cảm ứng để nhấp (touch-to-click), nhập liệu bằng bàn phím và các phím tắt.
- Ghép nối (pairing) bằng mã PIN dùng một lần, cần phê duyệt trực tiếp trên máy tính, kèm phiên (session) có thời hạn.
- Giao diện web có thể cài đặt như ứng dụng (PWA), có sẵn màn hình dự phòng khi ngoại tuyến (offline fallback screen).
- Các kiểm thử tự động cho logic xác thực và kiểm tra đầu vào.

## Bắt đầu trên Windows

Yêu cầu Python 3.11 trở lên và một phiên làm việc trên máy tính để bàn (desktop session). Trong PowerShell, tại thư mục dự án:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
ipconfig
```

Tìm địa chỉ IPv4 riêng (private IPv4) của Wi-Fi trên máy tính, chẳng hạn `192.168.1.25`, rồi dùng địa chỉ đó thay cho địa chỉ ví dụ bên dưới để tạo chứng chỉ TLS và khởi động máy chủ (host):

```powershell
.\.venv\Scripts\python.exe make_cert.py 192.168.1.25
.\.venv\Scripts\python.exe pocketpilot.py --host 192.168.1.25 --cert certs\server.crt --key certs\server.key
```

Gõ `ALLOW` trực tiếp trên máy tính, kết nối điện thoại vào cùng mạng Wi-Fi tin cậy, rồi mở địa chỉ HTTPS hiển thị trên màn hình. Trình duyệt có thể cảnh báo về chứng chỉ tự ký (self-signed certificate) được tạo tại máy của bạn; chỉ tiếp tục khi địa chỉ và chứng chỉ đúng là của máy của bạn, và **tuyệt đối không chấp nhận một cách mù quáng các chứng chỉ không xác định trên các mạng khác**. Sau đó nhập mã PIN dùng một lần. Chỉ cho phép máy chủ qua Windows Firewall trên mạng riêng (private network), và **đừng mở cổng trên router (port forwarding) hay công khai máy chủ ra mạng công cộng/Internet**. Dự án không dành cho truy cập không người giám sát (unattended access).

## Kiểm thử

```sh
python -m unittest discover -s tests -v
```

## Trạng thái và giới hạn

Đây là một nguyên mẫu ở giai đoạn đầu: máy chủ Windows và giao diện trình duyệt đã chạy được ở mức nguyên mẫu, nhưng dự án chưa được tăng cường bảo mật (hardened) cho môi trường production, chưa được kiểm toán bảo mật độc lập, việc kiểm thử trên thiết bị thật còn hạn chế, và độ trễ của hình ảnh màn hình có thể thay đổi tùy theo mạng và phần cứng. Đừng dùng PocketPilot cho các máy tính chứa dữ liệu nhạy cảm, và đừng để máy chủ chạy không có người giám sát. Xem [SECURITY.md](SECURITY.md) để biết thêm.

## Lộ trình

1. Kiểm chứng trên thiết bị thật và cải thiện độ trễ của hình ảnh màn hình.
2. Rà soát bảo mật, kèm việc lưu token (token storage) an toàn hơn.
3. Đóng gói ứng dụng cho Windows.
4. Hỗ trợ thêm các hệ điều hành máy chủ khác.

## Giấy phép

MIT. Xem [LICENSE](LICENSE). Các thư viện phụ thuộc (dependencies) có giấy phép riêng của chúng.
