# Tổng hợp Chương 5 – Tầng Liên kết và Mạng cục bộ (IT005 – UIT)

> Tóm tắt từ slide "Chương 5 - Tầng liên kết và mạng cục bộ" (119 slide, Kurose & Ross, 8th ed.).
> Phạm vi: toàn bộ chương: giới thiệu, phát hiện/sửa lỗi, đa truy cập, MAC/ARP, Ethernet, Switch, VLAN, ngữ cảnh yêu cầu web.
> Phần ⚠️ là các điểm dễ nhầm. Dòng có ghi *(bổ sung)* là kiến thức chuẩn không ghi rõ trong slide, thêm vào để làm bài tập.

---

## 1. Giới thiệu tầng liên kết

### 1.1 Thuật ngữ
- **Nút (node)**: host và router.
- **Liên kết (link)**: kênh truyền nối các nút **lân cận** (có dây, không dây, LAN).
- Gói tin tầng 2 là **frame**, đóng gói (encapsulate) **datagram** của tầng mạng.
- Nhiệm vụ: chuyển datagram từ một nút đến **nút liền kề vật lý** qua một đường liên kết.

| Tầng | Đơn vị dữ liệu | Địa chỉ |
|---|---|---|
| Vận chuyển | Segment | Port |
| Mạng | Datagram | IP (32 bit) |
| **Liên kết** | **Frame** | **MAC (48 bit)** |

- Một datagram có thể đi qua **nhiều loại liên kết khác nhau** (đoạn đầu WiFi, đoạn sau Ethernet), mỗi giao thức liên kết cung cấp dịch vụ khác nhau (có thể tin cậy hoặc không).
- Ví dụ du lịch: khách = datagram, đoạn đường = liên kết, phương tiện = giao thức tầng liên kết, đại lý du lịch = thuật toán định tuyến.

### 1.2 Các dịch vụ của tầng liên kết
- **Framing**: đóng gói datagram vào frame, thêm **header và trailer**.
- **Truy cập kênh (link access)**: điều phối truy cập nếu môi trường dùng chung; dùng **địa chỉ MAC** trong header để xác định nguồn, đích (khác địa chỉ IP).
- **Truyền tin cậy giữa các nút liền kề**: hiếm dùng trên liên kết ít lỗi (cáp quang, cáp xoắn); dùng nhiều trên **liên kết không dây** (tỷ lệ lỗi cao).
- **Kiểm soát lưu lượng (flow control)**: đồng bộ tốc độ giữa nút gửi và nút nhận liền kề.
- **Phát hiện lỗi**: lỗi do suy giảm tín hiệu, nhiễu. Bên nhận phát hiện lỗi thì yêu cầu truyền lại hoặc bỏ frame.
- **Sửa lỗi**: bên nhận xác định và sửa bit lỗi **mà không cần truyền lại**.
- **Half-duplex / Full-duplex**: half-duplex thì hai đầu đều truyền được nhưng **không đồng thời**.

### 1.3 Tầng liên kết được triển khai ở đâu
- Trong **mọi host** (và router), cụ thể trong **card mạng (NIC – network interface card)** hoặc chip (Ethernet, WiFi).
- NIC triển khai **cả tầng liên kết và tầng vật lý**, gắn vào bus hệ thống của host. Là tổ hợp **hardware, software, firmware**.
- Bên gửi: đóng gói datagram vào frame, thêm bit kiểm tra lỗi, rdt, flow control...
- Bên nhận: kiểm tra lỗi, rdt, flow control..., trích datagram chuyển lên tầng mạng.

---

## 2. Phát hiện và sửa lỗi

- **EDC** (Error Detection and Correction bits): các bit dư thừa để phát hiện/sửa lỗi. **D**: dữ liệu được bảo vệ (có thể gồm cả header).
- ⚠️ Phát hiện lỗi **không tin cậy 100%**: có thể bỏ sót (hiếm). EDC **càng dài** thì phát hiện và sửa lỗi **càng tốt**.

### 2.1 Kiểm tra chẵn lẻ (Parity checking)
| | Chẵn lẻ 1 chiều (1 bit) | Chẵn lẻ 2 chiều |
|---|---|---|
| Cách làm | Thêm 1 bit parity vào d bit dữ liệu | Xếp dữ liệu thành ma trận i×j, thêm parity cho **mỗi hàng và mỗi cột** |
| Khả năng | **Chỉ phát hiện** lỗi 1 bit | **Phát hiện và sửa** lỗi 1 bit |

