# Tổng hợp Chương 3 – Tầng Vận chuyển (IT005 – UIT)

> Tóm tắt từ slide "Chương 3 - Tầng vận chuyển" (Kurose & Ross, 8th ed.) và các đề giữa kỳ 2019–2025.
> **Phạm vi: đến hết phần quản lý kết nối TCP. Không gồm điều khiển tắc nghẽn** (đề giữa kỳ 2025 ghi rõ chưa thi phần này).
> Phần ⚠️ là bẫy hay gặp trong đề.

---

## 1. Dịch vụ tầng vận chuyển

- Cung cấp **truyền thông luận lý (logical communication) giữa các tiến trình** chạy trên các host khác nhau. Tầng mạng thì truyền giữa các **host**.
- Giao thức vận chuyển chỉ chạy ở **hệ thống đầu cuối**:
  - Bên gửi: chia message thành các **segment**, thêm header, chuyển xuống tầng mạng.
  - Bên nhận: kiểm tra header, ghép segment lại thành message, chuyển lên ứng dụng qua socket.
- Hai giao thức chính:

| | TCP | UDP |
|---|---|---|
| Độ tin cậy | Tin cậy, **đúng thứ tự** | Không tin cậy, có thể mất hoặc sai thứ tự |
| Kết nối | **Hướng kết nối** (bắt tay 3 bước) | **Không kết nối**, mỗi segment xử lý độc lập |
| Điều khiển luồng | Có | Không |
| Điều khiển tắc nghẽn | Có | Không |
| Header | **20 byte** (tối thiểu) | **8 byte** |
| Không đảm bảo | **Độ trễ, băng thông/thông lượng tối thiểu** | Độ trễ, băng thông |

- ⚠️ Câu "giao thức tầng vận chuyển **không** cung cấp dịch vụ nào" thì đáp án là **đảm bảo độ trễ** hoặc **đảm bảo thông lượng tối thiểu**. Checksum, multiplexing và demultiplexing đều **có**.

---

## 2. Multiplexing và demultiplexing

- **Multiplexing (bên gửi)**: nhận dữ liệu từ nhiều socket và thêm header vận chuyển (có port nguồn, port đích).
- **Demultiplexing (bên nhận)**: dùng thông tin trong header để chuyển segment đến **đúng socket**.
- Mỗi IP datagram có IP nguồn và IP đích, chở 1 segment. Segment có **port nguồn** và **port đích** (mỗi trường 16 bit, nằm ở đầu header). Host dùng **IP + port** để tìm socket.

| | UDP (không kết nối) | TCP (hướng kết nối) |
|---|---|---|
| Socket được xác định bởi | **IP đích + port đích** | **4 thông tin: IP nguồn, port nguồn, IP đích, port đích** |
| Hệ quả | Các segment từ nguồn khác nhau nhưng cùng port đích đều đến **cùng một socket** | Server có **nhiều socket** cùng port 80, mỗi socket ứng với một client |

- ⚠️ Đáp án đề 2024 câu 30 ghi "UDP socket xác định bởi IP nguồn, IP đích". Theo slide thì UDP demux dựa vào **IP đích và port đích**.
- Multiplexing/demultiplexing có ở **tất cả các tầng**, không riêng tầng vận chuyển.

---

## 3. UDP (User Datagram Protocol)

### 3.1 Đặc điểm
- Dịch vụ **"best-effort"**: segment có thể **mất** hoặc **đến sai thứ tự**.
- **Không kết nối**: không bắt tay, mỗi segment xử lý độc lập.
- Vì sao vẫn dùng UDP:
  - Không mất thời gian thiết lập kết nối, nên ít trễ.
  - Đơn giản, không lưu trạng thái kết nối.
  - Header nhỏ.
  - Không bị điều khiển tắc nghẽn kìm lại, gửi nhanh nhất có thể.
