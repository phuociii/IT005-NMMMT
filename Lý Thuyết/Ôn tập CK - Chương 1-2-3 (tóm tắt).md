# Ôn tập CK – Chương 1, 2, 3 (tóm tắt lý thuyết)

> **Phạm vi thi** (theo `Cuối Kì/IT005 - Ôn tập.md`): 1.4, 1.5 · 2.1 – 2.4 · 3.1 – 3.6 (có điều khiển tắc nghẽn).
> **Không thi:** 1.1, 1.2, 1.3, 2.5 (lập trình socket).
> Chi tiết: `Tổng hợp/Chương 2`, `Tổng hợp/Chương 3` và slide trong `Lý thuyết/`.
> ⚠️ = bẫy hay gặp. *(bổ sung)* = kiến thức chuẩn, không lấy từ tài liệu trong project.

---

# CHƯƠNG 1 – GIỚI THIỆU

## 1.4 Hiệu suất: trễ, mất gói, thông lượng

### Bốn loại trễ
**d_nodal = d_proc + d_queue + d_trans + d_prop**

| Loại trễ | Công thức | Phụ thuộc vào |
|---|---|---|
| Xử lý (d_proc) | – | Router kiểm tra lỗi, chọn cổng ra |
| Hàng đợi (d_queue) | – | Mức tải của router |
| **Truyền (d_trans)** | **L / R** | Độ dài gói L (bit), tốc độ liên kết R (bps) |
| **Lan truyền (d_prop)** | **d / s** | Chiều dài liên kết d, tốc độ lan truyền s (~2×10⁸ m/s) |

- **Ví dụ:** L = 1000 byte, R = 1 Mbps, d = 1000 km → d_trans = 8000/10⁶ = 8 ms; d_prop = 10⁶/(2×10⁸) = 5 ms; tổng **13 ms**.
- Qua N liên kết lưu-và-chuyển (cùng R), bỏ qua xử lý và hàng đợi: **N·L/R + Σ(d/s)**.
- ⚠️ Đổi **byte sang bit (×8)**, km sang m trước khi tính.
- ⚠️ d_trans không phụ thuộc khoảng cách; d_prop không phụ thuộc độ dài gói.

### Trễ hàng đợi và mất gói
- **Cường độ lưu lượng = L·a / R** (a: số gói đến mỗi giây).
  - ≈ 0: trễ nhỏ. → 1: trễ lớn. **> 1: trễ trung bình vô hạn.**
- Bộ đệm hữu hạn; **bộ đệm đầy thì gói đến bị hủy** (mất gói). Gói mất có thể được nút trước hoặc nguồn gửi lại, hoặc không gửi lại.
- **traceroute**: đo trễ đến từng router, gửi 3 gói với TTL = i cho router thứ i. Dấu `*` = không phản hồi.

### Thông lượng
- Số bit truyền từ nguồn đến đích trong một đơn vị thời gian (tức thời hoặc trung bình).
- Bị giới hạn bởi **liên kết chậm nhất (nút thắt cổ chai)**: **min(Rs, Rc)**.
- 10 kết nối chia sẻ đều đường trục R: **min(Rs, Rc, R/10)**.

## 1.5 Phân tầng và đóng gói

| Tầng | Nhiệm vụ | Đơn vị dữ liệu | Ví dụ |
|---|---|---|---|
| Ứng dụng | Hỗ trợ ứng dụng mạng | **Message** | HTTP, SMTP, IMAP, DNS |
| Vận chuyển | Truyền giữa các **tiến trình** | **Segment** = Ht + M | TCP, UDP |
| Mạng | Định tuyến từ **host** nguồn đến host đích | **Datagram** = Hn + segment | IP, giao thức định tuyến |
| Liên kết | Truyền giữa hai **nút lân cận** | **Frame** = Hl + datagram | Ethernet, WiFi, PPP |
| Vật lý | Truyền bit trên đường truyền | Bit | – |

- **Đóng gói:** đi xuống mỗi tầng thêm header của tầng đó; bên nhận bóc dần từ dưới lên.
- Switch xử lý đến **tầng liên kết**; router đến **tầng mạng**; host đủ 5 tầng.
- **Lợi ích phân tầng:** cấu trúc rõ ràng, mô-đun hóa; thay đổi bên trong một tầng không ảnh hưởng tầng khác.

---

# CHƯƠNG 2 – TẦNG ỨNG DỤNG

