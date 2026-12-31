# IT005 · LostTime CK1 · Đề 2

Nguồn [BHTCNPM] NMMMT LostTime CK1 DE2.pdf, 8 trang, 40 câu. Bản quét ghi mã đề 111, thời gian 75 phút. Câu 2 hỏi tầng kiểm tra lỗi khung nên xếp vào 5.2.

## [Chương 1](01-Gioi-thieu.md) · 1 câu · 2,5%

- **Câu 19 — Độ trễ và store-and-forward.** Tách L/R và d/v, xác định đề hỏi bit đầu hay cả gói.

## [Chương 2](02-Ung-dung.md) · 4 câu · 10%

- **Câu 8, 9, 36 — Web, cổng dịch vụ và HTTP.** Đọc Host, cổng ghi trong URL, cookie và nhóm mã phản hồi.
- **Câu 17 — DNS.** Phân biệt tên máy chủ trong NS với địa chỉ của nó.

## [Chương 3](03-Van-chuyen.md) · 5 câu · 12,5%

- **Câu 11, 18 — Bắt tay và cửa sổ TCP.** SYN dùng một số thứ tự. Phân biệt Receive Window với giới hạn gửi min(rwnd, cwnd).
- **Câu 26, 27, 28 — Đồ thị tắc nghẽn TCP.** Xác định nguyên nhân giảm, ngưỡng mới và pha tăng theo RTT.

## [Chương 4](04-Tang-mang.md) · 17 câu · 42,5%

- **Câu 1, 5, 10, 13, 14, 16, 29, 30, 31 — Địa chỉ IP, mask và subnet.** Tìm prefix, bước nhảy, network, broadcast và host hợp lệ. Đọc địa chỉ giao diện từ ipconfig.
- **Câu 12, 15 — DHCP và NAT.** Xác định cấu hình được cấp và phía LAN/WAN của bản dịch địa chỉ.
- **Câu 6, 23, 24, 25 — Định tuyến và Dijkstra.** Khởi tạo khoảng cách, dựng cây rồi suy ra chặng đầu.
- **Câu 32, 33 — Phân mảnh IPv4.** Tách header, nhân offset với 8 và kiểm tra MF.

## [Chương 5](05-Lien-ket.md) · 13 câu · 32,5%

- **Câu 2, 34, 40 — Parity, CRC và phát hiện lỗi.** Dò hàng và cột sai, xác định phép chia CRC thuộc bên gửi hay bên nhận.
- **Câu 4, 7 — CSMA/CD.** Xếp đúng thứ tự nghe, truyền, phát hiện va chạm, jam và chờ ngẫu nhiên.
- **Câu 3, 20, 21, 22, 39 — Switch và miền mạng.** Học nguồn, tra đích, cập nhật từng bảng và đếm miền quảng bá.
- **Câu 35, 37, 38 — ARP, MAC và IP theo chặng.** Chọn MAC đích theo subnet và viết lại hai MAC sau mỗi router.

## Tự chữa các cụm bài

- **Câu 1.** 192.168.1.153/28 thuộc khối .144–.159. Gateway phải là host cùng mạng, trong các lựa chọn có .145.
- **Câu 8–10.** Cổng 5000 thuộc server. Cookie giúp liên kết các lần thêm hàng. Trong ipconfig, đọc IPv4 Address và Physical Address cùng giao diện, tránh lấy Default Gateway.
- **Câu 19.** Riêng trễ lan truyền bằng 5.000.000/(2 × 10⁸) = 0,025 giây. Đổi kích thước gói từ byte sang bit trước khi cộng L/R.
- **Câu 20–22.** Bắt đầu với hai bảng rỗng. Theo thứ tự H ↔ F, J ↔ H, K ↔ B, A ↔ B, xét cả chiều đi và về. Nếu switch 2 đã học B ngay trên cổng nhận frame từ A thì lọc frame tại đó.
- **Câu 23–28.** Tách đồ thị mạng khỏi đồ thị TCP. Với Dijkstra, D ban đầu chỉ hữu hạn ở các láng giềng của u và u. Với TCP, câu 28 yêu cầu cộng số segment từng vòng đến khi tổng đạt 25.
- **Câu 29–31.** Mạng 172.23.150.0/23 chia đều để chứa tối đa 123 host mỗi LAN cần /25, mỗi khối 126 host. Có bốn khối bắt đầu ở 150.0, 150.128, 151.0 và 151.128. Dùng ba khối, còn một dự phòng. Địa chỉ .151.127 là broadcast của khối .151.0/25.
- **Câu 32–33.** Mảnh cuối có 1.240 − 20 = 1.220 byte tải. Trước nó có 370 × 8 = 2.960 byte, tổng tải 4.180 byte. Nếu hai mảnh đầu đầy và bằng nhau thì MTU = 2.960/2 + 20 = 1.500 byte.
- **Câu 36–38.** Trong 200, 304, 404, 302 chỉ 404 là lỗi. Khi A gửi B khác mạng, frame đầu hướng tới MAC router. Khi gói trả lời tới A, MAC nguồn là cổng router cùng LAN với A.

[So sánh hai đề và xem lịch ôn](00-Tong-quan.md)
