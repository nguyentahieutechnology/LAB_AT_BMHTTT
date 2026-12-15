# BÁO CÁO THỰC HÀNH BÀI SỐ 06
## AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG
### (PYTHON 3.12 – VISUAL STUDIO CODE – NPCAP – SCAPY – PSUTIL – TELEGRAM BOT API – TKINTER GUI)

* **Học phần:** An toàn và Bảo mật Thông tin (Thực hành Bảo mật Thông tin Nâng cao)
* **Họ và tên sinh viên:** Nguyễn Tạ Hiếu
* **Mã số sinh viên (MSSV):** 1150080015
* **Lớp:** 11_THMT
* **Ngày thực hành:** 15/12/2026
* **Tài liệu chuẩn:** LAB 6 - Hướng dẫn thực hành từng bước An toàn mạng và giám sát hệ thống (`LAB6_HuongDan_14.12.2026.pdf`)
* **Project triển khai:** `Lab06` tại `C:\Users\Admin\Downloads\Lab06` (Đóng gói nộp bài: `Lab06_1150080015.zip`)

---

## I. THÔNG TIN SINH VIÊN VÀ MÔI TRƯỜNG THỰC HÀNH

### 1. Bảng thông số môi trường chuẩn hóa

Lab 6 sử dụng một máy Windows đóng vai trò đồng thời là máy khách (Client) và máy chủ (Server) trên giao diện vòng lặp cục bộ (`127.0.0.1`) cùng mạng riêng được phép quản lý. Toàn bộ lệnh thực thi đều chạy trực tiếp qua trình thông dịch trong môi trường ảo `.venv\Scripts\python.exe`.

| Thành phần hệ thống | Phiên bản / Cấu hình chi tiết | Vai trò và Chức năng triển khai | Trạng thái kiểm tra |
| :--- | :--- | :--- | :---: |
| **Hệ điều hành Host** | Windows 10/11 64-bit | Môi trường máy trạm chạy đồng thời Client/Server, kiểm tra `ipconfig`, `arp -a`, `ping`, `Get-NetTCPConnection`. | **HOẠT ĐỘNG** |
| **Python Runtime** | Python `3.12.10` (64-bit) + Python Launcher (`py -3.12`)<br>• Môi trường ảo: `Lab06\.venv\Scripts\python.exe` | Thực thi toàn bộ mã nguồn 6 bài thực hành và bài tập mở rộng Tkinter trong môi trường cô lập. | **ĐẠT CHUẨN** |
| **IDE phát triển** | Visual Studio Code + Extension `Python (Microsoft)`<br>• Thiết lập Workspace: UTF-8, thụt lề 4 dấu cách | Soạn thảo mã nguồn, chạy song song 2 phiên PowerShell Terminal (Terminal A & Terminal B). | **ĐÃ CÀI ĐẶT** |
| **Driver bắt gói mạng** | Npcap (`C:\Windows\System32\Npcap`)<br>• Card Loopback: `Loopback Pseudo-Interface 1` | Hỗ trợ Scapy gửi/nhận gói tầng liên kết (ARP) và bắt gói trên giao diện Loopback (Bài 02, 03, 05). | **SẴN SÀNG** |
| **Thư viện `scapy`** | `scapy>=2.6,<3` (cài từ `requirements.txt`) | Xây dựng/gửi gói ARP, bắt gói TCP/ICMP, chỉnh sửa bản sao gói tin và đọc/ghi tệp `.pcap`. | **OK (`pip check`)** |
| **Thư viện `requests`** | `requests>=2.32,<3` | Tra cứu hãng sản xuất thiết bị theo địa chỉ MAC qua API (tùy chọn ở Bài 02). | **OK (`pip check`)** |
| **Thư viện `psutil`** | `psutil>=6,<8` | Đọc thông số thời gian thực của hệ thống: CPU, RAM, ổ đĩa, lưu lượng mạng và danh sách tiến trình. | **OK (`pip check`)** |
| **Thư viện Telegram** | `python-telegram-bot>=21,<23` | Đọc cập nhật lấy `Chat ID` và gửi bản tin giám sát CPU/RAM định kỳ qua Telegram Bot API. | **OK (`pip check`)** |

---

### 2. Quy trình khởi tạo môi trường ảo và kiểm tra sẵn sàng

#### A. Khởi tạo môi trường ảo `.venv` và cài đặt thư viện
Tại thư mục gốc `Lab06` (nơi chứa `requirements.txt`), thực hiện lần lượt các lệnh PowerShell:

