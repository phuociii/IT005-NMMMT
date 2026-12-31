# Chương 2 · Tầng ứng dụng

Ôn 2.1–2.4. Tra PDF từ khoảng trang 18 về HTTP, 42 về cache, 54 về thư và 66 về DNS.

## 2.1 Nguyên lý

Trong client–server, máy chủ thường trực phục vụ nhiều máy khách. Trong P2P, mỗi peer có thể vừa yêu cầu vừa cung cấp dữ liệu. Tiến trình giao tiếp qua socket. IP xác định giao diện mạng, cổng giúp giao dữ liệu đúng dịch vụ.

Giao thức quy định loại bản tin, cú pháp, ý nghĩa trường và thời điểm gửi hoặc phản hồi. Chọn dịch vụ vận chuyển dựa trên độ tin cậy, độ trễ, thông lượng và bảo mật. Truyền tệp cần đủ byte theo thứ tự. Thoại trực tiếp có thể chịu một ít mất gói nhưng nhạy với trễ.

| Dịch vụ | Cổng máy chủ thường gặp |
|---|---|
| HTTP, HTTPS | 80, 443 |
| SMTP giữa máy chủ | TCP 25 |
| POP3, IMAP | TCP 110, 143 |
| DNS | UDP hoặc TCP 53 |

## 2.2 HTTP

Trong URL ở Đề 2 câu 8, cổng 5000 ghi sau tên máy chủ là cổng đích. Trình duyệt thường dùng cổng nguồn tạm thời. Trong Wireshark, dòng yêu cầu cho biết phương thức, đường dẫn và phiên bản. Host cho biết tên máy chủ. Dòng đầu phản hồi chứa mã trạng thái.

- GET lấy tài nguyên, HEAD lấy tiêu đề, POST gửi dữ liệu để xử lý, PUT tạo hoặc thay thế tài nguyên tại URI chỉ định.
- 200 thành công, 301 chuyển vĩnh viễn, 302 chuyển tạm thời, 304 dùng lại bản cache, 400 yêu cầu sai, 404 thiếu tài nguyên, 505 phiên bản HTTP chưa hỗ trợ.
- HTTP phi trạng thái. Máy chủ trả Set-Cookie chứa mã phiên. Trình duyệt gửi lại Cookie để máy chủ nhận ra giỏ hàng.
- Proxy cache trả bản còn mới tại chỗ. Khi cần xác thực, gửi GET kèm If-Modified-Since. Nếu nội dung chưa đổi, 304 tiết kiệm phần thân phản hồi.

**Đếm RTT theo HTTP/1.x.** RTT là thời gian khứ hồi. Bỏ qua DNS, TLS và thời gian truyền dữ liệu. Kết nối TCP mới cần 1 RTT bắt tay và 1 RTT yêu cầu đến khi nhận byte đầu. Với HTML và 3 ảnh tải tuần tự, HTTP không duy trì cần 8 RTT. Dùng lại kết nối cần 5 RTT. Nếu gửi đồng loạt 3 yêu cầu ảnh trên kết nối đã mở sau khi nhận HTML, tổng là 3 RTT.

## 2.3 Thư điện tử

Ứng dụng gửi → hàng đợi máy chủ gửi → SMTP qua TCP → hộp thư máy chủ nhận → người nhận đọc bằng POP3, IMAP hoặc webmail. SMTP lần lượt chào hỏi, khai báo người gửi và người nhận, truyền DATA rồi QUIT. MIME biểu diễn tệp đính kèm. POP3 thường tải thư về máy, IMAP đồng bộ thư mục và trạng thái trên máy chủ.

## 2.4 DNS

Máy khách hỏi resolver cục bộ. Nếu chưa có cache, resolver lần lượt hỏi máy chủ gốc, miền cấp cao rồi máy chủ có thẩm quyền. Truy vấn lặp nhận chỉ dẫn đến máy chủ tiếp theo. Truy vấn đệ quy yêu cầu phía được hỏi tìm kết quả cuối. TTL giới hạn thời gian lưu cache.

| Bản ghi | Name → Value |
|---|---|
| A / AAAA | Tên máy → IPv4 / IPv6 |
| NS | Miền → tên máy chủ DNS có thẩm quyền |
| CNAME | Bí danh → tên chuẩn |
| MX | Miền nhận thư → tên máy chủ thư |

**Tự kiểm.** Đề 2 câu 17 hỏi Value của NS. Muốn biết IP của máy chủ vừa tìm được, tra tiếp A hoặc AAAA cho tên đó.