- Ứng dụng dùng UDP: **streaming đa phương tiện** (chịu mất mát, cần tốc độ), **DNS, SNMP, HTTP/3**.
  - Nếu cần tin cậy trên UDP (như HTTP/3) thì phải thêm cơ chế tin cậy và điều khiển tắc nghẽn ở **tầng ứng dụng**.

### 3.2 Header UDP: 8 byte, gồm 4 trường, mỗi trường 16 bit
```
 0          16          32
+-----------+-----------+
| src port  | dest port |   byte 1–2 | byte 3–4
+-----------+-----------+
|  length   | checksum  |   byte 5–6 | byte 7–8
+-----------+-----------+
|   data (payload)...   |   bắt đầu từ byte thứ 9
```
- **length = độ dài cả segment (header 8 byte + data)**, tính bằng byte.
  - Dữ liệu 1000 byte thì Length = **1008**.
  - Length = 150 thì dữ liệu thực sự là **142** byte.
- Dữ liệu bắt đầu từ **byte thứ 9**. Port nguồn ở byte 1–2, port đích ở byte 3–4.
- **Checksum dài 16 bit**. ⚠️ Đáp án đề 2023 câu 40 ghi 8 bit, nhưng thực tế là 16 bit.
- UDP **không có** Sequence Number và ACK. Hai trường này chỉ có ở TCP.

### 3.3 Internet checksum
- **Mục tiêu**: phát hiện lỗi bit trong khi truyền. Checksum chỉ **phát hiện** lỗi, **không sửa** được.
- **Bên gửi**: chia segment (kể cả header) thành các từ 16 bit, cộng tất cả lại theo **tổng bù 1**, rồi đặt kết quả vào trường checksum.
- **Bên nhận**: tính lại rồi so sánh. Khác nhau nghĩa là có lỗi. Giống nhau nghĩa là **không phát hiện** lỗi, chưa chắc đã không có lỗi.
- **Cách tính**:
  1. Cộng các chuỗi 16 bit.
  2. Nếu tổng ra **17 bit**, lấy bit nhớ ngoài cùng bên trái **cộng vòng (wraparound)** vào bit cuối.
  3. **Đảo tất cả các bit** (bù 1) để ra checksum.
- **Ví dụ trong slide (có nhớ)**:
```
  1110 0110 0110 0110
+ 1101 0101 0101 0101
= 1 1011 1011 1011 1011   ← 17 bit, đem bit 1 cộng vòng
= 1011 1011 1011 1100     (sum)
→ 0100 0100 0100 0011     (checksum = đảo bit)
```
- **Đề 2024 câu 42 (không có nhớ)**: 10101100 01010001 + 01001001 11001100 = 11110110 00011101, đảo bit được **00001001 11100010**.
- **Đề 2025 câu 5**: 0100 1100 0110 1110 + 1010 0101 0110 0001 = 1111 0001 1100 1111, đảo bit được **0000 1110 0011 0000**.
- **Điểm yếu**: nếu 2 bit ở cùng vị trí trong hai từ khác nhau bị đảo ngược chiều nhau, tổng không đổi nên **không phát hiện** được lỗi.

---

## 4. Nguyên lý truyền dữ liệu tin cậy (RDT)

### 4.1 Giao diện
| Hàm | Ai gọi | Tác dụng |
|---|---|---|
| `rdt_send()` | Tầng trên (ứng dụng) | Đưa dữ liệu xuống để gửi |
| `udt_send()` | rdt | Gửi gói lên **kênh không tin cậy** |
| `rdt_rcv()` | Khi gói đến bên nhận | Nhận gói từ kênh |
| `deliver_data()` | rdt | Chuyển dữ liệu lên tầng trên |

- Dùng **FSM** (máy trạng thái hữu hạn) để mô tả bên gửi và bên nhận. Chỉ xét truyền **một chiều**.
- Độ phức tạp của RDT phụ thuộc vào kênh bên dưới có thể **mất, hỏng hay đảo thứ tự** dữ liệu.
- ⚠️ Giao thức truyền tin cậy dùng trên **kênh không tin cậy** (đề 2024 câu 29).

