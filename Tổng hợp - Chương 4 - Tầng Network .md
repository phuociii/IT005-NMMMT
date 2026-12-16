# Tổng hợp Chương 4 – Tầng Network (IT005 – UIT)

> Tóm tắt từ slide "Chương 4 - Tầng Network" (172 slide, Kurose & Ross, 8th ed.).
> Phạm vi: toàn bộ chương (4.1 → 4.7). Các đề trong project hiện chưa có câu chương 4, nên phần ⚠️ là các điểm dễ nhầm rút ra từ slide.
> Dòng có ghi *(bổ sung)* là kiến thức chuẩn không ghi rõ trong slide (do bản trích xuất mất hình), thêm vào để làm bài tập.

---

## 1. Tổng quan tầng Network

- Nhiệm vụ: chuyển **segment** từ host gửi đến host nhận.
  - Bên gửi: đóng gói segment thành **datagram**, đưa xuống tầng liên kết.
  - Bên nhận: lấy segment ra, chuyển lên tầng vận chuyển.
- Giao thức tầng mạng chạy trên **mọi host và mọi router** (khác tầng vận chuyển chỉ chạy ở đầu cuối).
- Router **kiểm tra header** của mọi datagram đi qua và chuyển datagram từ cổng vào sang cổng ra.

### 1.1 Hai chức năng chính
| | Forwarding (chuyển tiếp) | Routing (định tuyến) |
|---|---|---|
| Làm gì | Chuyển gói từ **cổng vào → cổng ra phù hợp** của một router | Xác định **tuyến đường** từ nguồn đến đích |
| Phạm vi | **Cục bộ**, trên từng router | **Toàn mạng** |
| Thuộc | **Data plane** (mức dữ liệu) | **Control plane** (mức điều khiển) |
| Tốc độ | **nano giây**, làm bằng phần cứng | **mili giây**, làm bằng phần mềm |
| Ví dụ đời thường | Đi qua một nút giao | Lên kế hoạch cả chuyến đi |

### 1.2 Hai cách tổ chức control plane
- **Truyền thống (per-router)**: mỗi router chạy một phần thuật toán định tuyến, các router trao đổi với nhau.
- **SDN (Software-Defined Networking)**: một **bộ điều khiển từ xa** (remote controller) tính toán rồi cài bảng chuyển tiếp xuống router thông qua các agent (CA).

### 1.3 Mô hình dịch vụ
| Kiến trúc | Mô hình | Băng thông | Không mất | Đúng thứ tự | Thời gian |
|---|---|---|---|---|---|
| **Internet** | **Best effort** | không | không | không | không |
| ATM | Tốc độ không đổi (CBR) | có (cố định) | có | có | có |
| ATM | Tốc độ khả dụng (ABR) | tối thiểu | không | có | không |
| Internet | Intserv (RFC 1633) | có | có | có | có |
| Internet | Diffserv (RFC 2475) | khả thi | khả thi | khả thi | không |

- ⚠️ Internet "nỗ lực tốt nhất" **không đảm bảo** gì: không đảm bảo tới đích, không đảm bảo thời gian hay thứ tự, không đảm bảo băng thông.

---

## 2. Mạng mạch ảo (VC) và mạng datagram

| | Mạch ảo (Virtual Circuit) | Datagram |
|---|---|---|
| Dịch vụ | **Hướng kết nối** ở tầng mạng | **Phi kết nối** ở tầng mạng |
| Thiết lập | Phải **thiết lập cuộc gọi** trước khi truyền | Không thiết lập |
| Gói mang | **Số hiệu VC** (VC number), không phải địa chỉ đích | **Địa chỉ host đích** |
| Router | **Giữ trạng thái** của từng kết nối đi qua | **Không giữ trạng thái** kết nối |
| Tài nguyên | Có thể **dành riêng** băng thông, bộ đệm → dịch vụ dự đoán được | Không dành riêng |
| Dùng ở | ATM, frame relay, X.25 | **Internet** |
| Triết lý | Xuất phát từ điện thoại: đầu cuối "ít thông minh", mạng lõi phức tạp | Đầu cuối "thông minh" (máy tính), mạng lõi đơn giản |

- Một VC gồm: (1) **đường đi** từ nguồn tới đích, (2) **số hiệu VC** cho từng liên kết trên đường, (3) các **mục trong bảng chuyển tiếp** của router dọc đường.
- ⚠️ Số hiệu VC **có thể thay đổi trên từng liên kết**. Bảng chuyển tiếp VC có 4 cột: cổng vào, VC# vào, cổng ra, VC# ra.
- Giao thức báo hiệu (signaling) VC: khởi tạo cuộc gọi → cuộc gọi đến → chấp nhận → kết nối → bắt đầu dữ liệu. **Không dùng trong Internet ngày nay**.
- Điểm chung với tầng vận chuyển: cũng có dịch vụ hướng kết nối / phi kết nối. Khác ở chỗ: dịch vụ là **host-to-host**, mạng **chỉ cung cấp một** trong hai loại, và được thực hiện **trong mạng lõi**.

---

## 3. Bên trong router

### 3.1 Kiến trúc
- **Routing processor** (control plane, phần mềm, ms): chạy RIP/OSPF/BGP hoặc giao tiếp với bộ điều khiển SDN.
- **Switching fabric** tốc độ cao (data plane, phần cứng, ns) nối **cổng vào** với **cổng ra**.

