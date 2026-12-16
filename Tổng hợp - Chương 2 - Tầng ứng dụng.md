# Tổng hợp Chương 2 – Tầng Ứng dụng (IT005 – UIT)

> Tóm tắt từ slide "Chương 2 - Tầng ứng dụng" (Kurose & Ross, 8th ed.) và các đề thi giữa kỳ 2019–2025. Phần ⚠️ là những bẫy hay gặp trong đề.

---

## 1. Nguyên lý ứng dụng mạng

### 1.1 Kiến trúc ứng dụng
| | Client–Server | Peer-to-Peer (P2P) |
|---|---|---|
| Máy chủ | Luôn hoạt động, IP cố định, thường đặt ở trung tâm dữ liệu | Không có máy chủ luôn hoạt động |
| Máy khách | Kết nối không liên tục, IP có thể đổi, **không giao tiếp trực tiếp với client khác** | Các peer giao tiếp **trực tiếp**, vừa yêu cầu vừa cung cấp dịch vụ (vừa tải lên vừa tải xuống) |
| Mở rộng | Phải nâng cấp server | **Tự mở rộng**: peer mới vừa thêm nhu cầu vừa thêm năng lực phục vụ |
| Ví dụ | **HTTP (Web), Email (IMAP, SMTP), FTP** | **BitTorrent**, Skype (trong đề cũ) |
| Nhược điểm | Server là điểm tập trung | Quản lý phức tạp |

- Trong mô hình client–server, **client là bên chủ động khởi tạo kết nối**.
- Ứng dụng mạng chỉ chạy trên **hệ thống đầu cuối**, không chạy trên thiết bị mạng lõi (router).

### 1.2 Tiến trình, socket, định danh
- **Socket**: "cánh cửa" giữa tiến trình ứng dụng và tầng vận chuyển. Phía trên do nhà phát triển ứng dụng điều khiển, phía dưới do hệ điều hành điều khiển.
- **Định danh tiến trình = địa chỉ IP + số hiệu cổng (port)**. Chỉ IP là không đủ vì một host chạy nhiều tiến trình.

### 1.3 Một giao thức tầng ứng dụng định nghĩa
- Các **loại thông điệp** (request, response)
- **Cú pháp**: các trường và cách phân tách
- **Ngữ nghĩa**: ý nghĩa của thông tin trong các trường
- **Quy tắc**: khi nào và cách thức gửi/phản hồi
- Giao thức **mở** (định nghĩa trong RFC, ví dụ HTTP, SMTP) và giao thức **độc quyền** (Skype, Zoom)

### 1.4 Ứng dụng cần dịch vụ vận chuyển gì?
- **Toàn vẹn dữ liệu**: truyền file, web cần tin cậy 100%. Audio/video chịu được mất mát.
- **Định thì (timing)**: điện thoại Internet, game tương tác cần độ trễ thấp.
- **Thông lượng**: đa phương tiện cần thông lượng tối thiểu. Ứng dụng "mềm dẻo" (elastic) dùng bao nhiêu cũng được.
- **An ninh**: mã hóa, toàn vẹn.

| Ứng dụng | Mất dữ liệu | Thông lượng | Nhạy thời gian |
|---|---|---|---|
| Truyền file, email, web | Không | Mềm dẻo | Không |
| Audio/video thời gian thực | Chịu lỗi | audio 5 Kbps–1 Mbps, video 10 Kbps–5 Mbps | Có, vài chục ms |
| Streaming audio/video | Chịu lỗi | như trên | Có, vài giây |
| Game tương tác | Chịu lỗi | Kbps+ | Có, vài chục ms |