### 4.2 Các phiên bản (bảng quan trọng nhất)
| Phiên bản | Giả định về kênh / vấn đề | Cơ chế thêm vào |
|---|---|---|
| **rdt1.0** | Kênh **hoàn toàn tin cậy** | Không cần gì: gửi là tới |
| **rdt2.0** | Kênh có thể **đảo bit (lỗi bit)** | **Checksum** để phát hiện lỗi, **ACK/NAK** phản hồi, **gửi lại** khi nhận NAK. Đây là kiểu stop-and-wait |
| **rdt2.1** | ACK/NAK **cũng có thể bị lỗi** | **Đánh số thứ tự gói {0,1}**: bên gửi gửi lại khi ACK/NAK hỏng, bên nhận nhờ số thứ tự **phát hiện gói trùng** và bỏ đi |
| **rdt2.2** | Như 2.1 nhưng **không dùng NAK** | Bên nhận gửi **ACK cho gói cuối cùng nhận đúng** (kèm số thứ tự). **ACK trùng** ở bên gửi có tác dụng như NAK, tức là gửi lại |
| **rdt3.0** | Kênh có thể **mất gói** (cả dữ liệu lẫn ACK) | **Timer (bộ định thời)**: chờ ACK trong khoảng thời gian "hợp lý", hết giờ thì gửi lại. Gói bị trùng do gửi lại thì số thứ tự xử lý |

- **rdt3.0 cần đủ 5 cơ chế: checksum, số thứ tự, ACK, truyền lại, timer** (đề 2020 câu 27).
- Phiên bản **gửi lại khi không nhận được ACK sau thời gian chờ** là **rdt3.0**.
- Phiên bản xử lý được việc **mất ACK** là **rdt3.0**.
- Phiên bản đầu tiên **cung cấp truyền tin cậy trên kênh có lỗi và mất gói** cũng là **rdt3.0**.
- ⚠️ rdt2.0 có lỗ hổng nghiêm trọng: nếu ACK/NAK bị hỏng, bên gửi không biết bên nhận đã nhận được gói hay chưa. Gửi lại thì có thể sinh **gói trùng**. rdt2.1 sửa lỗi này bằng số thứ tự.

### 4.3 Bốn tình huống của rdt3.0 (đề hay cho hình và hỏi tên)
| Tình huống | Diễn biến |
|---|---|
| (a) Không mất mát | pkt0 → ack0 → pkt1 → ack1… |
| (b) **Mất gói dữ liệu** | pkt1 mất, bên gửi hết **timeout** rồi gửi lại pkt1 |
| (c) **Mất ACK** | ack1 mất, timeout, gửi lại pkt1, bên nhận **phát hiện trùng** và gửi lại ack1 |
| (d) **Timeout quá sớm / ACK bị trễ** | ACK đến muộn sau timeout nên bên gửi gửi lại. Bên nhận phát hiện trùng. Bên gửi nhận ack trùng thì bỏ qua |

- ⚠️ Hình có "Gửi pkt1, **X loss** trên đường đi của pkt1, timeout, gửi lại pkt1" thì đó là **mất gói dữ liệu** của rdt3.0.

### 4.4 Hiệu suất stop-and-wait và pipelining
- **U_sender** là tỉ lệ thời gian bên gửi thực sự bận truyền:

**U_sender = (L/R) / (RTT + L/R)**

- **Ví dụ trong slide**: R = 1 Gbps, L = 8000 bit, RTT = 30 ms.
  - L/R = 8000 / 10⁹ = 8 µs = 0.008 ms.
  - U = 0.008 / 30.008 ≈ **0.00027**. Hiệu suất rất kém: giao thức kìm hãm năng lực của đường truyền.
- **Pipelining**: gửi nhiều gói liên tiếp mà không chờ ACK. Cần dải số thứ tự lớn hơn và bộ đệm ở bên gửi và/hoặc bên nhận.
  - Gửi n gói mỗi lượt thì **U = n·(L/R) / (RTT + L/R)**. Với 3 gói, U = 0.024/30.008 ≈ **0.00081**, tăng gấp 3.

