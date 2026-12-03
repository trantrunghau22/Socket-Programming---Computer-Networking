# P2P LAN Chat & File Sharing

Ứng dụng nhắn tin và chia sẻ tệp tin ngang hàng (Peer-to-Peer) trong mạng nội bộ (LAN/Wi-Fi), sử dụng  100% Python Raw Socket API  (`UDP` cho khám phá ngang hàng/trạng thái và `TCP` cho nhắn tin/truyền tệp) cùng hai chế độ giao diện song song:  Web GUI  (tích hợp sẵn Admin Terminal) và  Console CLI .

---

## 1. Cài đặt & Chuẩn bị môi trường mạng

### 1.1. Yêu cầu hệ thống & Thư viện
* **Hệ điều hành:** Windows 10/11, Linux hoặc macOS.
* **Python:** Phiên bản  3.10 trở lên .
* **Thư viện bên ngoài:**  Không cần cài đặt (`pip install`) . Chương trình sử dụng hoàn toàn thư viện chuẩn của Python (`socket`, `threading`, `select`, `queue`, `http.server`, `hashlib`, `json`, `argparse`, `uuid`, `tempfile`).

### 1.2. Cấu trúc mã nguồn
* `main.py`: Điểm khởi chạy, tự động tìm cổng TCP trống (từ `5000`) và xử lý tham số dòng lệnh.
* `protocol.py`: Định nghĩa giao thức tầng ứng dụng (`HELLO`, `QUIT`, `CONNECT`, `CONNECT_ACK`, `MSG`, `FILE` kèm `SHA-256`, `SEEN`, `REACT`, `TYPING`, `RECALL`, `STATUS`, `PING`, `PONG`, `BYE`) và cơ chế đóng khung chống phân mảnh TCP (`recv_line`, `recv_exact`).
* `state.py`: Quản lý trạng thái dùng chung an toàn đa luồng (`threading.Lock` & `threading.Condition`) định danh theo `peer_id` bền vững.
* `udp_service.py`: Phân hệ UDP Discovery & trạng thái (`online`/`away`), broadcast mỗi `3 giây` trên cổng `9999`, timeout `10 giây`, lọc phòng LAN (`--room`).
* `tcp_service.py`: Phân hệ TCP đa luồng (hàng đợi gửi riêng theo từng peer, TCP Heartbeat `PING`/`PONG`, truyền tệp trên socket riêng, kiểm tra toàn vẹn `SHA-256`, hỗ trợ hủy/gửi lại và xóa tệp tạm `.part` khi lỗi).
* `web_ui.py`: Giao diện Web GUI cục bộ (`127.0.0.1`) cập nhật thời gian thực qua  SSE (Server-Sent Events) , kèm bảng  Admin Terminal . *(HTTP chỉ phục vụ giao diện trên máy cục bộ; 100% lưu lượng giữa các máy đi qua raw socket UDP/TCP).*
* `ui.py`: Bộ thực thi lệnh slash dùng chung và giao diện dòng lệnh Console CLI (`--cli`) chống vỡ dòng nhập liệu bằng cơ chế *Manual Redraw* (`\r\033[K` + `screen_lock`).

### 1.3. Cấu hình mạng trước khi chạy trên 2+ máy tính thật
Để các máy trong cùng mạng LAN/Wi-Fi có thể gửi/nhận gói  UDP Broadcast (cổng `9999`)  và mở kết nối  TCP (cổng `5000+`)  ổn định, vui lòng thực hiện đúng 3 bước sau trên  tất cả các máy tham gia :

1. **Tắt Tường lửa (Windows Defender Firewall) tạm thời khi chạy/demo:**
   * Mở  Windows Security  $\rightarrow$  Firewall & network protection  $\rightarrow$ tắt tường lửa ở cả  Private network  và  Public network  *(hoặc tối thiểu phải cho phép `python.exe` đi qua cả hai mạng Private và Public; đồng thời cho phép cổng UDP `9999` và TCP `5000–5100`)*.
