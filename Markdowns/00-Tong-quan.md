# IT005 · Tổng quan và lộ trình ôn cuối kỳ

**Chương 4 và 5 chiếm 62/80 câu (77,5%).** Bắt đầu bằng địa chỉ IP và subnet, sau đó dùng chính sơ đồ các mạng vừa chia để luyện ARP và switch. Hai cụm lặp lại ở cả hai đề là Dijkstra và đồ thị TCP, mỗi cụm 3 câu mỗi đề.

## Phân bố theo chương

| Tài liệu | [Đề 1](De-1.md) | [Đề 2](De-2.md) | Tổng | Tỷ lệ |
|---|---:|---:|---:|---:|
| [1. Hiệu suất và phân tầng](01-Gioi-thieu.md) | 2 | 1 | 3 | 3,75% |
| [2. Ứng dụng](02-Ung-dung.md) | 1 | 4 | 5 | 6,25% |
| [3. Vận chuyển](03-Van-chuyen.md) | 5 | 5 | 10 | 12,5% |
| [4. Tầng mạng](04-Tang-mang.md) | 21 | 17 | 38 | 47,5% |
| [5. Liên kết và LAN](05-Lien-ket.md) | 11 | 13 | 24 | 30% |
| **Tổng** | **40** | **40** | **80** | **100%** |

Tỷ lệ tính theo số lượt câu trong hai đề LostTime CK1. Mỗi câu chiếm 1,25% mẫu gộp, các câu dùng chung hình vẫn tính riêng. Đây là tần suất tham khảo. Đề cương IT005 xác định phạm vi thi và không công bố trọng số điểm.

## Phân bố theo nội dung

| Chương | Phần cần học | Đề 1 | Đề 2 | Tỷ lệ trên 80 câu |
|---|---|---:|---:|---:|
| 1 | Độ trễ và store-and-forward | 2 | 1 | 3,75% |
| 2 | Web, cổng dịch vụ và HTTP | 1 | 3 | 5% |
| 2 | DNS | 0 | 1 | 1,25% |
| 3 | Bắt tay và cửa sổ TCP | 2 | 2 | 5% |
| 3 | Đồ thị tắc nghẽn TCP | 3 | 3 | 7,5% |
| 4 | Địa chỉ IP, mask và subnet | 11 | 9 | 25% |
| 4 | DHCP và NAT | 3 | 2 | 6,25% |
| 4 | Bảng chuyển tiếp và lệnh mạng | 3 | 0 | 3,75% |
| 4 | Định tuyến và Dijkstra | 3 | 4 | 8,75% |
| 4 | Phân mảnh IPv4 | 1 | 2 | 3,75% |
| 5 | Parity, CRC và phát hiện lỗi | 4 | 3 | 8,75% |
| 5 | CSMA/CD | 1 | 2 | 3,75% |
| 5 | Switch và miền mạng | 2 | 5 | 8,75% |
| 5 | ARP, MAC và IP theo chặng | 4 | 3 | 8,75% |

Mỗi câu được xếp vào một phần theo thao tác chính. Đề 1 câu 19 về lệnh mạng xếp chương 4, câu 39 theo dõi IP qua sơ đồ LAN xếp chương 5. Đề 2 câu 10 đọc cả IP và MAC xếp chương 4, câu 2 về lỗi khung xếp chương 5. Xem số câu cụ thể trong hai tệp đề.

## Phạm vi cần học thêm ngoài các dạng đã gặp

- Chương 1 học 1.4–1.5, gồm cả thông lượng, mất gói và đóng gói. Bỏ 1.1–1.3 theo Note.
- Chương 2 học 2.1–2.4, dành thời gian cho email, DNS và cache dù đề mẫu ít hỏi. Bỏ 2.5 lập trình socket.
- Chương 3 học toàn bộ. Với 3.4, nhớ vấn đề từng phiên bản rdt giải quyết và mô phỏng GBN, SR.
- Chương 4 học 4.1–4.5, kể cả IPv6, thuật toán định tuyến và ICMP. Phần chia mạng có bổ sung từ PowerPoint IP.
- Chương 5 học 5.2–5.4. Phân biệt ba nhóm đa truy cập, giải thích chi tiết CD và CA, ôn cả VLAN.

## Lộ trình gợi ý 7 buổi

Mỗi buổi khoảng 90 phút. Với buổi 1–5, dành 25 phút đọc, 50 phút tự giải và 15 phút ghi lỗi. Giữ Đề 2 để thi thử trước khi mở phần tự chữa.

| Buổi | Việc cần làm                                                                          | Mốc tự kiểm                                                        |
| ---- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 1    | Ôn nhị phân, mask, private IP. Làm Đề 1 câu 1, 2, 4, 7, 11, 13, 17, 22, 26, 35, 40    | Đúng ít nhất 9/11 và ghi đủ network, broadcast, host               |
| 2    | Học router, DHCP, NAT, IPv6, ICMP. Làm câu 5, 9, 12, 18, 19, 25, 27, 32–34            | Tự lập bảng Dijkstra và kiểm tổng tải các mảnh                     |
| 3    | Mô phỏng ARP và switch, đếm miền, chia VLAN. Làm câu 3, 14, 16, 37–39                 | Viết đúng IP và MAC hai phía router                                |
| 4    | Học parity, CRC, CSMA/CD và CA. Ôn trễ và phân tầng. Làm câu 6, 8, 21, 23, 24, 31, 36 | Tự chia XOR và giải thích khác biệt giữa bit đầu và bit cuối       |
| 5    | Học UDP, rdt, GBN, SR, TCP. Làm câu 10, 15, 28–30                                     | Vẽ lại tình huống mất một gói và đọc đúng hai kiểu giảm cwnd       |
| 6    | Ôn HTTP, DNS, SMTP, làm câu 20*. Dùng thời gian còn lại làm lại câu sai Đề 1          | Tự kể từ lúc tra DNS tới khi nhận trang và phân biệt các mã HTTP   |
| 7    | Làm Đề 2 trong 75 phút, dành 15 phút đánh dấu câu sai hoặc đoán                       | Với từng lỗi, ghi số câu, quy tắc cần nhớ và cách kiểm tra lần sau |

Nếu chỉ còn ba ngày, ghép buổi 1–2 vào ngày đầu, 3–4 vào ngày hai và 5–7 vào ngày cuối. Ưu tiên giữ trọn 75 phút làm đề.