---

## 5. Go-Back-N và Selective Repeat

### 5.1 Go-Back-N (GBN)
**Bên gửi**:
- Gửi tối đa **N** gói liên tiếp chưa được ACK. N là kích thước **cửa sổ** (window).
- Số thứ tự k bit nằm trong header gói.
- **ACK(n) là ACK tích lũy (cumulative)**: xác nhận **tất cả** các gói đến n.
- Chỉ có **một timer**, cho **gói cũ nhất chưa được ACK**.
- **timeout(n)**: gửi lại **gói n và tất cả các gói sau nó** trong cửa sổ. Đây là ý nghĩa của "Go back N".

**Bên nhận**:
- Chỉ nhận gói **đúng thứ tự**. Gửi ACK cho gói đúng thứ tự có số thứ tự **cao nhất**.
- Gói đến **sai thứ tự** thì **hủy** (hoặc đệm, tùy cách cài đặt) và **gửi lại ACK** của gói đúng thứ tự cao nhất (ACK trùng).

**Ví dụ trong slide** (N = 4, pkt2 bị mất):
```
Gửi pkt0..3            Nhận pkt0 → ack0, pkt1 → ack1
                       Nhận pkt3 → hủy, gửi lại ack1
Nhận ack0 → gửi pkt4   Nhận pkt4 → hủy, ack1
Nhận ack1 → gửi pkt5   Nhận pkt5 → hủy, ack1
Bỏ qua ack1 trùng
pkt2 TIMEOUT → gửi lại pkt2, 3, 4, 5
```

**Các tình huống trong đề**:
- Gửi 0, 1, 2. Bên nhận nhận đủ và gửi 3 ACK, nhưng bên gửi **chỉ nhận ACK(0)** (ACK1, ACK2 mất). Kết quả: **chờ timeout rồi gửi lại gói 1 và 2**.
- **Mất ACK1 nhưng nhận được ACK2**: vì ACK tích lũy, ACK2 xác nhận luôn gói 1. Bên gửi **tiếp tục gửi gói mới**, không cần gửi lại.
- Khi một gói bị mất, bên nhận **bỏ qua các gói đến sau** gói bị mất và **gửi ACK lặp lại** cho gói cuối cùng nhận đúng.

### 5.2 Selective Repeat (SR)
- Bên nhận **ACK riêng từng gói** nhận đúng và **đệm (buffer) các gói đến sai thứ tự**.
- Bên gửi có **timer cho từng gói**. Hết giờ thì **chỉ gửi lại gói đó**.
- Bên gửi cũng có cửa sổ N gói, giới hạn số gói đã gửi mà chưa được ACK.
- **Ví dụ** (N = 4, pkt2 mất): bên nhận đệm pkt3, 4, 5 và gửi ack3, ack4, ack5. Khi pkt2 timeout, bên gửi **chỉ gửi lại pkt2**. Bên nhận nhận pkt2 rồi **chuyển lên tầng trên cả 2, 3, 4, 5**.

### 5.3 So sánh
| | Go-Back-N | Selective Repeat |
|---|---|---|
| ACK | **Tích lũy** (cumulative) | **Riêng từng gói** |
| Bên nhận gặp gói sai thứ tự | **Hủy**, gửi lại ACK cũ | **Đệm lại** |
| Timer | **Một** (gói cũ nhất) | **Mỗi gói một timer** |
| Khi timeout | Gửi lại **gói đó và mọi gói sau** | **Chỉ gửi lại gói đó** |

Câu ghép trong đề 2025: "ACK tuần tự, gửi lại toàn bộ từ gói bị mất" là **Go-Back-N**. "ACK độc lập từng gói, lưu đệm out-of-order" là **Selective Repeat**. "Dùng số thứ tự 0-1, stop-and-wait" là **rdt3.0**.

---

## 6. TCP: tổng quan và cấu trúc segment