### 1.5 TCP và UDP cung cấp gì
| TCP | UDP |
|---|---|
| ✓ Truyền **tin cậy** | ✗ Không tin cậy |
| ✓ **Điều khiển luồng** (không làm tràn bên nhận) | ✗ |
| ✓ **Điều khiển tắc nghẽn** | ✗ |
| ✓ **Hướng kết nối** (thiết lập trước) | ✗ Không kết nối, mỗi gói xử lý độc lập |
| ✗ Không đảm bảo: định thì, thông lượng tối thiểu, an ninh | ✗ Cũng không đảm bảo các thứ đó |

- ⚠️ **Cả TCP và UDP đều KHÔNG đảm bảo độ trễ hay băng thông.**
- **TLS** cung cấp kết nối TCP **được mã hóa**, toàn vẹn dữ liệu và chứng thực đầu cuối. TLS được triển khai ở **tầng ứng dụng** (ứng dụng gọi thư viện TLS). HTTPS = HTTP chạy trên TLS.

| Ứng dụng | Giao thức ứng dụng | Vận chuyển |
|---|---|---|
| Truyền file | FTP | TCP |
| Email | SMTP | TCP |
| Web | HTTP | TCP (HTTP/3 chạy trên QUIC/UDP) |
| Điện thoại Internet | SIP, RTP, độc quyền | TCP hoặc UDP |
| Streaming | HTTP, DASH | TCP |
| Game | độc quyền | UDP hoặc TCP |
| **DNS, SNMP** | | **UDP** |

---

## 2. Web và HTTP

### 2.1 Cơ bản
- Trang web gồm nhiều **đối tượng** (HTML, JPEG, audio…). Có một file HTML cơ sở tham chiếu đến các đối tượng khác.
- Mỗi đối tượng có một **URL** = tên máy + đường dẫn. Ví dụ: `www.someschool.edu/someDept/pic.gif`
  - ⚠️ `www.someschool.edu` chỉ là tên máy, `192.168.1.1` là IP. Cả hai đều không phải URL đầy đủ.
- HTTP (**HyperText Transfer Protocol**) theo mô hình client–server, **dùng TCP, cổng 80**. HTTPS dùng cổng **443**.
- HTTP **không lưu trạng thái (stateless)**: server không nhớ các yêu cầu trước của client.

### 2.2 HTTP không bền vững và bền vững
- **RTT** (Round Trip Time) = thời gian một gói nhỏ đi từ client đến server **và quay lại**.
- **Không bền vững (non-persistent, HTTP/1.0)**: mỗi kết nối TCP gửi **tối đa 1 đối tượng**, gửi xong là đóng.
  - Thời gian cho mỗi đối tượng = **2RTT + thời gian truyền file** (1 RTT thiết lập TCP + 1 RTT cho request và phần đầu response).
- **Bền vững (persistent, HTTP/1.1)**: server giữ kết nối mở, nhiều đối tượng đi qua **một** kết nối TCP. Client gửi request ngay khi gặp đối tượng được tham chiếu.

**Công thức hay ra** (1 file HTML tham chiếu n đối tượng, bỏ qua thời gian truyền):
| Kiểu | Tổng thời gian |
|---|---|
| Non-persistent, không song song | 2RTT (HTML) + n × 2RTT = **2(n+1) RTT** (n = 10 thì **22 RTT**) |
| Persistent, không pipelining | 2RTT + n × 1RTT |
| Persistent, có pipelining | 2RTT + 1RTT = **3RTT** |

### 2.3 Thông điệp HTTP
**Request** (dạng ASCII):
```
GET /index.html HTTP/1.1\r\n          ← dòng yêu cầu: method, URL, version
Host: www-net.cs.umass.edu\r\n        ← các dòng header
User-Agent: Mozilla/5.0 ...\r\n
Connection: keep-alive\r\n
\r\n                                  ← dòng trống báo kết thúc header
```
- ⚠️ Phiên bản HTTP nằm **cuối dòng yêu cầu** (`HTTP/1.1`). Không nhầm với `Mozilla/5.0` hay `Netscape/7.2` trong User-Agent.
- ⚠️ Tên file trong `GET /a/b/quotation3.htm HTTP/1.1` là `quotation3.htm`.
- `Connection: keep-alive` nghĩa là **persistent**. `Connection: close` nghĩa là không bền vững.