### 3.2 Cổng đầu vào
Line termination (tầng vật lý) → Link layer protocol (vd Ethernet) → **Lookup, forwarding, queueing**.
- **Chuyển mạch phi tập trung**: tra bảng chuyển tiếp ngay tại bộ nhớ cổng vào ("**match plus action**"), mục tiêu xử lý kịp **tốc độ đường truyền**.
- **Chuyển tiếp dựa trên đích** (truyền thống): chỉ xét **IP đích**.
- **Chuyển tiếp tổng quát**: xét **bất kỳ tập trường nào** trong header (nền tảng của SDN/OpenFlow).

### 3.3 Longest Prefix Matching (khớp tiền tố dài nhất)
Khi nhiều mục cùng khớp, chọn **mục có tiền tố dài nhất**.

Ví dụ trong slide *(số cổng bổ sung theo sách)*:
| Tiền tố đích | Cổng |
|---|---|
| 11001000 00010111 00010*** ******** | 0 |
| 11001000 00010111 00011000 ******** | 1 |
| 11001000 00010111 00011*** ******** | 2 |
| còn lại | 3 |

- `11001000 00010111 00010110 10100001` chỉ khớp mục 1 (21 bit) → **cổng 0**.
- `11001000 00010111 00011000 10101010` khớp cả mục 24 bit và mục 21 bit → chọn **24 bit** → **cổng 1**.
- Thực tế tra cứu bằng **TCAM** để ra kết quả trong 1 chu kỳ *(bổ sung)*.

### 3.4 Switching fabric: 3 loại
| Loại | Cách làm | Giới hạn |
|---|---|---|
| **Memory** | Router thế hệ đầu: CPU chép gói vào bộ nhớ rồi chép ra | **Băng thông bộ nhớ** (mỗi datagram qua bus 2 lần) |
| **Bus** | Gói đi thẳng từ bộ nhớ cổng vào → cổng ra qua **bus chung** | **Tranh chấp bus**, băng thông bus (vd Cisco 5600: 32 Gbps) |
| **Interconnection network** (crossbar, Clos, đa tầng) | Chuyển **song song**; chia datagram thành ô cố định, ghép lại ở đầu ra | Mở rộng tốt (Cisco CRS: 8 mặt phẳng, tới 100 Tbps) |

- Tốc độ fabric lý tưởng với N cổng tốc độ R là **N·R**.

### 3.5 Hàng đợi
- **Ở cổng vào**: xảy ra khi fabric chậm hơn tổng tốc độ cổng vào.
  - **HOL blocking (Head-of-the-Line)**: gói ở đầu hàng đợi bị kẹt (do tranh cổng ra) **chặn luôn các gói phía sau** dù cổng ra của chúng đang rảnh.
- **Ở cổng ra**: xảy ra khi gói từ fabric tới nhanh hơn tốc độ liên kết ra. Gây **trễ** và **mất gói do tràn bộ đệm**. Cần **chính sách loại bỏ** và **lập lịch**.
- **Bao nhiêu bộ đệm?**
  - RFC 3439: **B = RTT × C** (vd RTT 250 ms, C = 10 Gbps → 2,5 Gbit).
  - Với N luồng: **B = RTT × C / √N** *(căn bậc hai bị mất trong bản trích)*.
  - Quá nhiều bộ đệm → **tăng trễ** (bufferbloat), hại ứng dụng thời gian thực và làm TCP phản hồi chậm.

### 3.6 Quản lý bộ đệm và lập lịch
- **Drop**: drop ở cuối (bỏ gói vừa đến) hoặc drop theo **ưu tiên**.
- **Marking**: đánh dấu gói để báo tắc nghẽn (**ECN, RED**).
- **Lập lịch** (chọn gói gửi tiếp):
| Chính sách | Cách làm |
|---|---|
| **FCFS / FIFO** | Gửi theo thứ tự đến |
| **Priority** | Phân lớp; luôn gửi từ hàng đợi **ưu tiên cao nhất** còn gói; trong lớp dùng FCFS |
| **Round Robin** | Quét vòng các lớp, mỗi lượt gửi **1 gói hoàn chỉnh** từ mỗi lớp |
| **WFQ** (Weighted Fair Queuing) | RR tổng quát: lớp i được phần dịch vụ **wᵢ / Σwⱼ** → **đảm bảo băng thông tối thiểu** cho từng lớp |

- **Network neutrality**: vấn đề kỹ thuật (ISP phân bổ tài nguyên ra sao) + kinh tế xã hội + pháp lý; mỗi nước một quan điểm.

---

## 4. IP: Internet Protocol

Tầng mạng Internet gồm: **giao thức IP** (định dạng datagram, địa chỉ, quy ước xử lý gói), **giao thức định tuyến** (OSPF, BGP hoặc SDN controller) → bảng chuyển tiếp, và **ICMP** (báo lỗi, báo hiệu).