- **Parity chẵn (even)**: bit parity = **1** nếu số bit 1 trong d là **lẻ**, = **0** nếu số bit 1 là **chẵn** → tổng số bit 1 (kể cả parity) luôn chẵn.
  - Ví dụ: `0111000110101011` có 9 bit 1 (lẻ) → bit parity = **1**.
- Chẵn lẻ 2 chiều: bit lỗi nằm ở **giao của hàng sai và cột sai** → đảo bit đó để sửa.
- ⚠️ Parity 1 chiều **không phát hiện** được lỗi số chẵn bit (2, 4... bit đảo cùng lúc). *(bổ sung)*

### 2.2 Internet checksum
- Bên gửi: coi nội dung segment (gồm header) là chuỗi **số nguyên 16 bit**, **cộng bù 1** rồi lấy **bù 1** của tổng, ghi vào trường checksum.
- Bên nhận: tính lại checksum, so sánh. Khác → **có lỗi**. Bằng → **không phát hiện lỗi** (nhưng vẫn có thể có lỗi).
- Dùng ở **tầng vận chuyển** (UDP, TCP) và header IPv4; tầng liên kết dùng **CRC**. *(bổ sung)*

### 2.3 CRC (Cyclic Redundancy Check)
- Phát hiện lỗi **mạnh hơn**, dùng rộng rãi trong thực tế (**Ethernet, WiFi 802.11**).
- **D**: d bit dữ liệu. **G** (generator – bộ tạo): mẫu bit dài **r+1 bit**, hai bên đã thống nhất trước. **R**: r bit CRC.
- Mục tiêu: chọn R sao cho `<D,R> = D·2^r XOR R` **chia hết cho G** (chia modulo 2, tức là phép XOR, không nhớ/mượn).
- Công thức: **R = phần dư của (D·2^r) / G**.
  - D·2^r = dịch D sang trái r bit = **thêm r bit 0** vào cuối D.
- Bên nhận chia `<D,R>` cho G: **dư ≠ 0 → có lỗi**.
- CRC r bit phát hiện được **mọi lỗi chùm (burst) dài ≤ r bit** (slide ghi: "phát hiện được số lỗi bit nhỏ hơn r+1").

**Ví dụ (slide):** D = `101110`, G = `1001` (r = 3)
```
D·2^3 = 101110 000
101110000 ÷ 1001 (XOR từng bước)
→ thương = 101011, dư R = 011
Frame gửi đi: 101110 011
```

**Cách làm bài CRC:**
1. r = (số bit của G) − 1.
2. Thêm r số 0 vào cuối D.
3. Chia XOR cho G: mỗi bước, nếu bit đầu là 1 thì XOR với G, là 0 thì XOR với 000..0 (hoặc hạ bit tiếp).
4. Phần dư (r bit cuối) là R. Chuỗi truyền = D nối R.

---

## 3. Các giao thức đa truy cập (Multiple Access)

### 3.1 Hai loại liên kết
| Điểm–điểm (point-to-point) | Quảng bá (broadcast, môi trường dùng chung) |
|---|---|
| Liên kết giữa switch Ethernet và host | Ethernet đời cũ (bus, hub) |
| PPP cho truy cập quay số | HFC (mạng cáp đồng trục) |
| | WiFi 802.11, 4G/5G, vệ tinh |

### 3.2 Vấn đề
- Một kênh broadcast dùng chung cho nhiều nút. Hai nút trở lên truyền đồng thời → **xung đột (collision)**: một nút nhận **≥ 2 tín hiệu cùng lúc**.
- Giao thức đa truy cập: **thuật toán phân tán** quyết định **khi nào** nút được truyền.
- ⚠️ Việc phối hợp chia sẻ kênh phải dùng **chính kênh đó**, không có kênh riêng để điều phối (out-of-band).

### 3.3 Giao thức đa truy cập lý tưởng (kênh tốc độ R bps)
1. Chỉ 1 nút truyền → gửi được tốc độ **R**.
2. M nút truyền → mỗi nút trung bình **R/M**.
3. **Phi tập trung hoàn toàn**: không có nút đặc biệt điều phối, không cần đồng bộ đồng hồ/slot.
4. **Đơn giản**.