## 2.1 Nguyên lý ứng dụng mạng

| | Client–Server | P2P |
|---|---|---|
| Máy chủ | Luôn hoạt động, IP cố định | Không có máy chủ luôn hoạt động |
| Giao tiếp | Client **không** nói chuyện trực tiếp với nhau | Các peer giao tiếp trực tiếp |
| Mở rộng | Phải nâng cấp server | **Tự mở rộng**, nhưng quản lý phức tạp |
| Ví dụ | Web, Email, FTP | BitTorrent |

- **Socket**: "cánh cửa" giữa tiến trình và tầng vận chuyển.
- Định danh tiến trình = **IP + port**. ⚠️ Chỉ IP là không đủ.
- Giao thức ứng dụng định nghĩa: loại thông điệp, cú pháp, ngữ nghĩa, quy tắc gửi/phản hồi.

**Nhu cầu của ứng dụng**
- Truyền file, web, email: không chịu mất dữ liệu, thông lượng mềm dẻo.
- Audio/video, game: chịu được mất mát, nhạy với độ trễ.

| | TCP | UDP |
|---|---|---|
| Tin cậy, đúng thứ tự | ✓ | ✗ |
| Điều khiển luồng, tắc nghẽn | ✓ | ✗ |
| Hướng kết nối | ✓ | ✗ |
| **Đảm bảo trễ, thông lượng tối thiểu, an ninh** | **✗** | **✗** |

- **TLS**: mã hóa, toàn vẹn, chứng thực đầu cuối trên TCP; triển khai ở tầng ứng dụng. HTTPS = HTTP trên TLS.

## 2.2 Web và HTTP

- Dùng **TCP, cổng 80** (HTTPS **443**). HTTP **không lưu trạng thái (stateless)**.

### Thời gian tải trang (1 HTML + n đối tượng, bỏ qua thời gian truyền)
| Kiểu | Tổng |
|---|---|
| Không bền vững, tuần tự | **2(n + 1) RTT** |
| Bền vững, không pipelining | **(2 + n) RTT** |
| Bền vững, có pipelining | **3 RTT** |

- Không bền vững: mỗi đối tượng tốn **2 RTT + thời gian truyền file** (1 RTT mở TCP, 1 RTT cho request/response).
- `Connection: keep-alive` = bền vững; `Connection: close` = đóng sau khi gửi.

### Thông điệp
- Request: `GET /index.html HTTP/1.1`, các dòng header, **dòng trống**, thân.
- ⚠️ Phiên bản HTTP ở cuối dòng yêu cầu, không phải `Mozilla/5.0` trong User-Agent.
- **GET** lấy dữ liệu (có thể gửi dữ liệu qua URL sau `?`); **POST** gửi form trong thân; **HEAD** chỉ trả header; **PUT** tải lên/thay thế file.

| Mã | Ý nghĩa |
|---|---|
| 200 OK | Thành công |
| 301 Moved Permanently | Đã chuyển sang URL mới (header `Location:`) |
| 304 Not Modified | Bản trong cache vẫn dùng được |
| 400 Bad Request | Server không hiểu request |
| 404 Not Found | Không có **đối tượng** trên server |
| 505 | Không hỗ trợ phiên bản HTTP |

### Cookie
4 thành phần: (1) `Set-cookie:` trong **response**; (2) `Cookie:` trong **request** sau đó; (3) file cookie ở trình duyệt; (4) CSDL phía website. Dùng để giữ trạng thái: phiên đăng nhập, giỏ hàng, gợi ý.

### Web cache (proxy)
- Vừa là **server** (với client) vừa là **client** (với server gốc).
- Mục đích: giảm thời gian phản hồi, giảm lưu lượng trên đường truy cập.
- **Trễ TB = hit × RTT_cache + (1 − hit) × RTT_origin.** Ví dụ hit 0,5; cache 0,5 s; gốc 2 s → **1,25 s**.
- **GET có điều kiện:** `If-modified-since:` → chưa đổi: **304**, không gửi đối tượng; đã đổi: **200** kèm dữ liệu.

### Các phiên bản
- **HTTP/1.1**: phục vụ theo thứ tự, bị **HOL blocking**.
- **HTTP/2**: chia đối tượng thành frame, truyền xen kẽ → giảm HOL blocking.
- **HTTP/3**: chạy trên **QUIC/UDP**.

## 2.3 E-mail