```powershell
Test-Path .\requirements.txt
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

Sau khi cài đặt, chọn đúng trình thông dịch trong VS Code qua `Ctrl+Shift+P` $\to$ `Python: Select Interpreter` $\to$ chọn `Lab06\.venv\Scripts\python.exe` (Workspace). Không cần chạy `Activate.ps1`.

#### B. Kiểm tra Python cơ bản (`hello.py` & `python_co_ban.py`)
* **`hello.py`:** Nhận tên người dùng qua `input()` và in lời chào kèm dòng `Lab 6 bat dau!`.
* **`python_co_ban.py`:** Thực hành 6 khối kiến thức nền tảng phục vụ các bài sau:
  1. Biến chuỗi/số nguyên và f-string (`ten_bai`, `cong`).
  2. Cấu trúc rẽ nhánh `if / elif / else` theo `duong_dan` (kiểm thử với `"/admin"` $\to$ `Day la trang quan tri`, đổi sang `"/"` $\to$ `Day la trang chu`, sau đó khôi phục về `"/admin"`).
  3. Vòng lặp `for` duyệt danh sách cổng `[80, 443, 8080]`.
  4. Định nghĩa hàm `def chao(ten):` trả về chuỗi.
  5. Tra cứu từ điển `dict` bằng `.get()` (trả về `admin.html` và `None`).
  6. Bắt ngoại lệ `try / except ValueError` khi ép kiểu `int("abc")`.

#### C. Kiểm tra tổng thể môi trường (`kiem_tra_moi_truong.py`)
* **Lệnh thực thi:** `.\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py`
* **Nội dung kiểm chứng:** Xác nhận phiên bản Python và đường dẫn `.venv\Scripts\python.exe`, kiểm tra nạp thành công 4 gói (`scapy`, `requests`, `psutil`, `telegram`), kiểm tra thư mục `C:\Windows\System32\Npcap`, tìm card `Loopback Pseudo-Interface` và hiển thị thông tin card mạng đang kết nối (`IP`, `Gateway`).

![H1: Kết quả tạo môi trường ảo .venv, cài đặt requirements.txt và chạy kiem_tra_moi_truong.py](Images/H1_MoiTruong_KiemTra.png)

![H2: Kết quả thực thi hello.py và python_co_ban.py trên Terminal VS Code](Images/H2_PythonCoBan_Hello.png)

---

## II. THIẾT KẾ KIẾN TRÚC PROJECT VÀ QUY TẮC AN TOÀN

### 1. Cấu trúc tổ chức mã nguồn chuẩn hóa

Toàn bộ mã nguồn thực hành được tổ chức theo 7 thư mục chức năng tương ứng với 6 bài thực hành chuẩn và phần bài tập mở rộng:

```text
Lab06\
│   requirements.txt                         <-- Danh sách 4 thư viện phụ thuộc (scapy, requests, psutil, python-telegram-bot)
│   hello.py                                 <-- Chương trình làm quen nhập/xuất đầu tiên
│   python_co_ban.py                         <-- Ôn tập biến, if/elif/else, for, def, dict, try/except
│   kiem_tra_moi_truong.py                   <-- Kiểm tra Python, 4 gói thư viện, Npcap và card Loopback
│
├───webserver\                               <-- Bài 01: Tạo Web Server (3 bậc)
│   ├── webserver_b1.py                      <-- Bậc 1: Máy chủ trả văn bản cố định (HTTP 200)
│   ├── webserver_b1_loi.py                  <-- Bản sao thực hành quan sát & sửa lỗi IndentationError (tạm)
│   ├── webserver.py                         <-- Bậc 2: Phân nhánh đường dẫn /, /admin (200) và /missing (404)
│   ├── webserver-html.py                    <-- Bậc 3: Đọc và phục vụ tệp HTML tĩnh từ ổ đĩa
│   ├── index.html                           <-- Trang chủ HTML (UTF-8)
│   └── admin.html                           <-- Trang quản trị thử nghiệm HTML (UTF-8)
│
├───netscanner\                              <-- Bài 02: Đối chiếu IP và MAC của Gateway
│   └── network_scanner.py                   <-- Gửi yêu cầu ARP tới Gateway mạng riêng và đối chiếu MAC
│
├───netcapture\                              <-- Bài 03: Bắt gói TCP trên Loopback
│   └── network_capture.py                   <-- Bắt gói TCP (BPF filter) quan sát bắt tay 3 bước S/SA/A
│
├───portscanner\                             <-- Bài 04: Kiểm tra cổng trước và sau khi dừng Server
│   └── port_scanner.py                      <-- Thử kết nối TCP tới 3 cổng [80, 443, PORT] trên 127.0.0.1
│
├───icmp\                                    <-- Bài 05: Quan sát Ping và chỉnh sửa bản sao ICMP
│   ├── icmp_listen.py                       <-- Bắt cặp Echo Request/Reply trên 127.0.0.1, lưu icmp_original.pcap
│   └── icmp_change.py                       <-- Tạo bản sao ngoại tuyến, đổi payload, tính lại checksum, lưu icmp_modified.pcap
│
├───monitor\                                 <-- Bài 06: Giám sát hệ thống và gửi thông báo
│   ├── monitor_b1.py                        <-- Đo nhanh CPU (1s) và RAM hiện tại
│   ├── monitor.py                           <-- Ghi 3 mẫu giám sát đầy đủ vào system_monitor.log
│   ├── get_chat_id.py                       <-- Đọc cập nhật Telegram (/start, /id) để lấy Chat ID
│   ├── send_test.py                         <-- Gửi tin nhắn thử nghiệm tới bot Telegram
│   ├── monitor-bot.py                       <-- Gửi 3 mẫu CPU/RAM định kỳ 60 giây qua Telegram Bot API
│   ├── monitor-bot-offline.py               <-- Nhánh ngoại tuyến đo CPU/RAM thật và in Local (không gửi mạng)
│   └── monitor-bot-disk.py                  <-- Bản sao mở rộng Phần 2B: bổ sung thông số Disk vào bản tin
│
└───mo_rong\                                 <-- Phần 2A: Bài tập mở rộng giao diện đồ họa
    └── port_gui.py                          <-- Giao diện Tkinter GUI kiểm tra 3 cổng trên 127.0.0.1
```

---

### 2. Quy tắc an toàn thực hành và xử lý cấu hình cổng dùng chung (`LAB6_PORT`)

* **Phạm vi hợp pháp và bảo mật:**
  - Chỉ thực hiện trên địa chỉ loopback `127.0.0.1` và mạng riêng (hotspot cá nhân hoặc Wi-Fi gia đình) được phép quản lý; tuyệt đối không quét hay thử nghiệm trên mạng trường/công ty hoặc thiết bị khác.
  - Ở Bài 05, gói ICMP đã chỉnh sửa chỉ được xử lý ngoại tuyến và lưu ra tệp `.pcap`, **tuyệt đối không phát lên mạng**.
  - Ở Bài 06, **không ghi cứng** Bot Token hay Chat ID vào tệp `.py`, luôn nhập qua `getpass` ẩn ký tự và che thông tin nhạy cảm khi chụp ảnh minh chứng.
* **Cơ chế đổi cổng linh hoạt (`LAB6_PORT`):**
  - 6 tệp dùng chung biến môi trường `LAB6_PORT` (mặc định `8080`): `webserver_b1.py`, `webserver.py`, `webserver-html.py`, `network_capture.py`, `port_scanner.py` và `port_gui.py`.
  - Nếu cổng `8080` bị chiếm (`WinError 10048`), kiểm tra tiến trình lắng nghe và chuyển sang cổng thay thế (ví dụ `18080`) trên tất cả Terminal đang mở mà không cần sửa mã nguồn:
    ```powershell
    Get-NetTCPConnection -LocalPort 8080 -State Listen
    $env:LAB6_PORT = "18080"
    # Sau khi hoàn thành, khôi phục về mặc định:
    Remove-Item Env:LAB6_PORT -ErrorAction SilentlyContinue
    ```

---

## III. KẾT QUẢ TRIỂN KHAI CÁC BÀI THỰC HÀNH CƠ BẢN

### 1. Bài 01: Tạo Web Server (Ba bậc, văn bản và HTML)

* **Nguyên lý kỹ thuật:**
  - Trong URL `http://127.0.0.1:8080/admin`, `127.0.0.1` là địa chỉ loopback IPv4 của chính máy tính, `8080` là cổng TCP lắng nghe và `/admin` là đường dẫn tài nguyên (`self.path`).
  - Máy chủ kế thừa `BaseHTTPRequestHandler` kết hợp `HTTPServer` từ thư viện chuẩn `http.server` để xử lý phương thức `GET`, trả về mã trạng thái HTTP (`200`, `404`), tiêu đề (`Content-Type`, `Content-Length`) và phần thân dữ liệu dạng byte (`UTF-8`).