### 3.4 Phân loại giao thức MAC
| Loại | Ý tưởng | Ví dụ |
|---|---|---|
| **Phân hoạch kênh** (channel partitioning) | Chia kênh thành phần nhỏ (thời gian, tần số, mã), cấp **độc quyền** cho từng nút | TDMA, FDMA, CDMA |
| **Truy cập ngẫu nhiên** (random access) | Không chia kênh, **cho phép xung đột**, xung đột thì truyền lại | ALOHA, Slotted ALOHA, CSMA, CSMA/CD, CSMA/CA |
| **Luân phiên** (taking turns) | Các nút lần lượt truyền, nút có nhiều dữ liệu thì được lượt dài hơn | Polling, Token passing (Bluetooth, FDDI, Token ring) |

---

## 4. Phân hoạch kênh: TDMA, FDMA

| | TDMA (Time Division) | FDMA (Frequency Division) |
|---|---|---|
| Chia theo | **Thời gian**: mỗi vòng chia thành slot | **Tần số**: chia thành các dải tần |
| Mỗi trạm | Một **slot cố định** mỗi vòng (độ dài = thời gian truyền 1 gói) | Một **dải tần cố định** |
| Lãng phí | Trạm không truyền thì slot **bỏ trống**, trạm khác không được dùng | Dải tần không dùng thì **bỏ trống** |

- Ví dụ: LAN 6 trạm, trạm 1, 3, 4 có gói → slot/băng tần 2, 5, 6 **nhàn rỗi**.
- Ưu: công bằng, hiệu quả khi **tải cao**, không xung đột.
- ⚠️ Nhược: **không hiệu quả khi tải thấp**: dù chỉ 1 nút hoạt động thì nó vẫn chỉ được **R/N**.

---

## 5. Truy cập ngẫu nhiên

- Nút có gói → truyền với **tốc độ đầy đủ R**, không phối hợp trước.
- Giao thức cần chỉ ra: **cách phát hiện xung đột** và **cách khôi phục** (ví dụ trì hoãn truyền lại).

### 5.1 Slotted ALOHA
**Giả định:** frame cùng kích thước; thời gian chia slot bằng nhau (= thời gian truyền 1 frame); nút chỉ bắt đầu truyền **ở đầu slot**; các nút **đồng bộ**; xung đột thì mọi nút đều phát hiện.

**Hoạt động:**
- Có frame mới → truyền ở **slot kế tiếp**.
- Không xung đột → slot sau gửi frame mới được.
- Xung đột → ở mỗi slot tiếp theo truyền lại với **xác suất p** cho đến khi thành công (ngẫu nhiên hóa để tránh lặp lại xung đột).

| Ưu điểm | Nhược điểm |
|---|---|
| 1 nút hoạt động → truyền liên tục tốc độ tối đa R | Xung đột → **lãng phí slot** |
| Phi tập trung cao (chỉ cần đồng bộ slot) | Nhiều slot **nhàn rỗi** |
| Đơn giản | Phát hiện xung đột chậm (phải đợi hết slot) |
| | Phải **đồng bộ đồng hồ** |

**Hiệu suất** (N nút, mỗi nút truyền với xác suất p):
- P(1 nút cụ thể thành công) = **p(1−p)^(N−1)**
- P(có nút bất kỳ thành công) = **Np(1−p)^(N−1)**
- Tối đa khi N → ∞: **1/e ≈ 0.37** → kênh chỉ hữu ích **37%** thời gian.

### 5.2 Pure ALOHA (không chia slot)
- Đơn giản hơn, **không đồng bộ**: frame đến là **truyền ngay**.
- Frame gửi tại t₀ xung đột với frame gửi trong khoảng **[t₀−1, t₀+1]** (cửa sổ dễ tổn thương gấp đôi).
- **Hiệu suất: 1/(2e) ≈ 18%**.

⚠️ So sánh: **Pure ALOHA 18% < Slotted ALOHA 37%**.

### 5.3 CSMA (Carrier Sense Multiple Access)
- **Lắng nghe trước khi truyền**: kênh rỗi → truyền cả frame; kênh bận → **trì hoãn**. (Như người lịch sự: không ngắt lời người khác.)
- ⚠️ **Vẫn có xung đột** do **độ trễ lan truyền**: hai nút cùng bắt đầu truyền mà chưa nghe được tín hiệu của nhau. Khi xung đột, **toàn bộ thời gian truyền gói bị lãng phí**.
- **Khoảng cách và độ trễ lan truyền** quyết định xác suất xung đột.

