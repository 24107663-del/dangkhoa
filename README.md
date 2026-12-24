# Mô phỏng trao đổi thông tin giữa Ô tô và Trung tâm giám sát

Ô tô (Client) gửi dữ liệu vận hành (mã xe, tốc độ, nhiệt độ động cơ, nhiên liệu, áp suất lốp) và thông báo về trung tâm giám sát (Server) qua mạng.

## Chức năng
| Yêu cầu | Cách triển khai |
|---|---|
| TCP | Gửi yêu cầu bảo dưỡng, nhận xác nhận (ACK) |
| UDP | Ô tô gửi dữ liệu cảm biến mỗi giây |
| RPC (XML-RPC) | Tốc độ trung bình, mức tiêu thụ nhiên liệu, thời gian di chuyển dự kiến |
| Thông điệp tạm thời | Hai tiến trình gửi trực tiếp qua TCP |
| Thông điệp bền vững | Hàng đợi SQLite, chỉ xóa tin sau khi bên nhận xác nhận |
| Publish–Subscribe | Mọi bên đã đăng ký đều nhận cảnh báo |
| Hướng dòng | Bảng giám sát cập nhật theo thời gian thực |

## Cài đặt
Cần Python 3.8 trở lên, không cần thư viện ngoài.

    git clone https://github.com/<tai-khoan>/<ten-repo>.git
    cd <ten-repo>

## Chạy chương trình
**Windows:** bấm đúp `chay_demo.bat`.

**Chạy tay** (mỗi lệnh một cửa sổ, Server chạy trước):

    python server.py
    python subscriber.py ky_thuat
    python car.py XE01 --maintenance "Thay dầu"
    python car.py XE02 --loss 0.2

`--loss 0.2` giả lập mất 20% gói UDP. Nhấn `Ctrl+C` để dừng.

## Gửi thông điệp
Trực tiếp (bên nhận phải đang chạy):

    python message.py listen 9100
    python message.py direct 9100 "Xin chào"

Qua hàng đợi (bên nhận có thể đang tắt):

    python message.py queue XE01 "Mời xe vào bảo dưỡng"
    python subscriber.py XE01 --queue

## Thử bên nhận ngừng và kết nối lại
1. Chạy `subscriber.py ky_thuat` một lần để đăng ký, rồi tắt.
2. Để ô tô chạy đến khi có cảnh báo.
3. Chạy lại `subscriber.py ky_thuat`, các cảnh báo đã lưu sẽ được gửi đến.

## Kiểm thử tự động
Tắt Server đang chạy, sau đó:

    python test.py

## Cấu trúc mã nguồn
| File | Vai trò |
|---|---|
| `server.py` | Trung tâm giám sát |
| `car.py` | Ô tô |
| `subscriber.py` | Bên nhận thông báo |
| `message.py` | Demo thông điệp trực tiếp và hàng đợi |
| `cauhinh.py` | Địa chỉ, cổng, hàm gửi và nhận |
| `test.py` | Kiểm thử tự động |

Cổng: TCP 9000, UDP 9001, RPC 9002.

## Chạy trên nhiều máy
Máy Server đặt biến môi trường `BIND=0.0.0.0`, máy ô tô đặt `SERVER=<IP máy Server>`. Chỉ dùng trong mạng LAN tin cậy.

## Giới hạn
- Chưa có xác thực và mã hóa.
- Tin trong hàng đợi có thể bị nhận trùng nếu mất kết nối trước khi xác nhận.
- Dữ liệu cảm biến là ngẫu nhiên; 1 giây thật tương ứng 1 phút mô phỏng, bình xăng 50 L.