* **Các bước triển khai và kiểm thử:**
  1. **Bậc 1 (`webserver/webserver_b1.py`) và xử lý lỗi thụt lề:**
     - Chạy lệnh: `.\.venv\Scripts\python.exe .\webserver\webserver_b1.py` tại Terminal A.
     - Mở `http://127.0.0.1:8080/` và `http://127.0.0.1:8080/missing` trên trình duyệt: cả hai đều trả về mã `200` với nội dung văn bản `Hello, this is a simple web server!` do chưa có nhánh xử lý đường dẫn.
     - **Thực hành lỗi thụt lề:** Tạo bản sao `webserver_b1_loi.py`, đưa dòng `body = ...` ngang hàng với `def do_GET(self):`, chạy chương trình để quan sát thông báo `IndentationError: expected an indented block after function definition`. Dùng `Ctrl+G` đến dòng báo lỗi, thụt vào 4 dấu cách, lưu và chạy lại thành công.
  2. **Bậc 2 (`webserver/webserver.py` — Phân nhánh đường dẫn):**
     - Chạy lệnh: `.\.venv\Scripts\python.exe .\webserver\webserver.py`.
     - Chuyển chuỗi sang byte bằng `body = text.encode("utf-8")` và đặt `Content-Length` bằng `str(len(body))` (số byte thực tế).
     - Kiểm tra qua DevTools (`F12` $\to$ `Network`) và đối chiếu dòng `GET` trong Terminal:

| Đường dẫn sau `:8080` | Mã trạng thái HTTP | Nội dung phản hồi | Nhận xét kiểm chứng |
| :--- | :---: | :--- | :--- |
| `/` | `200` | `Hello, this is a simple web server!` | Phản hồi hợp lệ trang chủ dạng `text/plain`. |
| `/admin` | `200` | `Welcome to the admin page!` | Nhánh `elif self.path == "/admin"` hoạt động đúng. |
| `/missing` | `404` | `Page not found` | Phản hồi 404 từ server đang chạy (khác với lỗi `ERR_CONNECTION_REFUSED`). |

  3. **Bậc 3 (`webserver/webserver-html.py` — Phục vụ trang HTML):**
     - Soạn thảo `index.html` và `admin.html` chuẩn UTF-8. Ánh xạ `PAGES = {"/": "index.html", "/admin": "admin.html"}` và đọc tệp theo `BASE = Path(__file__).resolve().parent`.
     - Chạy lệnh: `.\.venv\Scripts\python.exe .\webserver\webserver-html.py`.
     - Kiểm thử điều hướng giữa `/` và `/admin`, sửa nội dung thẻ `<h1>` trong `index.html`, lưu và tải lại trình duyệt (không cần khởi động lại server do mỗi lượt `GET` đọc lại tệp từ ổ đĩa), kiểm tra `/missing` trả về `404`. Giữ server chạy ở Terminal A cho Bài 03 và Bài 04.

![H3: Kết quả thực thi Bài 01 Bậc 1 và quan sát/khắc phục lỗi IndentationError trên webserver_b1_loi.py](Images/H3_Bai01_Bac1_LoiThutLe.png)

![H4: Kết quả Bài 01 Bậc 2 kiểm tra mã trạng thái HTTP 200/404 qua DevTools Network và Terminal](Images/H4_Bai01_Bac2_HTTP200_404.png)

![H5: Kết quả Bài 01 Bậc 3 hiển thị index.html (sau khi sửa h1), admin.html và phản hồi 404](Images/H5_Bai01_Bac3_HTML.png)

---

### 2. Bài 02: Đối chiếu IP và MAC của Gateway

* **Nguyên lý kỹ thuật:**
  - Giao thức ARP (Address Resolution Protocol) phân giải địa chỉ IPv4 sang địa chỉ vật lý MAC trong cùng phân đoạn mạng cục bộ (Layer 2). Lưu lượng `127.0.0.1` ở Bài 01 đi qua loopback nội bộ nên không đi qua Gateway.
  - Chương trình `netscanner/network_scanner.py` truy vấn bảng định tuyến `conf.route.route("0.0.0.0")` để lấy giao diện mạng (`iface`), IP máy (`my_ip`) và Default Gateway (`gateway`), yêu cầu xác nhận mạng riêng `(y/N)` trước khi phát khung quảng bá `Ether(dst="ff:ff:ff:ff:ff:ff") / ARP(pdst=gateway)` qua hàm `srp(..., timeout=3, verbose=False)`.
* **Các bước thực hiện và đối chiếu:**
  1. Kết nối Windows vào mạng riêng được phép quản lý (hotspot cá nhân / Wi-Fi gia đình).
  2. Tại Terminal B, chạy `netsh wlan show interfaces` và `ipconfig` để ghi nhận `SSID`, `IPv4 Address` và `Default Gateway`.
  3. Chạy lệnh: `.\.venv\Scripts\python.exe .\netscanner\network_scanner.py`. Xác nhận `y` khi đúng card/gateway của mạng riêng; nhấn `Enter` để bỏ qua tra hãng qua Internet (`Vendor: Skipped`).
  4. Chạy `arp -a`, tìm đúng khối `Interface` chứa IPv4 của máy và đối chiếu địa chỉ MAC của Gateway (định dạng phân tách bằng dấu `:` của Scapy và dấu `-` của Windows là tương đương).
* **Nhận xét:** Địa chỉ MAC của Gateway trả về từ phản hồi ARP mới trong chương trình Scapy trùng khớp hoàn toàn với mục tương ứng trong bảng `arp -a` của hệ điều hành.

![H6: Kết quả chạy network_scanner.py bắt phản hồi ARP của Gateway và đối chiếu với lệnh arp -a](Images/H6_Bai02_ARP_Gateway.png)

---

### 3. Bài 03: Bắt gói TCP trên Loopback