### 4.1 Định dạng IPv4 datagram (mỗi hàng 32 bit)
```
| ver | head len | type of service |        length (tổng, byte)       |
|      16-bit identifier            | flgs |   fragment offset         |
| time to live | upper layer        |        header checksum           |
|                     source IP address (32 bit)                       |
|                  destination IP address (32 bit)                     |
|                         options (nếu có)                             |
|                  payload (thường là segment TCP/UDP)                 |
```
- **Header tối thiểu 20 byte**. Overhead TCP + IP = 20 + 20 = **40 byte** (chưa tính tầng ứng dụng).
- **Độ dài tối đa 64 KB**, thường ≤ 1500 byte.
- **Type of service**: Diffserv (bit 0–5) + **ECN** (bit 6–7).
- **TTL**: số hop tối đa còn lại, **giảm 1 ở mỗi router**; về 0 thì bị huỷ.
- **Upper layer**: giao thức tầng trên (TCP = 6, UDP = 17 *(bổ sung)*).
- **Header checksum**: chỉ kiểm tra **header**, tính lại ở mỗi router (vì TTL đổi).

### 4.2 Phân mảnh và tổng hợp
- Mỗi liên kết có **MTU** (kích thước frame lớn nhất). Datagram lớn hơn MTU bị **phân mảnh** trong mạng.
- ⚠️ Chỉ **tổng hợp lại ở đích cuối**, không phải ở router.
- Dùng 3 trường: **ID** (giống nhau cho mọi mảnh), **flag** (MF = 1 nếu còn mảnh sau), **offset** (vị trí tính theo **đơn vị 8 byte**).

**Ví dụ slide**: datagram 4000 byte (20 header + 3980 data), MTU = 1500 → mỗi mảnh chở tối đa **1480 byte** data.
| Mảnh | length | ID | fragflag | offset |
|---|---|---|---|---|
| 1 | 1500 | x | 1 | 0 |
| 2 | 1500 | x | 1 | **185** (= 1480/8) |
| 3 | **1040** (1020 data + 20) | x | **0** | **370** |

Mẹo: data mỗi mảnh = MTU − 20, phải **chia hết cho 8** (trừ mảnh cuối); offset = byte bắt đầu / 8.

### 4.3 Địa chỉ IPv4, subnet, CIDR
- Địa chỉ IP **32 bit**, gắn với **interface** (không phải với host). Router có **nhiều** interface; host thường có 1–2 (Ethernet, WiFi).
- Ký hiệu thập phân có chấm: `223.1.1.1 = 11011111 00000001 00000001 00000001`.
- **Subnet**: các interface **tới được nhau mà không qua router**. Cách tìm: tách mọi interface khỏi host/router, mỗi "đảo" còn lại là một subnet.
  - ⚠️ Đường nối trực tiếp giữa **hai router** cũng là một subnet (ví dụ slide 56 có **6 subnet**: 223.1.1/24, 223.1.2/24, 223.1.3/24, 223.1.7/24, 223.1.8/24, 223.1.9/24).
- Địa chỉ gồm **phần mạng** (bit bậc cao, chung trong subnet) + **phần host** (bit bậc thấp).
- **CIDR** (Classless InterDomain Routing): dạng **a.b.c.d/x**, x = số bit phần mạng, độ dài tùy ý.
  - Vd `200.23.16.0/23` = `11001000 00010111 0001000|0 00000000` (23 bit mạng).
- Công thức *(bổ sung)*: khối /x có **2^(32−x)** địa chỉ, dùng được cho host **2^(32−x) − 2** (trừ địa chỉ mạng và broadcast).

### 4.4 Host lấy địa chỉ thế nào? DHCP
- Hai cách: **cấu hình cứng** (vd `/etc/rc.config`) hoặc **DHCP** ("cắm là chạy").
- DHCP: cấp động, **có thời hạn thuê** (có thể gia hạn), **tái sử dụng** địa chỉ, hỗ trợ người dùng di động.
- **4 bước (DORA)**, đều **broadcast** tới 255.255.255.255:
| Bước | Nguồn → Đích | Ý nghĩa |
|---|---|---|
| **Discover** | 0.0.0.0:**68** → 255.255.255.255:**67** | Có DHCP server nào không? |
| **Offer** | server:67 → 255.255.255.255:68 | Đây là IP bạn có thể dùng (yiaddr, lifetime) |
| **Request** | 0.0.0.0:68 → 255.255.255.255:67 | OK, tôi muốn dùng IP này |
| **ACK** | server:67 → 255.255.255.255:68 | Xác nhận, IP là của bạn |
- ⚠️ Client dùng cổng **68**, server dùng cổng **67**. DHCP chạy trên **UDP**. Discover/Offer **có thể bỏ qua** nếu client nhớ và dùng lại địa chỉ cũ (RFC 2131).
- DHCP còn cấp: **default gateway** (router first-hop), **tên & IP DNS server**, **subnet mask**.
- Đóng gói: DHCP → UDP → IP → Ethernet; frame broadcast đích **FF:FF:FF:FF:FF:FF**. DHCP server thường nằm chung với router.

### 4.5 Mạng lấy địa chỉ thế nào? Địa chỉ phân cấp
- Mạng được ISP cấp **một phần khối địa chỉ** của ISP. Vd ISP có `200.23.16.0/20` chia thành 8 khối /23: `200.23.16.0/23`, `200.23.18.0/23`, …, `200.23.30.0/23`.
- **Route aggregation**: ISP chỉ cần quảng cáo "gửi cho tôi mọi thứ bắt đầu bằng 200.23.16.0/20".
- Khi Tổ chức 1 chuyển sang ISP khác, ISP mới quảng cáo thêm **tuyến cụ thể hơn** `200.23.18.0/23`; nhờ **longest prefix match**, gói vẫn đi đúng.
- ISP lấy khối từ **ICANN** (qua 5 cơ quan đăng ký khu vực RR). ICANN cũng quản lý vùng gốc DNS. Khối IPv4 cuối cùng được cấp năm **2011**.