2. **Tắt các phần mềm VPN và Card mạng ảo (Radmin VPN, Hamachi, VMware, VirtualBox...):**
   *  Thoát hoàn toàn các phần mềm VPN / LAN ảo  đang chạy như  Radmin VPN ,  Hamachi ,  ZeroTier ,  Cloudflare WARP ,  OpenVPN , v.v.
   *  Vô hiệu hóa các card mạng ảo  (Radmin VPN adapter, VMware Network Adapter, VirtualBox Host-Only, WSL/Hyper-V nếu gây xung đột):
     1. Nhấn `Win + R`, gõ `ncpa.cpl` rồi nhấn `Enter`.
     2. Chuột phải vào các card mạng ảo /  Radmin VPN  $\rightarrow$ chọn  Disable .
     3. Chỉ giữ lại card  Wi-Fi  hoặc  Ethernet  thật đang nối chung một mạng LAN.
   * *Lý do:* Card mạng ảo/VPN thường chiếm ưu tiên định tuyến trên Windows, khiến gói UDP Broadcast `255.255.255.255` bị đẩy lạc ra mạng ảo hoặc khiến các máy nhận sai địa chỉ IP và không thể bắt tay TCP với nhau.
3. **Kết nối chung một mạng LAN / Wi-Fi:**
   * Đảm bảo các máy kết nối cùng một mạng Wi-Fi/Router (nếu Wi-Fi công cộng/trường học bật *AP Isolation* chặn giao tiếp ngang hàng, hãy phát  Mobile Hotspot  từ điện thoại cho các máy kết nối chung).

---

## 2. How to Run (Cách chạy chương trình)

Mở Terminal/PowerShell tại thư mục chứa mã nguồn (ví dụ `Source/`) và chạy một trong các cách sau:

### Cách 1: Chạy mặc định với giao diện Web GUI (trên 2+ máy thật)
* **Trên Máy 1:**
  ```bash
  python main.py --name Linh
  ```
* **Trên Máy 2:**
  ```bash
  python main.py --name Minh
  ```
*(Có thể chỉ cần gõ `python main.py` rồi nhập tên hiển thị khi được hỏi. Chương trình tự động vào phòng `N08`, tự chọn cổng TCP trống từ `5000` và tự mở trình duyệt tới giao diện Web GUI).*

### Cách 2: Chạy giao diện Console CLI thuần túy
```bash
python main.py --name Linh --cli
```

### Cách 3: Chạy demo (tắt tự đóng khi đóng tab + giới hạn tốc độ file để thấy rõ %)
```bash
python main.py --name Linh --idle-shutdown 0 --file-speed-mb 2
```

### Cách 4: Chạy thử nhiều cửa sổ trên CÙNG một máy tính
* **Cửa sổ 1:**
  ```bash
  python main.py --name Linh --tcp-port 5000 --bcast 127.255.255.255
  ```
* **Cửa sổ 2:**
  ```bash
  python main.py --name Minh --tcp-port 5001 --bcast 127.255.255.255
  ```
*(Mẹo: Chương trình cũng hỗ trợ tự tách `peer_id` bằng khóa file mức HĐH nếu vô tình mở 2 cửa sổ trùng tên trên cùng một máy).*