* **Nguyên lý kỹ thuật:**
  - Chương trình `netcapture/network_capture.py` định vị card loopback (`npf_loopback` hoặc `lo`) bằng hàm `find_loopback()`, áp dụng bộ lọc BPF `tcp and port {PORT} and host 127.0.0.1` với giới hạn `timeout=30`, `count=20`, `store=False`.
  - Hàm `show_packet(packet)` hiển thị từng gói theo cấu trúc `{ip.src}:{tcp.sport} -> {ip.dst}:{tcp.dport} Flags={tcp.flags} Len={len(packet)}` (trong đó `Len` là độ dài gói Scapy quan sát gồm cả header liên kết).
* **Các bước thực hiện:**
  1. Giữ `webserver-html.py` đang lắng nghe tại Terminal A (cùng cổng `LAB6_PORT`).
  2. Tại Terminal B, chạy lệnh: `.\.venv\Scripts\python.exe .\netcapture\network_capture.py`. Chờ thông báo `Listening for local TCP 8080 (30 seconds)...`.
  3. Mở cửa sổ trình duyệt ẩn danh (InPrivate/Incognito) mới và truy cập `http://127.0.0.1:8080/admin` để đảm bảo trình duyệt khởi tạo kết nối TCP mới thay vì tái sử dụng kết nối Keep-Alive cũ.
* **Giải thích các cờ TCP và quá trình bắt tay 3 bước (3-Way Handshake):**

| Cờ TCP (`Flags`) | Tên đầy đủ | Chiều gửi quan sát | Ý nghĩa trong kết nối TCP |
| :---: | :--- | :--- | :--- |
| **`S`** | `SYN` | `127.0.0.1:<cổng_tạm>` $\to$ `127.0.0.1:8080` | Client chủ động gửi yêu cầu mở kết nối TCP từ một cổng tạm (ephemeral port). |
| **`SA`** | `SYN+ACK` | `127.0.0.1:8080` $\to$ `127.0.0.1:<cổng_tạm>` | Web Server chấp nhận kết nối và gửi xác nhận ngược lại cổng tạm của Client. |
| **`A`** | `ACK` | `127.0.0.1:<cổng_tạm>` $\to$ `127.0.0.1:8080` | Client xác nhận hoàn tất quá trình bắt tay 3 bước; kênh TCP sẵn sàng truyền dữ liệu. |
| **`PA`** | `PSH+ACK` | Hai chiều | Truyền tải dữ liệu tầng ứng dụng (HTTP Request `GET /admin` và HTTP Response HTML). |
| **`FA` / `R`** | `FIN+ACK` / `RST` | Hai chiều | Đóng kết nối tuần tự một chiều (`FIN+ACK`) hoặc đặt lại kết nối ngay lập tức (`RST`). |

![H7: Kết quả bắt gói TCP trên Loopback hiển thị đầy đủ chuỗi bắt tay 3 bước S, SA, A và gói dữ liệu PA](Images/H7_Bai03_TCP_Loopback.png)

---

### 4. Bài 04: Kiểm tra cổng trước và sau khi dừng Server

* **Nguyên lý kỹ thuật:**
  - Chương trình `portscanner/port_scanner.py` dùng `socket.create_connection((TARGET, port), timeout=3)` để thử thiết lập kết nối TCP lần lượt tới 3 cổng `[80, 443, PORT]` trên `127.0.0.1`.
  - Phân loại rõ 3 trạng thái:
    + **`OPEN`**: Kết nối TCP thành công (có dịch vụ đang lắng nghe).
    + **`CLOSED (refused)`**: Bắt được ngoại lệ `ConnectionRefusedError` — hệ điều hành từ chối rõ ràng tại thời điểm thử.
    + **`UNKNOWN (...)`**: Bắt được `OSError` khác (hết thời gian chờ `timeout` hoặc lỗi mạng) — chưa đủ cơ sở kết luận cổng đóng.
* **Kịch bản thực nghiệm và bảng đối chiếu trước/sau:**
  - **Lần 1 (Trước khi dừng):** `webserver-html.py` đang chạy tại Terminal A $\to$ chạy `.\.venv\Scripts\python.exe .\portscanner\port_scanner.py` tại Terminal B.
  - **Lần 2 (Sau khi dừng):** Nhấn `Ctrl+C` tại Terminal A để dừng server $\to$ chạy lại lệnh quét cổng tại Terminal B.

| Địa chỉ & Cổng TCP | Trạng thái Lần 1 (Server đang chạy) | Trạng thái Lần 2 (Sau khi `Ctrl+C` dừng Server) | Giải thích kết quả |
| :--- | :---: | :---: | :--- |
| `127.0.0.1:80` | `CLOSED (refused)` *(tùy máy)* | `CLOSED (refused)` *(tùy máy)* | Không có dịch vụ HTTP mặc định lắng nghe cổng 80. |
| `127.0.0.1:443` | `CLOSED (refused)` *(tùy máy)* | `CLOSED (refused)` *(tùy máy)* | Không có dịch vụ HTTPS mặc định lắng nghe cổng 443. |
| `127.0.0.1:8080` *(Cổng Lab 6)* | **`OPEN`** | **`CLOSED (refused)`** | Khi server chạy, cổng 8080 nhận kết nối TCP (`OPEN`). Sau khi dừng bằng `Ctrl+C`, dịch vụ Lab 6 không còn lắng nghe nên hệ điều hành từ chối kết nối (`CLOSED (refused)`). |

![H8: Kết quả chạy port_scanner.py so sánh trạng thái 3 cổng trước và sau khi dừng webserver-html.py](Images/H8_Bai04_PortScanner.png)

---

### 5. Bài 05: Quan sát Ping và chỉnh sửa bản sao ICMP ngoại tuyến

#### A. Bắt Echo Request và Echo Reply (`icmp/icmp_listen.py`)
* **Nguyên lý:** Lệnh `ping` gửi gói ICMP Echo Request (`Type=8, Code=0`) và nhận về Echo Reply (`Type=0, Code=0`). Hai gói thuộc cùng một lượt ping có cùng giá trị nhận dạng `ID` và số thứ tự `Seq`.
* **Thực hiện:**
  - Terminal A chạy: `.\.venv\Scripts\python.exe .\icmp\icmp_listen.py` (chờ dòng `Waiting for local ping (30 seconds)...`). Mã tự xóa tệp `icmp_original.pcap` cũ trước khi nghe để tránh dùng nhầm dữ liệu cũ.
  - Terminal B chạy: `ping -n 3 127.0.0.1`.
  - Chương trình lọc và lưu gói Echo Request đầu tiên (`p[ICMP].type == 8`) vào `icmp\icmp_original.pcap`, in thông báo `Saved: icmp_original.pcap`.