**Các phương thức**:
| Method | Ý nghĩa |
|---|---|
| **GET** | Lấy dữ liệu. Có thể gửi dữ liệu người dùng qua URL sau dấu `?` |
| **POST** | Gửi dữ liệu form trong **phần thân** (body) |
| **HEAD** | Chỉ trả về header, không có body |
| **PUT** | Tải đối tượng mới lên, **thay thế** file tại URL |

**Response**: dòng trạng thái `HTTP/1.1 200 OK`, rồi các header (Date, Server, Last-Modified, Content-Length, Content-Type…), rồi dữ liệu.

**Mã trạng thái**:
| Mã | Ý nghĩa |
|---|---|
| **200 OK** | Thành công, đối tượng đi kèm |
| **301 Moved Permanently** | Đối tượng **đã chuyển** sang URL mới (ở header `Location:`) |
| **304 Not Modified** | Bản trong cache vẫn mới (dùng với GET có điều kiện) |
| **400 Bad Request** | Server **không hiểu** request |
| **404 Not Found** | **Không tìm thấy đối tượng** trên server (⚠️ không phải "không tìm thấy server") |
| **505 HTTP Version Not Supported** | Server không hỗ trợ phiên bản HTTP |

- ⚠️ Mã 5xx là lỗi phía server (ví dụ 502). Chỉ 200 và 304 là xem được nội dung. Ví dụ: chuỗi 200, 304, 404, 502 thì xem thành công **2 lần**.

### 2.4 Cookie: giữ trạng thái trên HTTP
**4 thành phần**:
1. Header `Set-cookie:` trong **response** HTTP
2. Header `Cookie:` trong các **request** tiếp theo
3. File cookie lưu trên máy người dùng, **do trình duyệt quản lý**
4. **Cơ sở dữ liệu** ở phía website
- ⚠️ `Set-cookie` nằm trong **response**, không nằm trong request.
- Dùng cho: đăng nhập/cấp phép, giỏ hàng, gợi ý, **giữ phiên đăng nhập**.
- Cookie bên thứ nhất (first-party, của trang đang truy cập) và cookie bên thứ ba (third-party, theo dõi qua nhiều trang, ví dụ quảng cáo AdX). Theo GDPR, cookie xác định được cá nhân là dữ liệu cá nhân.

### 2.5 Web cache (proxy server)
- Trình duyệt gửi mọi request đến cache. Nếu cache có thì trả ngay. Nếu không, cache hỏi server gốc, lưu lại bản sao rồi trả về client.
- Cache đóng **cả hai vai trò**: là server đối với client, là client đối với server gốc.
- **Mục đích**: giảm thời gian phản hồi, giảm lưu lượng trên đường truy cập ra Internet của tổ chức, giúp nhà cung cấp nội dung "yếu" vẫn phân phối hiệu quả.
- **Ví dụ trong slide**: đường truy cập 1.54 Mbps, RTT đến server gốc 2 s, tỉ lệ trúng cache (hit rate) 0.4.
  - Tải trên đường truy cập: 0.6 × 1.5 Mbps = 0.9 Mbps. Mức sử dụng: 0.9/1.54 = 0.58, đủ thấp để trễ hàng đợi nhỏ.
  - Trễ trung bình = 0.6 × 2.01 + 0.4 × (vài ms) ≈ **1.2 s**. Rẻ hơn và tốt hơn nâng đường truy cập lên 154 Mbps.