### 4.6 NAT (Network Address Translation)
- Mọi thiết bị trong mạng cục bộ **dùng chung 1 IP công cộng** khi ra ngoài; ra ngoài thì cùng IP nguồn nhưng **khác cổng nguồn**.
- Dải **IP riêng**: **10/8, 172.16/12, 192.168/16**, chỉ dùng trong mạng cục bộ.
- Lợi ích: chỉ cần 1 IP từ ISP; đổi IP nội bộ không cần báo bên ngoài; đổi ISP không cần đổi IP nội bộ; **bảo mật** (bên ngoài không định địa chỉ trực tiếp được máy bên trong).
- Cách làm (router NAT "trong suốt"):
  1. Gói đi ra: thay **(IP nguồn, port nguồn)** bằng **(IP NAT, port mới)**.
  2. Ghi cặp ánh xạ vào **bảng dịch NAT**.
  3. Gói đi vào: thay **(IP NAT, port mới)** ở trường đích bằng **(IP, port)** nội bộ tương ứng.
- **Ví dụ slide**:
```
10.0.0.1:3345 → 128.119.40.186:80
   NAT đổi thành 138.76.29.7:5001 → 128.119.40.186:80   (bảng: 138.76.29.7,5001 ↔ 10.0.0.1,3345)
Trả lời: 128.119.40.186:80 → 138.76.29.7:5001
   NAT đổi thành 128.119.40.186:80 → 10.0.0.1:3345
```
- Tranh cãi: router lẽ ra chỉ xử lý tới **tầng 3** nhưng NAT sửa **port** (tầng 4) → **vi phạm nguyên lý end-to-end**; thiếu địa chỉ nên giải bằng IPv6; khó kết nối tới server nằm sau NAT (**NAT traversal**). Dù vậy NAT vẫn dùng rộng rãi (gia đình, tổ chức, 4G/5G).

### 4.7 ICMP (Internet Control Message Protocol)
- Host và router dùng để trao đổi **thông tin tầng mạng**: báo lỗi (host/mạng/cổng/giao thức không tới được), echo request/reply (**ping**).
- ICMP **nằm "trên" IP**: thông điệp ICMP được **chở trong IP datagram**.
- Thông điệp gồm **type, code** + **8 byte đầu** của datagram gây lỗi.

| Type | Code | Ý nghĩa |
|---|---|---|
| 0 | 0 | echo reply (ping) |
| 3 | 0 / 1 / 2 / **3** | dest network / host / protocol / **port** unreachable |
| 3 | 6 / 7 | dest network / host unknown |
| 4 | 0 | source quench (không còn dùng) |
| 8 | 0 | echo request (ping) |
| 9 / 10 | 0 | route advertisement / router discovery |
| **11** | **0** | **TTL expired** |
| 12 | 0 | bad IP header |
*(Số type/code bổ sung theo bảng chuẩn của sách; slide chỉ còn phần mô tả.)*

**Traceroute**:
- Nguồn gửi các segment **UDP** (tới cổng khó xảy ra) với **TTL = 1, 2, 3, …** (mỗi TTL gửi 3 gói thăm dò).
- Router thứ n: TTL về 0 → huỷ gói, gửi về **ICMP type 11 code 0** (kèm tên, IP router). Nguồn đo **RTT**.
- **Dừng** khi gói tới đích và đích trả **ICMP port unreachable (type 3 code 3)**.

### 4.8 IPv6
- Động lực: hết không gian **32 bit**; header **cố định 40 byte** để xử lý nhanh; hỗ trợ **luồng (flow)**.
- Header: ver, **priority** (traffic class), **flow label**, payload len, **next hdr**, **hop limit**, source & destination **128 bit**.
- ⚠️ **Bỏ** so với IPv4: **checksum**, **phân mảnh/tổng hợp tại router**, **options** (chuyển sang next header).
- **Chuyển đổi IPv4 → IPv6: tunneling (đường hầm)**: datagram IPv6 được đặt **làm payload trong datagram IPv4** khi đi qua đoạn mạng IPv4 ("packet trong packet").
  - Vd slide: A → B (IPv6) → [B–E qua IPv4: header ngoài src B dest E, bên trong vẫn src A dest F] → E → F (IPv6).
  - Tunneling cũng dùng nhiều trong 4G/5G.

---

## 5. Thuật toán định tuyến

### 5.1 Mô hình đồ thị
- G = (N, E): N là tập router, E là tập liên kết. **c(a,b)** là chi phí liên kết (∞ nếu không nối trực tiếp).
- Chi phí do nhà vận hành đặt: có thể luôn = 1, tỉ lệ nghịch băng thông, hoặc theo tắc nghẽn.
- Đường "tốt" = chi phí thấp nhất / nhanh nhất / ít tắc nghẽn nhất.

