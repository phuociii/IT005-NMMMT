# Chương 3 · Tầng vận chuyển

Ôn toàn chương. Tra PDF khoảng trang 30–42 về UDP, 54–85 về rdt và pipeline, từ 86 về TCP.

## 3.1–3.3 Dịch vụ, ghép kênh và UDP

Tầng vận chuyển liên kết các tiến trình. Bên gửi ghép dữ liệu từ nhiều socket và thêm tiêu đề. Bên nhận phân kênh để chuyển đúng socket.

- UDP theo mô hình bài giảng dùng IP và cổng đích để phân kênh. Nhiều nguồn có thể gửi vào cùng socket. UDP giữ ranh giới bản tin, không bắt tay, có thể mất hoặc đảo thứ tự gói.
- TCP phân biệt kết nối bằng IP nguồn, cổng nguồn, IP đích, cổng đích. Hai client cùng tới cổng 80 vẫn có kết nối riêng. TCP cung cấp luồng byte tin cậy, đúng thứ tự và song công.
- Tiêu đề UDP dài 8 byte gồm bốn trường 16 bit là cổng nguồn, cổng đích, độ dài cả datagram và checksum. Cộng bù một các từ 16 bit, cộng vòng bit nhớ rồi đảo bit. Bên nhận cộng cả checksum, kết quả toàn 1 thì phép kiểm tra đạt.

## 3.4 Truyền tin cậy

| Phiên bản | Vấn đề và cách xử lý |
|---|---|
| rdt1.0 | Kênh lý tưởng, gửi và giao thẳng |
| rdt2.0 | Lỗi bit, dùng checksum, ACK/NAK và gửi lại. Phản hồi cũng có thể hỏng |
| rdt2.1 | Đánh số 0/1 để loại bản trùng khi gửi lại do phản hồi hỏng |
| rdt2.2 | Dùng ACK cho gói đúng gần nhất thay NAK |
| rdt3.0 | Có thể mất gói hoặc ACK, hết giờ thì truyền lại |

Stop-and-wait chỉ có một gói chờ ACK. Nếu ACK rất nhỏ, hiệu suất xấp xỉ (L/R)/(RTT + L/R). Pipeline cho phép nhiều gói đang chờ.

| Gửi 0, 1, 2, 3 và mất 1 | Go-Back-N | Selective Repeat |
|---|---|---|
| Nhận 2 và 3 | Bỏ, lặp ACK 0 | Giữ trong đệm, ACK riêng 2 và 3 |
| Hết giờ | Timer cho gói cũ nhất, gửi lại 1, 2, 3 | Timer riêng, chỉ gửi lại 1 nếu các ACK khác đã tới |
| Sau khi nhận 1 | Chờ lại 2 và 3 | Giao liên tiếp 1, 2, 3 |

Với k bit số thứ tự, cửa sổ gửi GBN tối đa 2ᵏ − 1. SR với hai cửa sổ bằng nhau dùng tối đa 2ᵏ⁻¹ để tránh nhầm vòng số.

## 3.5 TCP

1. A gửi SYN với Seq = x. B trả SYN + ACK với Seq = y, ACK = x + 1. A trả ACK = y + 1. Đề 1 câu 10 cho ACK = 100 nên SYN đầu có Seq = 99.
2. Seq là số byte đầu của đoạn. ACK là byte tiếp theo đang chờ liên tục. Nhận đủ 500 byte từ Seq 100 thì ACK 600. Nếu thiếu byte 600, các đoạn đến sau vẫn có thể làm phát sinh ACK 600 lặp.
3. SYN và FIN mỗi cờ dùng một số thứ tự. ACK thuần không tiêu thụ số thứ tự. Mỗi chiều kết thúc bằng FIN và ACK tương ứng.
4. TCP ước lượng RTT bằng trung bình có trọng số. TimeoutInterval = EstimatedRTT + 4 × DevRTT. Hết giờ thì truyền lại đoạn chưa xác nhận sớm nhất và tăng thời gian chờ.

**Điều khiển luồng** bảo vệ bộ đệm bên nhận. rwnd là dung lượng trống được quảng bá trong Receive Window. **Điều khiển tắc nghẽn** dùng cwnd tại bên gửi để hạn chế tải mạng. Dữ liệu chưa ACK tối đa bằng min(rwnd, cwnd). Nếu hai cửa sổ là 12 và 8 MSS, đã gửi 5 MSS chưa ACK, còn gửi thêm được 3 MSS.

## 3.6 Đọc đồ thị TCP Reno

- Slow start tăng khoảng gấp đôi mỗi RTT tới ngưỡng ssthresh. Congestion avoidance tăng khoảng 1 MSS mỗi RTT.
- Ba ACK trùng kích hoạt fast retransmit. Theo slide, đặt ngưỡng bằng nửa cửa sổ trước mất gói, vào fast recovery với cwnd = ssthresh + 3 MSS. Khi ACK mới xác nhận phần mất, trở về ngưỡng rồi tăng tuyến tính.
- Timeout đưa cwnd về 1 MSS và đặt lại ngưỡng xấp xỉ nửa cửa sổ trước mất. Đồ thị theo RTT có thể lược bước tăng tạm thời trong fast recovery.

**Luyện Đề 1 câu 28–30 và Đề 2 câu 26–28.** Đánh dấu điểm trước mỗi lần giảm để tính ngưỡng. Muốn tìm segment thứ k, cộng số segment gửi từng vòng tới khi tổng đạt k. Ví dụ 1, 2, 4, 8 cho tổng 1, 3, 7, 15 nên segment 12 thuộc vòng 4.