- **Công thức chung**: trễ TB = hit × RTT_cache + (1 − hit) × RTT_origin. Ví dụ đề 2020: hit 0.5, RTT_origin 2 s, RTT_cache 0.5 s thì 0.5×0.5 + 0.5×2 = **1.25 s**.
- **GET có điều kiện** (cache của trình duyệt): client gửi `If-modified-since: <date>`.
  - Đối tượng không đổi: server trả `304 Not Modified`, không gửi lại đối tượng.
  - Đối tượng đã đổi: server trả `200 OK` kèm dữ liệu.
  - Header **`Last-Modified` và `If-Modified-Since`** là cơ chế cài đặt web cache.

### 2.6 HTTP/2 và HTTP/3
- **HTTP/1.1**: phục vụ theo thứ tự đến trước (FCFS). Đối tượng nhỏ phải chờ sau đối tượng lớn, gọi là **HOL blocking** (head-of-line).
- **HTTP/2** (RFC 7540): giữ nguyên method, mã trạng thái và hầu hết header. Chia đối tượng thành **frame**, truyền xen kẽ, thứ tự theo độ ưu tiên do client chỉ định. Nhờ đó giảm HOL blocking.
- **HTTP/3**: chạy trên **QUIC/UDP**, có cơ chế tin cậy và chống tắc nghẽn riêng cho từng luồng (xem chương 3).

---

## 3. Thư điện tử: SMTP, POP3, IMAP

### 3.1 Ba thành phần
1. **User agent** ("mail reader"): soạn và đọc thư. Ví dụ Outlook, ứng dụng Mail trên iPhone.
2. **Mail server**: có **mailbox** (hộp thư chứa thư đến của người dùng) và **message queue** (hàng đợi thư chuẩn bị gửi đi).
3. **SMTP**: giao thức chuyển thư giữa các mail server. Server gửi đóng vai client, server nhận đóng vai server.

### 3.2 SMTP (RFC 5321)
- Dùng **TCP, cổng 25**, truyền **trực tiếp** từ server gửi đến server nhận.
- 3 giai đoạn: **bắt tay** (chào hỏi), **truyền thông điệp**, **đóng**.
- Kiểu lệnh/phản hồi: lệnh là văn bản ASCII, phản hồi là mã trạng thái kèm cụm từ.
- **Thứ tự lệnh phía client**: `HELO` → `MAIL FROM` → `RCPT TO` → `DATA` → `QUIT`.
- Kết thúc thông điệp bằng một dòng chỉ có dấu chấm, tức chuỗi `CRLF.CRLF`.
- **So với HTTP**:
  - HTTP là **pull** (kéo), SMTP là **push** (đẩy).
  - Cả hai đều có tương tác lệnh/phản hồi và mã trạng thái ASCII.
  - HTTP đóng gói mỗi đối tượng trong một response. SMTP gửi nhiều đối tượng trong **một thông điệp nhiều phần**.
  - SMTP dùng **kết nối bền vững** và yêu cầu header lẫn body ở dạng **ASCII 7-bit**.
- Định dạng thư (RFC 2822): các header `To:`, `From:`, `Subject:`, một **dòng trống**, rồi body. ⚠️ Các header này khác với lệnh SMTP `MAIL FROM:` và `RCPT TO:`.

### 3.3 Đường đi của thư (Alice gửi cho Bob)
1. Alice soạn thư bằng user agent.
2. User agent gửi thư đến mail server của Alice bằng **SMTP**. Thư nằm trong **message queue**.
3. Phía client SMTP trên server của Alice mở kết nối TCP đến mail server của Bob.
4. Thư được gửi qua kết nối TCP đó.
5. Mail server của Bob đặt thư vào **mailbox của Bob**.
6. Bob dùng user agent đọc thư, qua **POP3/IMAP/HTTP**.
- ⚠️ Nếu Bob đang không kết nối mạng, thư vẫn nằm trong **mailbox của Bob trên mail server của Bob**.
- ⚠️ SMTP chuyển thư đến **mailbox trên server người nhận**, không đến thẳng user agent của người nhận.