### 6.1 Đặc điểm (RFC 793, 1122, 2018, 5681, 7323)
- **Point-to-point**: 1 bên gửi, 1 bên nhận.
- **Luồng byte tin cậy, đúng thứ tự**. Không có ranh giới giữa các message.
- **ACK tích lũy**.
- **Pipelining**: kích thước cửa sổ do điều khiển luồng và điều khiển tắc nghẽn quyết định.
- **Full duplex**: dữ liệu đi hai chiều trên cùng một kết nối.
- **MSS** (Maximum Segment Size): lượng **dữ liệu ứng dụng tối đa** trong một segment.
  - ⚠️ Câu "lượng dữ liệu lớn nhất một segment chứa được bị giới hạn bởi" thì đáp án là **MSS**, không phải MTU.
- **Hướng kết nối**: bắt tay trước khi trao đổi dữ liệu.
- **Có điều khiển luồng**: bên gửi không gửi quá khả năng của bên nhận.

### 6.2 Cấu trúc segment (32 bit mỗi hàng)
```
| source port # (16)        | dest port # (16)          |
| sequence number (32)                                  |
| acknowledgement number (32)                           |
| head len | not used | C E U A P R S F | receive window |
| checksum (16)             | Urg data pointer (16)     |
| options (độ dài thay đổi)                             |
| application data (độ dài thay đổi)                    |
```
- **Sequence number**: số thứ tự của **byte đầu tiên** trong phần dữ liệu của segment. Đếm theo **byte**, không đếm theo segment.
- **Acknowledgement number**: số thứ tự của **byte tiếp theo mà bên nhận đang chờ**. Bit **A** báo đây là ACK.
- **Head len**: độ dài header TCP.
- **Các cờ**:
  - **C, E**: thông báo tắc nghẽn.
  - **U**: có dữ liệu khẩn.
  - **A**: ACK hợp lệ.
  - **P**: push.
  - **R, S, F** (RST, SYN, FIN): quản lý kết nối.
- **Receive window**: số **byte** bên nhận còn có thể nhận thêm. Dùng cho **điều khiển luồng**.
- **Checksum**: Internet checksum, giống của UDP.
- **Header tối thiểu 20 byte**. Overhead của TCP + IP là 20 + 20 = 40 byte.

### 6.3 Sequence number và ACK
**Ví dụ chia message**: message 9000 byte, mỗi segment tối đa 2000 byte, ra 5 segment:

| Segment | Seq | Byte | ACK bên nhận gửi lại |
|---|---|---|---|
| 1 | 0 | 0–1999 | 2000 |
| 2 | 2000 | 2000–3999 | 4000 |
| 3 | 4000 | 4000–5999 | 6000 |
| 4 | 6000 | 6000–7999 | 8000 |
| 5 | 8000 | 8000–8999 (1000 byte) | 9000 |

**Quy tắc vàng**:
- **ACK = Seq + số byte dữ liệu** của segment vừa nhận đúng, tức byte tiếp theo cần nhận.
- **Seq của segment tiếp theo = ACK mà phía bên kia vừa gửi**.

**Ví dụ trong slide (hai chiều)**:
```
A → B: Seq=42, ACK=79, data 30B
B → A: Seq=79, ACK=72, data 50B    (72 = 42 + 30)
A → B: Seq=72, ACK=129              (129 = 79 + 50)
```

**Bài trong đề**:
- Wireshark: segment từ server có Seq = 1, data 305 byte. Bên nhận phản hồi **ACK = 306**.
- A gửi Seq=20, ACK=50, data 20 byte. B trả Seq=50, ACK=40, data 30 byte. Segment tiếp theo của A là **Seq = 40, ACK = 80**.
- GBN/TCP: pkt0 có seq = 100, mỗi gói 500 byte. ACK của 3 gói lần lượt là **600, 1100, 1600**.
- B gửi segment có Seq=1000, **ACK=2000, Window=4000**. Nghĩa là A có thể gửi tối đa **4000 byte** tiếp theo, **bắt đầu từ byte 2000**.