- 3 thành phần: **user agent**, **mail server** (mailbox + message queue), **SMTP**.
- **SMTP: TCP, cổng 25**; bắt tay → truyền → đóng. Lệnh: `HELO → MAIL FROM → RCPT TO → DATA → QUIT`. Kết thúc thư bằng dòng chỉ có dấu `.`

**Đường đi của thư:**
```
Người gửi ──SMTP──► server người gửi ──SMTP──► server người nhận ──IMAP/POP3/HTTP──► người nhận
```

| | HTTP | SMTP |
|---|---|---|
| Kiểu | **Pull** (kéo) | **Push** (đẩy) |
| Nhiều đối tượng | Mỗi đối tượng một response | Chung một thông điệp nhiều phần |
| Định dạng | – | ASCII 7-bit, kết nối bền vững |

- **POP3** (110): tải thư về. **IMAP** (143): thư lưu và quản lý trên server.
- ⚠️ SMTP chỉ để **gửi**. Người nhận offline thì thư nằm trong **mailbox trên server của người nhận**.

## 2.4 DNS

- Giao thức tầng ứng dụng, **UDP cổng 53**, CSDL **phân tán, phân cấp**.
- Dịch vụ: tên → IP, bí danh máy, bí danh mail server, cân bằng tải.
- Không tập trung hóa vì: một điểm hỏng, lưu lượng lớn, CSDL ở xa, khó bảo trì → không mở rộng được.

| Máy chủ | Vai trò |
|---|---|
| **Root** | 13 máy chủ logic, ICANN quản lý; chỉ đến TLD |
| **TLD** | .com, .org, .edu, .vn… |
| **Authoritative** | Giữ ánh xạ tên–IP của tổ chức |
| **Local DNS** | Host hỏi **đầu tiên**; không thuộc hẳn hệ phân cấp |

- **Tuần tự (iterative):** máy được hỏi trả lời "hãy hỏi máy X", local DNS **tự hỏi tiếp**.
- **Đệ quy (recursive):** **đẩy trách nhiệm** phân giải cho máy được hỏi; tải dồn lên cấp trên.
- **Cache** hết hạn theo **TTL**, có thể lỗi thời.

**Bản ghi (name, value, type, ttl)**

| Type | name | value |
|---|---|---|
| **A** | Tên máy | Địa chỉ IP |
| **NS** | Tên miền | Tên máy chủ DNS có thẩm quyền của miền |
| **CNAME** | Bí danh | Tên gốc (canonical) |
| **MX** | Tên miền | Tên mail server |

- Query và reply **cùng định dạng**; trường identification 16 bit để ghép cặp.
- Tấn công: DDoS (root, TLD), giả mạo/cache poisoning (chống bằng **DNSSEC**).

**Port cần nhớ:** FTP 20/21 · SSH 22 · Telnet 23 · SMTP 25 · DNS 53 (UDP) · HTTP 80 · POP3 110 · IMAP 143 · HTTPS 443.

---

# CHƯƠNG 3 – TẦNG VẬN CHUYỂN

## 3.1 Dịch vụ
- Truyền thông luận lý giữa các **tiến trình** (tầng mạng: giữa các **host**). Chỉ chạy ở hệ thống đầu cuối.
- ⚠️ Không giao thức nào đảm bảo **độ trễ** hay **thông lượng tối thiểu**.

## 3.2 Multiplexing / demultiplexing
- **Mux (gửi):** gom dữ liệu từ nhiều socket, thêm header. **Demux (nhận):** đưa segment đến đúng socket.

| | UDP | TCP |
|---|---|---|
| Socket xác định bởi | **IP đích, port đích** | **IP nguồn, port nguồn, IP đích, port đích** |
| Hệ quả | Khác nguồn, cùng port đích → **cùng socket** | Mỗi client một socket riêng, dù cùng port 80 |

## 3.3 UDP
- Best-effort, không bắt tay, không trạng thái, header nhỏ. Dùng cho DNS, SNMP, streaming, HTTP/3.
- **Header 8 byte**, 4 trường 16 bit: port nguồn, port đích, **length** (header + data), **checksum**.
  - Data 1000 byte → length = 1008. Dữ liệu bắt đầu từ byte thứ 9.
- **Checksum:** cộng các từ 16 bit → bit nhớ thứ 17 **cộng vòng** → **đảo bit**.
  - ⚠️ Chỉ **phát hiện**, không sửa lỗi; khớp cũng chưa chắc không có lỗi.