### 5.4 CSMA/CD (Collision Detection)
- CSMA + **phát hiện xung đột**: phát hiện trong thời gian ngắn, **hủy truyền ngay** → giảm lãng phí kênh.
- Dễ phát hiện xung đột trên **đường có dây**, **khó** với **không dây** (nên WiFi dùng **CSMA/CA**).

**Thuật toán CSMA/CD của Ethernet:**
1. NIC nhận datagram từ tầng mạng, tạo frame.
2. Cảm nhận kênh: **rỗi** → truyền; **bận** → chờ đến khi rỗi rồi truyền.
3. Truyền hết frame mà không xung đột → xong.
4. Phát hiện xung đột khi đang gửi → **hủy**, gửi **tín hiệu tắc nghẽn (jam signal)**.
5. **Binary (exponential) backoff**: sau lần xung đột thứ **m**, chọn ngẫu nhiên **K ∈ {0, 1, 2, ..., 2^m − 1}**, chờ **K × 512 bit-time** rồi quay lại bước 2.
   - Càng nhiều xung đột → khoảng chờ càng dài.

**Ví dụ backoff:** xung đột lần 1 → K ∈ {0,1}; lần 2 → K ∈ {0,1,2,3}; lần 3 → K ∈ {0..7}. Với Ethernet 10 Mbps, 1 bit-time = 0.1 µs → K=1 chờ 51.2 µs. *(bổ sung)*

**Hiệu suất CSMA/CD:**

```
efficiency = 1 / (1 + 5·t_prop / t_trans)
```
- t_prop: độ trễ lan truyền tối đa giữa 2 nút; t_trans: thời gian truyền frame kích thước tối đa.
- Hiệu suất → 1 khi **t_prop → 0** hoặc **t_trans → ∞**.
- Tốt hơn ALOHA, lại **đơn giản, rẻ, phi tập trung**.

---

## 6. Giao thức luân phiên (Taking turns)

| | Phân hoạch kênh | Truy cập ngẫu nhiên |
|---|---|---|
| Tải cao | **Hiệu quả**, công bằng | Xung đột nhiều, **kém** |
| Tải thấp | **Kém** (chỉ được 1/N băng thông) | **Hiệu quả** (1 nút dùng hết kênh) |

→ Giao thức luân phiên **kết hợp ưu điểm** của cả hai.

| | Polling (kiểm soát vòng) | Token passing (chuyển thẻ bài) |
|---|---|---|
| Cách làm | **Nút chủ** "mời" lần lượt từng nút con truyền | Một **bản tin token** được chuyển tuần tự giữa các nút, nút giữ token mới được truyền |
| Dùng với | Thiết bị "câm" (dumb devices), ví dụ Bluetooth | Token ring, FDDI |
| Nhược | Chi phí polling, độ trễ, **điểm lỗi duy nhất là nút chủ** | Chi phí token, độ trễ, **điểm lỗi duy nhất là token** |

### Mạng truy cập cáp (DOCSIS)
- Kết hợp **FDM, TDM và truy cập ngẫu nhiên**.
- **Downstream**: nhiều kênh FDM (tối đa 1.6 Gbps/kênh), chỉ **CMTS** phát → không tranh chấp.
- **Upstream**: nhiều kênh (tối đa 1 Gbps/kênh), chia **TDM**: một số slot được gán, một số slot **tranh chấp** (truy cập ngẫu nhiên, backoff nhị phân).
- **MAP frame** (gửi downstream) chỉ định slot upstream cho từng modem.

### Tóm tắt giao thức MAC
- **Phân hoạch kênh**: TDMA, FDMA (và CDMA).
- **Ngẫu nhiên**: ALOHA, S-ALOHA, CSMA, CSMA/CD. **CSMA/CD → Ethernet**, **CSMA/CA → 802.11 (WiFi)**.
- **Luân phiên**: polling, token passing → Bluetooth, FDDI, Token ring.

---

## 7. Địa chỉ MAC và ARP

### 7.1 Địa chỉ MAC
| | Địa chỉ IP | Địa chỉ MAC |
|---|---|---|
| Tầng | Mạng (3) | Liên kết (2) |
| Độ dài | **32 bit** (IPv4) | **48 bit** (6 byte) |
| Dùng để | Chuyển tiếp tầng 3, đi qua nhiều mạng | Chuyển frame **cục bộ** giữa các cổng nối vật lý (**cùng mạng IP**) |
| Ví dụ | 128.119.40.136 | **1A-2F-BB-76-09-AD** (hệ 16, mỗi ký tự 4 bit) |
| Ví như | **Địa chỉ nhà** (phụ thuộc vị trí) | **Số CMND/CCCD** (cố định) |
| Di động | Đổi mạng con → **phải đổi IP** | **Không đổi** khi chuyển LAN (portable) |
| Phân cấp | Có phân cấp | **Phẳng** (flat) |