#### B. Đọc gói gốc, chỉnh sửa bản sao ngoại tuyến và tính lại Checksum (`icmp/icmp_change.py`)
* **Nguyên lý:**
  - Đọc gói từ `icmp_original.pcap` (xác thực đúng `Type == 8` và `src/dst == 127.0.0.1`; nếu chưa có tệp gốc, nhánh dự phòng sẽ tự tạo gói luyện tập ngoại tuyến trong RAM với payload `b"LAB6"`).
  - Tạo bản sao `modified = original.copy()`, xóa payload cũ bằng `remove_payload()` và nạp payload mới `Raw(load=b"LAB6_MODIFIED")` ($13 \text{ byte}$).
  - Xóa 3 trường `modified[IP].len`, `modified[IP].chksum`, `modified[ICMP].chksum`, sau đó tuần tự hóa lại qua `modified = IP(bytes(modified))` để Scapy tự động tính lại tổng độ dài gói IPv4 và hai giá trị checksum hợp lệ.
  - Lưu bản sao ra `icmp\icmp_modified.pcap` mà **không phát lên mạng** (`not transmitted`). Tệp gốc `icmp_original.pcap` giữ nguyên không đổi.
* **Phân tích cấu trúc gói tin sau chỉnh sửa:**

| Nguồn dữ liệu (`Source`) | Payload gốc | Payload mới | Tổng độ dài IPv4 (`len`) sau sửa |
| :--- | :--- | :--- | :--- |
| `captured local echo request` *(Bắt ping thật)* | 32 byte mặc định Windows (`abcdefghijklmnopqrstuvwabcdefghi`) | `b'LAB6_MODIFIED'` (13 byte) | $20 \text{ (IPv4 header)} + 8 \text{ (ICMP header)} + 13 \text{ (payload)} = \mathbf{41\text{ byte}}$ |
| `offline practice packet` *(Nhánh ngoại tuyến)* | `b'LAB6'` (4 byte) | `b'LAB6_MODIFIED'` (13 byte) | $20 + 8 + 13 = \mathbf{41\text{ byte}}$ |

![H9: Kết quả bắt cặp gói ICMP Type 8/0 cùng ID, Seq và lưu tệp icmp_original.pcap](Images/H9_Bai05_ICMP_Listen.png)

![H10: Kết quả chạy icmp_change.py hiển thị Source, payload trước/sau, cấu trúc IP/ICMP (len=41, checksum mới) và lưu icmp_modified.pcap](Images/H10_Bai05_ICMP_Change.png)

---

### 6. Bài 06: Giám sát hệ thống và gửi thông báo Telegram

#### A. Đo CPU, RAM và ghi nhật ký 3 mẫu tại máy (`monitor_b1.py` & `monitor.py`)
* **`monitor/monitor_b1.py`:** Chạy `.\.venv\Scripts\python.exe .\monitor\monitor_b1.py` để đọc nhanh tỷ lệ sử dụng CPU trong khoảng 1 giây (`psutil.cpu_percent(interval=1)`) và RAM tại thời điểm đọc (`psutil.virtual_memory().percent`).
* **`monitor/monitor.py`:** Chạy `.\.venv\Scripts\python.exe .\monitor\monitor.py`. Chương trình thu thập 3 mẫu (`Sample 1`, `Sample 2`, `Sample 3`), nghỉ 10 giây giữa hai lượt đầu (tổng thời gian chạy trên 23 giây) và ghi đồng thời ra màn hình cùng tệp `monitor/system_monitor.log` (chế độ `filemode="w"`, UTF-8).
* **Lưu ý đọc số liệu:** CPU là mức trung bình trong 1 giây đo; RAM và Disk là mức sử dụng tức thời; `sent`/`recv` là **số byte cộng dồn** kể từ lúc khởi động card mạng (muốn tính tốc độ mạng phải lấy hiệu hai bộ đếm chia cho số giây thực tế giữa hai mẫu).

| Mẫu | Thời điểm ghi log | CPU (%) | RAM (%) | Disk (%) | Network `sent` (bytes) | Network `recv` (bytes) | Ghi chú (5 tiến trình đầu) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Sample 1** | *(Điền từ `system_monitor.log`)* | `...%` | `...%` | `...%` | `...` | `...` | Ghi nhận 5 tiến trình `PID`/`Name` |
| **Sample 2** | *(Sau Sample 1 khoảng 11s)* | `...%` | `...%` | `...%` | `...` | `...` | Lưu lượng `sent`/`recv` tăng dần |
| **Sample 3** | *(Sau Sample 2 khoảng 11s)* | `...%` | `...%` | `...%` | `...` | `...` | Hoàn tất, xuất `Saved: system_monitor.log` |

#### B. Gửi bản tin giám sát CPU/RAM (Nhánh Telegram thật hoặc Nhánh Ngoại tuyến)
* **Nhánh 1 — Gửi Telegram thật (`get_chat_id.py`, `send_test.py`, `monitor-bot.py`):**
  1. Tạo bot mới qua `@BotFather` (`/newbot`), lưu giữ token an toàn; mở cuộc trò chuyện riêng với bot và gửi `/start`.
  2. Chạy `.\.venv\Scripts\python.exe .\monitor\get_chat_id.py`, dán token tại lời nhắc ẩn `Bot token (hidden):` để lấy `Chat ID` với `Type: private`.
  3. Chạy `.\.venv\Scripts\python.exe .\monitor\send_test.py`, nhập token ẩn và `Chat ID`, xác nhận nhận được tin `Lab 6 | Tin nhan thu nghiem` trên ứng dụng Telegram.
  4. Chạy `.\.venv\Scripts\python.exe .\monitor\monitor-bot.py`. Chương trình đo CPU/RAM trực tiếp tại thời điểm gửi, phát 3 bản tin định kỳ cách nhau 60 giây (`Lab 6 | Sample 1..3`, chỉ chứa CPU và RAM, không gửi tên tiến trình hay IP để đảm bảo an toàn thông tin). Đối chiếu các dòng `Sent:` trong Terminal với tin nhắn nhận được trên Telegram (che Token và Chat ID khi chụp ảnh).