### 6.4 Bên gửi TCP (tinh giản): 3 sự kiện
1. **Nhận dữ liệu từ ứng dụng**: tạo segment với seq là số thứ tự byte đầu tiên. Nếu timer chưa chạy thì bật timer cho **segment cũ nhất chưa được ACK**.
2. **Timeout**: gửi lại segment bị timeout, khởi động lại timer.
3. **Nhận ACK**: nếu ACK xác nhận các segment chưa được ACK thì cập nhật trạng thái, rồi chạy lại timer nếu còn segment chưa được ACK.

### 6.5 Bên nhận TCP sinh ACK (RFC 5681)
| Sự kiện ở bên nhận | Hành động |
|---|---|
| Segment đúng thứ tự, mọi segment trước đã được ACK | **ACK trì hoãn**: chờ segment kế tiếp tối đa **500 ms**, không có thì mới ACK |
| Segment đúng thứ tự, đang có **1 segment chưa ACK** | Gửi ngay **1 ACK tích lũy** cho cả 2 segment |
| Segment **sai thứ tự** (seq cao hơn mong đợi, tức có khoảng trống) | Gửi ngay **ACK trùng**, chỉ ra byte đang chờ |
| Segment lấp vào khoảng trống | ACK ngay nếu segment lấp vào đầu khoảng trống |

### 6.6 Các tình huống truyền lại
- **Mất ACK**: A gửi Seq=92 (8 byte). ACK=100 bị mất. Timeout, A gửi lại Seq=92. B nhận được gói trùng và vẫn gửi ACK=100.
- **Timeout quá sớm**: A gửi Seq=92 (8 byte) và Seq=100 (20 byte). ACK=100 và ACK=120 đến **sau** timeout, nên A gửi lại Seq=92. B đã có đủ đến byte 119, nên trả **ACK=120** (tích lũy).
  - ⚠️ Đề 2020 câu 18: gói Seq=92 gửi lại, khi B nhận thì ACK = **120**, không phải 100.
- **ACK tích lũy cứu ACK bị mất**: ACK=100 mất nhưng ACK=120 đến trước timeout. A biết cả hai segment đã tới nên **không gửi lại**.
- **Truyền lại nhanh (fast retransmit)**: bên gửi nhận **3 ACK trùng** cho cùng một byte, tức 3 segment phía sau đã đến nhưng một segment bị thiếu. Bên gửi **gửi lại ngay segment đó mà không chờ timeout**.

---

## 7. Điều khiển luồng (flow control)

- **Vấn đề**: tầng mạng đưa dữ liệu vào bộ đệm socket nhanh hơn tốc độ ứng dụng đọc ra, làm **tràn bộ đệm bên nhận**.
- **Giải pháp**: **bên nhận kiểm soát bên gửi**.
  - Bên nhận báo khoảng trống còn lại trong bộ đệm qua trường **rwnd (receive window)** trong header TCP.
  - Bên gửi giới hạn số byte đã gửi mà chưa được ACK **không vượt quá rwnd**.
- **rwnd = RcvBuffer − lượng dữ liệu đang nằm trong bộ đệm** (chưa được ứng dụng đọc).
- ⚠️ Trường Window Size cho biết **số byte bên nhận còn nhận thêm được** mà không tràn bộ đệm. Nó **không** dùng để đổi thứ tự gói, không phải độ dài dữ liệu, không phải số kết nối.
- ⚠️ Điều khiển **luồng** là bảo vệ **bên nhận**. Điều khiển **tắc nghẽn** là bảo vệ **mạng**. Không được nhầm hai khái niệm này.

---

## 8. Quản lý kết nối TCP

### 8.1 Bắt tay 3 bước (3-way handshake)
Mục đích: **thiết lập và xác nhận kết nối TCP hai chiều**. Hai bên đồng ý kết nối và thống nhất các thông số, như số thứ tự bắt đầu.

