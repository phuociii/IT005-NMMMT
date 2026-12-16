# Hướng dẫn ôn tập cuối kỳ – IT005

> Số câu lấy từ hai đề thi **thử** CK1 2025-2026 (xem thư mục `Đề CKI/`). Việc xếp câu vào chủ đề do Claude làm. Đề chính thức có thể phân bố khác.

## Chương 4 – Tầng Network (43/80 câu)

### Ưu tiên 1: địa chỉ IPv4 và chia subnet (17 câu)
- [ ] Lớp A, B, C; IP public và private.
- [ ] Subnet mask, CIDR.
- [ ] Tìm địa chỉ mạng, broadcast, dải host; số host = 2^h − 2.
- [ ] Chia VLSM: mạng nhiều host cấp trước.

### Ưu tiên 2: dạng tính và đọc hình (13 câu)
- [ ] Định tuyến (5 câu): Dijkstra, Bellman-Ford, lỗi lan truyền và vòng lặp của distance vector.
- [ ] Phân mảnh (4 câu): data mỗi mảnh = MTU − 20, offset = byte bắt đầu / 8; tính xuôi và ngược.
- [ ] NAT (4 câu): bảng NAT, IP và port ở mỗi bước.

### Ưu tiên 3: lý thuyết dễ lấy điểm (12 câu)
- [ ] Tổng quan (4 câu): forwarding/routing, data/control plane, mô hình dịch vụ, datagram và mạch ảo.
- [ ] Router (4 câu): longest prefix matching, bộ đệm B = RTT × C / √N.
- [ ] DHCP (2 câu): Discover – Offer – Request – ACK, thông số được cấp.
- [ ] IP header (2 câu): TTL/Hop Limit, địa chỉ IPv6 128 bit.

Câu còn lại: đọc bảng `route print`.

**Đọc lướt (hai đề không hỏi):** ICMP, RIP, OSPF, BGP, SDN/OpenFlow, SNMP/NETCONF, broadcast/multicast.

Chi tiết: `Tổng hợp - Chương 4 - Tầng Network .md` (mục 10: bẫy và mẹo).

## Chương 5 – Tầng liên kết và mạng cục bộ (29/80 câu)

### Ưu tiên 1: giao thức đa truy cập (10 câu)
- [ ] 3 nhóm: chia kênh (TDMA, FDMA, CDMA), truy cập ngẫu nhiên, luân phiên.
- [ ] Pure ALOHA và Slotted ALOHA; xác suất thành công của Slotted = N·p·(1−p)^(N−1).
- [ ] CSMA: nghe trước khi truyền.
- [ ] CSMA/CD (Ethernet): phát hiện xung đột thì dừng, gửi jam signal. CSMA/CA (Wi-Fi).

### Ưu tiên 2: MAC, ARP và đi qua router (7 câu)
- [ ] MAC = Media Access Control.
- [ ] ARP: request gửi broadcast, chỉ chủ IP trả lời; lệnh `arp`.
- [ ] Gửi sang subnet khác: MAC đổi theo từng chặng, IP nguồn/đích giữ nguyên (khi không có NAT).
- [ ] Default gateway và MAC đích khi gửi cùng LAN hoặc khác LAN.

### Ưu tiên 3: phát hiện và sửa lỗi (5 câu)
- [ ] Parity 1 chiều và 2 chiều (tìm bit lỗi ở giao hàng và cột).
- [ ] CRC: nối r bit 0 vào D, chia XOR cho G, G dài r+1 bit.
- [ ] CRC mạnh hơn parity và Internet checksum.

### Ưu tiên 4: tổng quan, Ethernet, không dây (5 câu)
- [ ] Nhiệm vụ tầng liên kết: chuyển datagram giữa hai nút kề nhau.
- [ ] Half-duplex và full-duplex.
- [ ] Ethernet là công nghệ LAN có dây phổ biến nhất; 10BASE-T dùng đầu nối RJ45.
- [ ] Wi-Fi: họ chuẩn IEEE 802.11 cho mạng không dây.

### Switch (2 câu)
- [ ] Tự học theo MAC **nguồn**; biết đích thì chuyển đúng cổng, chưa biết thì flood.

**Đọc lướt (hai đề không hỏi):** VLAN, DOCSIS, cấu trúc Ethernet frame, kịch bản một yêu cầu web.

Chi tiết: `Tổng hợp - Chương 5 - Tầng liên kết.md` (mục 12: điểm hay nhầm). Đầu nối RJ45/10BASE-T và định nghĩa Wi-Fi không có trong file này.