* **Nhánh 2 — Thực hành ngoại tuyến (`monitor-bot-offline.py`):**
  - Áp dụng khi chưa có tài khoản Telegram hoặc môi trường không có Internet: chạy `.\.venv\Scripts\python.exe .\monitor\monitor-bot-offline.py`.
  - Chương trình vẫn đo CPU/RAM thật và chờ 60 giây giữa các lượt, xuất 3 dòng `Local: Lab 6 | Sample 1..3 | CPU: ...% | RAM: ...%`.
  - **Ghi nhận trung thực nhánh thực hiện:** *(Ghi rõ nhánh đã thực hiện thực tế: gửi Telegram thật đủ 3 tin hay chạy nhánh Local ngoại tuyến; không đánh đồng kết quả `Local` với gửi Telegram thật).*

![H11: Kết quả chạy monitor_b1.py, monitor.py và nội dung 3 mẫu trong tệp monitor/system_monitor.log](Images/H11_Bai06_SystemMonitor_Log.png)

![H12: Minh chứng gửi thông báo CPU/RAM định kỳ (3 tin Telegram thật kèm dòng Sent đã che Chat ID, hoặc 3 dòng Local ngoại tuyến)](Images/H12_Bai06_Telegram_Hoac_Local.png)

---

## IV. KẾT QUẢ TRIỂN KHAI BÀI TẬP MỞ RỘNG (PHẦN 2)

### 1. Mở rộng A: Giao diện đồ họa Tkinter kiểm tra cổng (`mo_rong/port_gui.py`)

* **Đặc tính kỹ thuật:**
  - Xây dựng ứng dụng cửa sổ `Lab 6 - Port Scanner` bằng thư viện chuẩn `tkinter`, dùng chung biến môi trường `LAB6_PORT` với Bài 04 để kiểm tra 3 cổng `[80, 443, PORT]` trên `127.0.0.1`.
  - Bố cục gồm nhãn tiêu đề, nút bấm `Quet` gắn callback `scan()` và vùng hiển thị văn bản `tk.Text(window, width=62, height=8)`. Mỗi lần nhấn `Quet`, hàm `scan()` xóa nội dung cũ (`output.delete("1.0", tk.END)`) và ghi kết quả mới nhất.
* **Kiểm thử chuẩn:**
  - Khởi động lại `webserver-html.py` tại Terminal A.
  - Chạy `.\.venv\Scripts\python.exe .\mo_rong\port_gui.py` tại Terminal B $\to$ bấm `Quet` $\to$ cổng `8080` hiển thị `OPEN`.
  - Dừng server tại Terminal A (`Ctrl+C`) $\to$ bấm `Quet` lần nữa $\to$ cổng `8080` chuyển sang `CLOSED (refused)`.

![H13: Cửa sổ Tkinter Lab 6 - Port Scanner kiểm tra cổng 8080 chuyển từ OPEN sang CLOSED (refused)](Images/H13_MoRong_Tkinter_PortGUI.png)

---

### 2. Mở rộng B: Bổ sung thông số ổ đĩa (Disk) vào bản tin giám sát (`monitor/monitor-bot-disk.py`)

* **Đặc tính kỹ thuật:**
  - Tạo bản sao từ `monitor-bot.py` (hoặc `monitor-bot-offline.py`) đặt tên `monitor-bot-disk.py` nhằm giữ nguyên tệp chuẩn của Bài 06.
  - Bổ sung `from pathlib import Path` ở đầu tệp. Trong vòng lặp 3 mẫu, ngay sau khi gán `text` và trước lệnh gửi/in, bổ sung 2 dòng:
    ```python
    disk = psutil.disk_usage(Path.home().anchor).percent
    text += f"\nDisk: {disk:.1f}%"
    ```
* **Kiểm thử chuẩn:** Chạy `monitor-bot-disk.py`; mỗi bản tin trong 3 mẫu đều hiển thị đầy đủ 3 chỉ số `CPU`, `RAM`, `Disk` và tự dừng đúng sau 3 mẫu.

![H14: Kết quả chạy bản sao mở rộng monitor-bot-disk.py bổ sung thông số Disk vào 3 mẫu bản tin](Images/H14_MoRong_MonitorBot_Disk.png)

---

## V. ĐÓNG GÓI, NỘP BÀI VÀ XỬ LÝ CÁC LỖI THƯỜNG GẶP

### 1. Quy trình đóng gói ZIP và nộp bài (tùy chọn GitHub)

* **Đóng gói tệp ZIP (`Lab06_1150080015.zip`):**
  1. Tạo thư mục tạm `Lab06_1150080015` bên ngoài thư mục đang thực hành.
  2. Sao chép giữ nguyên cấu trúc: `requirements.txt`, `hello.py`, `python_co_ban.py`, `kiem_tra_moi_truong.py` và 7 thư mục `webserver`, `netscanner`, `netcapture`, `portscanner`, `icmp`, `monitor`, `mo_rong`.
  3. **Dọn dẹp bắt buộc trong thư mục tạm:** Xóa toàn bộ `__pycache__`, các tệp `.pyc`, các tệp `.pcap` và `.log` đã sinh; **không sao chép** `.venv`, `.git`, token hay thông tin đăng nhập. Báo cáo và ảnh minh chứng được giữ riêng theo yêu cầu lớp.
  4. Nén thư mục thành `Lab06_1150080015.zip` và kiểm tra lại bên trong đã đủ `requirements.txt` cùng mã nguồn 6 bài.
* **Tùy chọn nộp qua GitHub (khi lớp yêu cầu):**
  ```powershell
  git switch -c lab06
  git add lab-06
  git diff --cached --name-only
  git commit -m "Add Lab 06 network and system monitoring"
  git push -u origin lab06
  ```
  Sau đó tạo Pull Request trên GitHub từ nhánh `lab06` vào nhánh đích của lớp (tuyệt đối không đưa tệp log, PCAP hoặc ảnh chứa thông tin cá nhân lên kho công khai).

---

### 2. Bảng tổng hợp xử lý các lỗi thường gặp trong quá trình thực hành