### 5.2 Phân loại
| Tiêu chí | Loại |
|---|---|
| Thông tin | **Toàn cục** (mọi router biết toàn bộ topo và chi phí) → **Link State**; **Phi tập trung** (chỉ biết hàng xóm, tính lặp và trao đổi) → **Distance Vector** |
| Thay đổi | **Tĩnh** (tuyến đổi chậm) / **Động** (cập nhật định kỳ hoặc khi chi phí đổi) |

### 5.3 Link State: thuật toán Dijkstra
- Mọi nút biết topo nhờ **link-state broadcast**; mỗi nút tự tính đường ngắn nhất từ **nó** tới mọi nút → ra bảng chuyển tiếp.
- Ký hiệu: **D(v)** chi phí hiện tại tới v, **p(v)** nút liền trước v, **N'** tập nút đã chốt.
- Thuật toán:
```
Khởi tạo: N' = {u}; D(v) = c(u,v) nếu v kề u, ngược lại ∞
Lặp:  chọn w ∉ N' có D(w) nhỏ nhất, thêm w vào N'
      với mọi v kề w, v ∉ N':  D(v) = min( D(v), D(w) + c(w,v) )
cho đến khi N' chứa mọi nút
```
- Sau k vòng lặp biết đường ngắn nhất tới k đích.

**Ví dụ 1 (slide 93)**: c(u,v)=2, c(u,x)=1, c(u,w)=5, c(v,x)=2, c(v,w)=3, c(x,w)=3, c(x,y)=1, c(w,y)=1, c(w,z)=5, c(y,z)=2.
| Bước | N' | D(v),p | D(w),p | D(x),p | D(y),p | D(z),p |
|---|---|---|---|---|---|---|
| 0 | u | 2,u | 5,u | **1,u** | ∞ | ∞ |
| 1 | ux | **2,u** | 4,x | | 2,x | ∞ |
| 2 | uxy | | 3,y | | | 4,y |
| 3 | uxyv | | **3,y** | | | 4,y |
| 4 | uxyvw | | | | | **4,y** |
| 5 | uxyvwz | | | | | |

Bảng chuyển tiếp tại u: tới **v** đi liên kết **(u,v)**; tới **x, y, w, z** đều đi **(u,x)**.

**Ví dụ 2 (slide 95)**:
| Bước | N' | D(v) | D(w) | D(x) | D(y) | D(z) |
|---|---|---|---|---|---|---|
| 0 | u | 7,u | **3,u** | 5,u | ∞ | ∞ |
| 1 | uw | 6,w | | **5,u** | 11,w | ∞ |
| 2 | uwx | **6,w** | | | 11,w | 14,x |
| 3 | uwxv | | | | **10,v** | 14,x |
| 4 | uwxvy | | | | | **12,y** |
| 5 | uwxvyz | | | | | |

Mẹo làm bài: mỗi bước **gạch chân/chốt** giá trị nhỏ nhất, chỉ cập nhật các nút **kề** nút vừa chốt; khi bằng nhau thường chọn theo thứ tự chữ cái. Truy ngược p(·) để dựng cây đường đi.

- **Độ phức tạp**: tính toán **O(n²)** (cài đặt tốt: O(n log n)); thông điệp **O(n²)**.
- **Dao động (oscillation)**: khi chi phí phụ thuộc lưu lượng, tuyến có thể đổi qua đổi lại liên tục.

### 5.4 Distance Vector: Bellman-Ford
- Công thức: **Dx(y) = min over v { c(x,v) + Dv(y) }**, v chạy trên các **hàng xóm** của x. Nút v đạt min là **next hop**.
- **Ví dụ slide 99**: hàng xóm của u có Dv(z)=5, Dx(z)=3, Dw(z)=3; c(u,v)=2, c(u,x)=1, c(u,w)=5 →
  Du(z) = min{2+5, 1+3, 5+3} = **4**, next hop là **x**.
- Hoạt động: **lặp, bất đồng bộ** (kích hoạt khi chi phí liên kết cục bộ đổi hoặc nhận DV mới từ hàng xóm), **phân tán, tự dừng** (chỉ báo hàng xóm khi DV của mình **thay đổi**).
- Thông tin lan **1 hop mỗi vòng lặp** (t=1 tới hàng xóm, t=2 tới hàng xóm của hàng xóm, …).
- **Ví dụ tính tại b (t=1)**, nhận DV từ a, c, e (c(b,a)=8, c(b,c)=1, c(b,e)=1):
  Db = { a: 8, c: 1, **d: 2**, e: 1, **f: 2**, g: ∞, **h: 2**, i: ∞ }.
  - Vd Db(d) = min{ c(b,a)+Da(d), c(b,c)+Dc(d), c(b,e)+De(d) } = min{8+1, 1+∞, 1+1} = **2**, next hop **e**. (Slide ghi min{9,2,∞}, thứ tự phần tử bị đảo nhưng kết quả vẫn là 2.)
  - Tương tự c (chỉ có hàng xóm b) tính được Dc(a) = 1+8 = 9, Dc(e) = 1+1 = 2.
- **Thay đổi chi phí liên kết**:
  - **Tin tốt lan nhanh**: chi phí giảm → hội tụ sau vài vòng.
  - **Tin xấu lan chậm – đếm đến vô cùng (count-to-infinity)**: vd c(x,y) tăng 4 → 60; y tưởng đi qua z được (z từng báo 5) nên y = 6, z = 7, y = 8, … tăng dần rất lâu mới ổn định.
  - Giải pháp: **poison reverse** (z đi tới x qua y thì báo cho y rằng Dz(x) = ∞) *(chi tiết bổ sung; slide chỉ nhắc ở phần RIP)*.