### Bảng tham số dòng lệnh tùy chọn
| Tham số | Mặc định | Ý nghĩa |
| :--- | :--- | :--- |
| `--name <tên>` | *(hỏi khi chạy)* | Tên hiển thị (không chứa khoảng trắng hoặc ký tự `\|`). |
| `--tcp-port <cổng>` | `0` *(từ 5000)* | Cổng lắng nghe TCP (`0` = tự tìm cổng trống từ `5000`). |
| `--udp-port <cổng>` | `9999` | Cổng lắng nghe và broadcast UDP Discovery. |
| `--room <tên_phòng>` | `N08` | Tên phòng cô lập trên cùng mạng LAN (các máy cùng phòng mới thấy nhau). |
| `--bcast <địa_chỉ>` | `255.255.255.255` | Địa chỉ UDP Broadcast (có thể chỉ định broadcast subnet, vd `192.168.1.255`). |
| `--cli` | *(tắt)* | Chạy giao diện Console CLI thay cho Web GUI. |
| `--web-port <cổng>` | `0` *(tự chọn)* | Cổng HTTP cục bộ trên `127.0.0.1` cho Web GUI. |
| `--no-browser` | *(tắt)* | Không tự động mở trình duyệt khi khởi động Web GUI. |
| `--idle-shutdown <giây>` | `7.0` | Tự thoát chương trình sau N giây đóng hết tab web (`0` = tắt). |
| `--file-speed-mb <MB/s>` | `0.0` *(tối đa)* | Giới hạn băng thông gửi tệp để dễ quan sát tiến độ `%` khi demo. |

### Danh sách lệnh hỗ trợ (dùng trên cả Console CLI và Web Admin Terminal)
* `/list`: Hiển thị danh sách peer online (STT, tên, mã định danh, IP:Port, trạng thái, số tin chưa đọc).
* `/chat <tên|số|peer_id>`: Mở kết nối TCP tới peer (tự động kết nối lại nếu trước đó đã `/leave`).
* `<văn bản>`: Gửi tin nhắn tới đối tác hiện tại.
* `/send <đường_dẫn_file>`: Gửi tệp/ảnh cho đối tác hiện tại trên luồng TCP riêng.
* `/transfers`: Xem danh sách các tệp đang gửi/nhận kèm tiến độ và tốc độ.
* `/cancel [send|recv|id]`: Hủy tiến trình truyền tệp đang chạy.
* `/leave`: Gửi gói `BYE` và đóng phiên trò chuyện TCP hiện tại.
* `/reconnect [tên|số|id]`: Kết nối lại phiên TCP sau khi rời chat hoặc mất kết nối.
* `/status <online|away>`: Đổi trạng thái hiện diện (đồng bộ qua UDP và TCP).
* `/delete`: Xóa lịch sử cuộc trò chuyện hiện tại.
* `/clear`: Xóa màn hình terminal.
* `/help` / `/quit`: Xem trợ giúp / Thoát chương trình an toàn.

---

## 3. How to Test (Kịch bản kiểm thử)

### 3.1. Kiểm thử Khám phá UDP & Trạng thái (`/list`, `/status`)
1. Khởi động ứng dụng trên Máy 1 (`Linh`) và Máy 2 (`Minh`).
2.  Kết quả mong đợi:  Trong vòng `3 giây`, hai máy tự động phát hiện nhau; gõ `/list` hiện đủ STT, tên, `IP:Port` và trạng thái `[online]`.
3. Trên Máy 2 đổi trạng thái sang `away` (`/status away` hoặc bấm nút trạng thái trên Web GUI) $\rightarrow$ Máy 1 cập nhật trạng thái của `Minh` sang `[away]` ngay lập tức (nhưng vẫn có thể nhắn tin và gửi tệp bình thường).

### 3.2. Kiểm thử Chat TCP đa kết nối, Tin chưa đọc & Chống vỡ dòng gõ
1. Trên Máy 1 gõ `/chat Minh` (hoặc chọn `Minh` trên Web GUI) và nhắn tin tiếng Việt có dấu (UTF-8), thử trả lời tin nhắn, thả cảm xúc và thu hồi tin nhắn.
2. Mở thêm Máy 3 (`Huy`) nhắn tin tới Máy 1 trong khi Máy 1 đang chat với `Minh` $\rightarrow$ Máy 1 lưu tin nhắn vào lịch sử của `Huy` và hiện thông báo `(1 unread)`, `(2 unread)`...; khi chuyển sang `Huy`, toàn bộ tin nhắn hiển thị đầy đủ và đồng bộ trạng thái `Đã xem` (`SEEN`).
3. Trên chế độ `--cli`, gõ dở một câu chưa bấm `Enter` trong lúc máy kia gửi tin đến $\rightarrow$ Tin nhắn đến được chèn lên phía trên, nội dung người dùng đang gõ ở dòng dưới vẫn giữ nguyên vẹn.
4. Gõ `/leave` để đóng phiên chat (gửi `BYE` + `FIN`); sau đó gõ lại `/chat Minh` hoặc bấm  Kết nối lại  để mở lại kênh TCP.