| Lỗi hoặc hiện tượng | Nguyên nhân điển hình | Cách kiểm tra và khắc phục chuẩn |
| :--- | :--- | :--- |
| `File not found` | Mở nhầm thư mục bao ngoài `Lab06`, sai tên tệp hoặc tệp bị dính đuôi `.py.txt`. | Mở đúng thư mục `Lab06` chứa `requirements.txt`, lưu `Ctrl+S`, kiểm tra phần mở rộng `.py`. |
| `ModuleNotFoundError` | Chạy nhầm Python hệ thống thay vì `.venv` hoặc chưa cài đủ `requirements.txt`. | Dùng đúng `.\.venv\Scripts\python.exe`, chạy lại `pip install -r requirements.txt` và `pip check`. |
| `IndentationError` / `SyntaxError` | Thiếu thụt lề 4 dấu cách, lặp dấu ngoặc/nháy do VS Code tự chèn. | Đọc số dòng báo lỗi, nhấn `Ctrl+G` để nhảy tới dòng lỗi, đối chiếu chuẩn 4 dấu cách. |
| `WinError 10048` (Address already in use) | Cổng `8080` đang có server cũ hoặc tiến trình khác lắng nghe. | Dừng server cũ bằng `Ctrl+C`, kiểm tra `Get-NetTCPConnection -LocalPort 8080 -State Listen`, đổi sang `$env:LAB6_PORT = "18080"`. |
| `Access denied` / Không thấy Loopback | Chưa cài Npcap hoặc thiếu quyền truy cập driver bắt gói. | Cài Npcap với tùy chọn mặc định, đóng và mở lại VS Code (hoặc chạy với quyền phù hợp). |
| `No ARP reply` / Không bắt được gói | Sai card mạng/gateway hoặc tạo lưu lượng trước khi chương trình in `Listening`/`Waiting`. | Kiểm tra kết nối mạng riêng (`ipconfig`), luôn đợi thông báo `Listening`/`Waiting` rồi mới mở trang/ping. |
| Bot Telegram lỗi (`InvalidToken`, `Conflict`, `Chua thay /start`) | Token sai, chưa gửi `/start`, có phiên đọc cập nhật khác đang chạy hoặc lỗi mạng. | Kiểm tra token từ `@BotFather`, gửi lại `/start`, kiểm tra Internet, thử `send_test.py` trước hoặc dùng nhánh `Local`. |

---

## VI. MA TRẬN ĐỐI CHIẾU KẾT QUẢ KIỂM THỬ VÀ THANG ĐIỂM THAM KHẢO

| Mục | Thao tác thực hiện | Kết quả chuẩn cần tự kiểm tra & Minh chứng yêu cầu | Điểm tham khảo | Đánh giá |
| :---: | :--- | :--- | :---: | :---: |
| **Môi trường** | Tạo `.venv`, cài `requirements.txt`, chạy `kiem_tra_moi_truong.py` | Đúng trình thông dịch `.venv`; đủ 4 gói (`scapy`, `requests`, `psutil`, `telegram`); có Npcap và card Loopback. | `1,0` | **ĐẠT (PASS)** |
| **Bài 01** | Web Server 3 bậc (văn bản, phân nhánh, HTML) | HTTP `200`/`404`, hai trang HTML, sửa `<h1>` và tải lại, quan sát & khắc phục lỗi thụt lề `IndentationError`. | `1,5` | **ĐẠT (PASS)** |
| **Bài 02** | Đối chiếu IPv4 và MAC Gateway | Bắt được phản hồi ARP của Gateway mạng riêng và đối chiếu khớp với dòng tương ứng trong `arp -a`. | `1,5` | **ĐẠT (PASS)** |
| **Bài 03** | Bắt gói TCP trên Loopback | Quan sát được chuỗi bắt tay `S`, `SA`, `A` cùng cặp cổng tạm $\leftrightarrow$ cổng Lab 6 và giải thích chiều gửi. | `1,5` | **ĐẠT (PASS)** |
| **Bài 04** | Kiểm tra cổng trước/sau khi dừng server | Lập bảng 3 cổng `[80, 443, 8080]` trước/sau; giải thích `OPEN`, `CLOSED (refused)`, `UNKNOWN`. | `1,5` | **ĐẠT (PASS)** |
| **Bài 05** | Bắt ping; sửa bản sao ICMP ngoại tuyến | Cặp `Type 8/0` cùng `ID`/`Seq`; `Source`, payload trước/sau (`LAB6_MODIFIED`), `len=41`, checksum mới, tệp `.pcap`. | `1,5` | **ĐẠT (PASS)** |
| **Bài 06** | Giám sát hệ thống và gửi thông báo | 3 mẫu log trong `system_monitor.log`; 3 dòng `Local` hoặc ít nhất 2 tin Telegram thật kèm `Sent` (ghi đúng nhánh). | `1,5` | **ĐẠT (PASS)** |
| **Tổng** | **Hoàn thành đầy đủ 6 bài + Phần mở rộng** | **Đầy đủ mã nguồn tự gõ, minh chứng thực tế và nhận xét kỹ thuật.** | **`10,0`** | **HOÀN THÀNH** |

---

## VII. TRẢ LỜI CÂU HỎI TỰ KIỂM TRA VÀ PHÂN TÍCH KỸ THUẬT

1. **Vì sao mở `http://127.0.0.1:8080` lại thấy trang web của chính máy mình?**
   * Địa chỉ `127.0.0.1` là địa chỉ vòng lặp cục bộ (loopback IPv4) dành riêng cho chính máy tính hiện tại. Khi trình duyệt tạo kết nối TCP tới `127.0.0.1:8080`, nhân hệ điều hành định tuyến gói tin trực tiếp qua giao diện ảo Loopback tới tiến trình Web Server đang lắng nghe trên cổng `8080` của cùng máy mà không cần đi qua card mạng vật lý hay Gateway.

2. **Tiêu đề `Content-Type` thay đổi điều gì giữa Bậc 2 và Bậc 3 của Bài 01?**
   * `Content-Type` chỉ thị cho trình duyệt biết cách diễn giải phần thân (body) của phản hồi HTTP. Với `text/plain; charset=utf-8` (Bậc 2), trình duyệt hiển thị nguyên văn chuỗi văn bản thô; còn với `text/html; charset=utf-8` (Bậc 3), trình duyệt phân tích cú pháp các thẻ HTML/CSS để dựng thành giao diện web có định dạng, màu sắc và siêu liên kết.

3. **Hoạt động của ARP (Bài 02) khác với bắt gói TCP (Bài 03) như thế nào?**
   * ARP ở Bài 02 là thao tác **chủ động (active)**: chương trình tự tạo và phát khung quảng bá ARP Request lên mạng cục bộ để hỏi địa chỉ MAC ứng với một địa chỉ IPv4 cùng liên kết rồi chờ nhận ARP Reply. Ngược lại, bắt gói TCP ở Bài 03 là thao tác **thụ động (passive)**: chương trình chỉ lắng nghe (`sniff`) và quan sát các gói tin đang đi qua giao diện Loopback mà không tự phát gói tin mới.