### 3.4 Giao thức truy cập thư (lấy thư về)
- **POP3** (RFC 1939, **cổng 110**): xác thực rồi **tải thư về**. Hỗ trợ kiểm chứng (authorization), đọc thư và xóa thư.
- **IMAP** (RFC 3501, cổng 143): thư **lưu trên server**. Hỗ trợ truy xuất, xóa và quản lý thư mục ngay trên server.
- **Webmail** (Gmail, Yahoo): dùng HTTP làm giao diện, phía sau vẫn dùng SMTP để gửi và IMAP/POP để lấy thư.
- ⚠️ SMTP dùng để **gửi**. POP3/IMAP dùng để **lấy thư về đọc**. Không dùng SMTP để lấy thư về.

---

## 4. DNS: Hệ thống phân giải tên miền

### 4.1 Dịch vụ của DNS
- Dịch **tên máy sang địa chỉ IP** (và ngược lại)
- **Bí danh máy** (host aliasing): tên gốc (canonical) và các bí danh
- **Bí danh mail server**
- **Cân bằng tải**: một tên ứng với nhiều IP (các bản sao web server)
- DNS là **giao thức tầng ứng dụng**, chạy trên **UDP, cổng 53**. Đây là chức năng cốt lõi của Internet nhưng được đặt ở biên mạng.

### 4.2 Vì sao không tập trung hóa?
- **Một điểm hỏng** làm tê liệt cả hệ thống
- **Lưu lượng** tại một điểm quá lớn (Comcast 600 tỷ truy vấn/ngày)
- Cơ sở dữ liệu ở **xa** người hỏi
- **Bảo trì** tốn kém
- Kết luận: **không mở rộng được**. DNS là CSDL **phân tán, phân cấp**.

### 4.3 Phân cấp máy chủ DNS
| Cấp | Vai trò |
|---|---|
| **Root** | Điểm liên hệ cuối cùng khi không phân giải được. **13** máy chủ gốc logic, mỗi máy được sao chép nhiều lần. Do **ICANN** quản lý. DNSSEC cung cấp bảo mật |
| **TLD** (Top-Level Domain) | .com, .org, .net, .edu, .vn, .uk… |
| **Authoritative** (có thẩm quyền) | Máy chủ DNS riêng của tổ chức, giữ ánh xạ tên–IP của tổ chức đó |
| **Local DNS** | Không thuộc hẳn hệ phân cấp. Mỗi ISP có một. **Host luôn hỏi local DNS trước**. Trả lời từ cache hoặc đi hỏi tiếp trong hệ phân cấp |

Lần đầu tìm `www.amazon.com`: hỏi root để biết DNS của `.com`, hỏi DNS `.com` để biết DNS của `amazon.com`, rồi hỏi DNS `amazon.com` để lấy IP.

### 4.4 Truy vấn tuần tự và đệ quy
- **Tuần tự (iterative)**: máy chủ được hỏi trả lời "tôi không biết, hãy hỏi máy chủ X". Bên hỏi (thường là local DNS) **tự đi hỏi tiếp** từng máy chủ.
  - ⚠️ Câu "local DNS **tự truy vấn tiếp** các máy chủ khác" là truy vấn **tuần tự (iterative)**.
- **Đệ quy (recursive)**: **đẩy trách nhiệm phân giải** cho máy chủ được hỏi, máy chủ đó tự đi hỏi rồi trả về kết quả cuối. Tải dồn nặng lên các cấp trên.
  - ⚠️ Câu "**đẩy trách nhiệm** phân giải tên cho máy chủ được hỏi" là truy vấn **đệ quy**.

### 4.5 Caching DNS
- Máy chủ học được ánh xạ nào thì lưu cache và trả lời ngay ở lần sau.
- Mỗi mục cache hết hạn sau **TTL**. Thông tin của TLD thường được cache ở local DNS (nên ít phải hỏi root).
- Cache có thể **lỗi thời**: nếu IP thay đổi, cả Internet chỉ biết sau khi TTL hết hạn. DNS là dịch vụ "nỗ lực tốt nhất".