### 5.5 So sánh LS và DV
| | Link State | Distance Vector |
|---|---|---|
| Thông tin | Toàn cục | Chỉ hàng xóm |
| Thông điệp | **O(n²)** (n router, mỗi router flood) | Chỉ trao đổi giữa hàng xóm |
| Hội tụ | Thuật toán O(n²); **có thể dao động** | Thời gian hội tụ **thay đổi**; có thể **vòng lặp định tuyến**, **đếm đến vô cùng** |
| Khi router lỗi/bị xâm phạm | Quảng cáo sai **chi phí liên kết**, nhưng mỗi router **tự tính bảng riêng** → lỗi bị giới hạn | Quảng cáo sai **chi phí đường đi** ("black-holing"); bảng của router này được router khác dùng → **lỗi lan khắp mạng** |

---

## 6. Định tuyến trong Internet

### 6.1 Định tuyến phân cấp và AS
- Lý do: **quy mô** (hàng tỷ đích, không thể lưu và trao đổi hết) và **quyền quản trị** (mỗi mạng muốn tự kiểm soát).
- Gom router thành **hệ thống tự quản (AS)**, còn gọi là **miền (domain)**.
| | Intra-AS (nội miền) | Inter-AS (liên miền) |
|---|---|---|
| Phạm vi | Giữa các router **trong cùng AS** | **Giữa các AS** |
| Ràng buộc | Mọi router trong AS chạy **cùng một** giao thức nội miền; AS khác có thể chạy giao thức khác | Do **gateway router** (router biên) đảm nhiệm; gateway chạy cả nội miền lẫn liên miền |
| Giao thức | RIP, EIGRP, **OSPF**, IS-IS | **BGP** |
| Ưu tiên | **Hiệu suất** | **Chính sách** chi phối hiệu suất |
- Bảng chuyển tiếp được cấu hình bởi **cả hai**: intra-AS lo đích bên trong; intra + inter lo đích bên ngoài.
- Định tuyến liên miền của AS1 phải: (1) biết đích nào tới được qua AS2, đích nào qua AS3; (2) **truyền thông tin đó tới mọi router trong AS1**.

### 6.2 RIP (Routing Information Protocol)
- Năm 1982 (BSD-UNIX), thuật toán **Distance Vector**.
- Metric: **số hop**, mỗi link = 1, **tối đa 15 hop**; **16 = vô cùng**.
- Trao đổi DV với hàng xóm **mỗi 30 giây** (advertisement), mỗi advertisement tối đa **25 subnet** đích.
- **Không nhận advertisement sau 180 giây** → coi hàng xóm/liên kết đã chết, vô hiệu các tuyến qua nó, gửi quảng cáo mới.
- Dùng **poison reverse** chống vòng lặp ping-pong.
- Hiện **không còn dùng rộng rãi**.
- **EIGRP**: dựa trên DV, độc quyền Cisco, mở năm 2013 (RFC 7868).

### 6.3 OSPF (Open Shortest Path First)
- "Open" = công khai. Thuật toán **Link State**, mỗi router có topo đầy đủ và chạy **Dijkstra**.
- Gói quảng cáo LS được gửi **trực tiếp qua IP** (không dùng TCP/UDP), flood tới mọi router trong AS.
- Hỗ trợ **nhiều loại chi phí** (băng thông, độ trễ).
- **Bảo mật**: mọi thông điệp OSPF đều được **xác thực**.
- **IS-IS** (chuẩn ISO) gần như giống OSPF.
- **OSPF phân cấp 2 mức**: **local area** và **backbone**.
  - LS chỉ flood **trong area** (hoặc trong backbone).
  - **Area border router**: tóm tắt khoảng cách tới các đích trong area của mình và quảng cáo vào backbone.
  - **Backbone router**: chạy OSPF giới hạn trong backbone.
  - **Boundary router**: nối sang AS khác.
  - Router cục bộ: chỉ biết topo chi tiết trong area, gói ra ngoài đi qua area border router.

### 6.4 BGP (Border Gateway Protocol)
- Giao thức liên miền **thực tế**, "**chất keo**" gắn kết Internet.
- Cho phép subnet quảng cáo "**tôi ở đây, tôi tới được ai, bằng cách nào**".
- Mỗi AS dùng BGP để:
  - **eBGP**: lấy thông tin khả năng tiếp cận subnet từ **AS láng giềng**.
  - **iBGP**: truyền thông tin đó tới **mọi router bên trong AS**.
  - Chọn tuyến "tốt" dựa trên thông tin tiếp cận **và chính sách**.
- **Gateway router chạy cả eBGP và iBGP**.
- BGP chạy trên **TCP** (cổng 179) *(bổ sung)*.

### 6.5 Vì sao intra-AS và inter-AS khác nhau?
- **Chính sách**: inter-AS cần kiểm soát ai đi qua mạng mình; intra-AS chỉ một quản trị viên.
- **Quy mô**: phân cấp giảm kích thước bảng và lưu lượng cập nhật.
- **Hiệu suất**: intra-AS tối ưu hiệu suất; inter-AS chính sách quan trọng hơn hiệu suất.

