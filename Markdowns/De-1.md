# IT005 · LostTime CK1 · Đề 1

Nguồn [BHTCNPM] NMMMT LostTime CK1 DE1.pdf, 8 trang, 40 câu. Câu HTTP sau câu 19 in số 40, được ghi 20* ở đây. Câu 40 cuối đề hỏi địa chỉ IP.

## [Chương 1](01-Gioi-thieu.md) · 2 câu · 5%

- **Câu 8, 31 — Độ trễ và store-and-forward.** Tách L/R và d/v, xác định đề hỏi bit đầu hay cả gói.

## [Chương 2](02-Ung-dung.md) · 1 câu · 2,5%

- **Câu 20* — Web, cổng dịch vụ và HTTP.** Đọc Host, cổng ghi trong URL, cookie và nhóm mã phản hồi.

## [Chương 3](03-Van-chuyen.md) · 5 câu · 12,5%

- **Câu 10, 15 — Bắt tay và cửa sổ TCP.** SYN dùng một số thứ tự. Phân biệt Receive Window với giới hạn gửi min(rwnd, cwnd).
- **Câu 28, 29, 30 — Đồ thị tắc nghẽn TCP.** Xác định nguyên nhân giảm, ngưỡng mới và pha tăng theo RTT.

## [Chương 4](04-Tang-mang.md) · 21 câu · 52,5%

- **Câu 1, 2, 4, 7, 11, 13, 17, 22, 26, 35, 40 — Địa chỉ IP, mask và subnet.** Tìm prefix, bước nhảy, network, broadcast và host hợp lệ. Đọc địa chỉ giao diện từ ipconfig.
- **Câu 9, 12, 18 — DHCP và NAT.** Xác định cấu hình được cấp và phía LAN/WAN của bản dịch địa chỉ.
- **Câu 5, 19, 25 — Bảng chuyển tiếp và lệnh mạng.** Đối chiếu đích với mask, chọn tiền tố dài nhất và xác định gateway.
- **Câu 32, 33, 34 — Định tuyến và Dijkstra.** Khởi tạo khoảng cách, dựng cây rồi suy ra chặng đầu.
- **Câu 27 — Phân mảnh IPv4.** Tách header, nhân offset với 8 và kiểm tra MF.

## [Chương 5](05-Lien-ket.md) · 11 câu · 27,5%

- **Câu 6, 21, 23, 36 — Parity, CRC và phát hiện lỗi.** Dò hàng và cột sai, xác định phép chia CRC thuộc bên gửi hay bên nhận.
- **Câu 24 — CSMA/CD.** Xếp đúng thứ tự nghe, truyền, phát hiện va chạm, jam và chờ ngẫu nhiên.
- **Câu 14, 16 — Switch và miền mạng.** Học nguồn, tra đích, cập nhật từng bảng và đếm miền quảng bá.
- **Câu 3, 37, 38, 39 — ARP, MAC và IP theo chặng.** Chọn MAC đích theo subnet và viết lại hai MAC sau mỗi router.

## Tự chữa các cụm bài

- **Câu 1 và 4.** /29 có bước 8 nên .153 nằm trong khối .152–.159, host .153–.158. Với 172.16.10.0/23, hai octet cuối chạy từ 10.0 tới 11.255, host từ 172.16.10.1 tới 172.16.11.254.
- **Câu 7, 13 và 22.** /19 có 13 bit host, cấp được 8.190 host thông thường. Từ /16 sang /20 tạo 16 mạng. Từ /24 sang /26 tạo 4 mạng, mỗi mạng 62 host.
- **Câu 27.** Với header 20 byte, 1.980 byte còn lại của MTU phải làm tròn xuống 1.976 cho mảnh chưa cuối. Ba mảnh mới mang 5.928 trong 5.980 byte tải nên còn mảnh thứ tư.
- **Câu 28–30.** Khoanh các đoạn tăng gấp đôi. Khi tìm ngưỡng tại t = 24, lần ngược tới lần mất gói gần nhất và lấy nửa cửa sổ ngay trước lần mất đó.
- **Câu 32–34.** Dùng chung một bảng khoảng cách. Giữ riêng dòng khởi tạo cho câu 32, cột cha cuối cùng cho câu 33 và chặng đầu từ u cho câu 34.
- **Câu 37–39.** Vẽ từng LAN, đánh dấu cổng router cùng LAN với A. ARP request được flood trong LAN đó. Ở vị trí đề đánh số, xác định hai đầu liên kết để ghi MAC và hai máy đầu cuối để ghi IP.

[So sánh hai đề và xem lịch ôn](00-Tong-quan.md)
