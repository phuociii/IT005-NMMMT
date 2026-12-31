# Chương 4 · Tầng mạng

Ôn 4.1–4.5. Trọng tâm là 4.3. Phần phân lớp, bước nhảy và chia đều dưới đây dùng thêm IT005_DiaChiIP_Subnetting.pptx. Trong PDF, tra khoảng trang 30 về tiền tố, 54 về subnet, 90–103 về định tuyến.

## 4.1–4.2 Router làm gì?

**Routing** tính đường đi qua mạng và cung cấp thông tin lập bảng. **Forwarding** xử lý từng gói tại router, chọn cổng ra theo bảng. IP cung cấp dịch vụ best effort, gói có thể bị mất, trễ hoặc đảo thứ tự.

Cổng vào tháo khung và tra bảng → trường chuyển mạch đưa gói qua bộ nhớ, bus hoặc mạng kết nối → cổng ra xếp hàng và truyền. Nhiều gói tranh một cổng gây trễ hoặc tràn bộ đệm. FCFS phục vụ theo thứ tự đến, priority ưu tiên lớp cao, round robin luân phiên các hàng.

**Longest prefix match.** Với đích 10.1.2.8, cả 10.0.0.0/8 và 10.1.2.0/24 đều khớp. Chọn /24 vì có nhiều bit đầu khớp hơn. Tuyến mặc định 0.0.0.0/0 dùng khi thiếu tuyến cụ thể hơn. Khi đọc route print, tách đích mạng, mask, gateway và giao diện ra.

## 4.3 IPv4 và chia mạng con

IPv4 dài 32 bit, gồm 4 octet. /p dành p bit đầu cho mạng và h = 32 − p bit cuối cho host. Mask gồm p bit 1 rồi h bit 0. IP AND mask cho địa chỉ mạng. Đặt toàn bộ bit host thành 1 được broadcast.

| Phân lớp cũ | Octet đầu | Mask mặc định |
|---|---|---|
| A thông thường | 1–126 | /8 |
| B | 128–191 | /16 |
| C | 192–223 | /24 |
| D, E | 224–239, 240–255 | Multicast, dự trữ hoặc đặc biệt |

Có prefix cụ thể thì dùng CIDR theo prefix đã cho. Dải riêng gồm 10.0.0.0/8, 172.16.0.0/12 (172.16 đến 172.31), 192.168.0.0/16. IP public có thể được định tuyến toàn cầu. Cần loại cả địa chỉ đặc biệt như loopback 127/8, link-local 169.254/16 và broadcast giới hạn 255.255.255.255 khi chọn IP public.

### Quy trình giải subnet

1. Cần S mạng đều nhau thì mượn b bit nhỏ nhất sao cho 2ᵇ ≥ S. Prefix mới bằng p + b. Cần H host thì chọn h nhỏ nhất sao cho 2ʰ − 2 ≥ H, prefix bằng 32 − h. Công thức trừ hai áp dụng cho LAN IPv4 thông thường.
2. Tìm octet có mask khác 255 đầu tiên. Bước nhảy B = 256 − giá trị mask tại đó. Làm tròn octet IP xuống bội của B, đặt các octet sau bằng 0.
3. Broadcast bằng đầu mạng kế tiếp trừ 1. Host đi từ network + 1 đến broadcast − 1. Hai máy cùng subnet khi AND cùng mask ra cùng network.
4. Kiểm tra lại số mạng, số host từng mạng và phạm vi mạng gốc. Với nhu cầu khác nhau, có thể xếp khối lớn trước rồi cấp từng khối đúng ranh giới.

| Prefix | Mask | Tổng địa chỉ | Host dùng được |
|---|---|---:|---:|
| /21 | 255.255.248.0 | 2048 | 2046 |
| /23 | 255.255.254.0 | 512 | 510 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |

**Đề 1 câu 2.** 223.112.15.143/21 có bước 8 ở octet thứ ba. 15 nằm trong 8–15. Network là 223.112.8.0, broadcast 223.112.15.255, host từ 223.112.8.1 tới 223.112.15.254.

**Đề 1 câu 11.** Chia 192.168.100.0/24 thành 8 phần cần mượn 3 bit. Tám mạng /27 bắt đầu tại .0, .32, .64, .96, .128, .160, .192, .224. Mạng .96 có host .97–.126 và broadcast .127.

### DHCP, NAT và IPv6

- DHCP cấp cấu hình theo thời hạn bằng UDP 67 phía server và 68 phía client. Discover tìm máy chủ → Offer đề nghị → Request chọn → ACK xác nhận. Có thể nhận IP, mask, gateway và DNS. Máy mới thường phát broadcast khi chưa biết máy chủ.
- NAT chia sẻ một IP công cộng bằng cách ánh xạ IP và cổng nội bộ sang IP và cổng bên ngoài. Chiều đi đổi nguồn, chiều về tra bảng đổi đích. Hai máy tới cùng server có thể phân biệt bằng cổng ngoài.
- IPv6 mở rộng không gian lên 128 bit, gồm 8 nhóm 16 bit hệ hex. Bỏ số 0 đầu nhóm, rút một chuỗi nhóm 0 liên tiếp bằng :: tối đa một lần. Ví dụ 2001:0db8:0000:0000:0000:0000:0000:0001 thành 2001:db8::1. Với /64, 64 bit đầu là prefix và 64 bit cuối là định danh giao diện. Header cơ sở 40 byte, router IPv6 không phân mảnh.

### Phân mảnh IPv4

MTU tính cả header. Nếu header dài H byte, tải tối đa mỗi mảnh chưa cuối là 8 × floor((MTU − H)/8). Offset bằng số byte tải đứng trước chia 8. Các mảnh cùng Identification. MF = 1 khi còn mảnh sau, MF = 0 ở mảnh cuối. Đích ghép lại.

**Đề 1 câu 27.** Giả sử header 20 byte, datagram 6.000 byte có 5.980 byte tải. MTU 2.000 cho tối đa 1.976 byte tải căn bội 8. Bốn mảnh mang 1.976, 1.976, 1.976 và 52 byte. Offset lần lượt 0, 247, 494, 741. Mảnh thứ ba vẫn có MF = 1.

## 4.4 Định tuyến

**Link State, Dijkstra.** Mỗi router biết đồ thị và chi phí liên kết. OSPF thuộc nhóm này.

1. Đưa nguồn u vào tập đã chốt. Gán D cho láng giềng bằng chi phí trực tiếp, nút khác bằng ∞.
2. Chọn w chưa chốt có D nhỏ nhất. Với từng v kề w, nếu D(w) + c(w,v) nhỏ hơn D(v), cập nhật D(v) và ghi cha là w.
3. Lặp đến hết. Nối mỗi nút với cha để có cây. Lần từ đích về u, lấy nút đầu tiên sau u theo chiều đi làm next hop.

**Distance Vector, Bellman–Ford.** Mỗi nút trao đổi khoảng cách với láng giềng. Đến y qua v tốn c(x,v) + Dᵥ(y). Chọn giá trị nhỏ nhất qua các v. RIP dùng số hop. Khi chi phí tăng, cập nhật phân tán có thể hội tụ chậm hoặc đếm tới vô cực.

## 4.5 ICMP

ICMP nằm trong IP, báo lỗi hoặc hỗ trợ chẩn đoán. Ping dùng Echo Request/Reply. Traceroute tăng TTL lần lượt từ 1 để từng router trả Time Exceeded khi TTL hết. Destination Unreachable báo không tới được đích hoặc cổng. Trên Windows, ipconfig xem cấu hình, route print xem tuyến, tracert xem chặng, arp -a xem ánh xạ IP–MAC.
