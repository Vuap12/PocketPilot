# PocketPilot

[![Tests](https://github.com/flower290602-wq/PocketPilot/actions/workflows/tests.yml/badge.svg)](https://github.com/flower290602-wq/PocketPilot/actions/workflows/tests.yml)

[English](README.md) · [Lộ trình](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Danh sách kiểm thử thủ công](docs/MANUAL_TEST_CHECKLIST.md) · [Các issue đang mở](https://github.com/flower290602-wq/PocketPilot/issues)

**Trạng thái dự án:** bản xem trước v0.1.0 chưa phát hành. Dự án chưa sẵn sàng cho môi trường production (not production-ready).

Một nguyên mẫu điều khiển máy tính từ xa bằng điện thoại hoặc máy tính bảng, chạy trên mạng nội bộ (LAN) tin cậy. Máy chủ (host) chạy trên Windows; điện thoại hoặc máy tính bảng mở giao diện điều khiển trên trình duyệt. Dự án được xây dựng để sử dụng trong nhà, trên cùng một mạng Wi-Fi, có người ở gần máy — không dành cho truy cập không người giám sát (unattended access) hay dùng qua Internet công cộng.

## Tính năng

- Điều khiển chuột trên Windows từ trình duyệt trên điện thoại/máy tính bảng, kèm hình ảnh màn hình trực tiếp.
- Ghép nối (pairing) bằng mã PIN 6 chữ số dùng một lần, do người dùng tại máy chủ phê duyệt.
- Xác thực bằng token phiên (session token), giới hạn tốc độ (rate limiting) và kết nối HTTPS/WSS qua mạng LAN.
- Ứng dụng web có thể cài đặt (PWA), có sẵn màn hình dự phòng khi ngoại tuyến (offline fallback screen).
- Bộ kiểm thử tự động cho logic xác thực và kiểm tra đầu vào.

## Bắt đầu trên Windows

Yêu cầu Python 3.11 trở lên. Trong PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
ipconfig
```

Tìm địa chỉ IPv4 của máy trên mạng LAN (ví dụ `192.168.1.25`), rồi tạo chứng chỉ (certificate) cho địa chỉ đó và khởi động máy chủ:

```powershell
.\.venv\Scripts\python.exe make_cert.py 192.168.1.25
.\.venv\Scripts\python.exe pocketpilot.py --host 192.168.1.25
```

Gõ `ALLOW` khi máy chủ yêu cầu xác nhận. Sau đó mở địa chỉ `https://` hiển thị trên cửa sổ điều khiển (console) bằng điện thoại hoặc máy tính bảng, phê duyệt việc ghép nối tại máy Windows, rồi nhập mã PIN. Trình duyệt có thể cảnh báo về chứng chỉ tự ký (self-signed certificate) — điều này là bình thường với chứng chỉ do chính bạn tạo, nhưng bạn chỉ nên tiếp tục khi địa chỉ và chứng chỉ đúng là của máy của bạn. **Tuyệt đối không chấp nhận một cách mù quáng các chứng chỉ không xác định trên các mạng khác.** Hãy giữ máy chủ trong mạng nội bộ (LAN) tin cậy: **đừng mở cổng trên router (port forwarding) và đừng công khai máy chủ ra Internet.** Nếu Windows Firewall hỏi, chỉ cho phép Python trên mạng riêng (private network).

## Kiểm thử

```sh
python -m unittest discover -s tests -v
```

## Trạng thái và giới hạn

Máy chủ Windows và giao diện trình duyệt đã chạy được ở mức nguyên mẫu. Dự án chưa được kiểm toán bảo mật độc lập, việc kiểm thử trên thiết bị thật còn hạn chế, và độ trễ khi truyền hình ảnh màn hình có thể thay đổi tùy theo phần cứng và mạng. Đừng dùng PocketPilot cho các máy tính chứa dữ liệu nhạy cảm, và đừng để máy chủ chạy không có người giám sát. Xem [SECURITY.md](SECURITY.md) để biết thêm.

## Lộ trình

1. Kiểm thử trên nhiều thiết bị thật và cải thiện độ trễ của hình ảnh màn hình.
2. Rà soát bảo mật, kèm việc lưu token (token storage) an toàn hơn.
3. Đóng gói ứng dụng cho Windows.
4. Hỗ trợ thêm các hệ điều hành máy chủ khác.

## Giấy phép

MIT. Xem [LICENSE](LICENSE). Các thư viện phụ thuộc (dependencies) có giấy phép riêng của chúng.