## 3.4 Truyền dữ liệu tin cậy (rdt)

| Phiên bản | Vấn đề của kênh | Điểm chính |
|---|---|---|
| rdt1.0 | Hoàn toàn tin cậy | Không cần gì |
| rdt2.0 | Lỗi bit | Checksum, **ACK/NAK**, gửi lại |
| rdt2.1 | ACK/NAK cũng bị lỗi | **Số thứ tự {0,1}**, phát hiện gói trùng |
| rdt2.2 | Như 2.1 | **Bỏ NAK**; ACK kèm số thứ tự, ACK trùng = NAK |
| rdt3.0 | Thêm **mất gói** (dữ liệu hoặc ACK) | **Timer**, hết giờ thì gửi lại |

- Bốn tình huống rdt3.0: không mất; mất gói; mất ACK; timeout quá sớm/ACK trễ. Gói trùng được loại nhờ số thứ tự.
- **Stop-and-wait: U = (L/R) / (RTT + L/R)**. Pipelining n gói: **U tăng n lần**.
  - Ví dụ R = 1 Gbps, L = 8000 bit, RTT = 30 ms → U = 0,008/30,008 ≈ 0,00027.

### Go-Back-N và Selective Repeat
| | Go-Back-N | Selective Repeat |
|---|---|---|
| ACK | **Tích lũy**: ACK(n) xác nhận mọi gói đến n | **Riêng từng gói** |
| Gói sai thứ tự | **Hủy**, gửi lại ACK của gói đúng thứ tự cao nhất | **Lưu đệm** |
| Timer | **Một**, cho gói cũ nhất chưa ACK | **Mỗi gói một timer** |
| Timeout | Gửi lại gói đó **và mọi gói sau** đã gửi trong cửa sổ | **Chỉ gửi lại gói đó** |

- Ví dụ (N = 4, mất pkt2, đã gửi đến pkt5): GBN gửi lại **2, 3, 4, 5**; SR chỉ gửi lại **2**.
- ⚠️ GBN: mất ACK1 nhưng nhận được ACK2 thì **không cần gửi lại** gói 1.

## 3.5 TCP

**Đặc điểm:** điểm-điểm, luồng byte tin cậy đúng thứ tự, ACK tích lũy, pipelining, full duplex, hướng kết nối, điều khiển luồng. **MSS** = lượng dữ liệu ứng dụng tối đa trong một segment. Header **tối thiểu 20 byte**.

### Seq và ACK
- **Seq** = số thứ tự **byte đầu tiên** của dữ liệu trong segment (đếm theo byte).
- **ACK** = byte **tiếp theo đang chờ** = Seq nhận được + số byte dữ liệu.
- Seq của mình ở segment sau = ACK mà bên kia vừa gửi.
```
A → B: Seq=42, ACK=79, 30 byte
B → A: Seq=79, ACK=72, 50 byte      (72 = 42 + 30)
A → B: Seq=72, ACK=129              (129 = 79 + 50)
```

### Truyền lại
- **Timeout:** gửi lại segment cũ nhất chưa được ACK.
- **Fast retransmit:** nhận **3 ACK trùng** → gửi lại ngay, không chờ timeout.
- ACK sau đến trước timeout thì bù được ACK trước bị mất (tích lũy).
- Bên nhận: segment đúng thứ tự → chờ tối đa 500 ms rồi ACK; đang có 1 segment chưa ACK → ACK tích lũy ngay; sai thứ tự → **ACK trùng ngay**.
- Ước lượng timeout *(bổ sung)*: EstimatedRTT = (1 − α)·EstimatedRTT + α·SampleRTT (α = 0,125); **TimeoutInterval = EstimatedRTT + 4·DevRTT**.

### Điều khiển luồng
- Bên nhận báo **rwnd** (chỗ trống trong bộ đệm); bên gửi giữ lượng dữ liệu chưa ACK **≤ rwnd**.
- ⚠️ Điều khiển **luồng** bảo vệ **bên nhận**; điều khiển **tắc nghẽn** bảo vệ **mạng**.