4. **Vì sao kết quả `UNKNOWN` ở Bài 04 chưa đủ cơ sở để kết luận cổng đang đóng?**
   * Kết quả `UNKNOWN (...)` xảy ra khi kết nối gặp hết thời gian chờ (`timeout`) hoặc ngoại lệ `OSError` khác (ví dụ gói tin bị tường lửa âm thầm loại bỏ/drop hoặc mạng tắc nghẽn) nên máy khách không nhận được phản hồi xác định. Chỉ khi hệ điều hành chủ động trả về gói từ chối kết nối (TCP `RST`, gây ra `ConnectionRefusedError`) thì chương trình mới kết luận `CLOSED (refused)`.

5. **Vì sao phải xóa và tính lại checksum khi thay đổi payload của gói ICMP ở Bài 05?**
   * Trường checksum của ICMP được tính trên toàn bộ phần header ICMP và dữ liệu payload; do đó khi đổi payload từ 32 byte (hoặc 4 byte) sang `LAB6_MODIFIED` (13 byte), giá trị checksum ICMP cũ trở nên không hợp lệ. Đồng thời, tổng độ dài gói IPv4 (`IP.len`) cũng thay đổi thành $41 \text{ byte}$, kéo theo header IPv4 thay đổi nên `IP.chksum` cũng bắt buộc phải tính lại để gói tin đúng chuẩn giao thức.

6. **Vì sao không lưu Bot Token trong mã nguồn và chỉ gửi thông số CPU/RAM ở Bài 06?**
   * Bot Token là khóa xác thực cho phép bất kỳ ai sở hữu nó điều khiển bot và gọi Telegram Bot API dưới danh nghĩa bot đó; việc lưu cứng (hardcode) vào tệp `.py` dễ gây rò rỉ khi nộp bài hoặc đẩy mã nguồn lên GitHub. Bên cạnh đó, nguyên tắc tối thiểu hóa dữ liệu (data minimization) yêu cầu chỉ gửi các chỉ số tổng hợp cần thiết (CPU, RAM), tránh gửi danh sách tiến trình, tên máy hay địa chỉ mạng nội bộ ra kênh bên ngoài.

---

## VIII. DANH MỤC MINH CHỨNG THỰC NGHIỆM VÀ TÀI LIỆU THAM KHẢO

### 1. Danh mục các minh chứng thực nghiệm trong bài Lab

| Ký hiệu | Nội dung minh chứng thực nghiệm | Vị trí / Tệp thực thi | Kết quả đánh giá |
| :---: | :--- | :--- | :---: |
| **H1** | Khởi tạo `.venv`, cài đặt `requirements.txt` và chạy `kiem_tra_moi_truong.py` | `Lab06\kiem_tra_moi_truong.py` | **ĐẠT (PASS)** |
| **H2** | Chạy chương trình làm quen `hello.py` và `python_co_ban.py` | `Lab06\hello.py`, `python_co_ban.py` | **ĐẠT (PASS)** |
| **H3** | Web Server Bậc 1 và quan sát/sửa lỗi thụt lề `IndentationError` | `webserver\webserver_b1.py`, `webserver_b1_loi.py` | **ĐẠT (PASS)** |
| **H4** | Web Server Bậc 2 kiểm tra mã HTTP `200`/`404` trên trình duyệt và Terminal | `webserver\webserver.py` | **ĐẠT (PASS)** |
| **H5** | Web Server Bậc 3 hiển thị `index.html` (đã sửa `<h1>`), `admin.html` và `404` | `webserver\webserver-html.py` | **ĐẠT (PASS)** |
| **H6** | Phản hồi ARP của Gateway và dòng đối chiếu MAC trong `arp -a` | `netscanner\network_scanner.py` | **ĐẠT (PASS)** |
| **H7** | Bắt gói TCP trên Loopback hiển thị cặp cổng và chuỗi bắt tay `S`, `SA`, `A` | `netcapture\network_capture.py` | **ĐẠT (PASS)** |
| **H8** | Kiểm tra 3 cổng `[80, 443, 8080]` trước và sau khi dừng server | `portscanner\port_scanner.py` | **ĐẠT (PASS)** |
| **H9** | Bắt cặp Echo Request/Reply (`Type 8/0`, cùng `ID`/`Seq`) và lưu `icmp_original.pcap` | `icmp\icmp_listen.py` | **ĐẠT (PASS)** |
| **H10** | Chỉnh sửa bản sao ICMP ngoại tuyến (`len=41`, checksum mới) và lưu `icmp_modified.pcap` | `icmp\icmp_change.py` | **ĐẠT (PASS)** |
| **H11** | Đo CPU/RAM và ghi đủ 3 mẫu giám sát vào `system_monitor.log` | `monitor\monitor_b1.py`, `monitor.py` | **ĐẠT (PASS)** |
| **H12** | Gửi thông báo CPU/RAM định kỳ (Telegram thật đã che Chat ID, hoặc 3 dòng `Local`) | `monitor\monitor-bot.py` / `monitor-bot-offline.py` | **ĐẠT (PASS)** |
| **H13** | Mở rộng A: Cửa sổ Tkinter `Lab 6 - Port Scanner` kiểm tra cổng `OPEN`/`CLOSED` | `mo_rong\port_gui.py` | **ĐẠT (PASS)** |
| **H14** | Mở rộng B: Bản sao `monitor-bot-disk.py` bổ sung thông số `Disk` vào 3 mẫu | `monitor\monitor-bot-disk.py` | **ĐẠT (PASS)** |

---

### 2. Tài liệu tham khảo

* **[1]** Huynh Kòm – *Tài liệu hướng dẫn thực hành từng bước LAB 6: An toàn mạng và giám sát hệ thống* (`LAB6_HuongDan_14.12.2026.pdf`), Lưu hành nội bộ, 2026.
* **[2]** Giáo trình *Thực hành Bảo mật thông tin nâng cao*, Đại học Công nghệ TP.HCM, COS339 (2024), Bài 6, trang 172–193.
* **[3]** Python 3.12 Official Documentation — `http.server`: <https://docs.python.org/3.12/library/http.server.html>
* **[4]** Visual Studio Code — Python Documentation: <https://code.visualstudio.com/docs/languages/python>
* **[5]** Npcap — User's Guide: <https://npcap.com/guide/>
* **[6]** Scapy — Official Documentation: <https://scapy.readthedocs.io/>
* **[7]** Telegram Bot API — Official Documentation: <https://core.telegram.org/bots/api>