### 4.6 Bản ghi tài nguyên (RR)
Định dạng: **(name, value, type, ttl)**

| Type | name | value |
|---|---|---|
| **A** | tên máy (hostname) | **địa chỉ IP** (ánh xạ tên sang IP) |
| **NS** | **tên miền** (ví dụ foo.com) | tên máy chủ DNS có thẩm quyền của miền đó |
| **CNAME** | **bí danh** | **tên gốc (canonical)** |
| **MX** | tên miền | tên mail server SMTP của miền đó |

- ⚠️ `(cnn.com, r1.infor.cnn.com, CNAME)`: `cnn.com` là **bí danh** (tên ngắn) của `r1.infor.cnn.com`.
- ⚠️ `(alpha.com, 123.4.5.7, NS)`: `alpha.com` là **một tên miền**, không phải một máy.
- Ví dụ đăng ký miền networkutopia.com: thêm `(networkutopia.com, dns1.networkutopia.com, NS)` và `(dns1.networkutopia.com, 212.212.212.1, A)` vào máy chủ TLD `.com`.

### 4.7 Thông điệp DNS
- Query và reply có **cùng định dạng**.
- Header: **identification** (16 bit, ghép reply với query), **flags** (là query hay reply, có mong muốn đệ quy không, có hỗ trợ đệ quy không, có phải câu trả lời có thẩm quyền không), rồi số lượng câu hỏi, answer RR, authority RR, additional RR.
- Thân: questions (name, type), answers, authority, additional info.

### 4.8 Tấn công DNS
- **DDoS** máy chủ gốc: chưa thành công đến nay, nhờ lọc lưu lượng và việc local DNS cache sẵn IP của TLD. DDoS máy chủ TLD nguy hiểm hơn.
- **Giả mạo**: chặn truy vấn và trả lời sai, tức **DNS cache poisoning**. Biện pháp là **DNSSEC** (RFC 4033).

---

## 5. Ứng dụng P2P

### 5.1 Thời gian phân phối file F đến N máy
Ký hiệu: u_s là tốc độ upload của server, u_i là tốc độ upload của peer i, d_min là tốc độ download của client chậm nhất.

| Mô hình | Thời gian tối thiểu |
|---|---|
| Client–server | **D_cs ≥ max{ N·F/u_s , F/d_min }**, tăng tuyến tính theo N |
| P2P | **D_P2P ≥ max{ F/u_s , F/d_min , N·F/(u_s + Σu_i) }**. Tử số tăng theo N nhưng mẫu số cũng tăng, vì mỗi peer thêm vào **góp thêm năng lực upload** |

### 5.2 BitTorrent
- File được chia thành các **khối (chunk) 256 KB**. **Torrent** là nhóm peer trao đổi các khối của cùng một file.
- **Tracker**: theo dõi các peer tham gia torrent. Peer mới hỏi tracker để lấy danh sách peer.
- **Xin khối**: định kỳ hỏi các peer xem họ có khối nào, rồi xin **khối hiếm nhất trước** (rarest first).
- **Gửi khối (tit-for-tat)**:
  - Gửi cho **4 peer** đang gửi cho mình **nhanh nhất**. Đánh giá lại top 4 **mỗi 10 giây**.
  - **Mỗi 30 giây** chọn ngẫu nhiên thêm 1 peer để gửi (optimistic unchoke). Peer này có thể lọt vào top 4.
- Peer có thể vào/ra nhóm bất kỳ lúc nào. Khi đã có đủ file, peer có thể rời đi (ích kỷ) hoặc ở lại tiếp tục chia sẻ (vị tha).

---

## 6. Lập trình socket