- MAC được ghi trong **ROM của NIC**, đôi khi cài đặt bằng phần mềm.
- Phân bổ do **IEEE** quản lý: nhà sản xuất **mua một phần** không gian địa chỉ → đảm bảo **duy nhất toàn cầu**. (24 bit đầu là OUI của hãng *(bổ sung)*)
- Địa chỉ quảng bá MAC: **FF-FF-FF-FF-FF-FF**.
- Mỗi cổng (interface) trên LAN có **1 MAC 48 bit duy nhất** và **1 IP 32 bit**.

### 7.2 ARP (Address Resolution Protocol)
- Câu hỏi: **biết IP**, làm sao tìm **MAC** tương ứng? → ARP.
- **Bảng ARP**: mỗi nút IP (host, router) trên LAN có bảng ánh xạ `< địa chỉ IP; địa chỉ MAC; TTL >`.
  - **TTL**: thời gian sau đó dòng ánh xạ bị xóa (thường **20 phút**).

**Hoạt động (A muốn gửi cho B, cùng LAN, bảng ARP của A chưa có B):**
1. A gửi **ARP query quảng bá**, chứa IP của B, **MAC đích = FF-FF-FF-FF-FF-FF** → mọi nút trên LAN đều nhận.
2. B nhận, trả lời A bằng **ARP reply** (gửi **unicast** đến MAC của A) chứa MAC của B.
3. A lưu cặp (IP_B, MAC_B) vào bảng ARP (cache) đến khi hết TTL.

- ARP là **plug-and-play**: nút tự tạo bảng ARP, không cần quản trị viên. *(bổ sung)*
- ⚠️ ARP query: **broadcast**; ARP reply: **unicast**.
- ⚠️ ARP chỉ phân giải trong **cùng mạng con**. Gửi ra mạng khác thì ARP lấy **MAC của router (default gateway)**, không phải MAC của đích cuối.

### 7.3 Gửi datagram sang mạng con khác (A → B qua router R)
- A biết IP của B, IP của cổng R (default gateway, nhận từ **DHCP**), MAC của cổng R (qua **ARP**).

| Chặng | IP nguồn | IP đích | MAC nguồn | MAC đích |
|---|---|---|---|---|
| A → R | IP **A** | IP **B** | MAC **A** | MAC **cổng R phía A** |
| R → B | IP **A** | IP **B** | MAC **cổng R phía B** | MAC **B** |

- R nhận frame, bóc ra datagram chuyển lên tầng IP, tra bảng chuyển tiếp chọn cổng ra, đóng gói vào **frame mới** với MAC đích là MAC của B.
- ⚠️ **IP nguồn/đích giữ nguyên** suốt đường đi; **MAC nguồn/đích thay đổi ở mỗi chặng** (mỗi router).

---

## 8. Ethernet

- Công nghệ **LAN có dây thống trị**: là LAN đầu tiên dùng rộng rãi, đơn giản, rẻ, tốc độ **10 Mbps → 400 Gbps**.

### 8.1 Cấu trúc vật lý
| Bus (đến giữa thập niên 90) | Switch (ngày nay) |
|---|---|
| Cáp đồng trục, mọi nút **cùng một miền xung đột** | **Switch tầng 2** ở trung tâm |
| Nhiều nút truyền cùng lúc → xung đột | Mỗi kết nối chạy Ethernet riêng → các nút **không xung đột** |

### 8.2 Cấu trúc Ethernet frame
```
| Preamble | Dest MAC | Src MAC | Type | Data (payload) | CRC |
|  8 byte  |  6 byte  | 6 byte  | 2 B  |  46–1500 byte  | 4 B |
```
- **Preamble**: đồng bộ tốc độ đồng hồ bên gửi và nhận. **7 byte `10101010`** + **1 byte `10101011`** (SFD).
- **Địa chỉ đích, nguồn**: MAC **6 byte** mỗi trường.
  - Adapter nhận frame có MAC đích **khớp với mình** hoặc là **địa chỉ quảng bá** (ví dụ gói ARP) → chuyển dữ liệu lên tầng mạng. Ngược lại → **bỏ frame**.