### Quản lý kết nối
```
Bắt tay 3 bước                          Đóng kết nối
C → S: SYN=1, Seq=x                     C → S: FIN=1, seq=x      (C: FIN_WAIT_1)
S → C: SYN=1, Seq=y, ACK=x+1            S → C: ACK=x+1           (S: CLOSE_WAIT, C: FIN_WAIT_2)
C → S: ACK=y+1 (có thể kèm dữ liệu)     S → C: FIN=1, seq=y      (S: LAST_ACK)
                                        C → S: ACK=y+1           (C: TIMED_WAIT, chờ 2×MSL)
```
- SYN và FIN mỗi cái chiếm **1 số thứ tự**. Seq ban đầu là ngẫu nhiên, ⚠️ không phải luôn bằng 0.
- Bên đã gửi FIN không gửi thêm dữ liệu nhưng **vẫn nhận được**.

## 3.6 Điều khiển tắc nghẽn TCP

- **AIMD:** tăng cộng 1 MSS mỗi RTT, giảm nhân một nửa khi mất gói → thăm dò băng thông.
- **cwnd**: cửa sổ tắc nghẽn. **ssthresh**: ngưỡng chuyển từ slow start sang congestion avoidance.
- Lượng dữ liệu chưa ACK ≤ **min(cwnd, rwnd)**; tốc độ gửi ≈ cwnd/RTT *(bổ sung)*.

| Giai đoạn | Khi nào | cwnd thay đổi |
|---|---|---|
| **Slow start** | cwnd < ssthresh | Bắt đầu 1 MSS, **gấp đôi mỗi RTT** |
| **Congestion avoidance** | cwnd ≥ ssthresh | **+1 MSS mỗi RTT** |
| **Fast recovery** | Sau 3 ACK trùng | +1 MSS với mỗi ACK trùng thêm; có **ACK mới** thì cwnd = ssthresh, sang congestion avoidance |

| Sự kiện mất | ssthresh | cwnd | Chuyển sang |
|---|---|---|---|
| **Timeout** (nặng) | cwnd/2 | **1 MSS** | Slow start |
| **3 ACK trùng** (nhẹ) | cwnd/2 | **ssthresh + 3** | Fast recovery |

- ⚠️ TCP Tahoe đưa cwnd về **1 trong cả hai trường hợp**; bảng trên là TCP Reno. *(bổ sung)*

**Ví dụ** (ssthresh ban đầu = 8, đơn vị MSS, mỗi bước 1 RTT):
```
Slow start:            1 → 2 → 4 → 8
Congestion avoidance:  9 → 10 → 11 → 12
3 ACK trùng ở 12:      ssthresh = 6, cwnd = 6 + 3 = 9
Có ACK mới:            cwnd = 6 → 7 → 8
Timeout ở 8:           ssthresh = 4, cwnd = 1 → 2 → 4 → 5 …
```
- **Đọc đồ thị cwnd:** cong lên gấp đôi = slow start; đường thẳng = congestion avoidance; rơi về 1 = timeout (hoặc Tahoe); rơi khoảng một nửa = 3 ACK trùng.

---

# CÔNG THỨC CẦN THUỘC

| Nội dung | Công thức |
|---|---|
| Trễ truyền / lan truyền | L/R ; d/s |
| Cường độ lưu lượng | L·a/R |
| Thông lượng | min(các liên kết) |
| HTTP (n đối tượng) | 2(n+1) ; 2+n ; 3 RTT |
| Web cache | hit·RTT_cache + (1−hit)·RTT_origin |
| UDP length | 8 + data |
| Stop-and-wait | (L/R)/(RTT + L/R) |
| TCP ACK | Seq + số byte dữ liệu |
| Timeout | ssthresh = cwnd/2, cwnd = 1 |
| 3 ACK trùng | ssthresh = cwnd/2, cwnd = ssthresh + 3 |

# CHECKLIST
- [ ] Tính được tổng trễ qua một và nhiều liên kết (đổi đơn vị đúng).
- [ ] Ghép đúng tầng – đơn vị dữ liệu – giao thức.
- [ ] Tính RTT cho 3 kiểu HTTP; trễ trung bình khi có web cache.
- [ ] Vẽ được đường đi của email kèm giao thức từng chặng.
- [ ] Phân biệt iterative/recursive và 4 loại bản ghi DNS.
- [ ] Tính checksum 16 bit có cộng vòng.
- [ ] Nói được mỗi bản rdt giải quyết vấn đề gì.
- [ ] Làm một tình huống mất gói với cả GBN và SR.
- [ ] Điền Seq/ACK cho trao đổi hai chiều; bắt tay và đóng kết nối.
- [ ] Vẽ cwnd qua từng RTT khi có timeout và 3 ACK trùng.