| | UDP | TCP |
|---|---|---|
| Loại socket | `socket(AF_INET, SOCK_DGRAM)` | `socket(AF_INET, SOCK_STREAM)` |
| Kết nối | **Không** bắt tay. Mỗi gói ghi rõ IP và port đích (`sendto`) | Client `connect()` để **thiết lập kết nối** trước. Server phải chạy trước |
| Phía server | `bind` rồi `recvfrom` (nhận được kèm địa chỉ client) | Socket chào đón: `bind`, `listen`, rồi `accept()` **tạo socket mới** riêng cho mỗi client |
| Dịch vụ | Truyền datagram **không tin cậy**, có thể mất hoặc sai thứ tự | Truyền **luồng byte tin cậy, đúng thứ tự** |

- TCP server dùng socket mới riêng cho từng client nên phục vụ được nhiều client. Server phân biệt các client nhờ port nguồn (xem chương 3).
- Đóng kết nối với một client thì chỉ đóng `connectionSocket`, **không** đóng socket chào đón.

---

## 7. Bảng số cổng (port) hay hỏi

| Giao thức | Vận chuyển | Port |
|---|---|---|
| FTP | TCP | **20** (dữ liệu), **21** (điều khiển) |
| SSH | TCP | 22 |
| Telnet | TCP | 23 |
| **SMTP** | TCP | **25** |
| **DNS** | **UDP** (TCP khi truyền vùng) | **53** |
| DHCP | UDP | 67/68 |
| **HTTP** | TCP | **80** |
| **POP3** | TCP | **110** |
| IMAP | TCP | 143 |
| SNMP | UDP | 161 |
| **HTTPS** | TCP | **443** |

- ⚠️ "FTP: UDP Port 22" là **sai** (FTP dùng TCP 20/21). "SMTP: TCP Port 25" là **đúng**.
- ⚠️ Đề 2024 câu 21 có đáp án ghi "ARP, DNS, Telnet đều chạy trên UDP". Thực tế chỉ DNS chạy trên UDP: Telnet dùng TCP, còn ARP không dùng UDP. Nếu gặp lại thì cân nhắc kỹ.

---

## 8. Checklist ôn nhanh (theo các câu đã ra)
- [ ] Mã 301 nghĩa là URL của đối tượng đã đổi sang URL mới (ở header `Location`), không phải đối tượng bị xóa.
- [ ] Mã 404 nghĩa là đối tượng client yêu cầu không có trên server.
- [ ] Đọc phiên bản HTTP từ dòng request hoặc response, không nhìn User-Agent.
- [ ] HTTP không bền vững: 2RTT + t_file mỗi đối tượng. 10 ảnh thì tổng 22 RTT.
- [ ] Web cache: tính trễ trung bình theo tỉ lệ trúng cache. Mục đích là giảm thời gian phản hồi và băng thông khi truy cập lại cùng tài nguyên.
- [ ] Cookie dùng để giữ phiên đăng nhập. Không phải DNS cache, không phải web cache.
- [ ] Đọc header HTTP response: Server, Content-Length, Connection: close. Mã 404 nghĩa là **không** trả về thành công một trang web.
- [ ] Thứ tự lệnh SMTP: HELO, MAIL FROM, RCPT TO, DATA, QUIT.
- [ ] Ghép ứng dụng với giao thức: duyệt web–HTTP, gửi mail–SMTP, xem mail–POP/IMAP, phân giải tên–DNS, gọi điện qua Internet–SIP.
- [ ] Máy cần IP của một tên miền thì bước đầu tiên là hỏi **local DNS**.
- [ ] Phân biệt truy vấn đệ quy và tuần tự, đọc đúng bản ghi CNAME và NS.
- [ ] Socket được định danh bởi (IP, port).
- [ ] Mạng biên gồm các thiết bị đầu cuối: PC, smartphone, máy chủ.
- [ ] HTTPS khác HTTP ở chỗ dữ liệu được mã hóa qua TLS/SSL.
- [ ] Ứng dụng dùng UDP: DNS, SNMP, đa phương tiện, HTTP/3. Ứng dụng dùng TCP: Web, truyền file, Email.