- **Type**: giao thức tầng trên (chủ yếu **IP**; có thể Novell IPX, AppleTalk...) → dùng để **demultiplex** ở bên nhận.
- **CRC**: kiểm tra lỗi ở bên nhận, có lỗi → **bỏ frame**.
- Kích thước payload 46–1500 byte (MTU = 1500), CRC 4 byte. *(bổ sung)*

### 8.3 Đặc điểm dịch vụ
- **Không kết nối (connectionless)**: không bắt tay giữa NIC gửi và nhận.
- **Không tin cậy (unreliable)**: NIC nhận **không gửi ACK hay NAK**. Frame mất chỉ được khôi phục nếu tầng trên dùng rdt (ví dụ **TCP**), nếu không thì mất luôn.
- Giao thức MAC: **unslotted CSMA/CD với binary backoff**.

### 8.4 Chuẩn 802.3
- Nhiều chuẩn Ethernet: **chung giao thức MAC và định dạng frame**, khác nhau ở:
  - **Tốc độ**: 2 Mbps, 10 Mbps, 100 Mbps, 1 Gbps, 10 Gbps, 40 Gbps...
  - **Môi trường vật lý**: cáp quang (100BASE-FX, SX, BX), cáp đồng xoắn đôi (100BASE-TX, T2, T4).

---

## 9. Switch (bộ chuyển mạch)

### 9.1 Đặc điểm
- **Thiết bị tầng liên kết**, vai trò tích cực:
  - **Lưu trữ và chuyển tiếp** (store-and-forward) frame.
  - Kiểm tra **MAC đích** của frame, chuyển tiếp **có chọn lọc** ra một hoặc nhiều cổng.
- **Trong suốt (transparent)**: host **không biết** có switch.
- **Plug-and-play, tự học**: không cần cấu hình.

### 9.2 Nhiều kết nối đồng thời
- Host nối **trực tiếp** với switch; switch có **bộ đệm** gói tin.
- Mỗi liên kết là **một miền xung đột riêng** → **không xung đột, full-duplex**.
- A→A' và B→B' truyền **đồng thời** được. ⚠️ Nhưng A→A' và C→A' **không** đồng thời được (cùng cổng ra).

### 9.3 Bảng chuyển tiếp (switch table) và tự học
- Mỗi mục: **(địa chỉ MAC của host, cổng switch nối tới host, TTL/nhãn thời gian)**.
- **Tự học**: khi nhận frame, switch ghi lại **MAC nguồn + cổng vào** vào bảng.
- ⚠️ Switch học từ **MAC nguồn**, tra bảng bằng **MAC đích**.

**Thuật toán lọc/chuyển tiếp khi nhận frame:**
1. Ghi lại cổng vào và MAC nguồn.
2. Tra bảng chuyển tiếp bằng **MAC đích**.
3. Nếu **có** mục cho MAC đích:
   - Đích **cùng phân đoạn (cùng cổng)** với frame đến → **bỏ frame (filter)**.
   - Ngược lại → **chuyển tiếp** ra cổng ghi trong bảng.
4. Nếu **không có** → **flood**: gửi ra **mọi cổng trừ cổng nhận vào**.

**Ví dụ:** bảng trống, A (cổng 1) gửi cho A' (cổng 4):
- Học (A, 1). A' chưa biết → flood ra cổng 2–6.
- A' trả lời A: học (A', 4). A đã biết → gửi **chọn lọc** ra cổng 1.

- **Nhiều switch nối nhau**: vẫn hoạt động bằng **tự học** y như một switch.

### 9.4 Switch và Router
| | Router | Switch |
|---|---|---|
| Tầng | **Mạng (3)**, kiểm tra header tầng mạng | **Liên kết (2)**, kiểm tra header tầng liên kết |
| Cơ chế | Store-and-forward | Store-and-forward |
| Bảng chuyển tiếp | Tính bằng **thuật toán định tuyến**, dùng **địa chỉ IP** | Tạo bằng **flooding, tự học**, dùng **địa chỉ MAC** |
| Chồng giao thức | network + link + physical | link + physical |

- Miền xung đột / miền quảng bá *(bổ sung)*:

| Thiết bị | Tách miền xung đột? | Tách miền quảng bá? |
|---|---|---|
| Hub (tầng 1) | Không | Không |
| Switch (tầng 2) | **Có** (mỗi cổng 1 miền) | **Không** (trừ khi dùng VLAN) |
| Router (tầng 3) | Có | **Có** (mỗi cổng 1 miền) |