```
Client (chọn ISN x)                         Server (chọn ISN y)
LISTEN                                      LISTEN
  ── SYN: SYNbit=1, Seq=x ──────────────►                    (1)
SYNSENT                                     SYN RCVD
  ◄── SYNACK: SYNbit=1, Seq=y,
               ACKbit=1, ACKnum=x+1 ─────                    (2)
ESTAB
  ── ACK: ACKbit=1, ACKnum=y+1 ─────────►                    (3)
     (segment này có thể mang dữ liệu)       ESTAB
```

- Segment SYN có **Seq = ISN** (initial sequence number, số chọn ngẫu nhiên) và **SYN = 1**. ⚠️ Seq **không** luôn bằng 0.
- **SYN chiếm 1 số thứ tự**, nên ACK ở bước 2 là **x + 1**, ACK ở bước 3 là **y + 1**.
- Gói **SYN đầu tiên do client gửi**, không phải server.
- Bước 3 có thể chở dữ liệu từ client đến server.
- Nếu client không gửi ACK ở bước 3, server **chờ một thời gian rồi hủy kết nối (timeout)**.

### 8.2 Đóng kết nối
- Mỗi bên tự đóng phía của mình bằng cách gửi segment có **FIN = 1**. Bên nhận FIN phản hồi bằng **ACK**. ACK có thể gộp chung với FIN của chính nó.

```
Client                                     Server
ESTAB                                      ESTAB
clientSocket.close()
  ── FINbit=1, seq=x ──────────────►
FIN_WAIT_1   (không gửi thêm, vẫn nhận)    CLOSE_WAIT  (vẫn có thể gửi dữ liệu)
  ◄── ACKbit=1, ACKnum=x+1 ─────────
FIN_WAIT_2   (chờ server đóng)
  ◄── FINbit=1, seq=y ──────────────       LAST_ACK    (không gửi dữ liệu nữa)
TIMED_WAIT
  ── ACKbit=1, ACKnum=y+1 ─────────►       CLOSED
(chờ 2 × maximum segment lifetime)
CLOSED
```
- ⚠️ Máy A gửi FIN nhưng máy B **chưa gửi FIN**: A **vẫn còn nhận được dữ liệu** từ B. Kết nối mới đóng một chiều (half-close).

---

## 9. Bẫy và mẹo tổng hợp
- [ ] UDP header **8 byte**, 4 trường mỗi trường 16 bit. Length tính cả header. Data bắt đầu ở byte 9. **Không có Seq/ACK**.
- [ ] Checksum: cộng, cộng vòng bit nhớ, rồi **đảo bit**. Chỉ phát hiện lỗi, không sửa.
- [ ] RDT: 2.0 có ACK/NAK. 2.1 thêm số thứ tự 0/1. 2.2 bỏ NAK. 3.0 thêm **timer**, xử lý mất gói và mất ACK.
- [ ] Stop-and-wait: U = (L/R)/(RTT + L/R). Pipelining n gói thì nhân n.
- [ ] GBN: ACK tích lũy, 1 timer, timeout thì gửi lại **từ gói mất đến hết cửa sổ**. SR: ACK riêng, đệm gói, gửi lại **đúng gói mất**.
- [ ] TCP **Seq = byte đầu tiên**, **ACK = byte tiếp theo đang chờ** = Seq + số byte dữ liệu.
- [ ] SYN và FIN mỗi cái chiếm 1 số thứ tự, nên bắt tay có ACKnum = x+1 và y+1.
- [ ] 3 ACK trùng thì **fast retransmit**, không chờ timeout.
- [ ] Window size = rwnd = **số byte bên nhận còn nhận thêm được**.
- [ ] TCP không đảm bảo **độ trễ** và **thông lượng tối thiểu**.
- [ ] Lượng dữ liệu tối đa trong một segment là **MSS**.
- [ ] Ứng dụng cần nhanh và chịu được mất mát thì dùng **UDP**. Truyền file, web, email thì dùng **TCP**.