### 3.3. Kiểm thử Truyền tệp tin đa luồng & Toàn vẹn SHA-256 (`/send`)
1. Gửi tệp/ảnh bằng kéo thả trên Web GUI hoặc lệnh `/send <đường_dẫn_file>` (có thể bật `--file-speed-mb 2` nếu thử tệp cỡ nhỏ).
2.  Kết quả mong đợi:  Hiển thị `%` tiến độ, dung lượng đã truyền, tốc độ truyền; trong lúc tệp đang truyền, hai máy vẫn nhắn tin song song bình thường.
3. Khi đạt `100%`, bên nhận đối chiếu toàn vẹn mã băm  SHA-256  và lưu tệp chính thức vào thư mục `downloads/` (tự động đổi tên `file(1).ext` nếu trùng).
4. Thử hủy giữa chừng bằng nút `×` trên Web GUI hoặc lệnh `/cancel` $\rightarrow$ Dừng truyền ngay lập tức và bên nhận tự động xóa tệp tạm `.part`.

### 3.4. Kiểm thử Xử lý lỗi & Độ ổn định
1.  Rời mạng đột ngột (Crash) & UDP Timeout 10 giây:  Tắt ngang tiến trình Python trên Máy 2 bằng Task Manager (*End Task*) hoặc tắt Wi-Fi (không dùng `/quit`) $\rightarrow$ Kênh chat TCP trên Máy 1 phát hiện đứt kết nối ngay (hoặc sau tối đa 11s qua TCP Heartbeat), đồng thời sau `10 giây` không nhận được `HELLO`, Máy 2 tự động bị xóa khỏi danh sách online với thông báo `is offline (timeout)`.
2.  Kết nối tới peer vừa offline:  Ngay sau khi tắt ứng dụng trên Máy 2 (chưa hết 10s timeout), thử `/chat Minh` từ Máy 1 $\rightarrow$ Chương trình báo lỗi kết nối rõ ràng và không bị crash.
3.  Đứt mạng giữa lúc gửi tệp:  Tắt Wi-Fi bên gửi khi tiến độ đạt ~50% $\rightarrow$ Cả hai máy báo lỗi truyền tệp và máy nhận tự động xóa tệp dở `.part` trong `downloads/`.
4.  Gói tin sai định dạng / Kết nối lạ (netcat hoặc Python test):  Mở PowerShell mới và gửi chuỗi rác trực tiếp vào cổng TCP `5000`:
   ```powershell
   # Trường hợp 1: Gửi tiêu đề rác có Enter -> đóng kết nối ngay lập tức
   python -c "import socket; s=socket.create_connection(('127.0.0.1', 5000)); s.sendall(b'abc\n'); print('Server closed:', s.recv(1024))"

   # Trường hợp 2: Gửi dữ liệu không có Enter -> tự ngắt sau HANDSHAKE_TIMEOUT (15s)
   python -c "import socket; s=socket.create_connection(('127.0.0.1', 5000)); s.sendall(b'abc'); print('Server closed:', s.recv(1024))"
   ```
    Kết quả mong đợi:  Chương trình ghi log từ chối kết nối rác, đóng riêng socket lỗi và tiếp tục hoạt động bình thường.
5.  Nhập sai lệnh / tệp không tồn tại:  Gõ `/chta Minh` hoặc `/send khong_ton_tai.pdf` $\rightarrow$ In hướng dẫn ngắn / báo `File not found`.
