# Chương 1 · Hiệu suất và phân tầng

Theo đề cương IT005, tập trung 1.4 và 1.5 của slide Giới thiệu.

## 1.4 Độ trễ, mất gói và thông lượng

| Trễ tại một nút | Cách tính hoặc nhận biết |
|---|---|
| Xử lý | Kiểm tra lỗi, đọc tiêu đề và chọn cổng ra |
| Xếp hàng | Đợi các gói phía trước. Nếu còn n gói nguyên vẹn cùng cỡ thì chờ nL/R |
| Truyền | L/R giây để đẩy L bit lên đường truyền R bit/s |
| Lan truyền | d/v giây để tín hiệu đi d mét với vận tốc v m/s |

Cộng bốn thành phần theo từng chặng. Tăng tốc độ đường truyền làm giảm L/R. Rút ngắn đường dây làm giảm d/v.

**Ví dụ.** Gói 1.500 byte qua đường 10 Mb/s dài 200 km, v = 2 × 10⁸ m/s. Trễ truyền bằng 12.000/10⁷ = 1,2 ms, trễ lan truyền bằng 200.000/(2 × 10⁸) = 1 ms. Bỏ qua xử lý và hàng đợi, bit đầu đến sau 1 ms, bit cuối sau 2,2 ms.

### Store-and-forward

Router nhận đủ gói rồi mới gửi tiếp. Với H liên kết cùng tốc độ R, trễ lan truyền mỗi liên kết t, bỏ qua xử lý và chờ đợi, ta có các mốc sau.

- Bit đầu tới đích sau (H − 1)L/R + Ht. Đề 1 câu 31 hỏi mốc này.
- Bit cuối tới sau HL/R + Ht. Với P gói liên tiếp cùng cỡ, gói cuối hoàn tất sau (H + P − 1)L/R + Ht nhờ các liên kết hoạt động đồng thời.
- Với tốc độ khác nhau, cộng riêng L/Rᵢ cho từng chặng phải truyền đủ gói.

### Tải và thông lượng

Với a gói/giây, tải ρ = aL/R. Khi ρ tiến gần 1, thời gian chờ có thể tăng mạnh. Khi ρ > 1 kéo dài, dữ liệu đến nhanh hơn khả năng phục vụ. Bộ đệm hữu hạn đầy sẽ làm rơi gói.

Thông lượng trung bình = số bit nhận được / thời gian. Luồng qua các đường 10, 3 và 8 Mb/s đạt tối đa 3 Mb/s. Nếu 3 luồng chia đều đường 3 Mb/s, mỗi luồng đạt tối đa 1 Mb/s. Gửi tệp 5 MB ở mức này cần ít nhất 40 giây.

## 1.5 Năm tầng Internet

| Tầng | Đơn vị | Chức năng |
|---|---|---|
| Ứng dụng | Message | Quy định ý nghĩa bản tin HTTP, DNS, SMTP |
| Vận chuyển | TCP segment hoặc UDP datagram | Giao cho tiến trình qua cổng |
| Mạng | IP datagram | Chuyển giữa các máy qua router |
| Liên kết | Frame | Chuyển giữa hai nút kề nhau |
| Vật lý | Bit | Truyền tín hiệu |

Máy gửi lần lượt thêm tiêu đề, tầng liên kết có thể thêm đuôi kiểm lỗi. Máy nhận tháo từng lớp theo chiều ngược lại. Switch lớp 2 đọc MAC. Router bỏ khung cũ, tra IP đích, giảm TTL rồi đóng khung mới. OSI tách thêm tầng phiên và trình diễn từ nhóm chức năng ứng dụng.

**Tự kiểm.** Tăng gấp đôi kích thước gói trên cùng đường truyền làm trễ truyền tăng gấp đôi, trễ lan truyền giữ nguyên.