---

## 10. VLAN (Virtual LAN)

### 10.1 Nhu cầu
- LAN lớn là **một miền quảng bá duy nhất**: mọi lưu lượng broadcast tầng 2 (**ARP, DHCP, MAC chưa biết**) phải đi qua **toàn bộ LAN** → vấn đề **hiệu quả, bảo mật, quyền riêng tư**.
- Vấn đề quản trị: người dùng phòng CS chuyển sang khu EE, cắm vào switch của EE nhưng vẫn muốn **thuộc mạng logic** của CS.

### 10.2 Port-based VLAN
- Switch hỗ trợ cấu hình để tạo **nhiều LAN ảo trên một LAN vật lý**: nhóm các cổng lại (qua phần mềm quản lý switch) → **1 switch vật lý thành nhiều switch ảo**.
  - Ví dụ: cổng 1–8 là VLAN EE, cổng 9–15 là VLAN CS.
- **Cách ly lưu lượng**: frame đến/từ cổng 1–8 **chỉ đến được cổng 1–8**.
  - Cũng có thể xác định VLAN theo **MAC của đầu cuối** thay vì theo cổng.
- **Thành viên động**: cổng có thể gán động giữa các VLAN.
- ⚠️ **Chuyển tiếp giữa các VLAN** phải qua **định tuyến** (router), giống như hai switch riêng biệt. Thực tế hãng bán thiết bị gộp **switch + router** (switch tầng 3).

### 10.3 VLAN trên nhiều switch: Trunk port
- **Trunk port**: mang frame của **nhiều VLAN** giữa các switch vật lý.
- Frame đi qua trunk **không thể là frame 802.1 chuẩn**, vì phải mang **VLAN ID** để biết thuộc VLAN nào.
- Giao thức **802.1Q** **thêm/xóa** các trường bổ sung vào header frame khi đi qua cổng trunk.

### 10.4 Định dạng frame 802.1Q
```
| Preamble | Dest MAC | Src MAC | TPID (0x8100) | TCI | Type | Data | CRC (tính lại) |
                                 └── 2 byte ──┘ └ 2 byte ┘
```
- Chèn thêm **4 byte** (tag) sau địa chỉ nguồn:
  - **Tag Protocol Identifier**: 2 byte, giá trị **81-00**.
  - **Tag Control Information**: **VLAN ID 12 bit** + **priority 3 bit** (giống IP TOS).
- **CRC phải tính lại** vì frame thay đổi.
- VLAN ID 12 bit → tối đa **4096** VLAN (thực tế dùng 1–4094). *(bổ sung)*

---

## 11. Tổng hợp: Ngữ cảnh một yêu cầu web

**Kịch bản:** sinh viên cắm laptop vào mạng UIT (68.80.2.0/24), truy cập **www.google.com** (64.233.169.105).

### Bước 1: Kết nối mạng – DHCP
- Laptop cần **IP của mình, IP default gateway, IP DNS server** → dùng **DHCP**.
- Đóng gói: **DHCP → UDP → IP → Ethernet 802.3**.
- Gửi **broadcast Ethernet** (MAC đích **FF-FF-FF-FF-FF-FF**), router chạy DHCP server nhận, bóc dần Ethernet → IP → UDP → DHCP.
- DHCP server tạo **DHCP ACK** chứa: IP cấp cho client, IP default gateway, tên và IP DNS server.
- Frame trả về được **switch** chuyển tiếp (switch đã tự học vị trí client) đến laptop.

### Bước 2: ARP (trước DNS và HTTP)
- Cần IP của www.google.com → tạo **truy vấn DNS** (DNS → UDP → IP → Eth).
- Để gửi frame tới default gateway cần **MAC của gateway** → **ARP**.
- **ARP request** broadcast → router trả **ARP reply** chứa MAC cổng gateway.
- Client giờ gửi được frame chứa truy vấn DNS.

### Bước 3: DNS
- Datagram chứa truy vấn DNS đi qua switch LAN → default gateway.
- Được chuyển từ mạng UIT vào mạng ISP (Viettel/FPT), **định tuyến** (bảng tạo bởi **RIP, OSPF, IS-IS và/hoặc BGP**) đến DNS server.
- DNS server bóc tin, trả lời client **IP của www.google.com**.

### Bước 4: Kết nối TCP
- Client mở **TCP socket** tới web server.
- **SYN** (bước 1 bắt tay 3 bước) được định tuyến đến server → server trả **SYNACK** (bước 2) → client gửi **ACK** → **kết nối TCP được thiết lập**.

