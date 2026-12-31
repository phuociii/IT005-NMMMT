# Chương 5 · Tầng liên kết và LAN

Ôn 5.2–5.4, ưu tiên CSMA/CD và CSMA/CA. Trong PDF, xem phần đa truy cập từ khoảng trang 18, địa chỉ từ 42, Ethernet từ 54 và switch từ 66.

## 5.2 Phát hiện và sửa lỗi

| Kỹ thuật | Cách kiểm tra | Giới hạn |
|---|---|---|
| Parity một chiều | Thêm bit để tổng số bit 1 chẵn hoặc lẻ theo quy ước | Bỏ sót số chẵn bit đảo |
| Parity hai chiều | Kiểm tra từng hàng và cột | Một lỗi đơn nằm tại giao hàng và cột sai. Nhiều lỗi có thể che nhau |
| Checksum | Cộng bù một, kiểm tra tổng gồm checksum | Có thể bỏ sót các thay đổi bù trừ |
| CRC | Chia modulo 2 bằng XOR | Dư khác 0 phát hiện lỗi. Dư 0 vẫn có khả năng lọt lỗi |

**Cách tính CRC.** G dài r + 1 bit. Nối r số 0 vào dữ liệu D. Căn bit 1 đầu của G với bit 1 cao nhất còn lại rồi XOR, lặp đến khi dư dưới r + 1 bit. Ghi dư đủ r bit vào sau D. Bên nhận chia thẳng chuỗi nhận cho G. Ví dụ G = 10011 cần 4 bit dư. Đề 1 câu 36 hỏi bên nhận, Đề 2 câu 34 hỏi bên gửi.

## 5.3 Ai được dùng đường truyền?

| Nhóm | Ví dụ | Đặc điểm |
|---|---|---|
| Phân chia kênh | TDMA chia thời gian, FDMA chia tần số | Có phần riêng, lãng phí khi trạm rỗi |
| Truy cập ngẫu nhiên | ALOHA, slotted ALOHA, CSMA | Trạm có dữ liệu tự tranh kênh, có thể va chạm |
| Luân phiên | Polling, token passing | Phải được hỏi hoặc giữ thẻ, có chi phí điều phối |

CSMA nghe trước khi gửi. Hai trạm vẫn có thể cùng thấy kênh rỗi vì tín hiệu từ trạm kia chưa kịp tới.

### CSMA/CD trong Ethernet dùng chung, bán song công

1. NIC tạo frame và nghe kênh. Nếu bận thì đợi, nếu rỗi thì truyền và tiếp tục nghe.
2. Nếu truyền hết mà không va chạm thì hoàn tất. Nếu phát hiện va chạm thì dừng, phát tín hiệu jam.
3. Sau lần va chạm thứ m, chọn ngẫu nhiên K từ 0 đến 2ᵏ − 1 với k = min(m, 10). Đợi K khe rồi thử lại. Sau lần thứ ba, K thuộc 0–7. Chọn ngẫu nhiên giúp các trạm tránh lặp lại va chạm cùng lúc.

### CSMA/CA trong Wi-Fi 802.11

Trạm khó phát hiện va chạm khi đang phát và có thể gặp nút ẩn. Trạm nghe kênh, đợi khoảng rỗi quy định, đếm lùi ngẫu nhiên khi cần tranh kênh. Kênh bận thì đóng băng bộ đếm, rỗi đủ lâu mới đếm tiếp. Khi về 0 thì gửi. Với unicast cần ACK, thiếu ACK dẫn tới thử lại với cửa sổ tranh chấp lớn hơn. RTS/CTS có thể giúp dành kênh.

**Dấu hiệu nhận diện.** Nghe trong lúc phát và jam gợi CD. Đếm lùi trước phát và chờ ACK gợi CA. Ethernet chuyển mạch full-duplex hiện đại không cần CSMA/CD.

## 5.4 ARP, Ethernet, switch và VLAN

MAC Ethernet dài 48 bit. Frame gồm phần mở đầu, MAC đích, MAC nguồn, loại giao thức, dữ liệu và FCS dùng CRC. Ethernet thông thường mang tối đa 1.500 byte dữ liệu trong mỗi frame.

**Chọn MAC đích.** Máy gửi đối chiếu prefix. Nếu cùng subnet, ARP tìm MAC máy nhận. Nếu khác subnet, ARP tìm MAC gateway. Request phát tới FF-FF-FF-FF-FF-FF, reply thường unicast. Bảng ARP lưu IP → MAC có thời hạn.

Ví dụ A → R → B qua hai LAN, giả sử không NAT. Trên LAN đầu, MAC nguồn là A và đích là cổng R phía A. Trên LAN sau, MAC nguồn là cổng R phía B và đích là B. IP nguồn và đích vẫn là A và B.

### Mô phỏng switch theo từng frame

1. Học MAC **nguồn** và cổng vào, làm mới thời hạn. Bảng switch lưu MAC → cổng.
2. Tra MAC **đích**. Nếu đã biết và ở cổng khác, chỉ gửi cổng đó. Nếu cùng cổng vào, lọc bỏ. Nếu chưa biết hoặc là broadcast, phát ra các cổng còn lại cùng VLAN.
3. Cập nhật riêng từng switch thực sự nhận frame. Nhiều MAC có thể nằm sau cùng một cổng nối switch khác.

Hub tạo một miền va chạm chung. Theo quy ước đếm trong bài tập, mỗi đoạn nối vào switch tách miền va chạm. Một VLAN là một miền quảng bá. Router tách các miền quảng bá. Cổng access thường mang một VLAN, trunk 802.1Q mang nhiều VLAN có gắn thẻ. Liên lạc giữa VLAN cần định tuyến.

**Tự kiểm.** A gửi B khi bảng rỗng, switch học A rồi flood. B trả lời ngay, switch học B và chuyển riêng về cổng A. Nếu A và B cùng nằm sau một switch khác, switch phía trên có thể lọc frame khi đã biết cả hai cùng cổng.