---

## 7. SDN (Software-Defined Networking)

### 7.1 Vì sao cần SDN
- Trước đây: router **nguyên khối**, hệ điều hành độc quyền (vd Cisco IOS), thêm nhiều "**middlebox**" (firewall, cân bằng tải, NAT). Khoảng **2005** bắt đầu xem lại control plane.
- Lợi ích control plane **tập trung logic**:
  - Quản lý dễ hơn, tránh cấu hình sai, điều hướng lưu lượng linh hoạt.
  - Chuyển tiếp dựa trên bảng (OpenFlow) cho phép "**lập trình**" router; lập trình tập trung dễ hơn phân tán.
  - Cài đặt **mở**, thúc đẩy đổi mới (giống cuộc cách mạng **mainframe → PC**: từ tích hợp dọc, đóng sang tích hợp ngang, mở).
- **Traffic engineering** khó với định tuyến truyền thống: muốn ép u→z đi đường khác thì phải chỉnh trọng số; **không** cân bằng tải chia 2 đường được; **không** định tuyến khác nhau cho 2 luồng cùng đích (vì chuyển tiếp chỉ dựa trên đích). SDN + chuyển tiếp tổng quát làm được tất cả.

### 7.2 Bốn đặc trưng SDN
1. Chuyển tiếp **tổng quát dựa trên luồng (flow-based)**, vd OpenFlow.
2. **Tách riêng** control plane và data plane.
3. Chức năng điều khiển nằm **bên ngoài** switch.
4. **Ứng dụng điều khiển mạng có thể lập trình** (routing, access control, load balance).

### 7.3 Kiến trúc 3 lớp
```
Network-control apps  (routing, access control, load balance)  ← "bộ não", có thể của bên thứ 3
        │ northbound API
SDN Controller (network OS)  ← giữ trạng thái mạng, triển khai phân tán (hiệu năng, chịu lỗi)
        │ southbound API (OpenFlow, SNMP…)
SDN-controlled switches (data plane)  ← chuyển mạch nhanh, đơn giản, bảng luồng do controller cài
```
- Thành phần controller: **lớp giao diện** cho app (network graph, RESTful API, intent); **quản lý trạng thái toàn mạng** (link-state, host, switch info, statistics, flow tables — CSDL phân tán); **lớp truyền thông** với thiết bị (OpenFlow, SNMP).

### 7.4 OpenFlow
- Chạy giữa controller và switch, dùng **TCP** (mã hoá tuỳ chọn).
- 3 lớp thông điệp: controller → switch, **bất đồng bộ** (switch → controller), **đối xứng**.
- **Controller → switch**: features (hỏi tính năng), configure, **modify-state** (thêm/xoá/sửa mục flow), **packet-out** (gửi gói ra cổng cụ thể).
- **Switch → controller**: **packet-in** (chuyển gói lên controller), **flow-removed**, **port status** (báo cổng thay đổi).
- ⚠️ OpenFlow **protocol** khác OpenFlow **API** (API dùng để chỉ định hành động chuyển tiếp tổng quát). Người vận hành không tự viết thông điệp OpenFlow mà dùng trừu tượng cấp cao ở controller.

**Ví dụ tương tác (slide 150–151)**:
1. Switch S1 gặp sự cố liên kết → gửi **port status** tới controller.
2. Controller cập nhật thông tin link-state.
3. App Dijkstra (đã đăng ký) được gọi.
4. Dijkstra đọc network graph, tính tuyến mới.
5. App tương tác với thành phần flow table, tính bảng luồng mới.
6. Controller dùng **OpenFlow** cài bảng mới xuống các switch cần cập nhật.

- Controller thực tế: **OpenDaylight (ODL)** (có Service Abstraction Layer – SAL), **ONOS** (khung **intent**, nhấn mạnh **lõi phân tán**).
- Thách thức: control plane tin cậy, mở rộng, bảo mật; đáp ứng yêu cầu đặc thù (thời gian thực); mở rộng ra ngoài một AS; quan trọng trong **5G**.

---

## 8. Quản lý mạng

- Thành phần: **managing server/controller** (có người quản trị), **managed device** (có **agent** và **dữ liệu**: cấu hình, vận hành, thống kê), **giao thức quản lý mạng**.
- 3 cách quản lý:
  - **CLI**: gõ lệnh trực tiếp vào từng thiết bị (vd qua ssh).
  - **SNMP/MIB**: truy vấn/đặt dữ liệu thiết bị (MIB) qua SNMP.
  - **NETCONF/YANG**: trừu tượng hơn, toàn diện hơn, nhấn mạnh **quản lý cấu hình nhiều thiết bị**.

### 8.1 SNMP
- 2 chế độ: **request/response** và **trap** (thiết bị chủ động báo).
| Thông điệp | Hướng | Chức năng |
|---|---|---|
| GetRequest, GetNextRequest, GetBulkRequest | manager → agent | Lấy dữ liệu (một mục, mục kế tiếp, cả khối) |
| SetRequest | manager → agent | Đặt giá trị MIB |
| Response | agent → manager | Trả giá trị / phản hồi request |
| **Trap** | agent → manager | Báo **sự kiện đặc biệt** |
- **MIB**: dữ liệu vận hành (và một phần cấu hình) của thiết bị, gom thành module (~400 module trong RFC + nhiều module riêng của hãng). Ngôn ngữ định nghĩa: **SMI**.