### Bước 5: HTTP request/response
- **HTTP request** gửi vào TCP socket, datagram chứa request được định tuyến tới www.google.com.
- Server trả **HTTP response** (chứa trang web), định tuyến về client.
- Trang web hiển thị trên laptop. 🎉

**Thứ tự giao thức:** **DHCP → ARP → DNS → TCP (3-way handshake) → HTTP**

| Giao thức | Tầng | Vận chuyển | Kiểu gửi |
|---|---|---|---|
| DHCP | Ứng dụng | UDP | Broadcast |
| ARP | Liên kết (2.5) | Đóng gói thẳng vào Ethernet | Request broadcast, reply unicast |
| DNS | Ứng dụng | UDP (port 53) | Unicast |
| HTTP | Ứng dụng | TCP (port 80) | Unicast |

---

## 12. Tổng hợp các điểm ⚠️ hay nhầm

1. Gói tin tầng liên kết là **frame**; địa chỉ MAC **48 bit**, IP **32 bit**.
2. Tầng liên kết triển khai trong **NIC**, gồm cả **tầng liên kết + vật lý**.
3. Parity 1 chiều chỉ **phát hiện** lỗi 1 bit; parity 2 chiều **phát hiện và sửa** lỗi 1 bit.
4. CRC: **R = dư(D·2^r / G)**, G dài **r+1** bit, phép chia **XOR**. Ethernet và WiFi dùng CRC.
5. Hiệu suất: **Pure ALOHA 18%**, **Slotted ALOHA 37%** (1/e).
6. CSMA **vẫn có xung đột** do trễ lan truyền.
7. Backoff: lần xung đột thứ m chọn **K ∈ {0..2^m−1}**, chờ **K×512 bit-time**.
8. **CSMA/CD → Ethernet** (có dây); **CSMA/CA → WiFi 802.11** (không dây).
9. Phân hoạch kênh tốt khi **tải cao**; ngẫu nhiên tốt khi **tải thấp**; luân phiên kết hợp cả hai.
10. Polling: điểm lỗi là **nút chủ**; Token: điểm lỗi là **token**.
11. ARP query **broadcast (FF-FF-FF-FF-FF-FF)**, reply **unicast**; TTL bảng ARP ~**20 phút**.
12. Qua router: **IP giữ nguyên**, **MAC đổi theo từng chặng**.
13. Ethernet **không kết nối, không tin cậy** (không ACK/NAK), dùng **unslotted CSMA/CD + binary backoff**.
14. Preamble: **7 byte 10101010 + 1 byte 10101011**; Ethernet frame bị lỗi CRC thì **bỏ**.
15. Switch học bằng **MAC nguồn**, chuyển tiếp bằng **MAC đích**; không biết đích → **flood** (trừ cổng vào); đích cùng cổng vào → **bỏ**.
16. Switch **trong suốt, plug-and-play**; router dùng thuật toán định tuyến và IP.
17. Giữa các VLAN phải đi qua **router (định tuyến)**.
18. 802.1Q thêm **4 byte**: TPID **0x8100** + VLAN ID **12 bit** + priority **3 bit**; **CRC tính lại**.
19. Thứ tự yêu cầu web: **DHCP → ARP → DNS → TCP → HTTP**.

## 13. Cách làm các dạng bài tập
### Đếm miền quảng bá

Số miền quảng bá = số cổng router đang nối vào mạng, nếu không có VLAN và mỗi cổng router nối vào một mạng riêng.

Cách nhìn hình: xóa router đi, hình còn bao nhiêu cụm rời nhau thì có bấy nhiêu miền quảng bá.

Hai router nối trực tiếp với nhau: đoạn dây giữa chúng cũng là 1 miền quảng bá.
Không có router: mỗi cụm nối liền nhau là 1 miền.
Switch có chia VLAN: mỗi VLAN là 1 miền quảng bá.

### Đếm miền đụng độ

Số miền đụng độ = số đoạn dây, trong đó hub và mọi dây cắm vào nó gộp lại thành 1.

Khoanh mỗi hub cùng tất cả dây nối vào nó: 1 miền. Các hub nối trực tiếp với nhau vẫn chung 1 miền.
Đếm các dây còn lại (switch–host, switch–switch, switch–router, router–router, router–host): mỗi dây 1 miền.
Cộng lại.