### 8.2 NETCONF/YANG
- **NETCONF**: quản lý/cấu hình **chủ động trên toàn mạng**; truy xuất, đặt, sửa, kích hoạt cấu hình; **commit trên nhiều thiết bị**; mô hình **RPC**; thông điệp mã hoá **XML**; chạy trên giao thức vận chuyển an toàn (vd **TLS**).
  - Phiên: `<hello>` (khởi tạo, trao đổi khả năng) → các `<rpc>`/`<rpc-reply>`, `<notification>` → `<close-session>`.
- **YANG**: **ngôn ngữ mô hình hoá dữ liệu** cho NETCONF; từ mô tả YANG sinh ra XML; biểu diễn được **ràng buộc** để đảm bảo cấu hình hợp lệ, nhất quán.

---

## 9. Broadcast và Multicast routing

### 9.1 Broadcast (gửi tới mọi nút)
- **Nhân bản tại nguồn**: kém hiệu quả, và nguồn phải biết địa chỉ mọi nút nhận.
- **Nhân bản trong mạng**:
  - **Flooding**: nhận gói thì gửi bản sao cho mọi hàng xóm → **vòng lặp & bão broadcast**.
  - **Flooding có điều khiển**: chỉ phát lại nếu **chưa từng** phát gói đó (theo dõi gói đã gửi), hoặc **RPF (Reverse Path Forwarding)**: chỉ chuyển tiếp gói nếu nó đến từ cổng nằm trên **đường ngắn nhất từ nút về nguồn**.
  - **Spanning tree**: **không nút nào nhận gói dư thừa**.

### 9.2 Multicast (gửi tới nhóm)
- Mục tiêu: tìm **cây** nối các router có thành viên nhóm.
| Loại cây | Mô tả | Cách xây |
|---|---|---|
| **Shared tree** | Cả nhóm dùng **chung 1 cây** | Steiner tree (cây tối thiểu), **center-based tree** |
| **Source-based tree** | **Mỗi nguồn một cây** | Cây đường đi ngắn nhất, cây đường đi ngược (RPF) |

---

## 10. Bẫy và mẹo tổng hợp
- [ ] **Forwarding** = cục bộ, data plane, ns, phần cứng. **Routing** = toàn mạng, control plane, ms, phần mềm.
- [ ] Internet = **datagram, best effort, không đảm bảo gì**. VC (ATM, X.25, frame relay) = có thiết lập, router giữ trạng thái, gói mang **VC number**.
- [ ] Bảng chuyển tiếp dùng **longest prefix match**.
- [ ] **HOL blocking** xảy ra ở **hàng đợi cổng vào**.
- [ ] Bộ đệm: **RTT × C**, N luồng thì chia **√N**.
- [ ] **WFQ** đảm bảo băng thông tối thiểu theo trọng số wᵢ/Σwⱼ.
- [ ] IPv4 header **20 byte**, IPv6 header **40 byte cố định**; IPv6 **bỏ checksum, phân mảnh, options**.
- [ ] TTL giảm 1 mỗi hop; IPv6 gọi là **hop limit**.
- [ ] Phân mảnh: data mỗi mảnh = MTU − 20 (bội của 8), offset = byte/8, mảnh cuối flag = 0; **chỉ ghép ở đích**.
- [ ] /x có 2^(32−x) địa chỉ; liên kết router–router cũng là một subnet.
- [ ] DHCP: **Discover–Offer–Request–ACK**, UDP, client **68**, server **67**, đều broadcast; cấp thêm gateway, DNS, subnet mask.
- [ ] NAT: IP riêng **10/8, 172.16/12, 192.168/16**; đổi **(IP, port)**; vi phạm end-to-end.
- [ ] ICMP nằm trong IP datagram; traceroute dựa vào **type 11 (TTL expired)** và dừng khi nhận **type 3 code 3 (port unreachable)**.
- [ ] IPv4 → IPv6 bằng **tunneling** (IPv6 làm payload của IPv4).
- [ ] **LS = Dijkstra = OSPF/IS-IS** (toàn cục, O(n²), có thể dao động). **DV = Bellman-Ford = RIP/EIGRP** (phân tán, đếm đến vô cùng, tin xấu lan chậm).
- [ ] RIP: hop count, max 15 (16 = ∞), 30 s/lần, 180 s timeout, poison reverse.
- [ ] OSPF: chạy thẳng trên IP, có xác thực, phân cấp area/backbone.
- [ ] **BGP** = liên miền; **eBGP** giữa các AS, **iBGP** trong AS; chọn tuyến theo **chính sách**.
- [ ] SDN: northbound API (app ↔ controller), southbound API (controller ↔ switch, vd OpenFlow qua TCP). Packet-in và port status là switch → controller; modify-state và packet-out là controller → switch.
- [ ] SNMP **Trap** là agent tự báo sự kiện; NETCONF dùng **XML + RPC**, YANG là **ngôn ngữ mô hình dữ liệu**.
- [ ] Broadcast chống bão bằng **controlled flooding / RPF / spanning tree**. Multicast: **shared tree** vs **source-based tree**.
