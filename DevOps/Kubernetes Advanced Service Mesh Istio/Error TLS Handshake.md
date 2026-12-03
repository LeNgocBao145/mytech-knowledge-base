# curl -H "Host: bookstore.local" --cacert certs/ca.crt [https://localhost:8443/productpage](https://localhost:8443/productpage) sao lại không được ?

Lệnh này thất bại vì với kết nối **HTTPS**, quá trình bắt tay bảo mật TLS diễn ra **trước** khi header HTTP (`-H "Host: bookstore.local"`) được gửi đi, nên `curl` hoàn toàn bỏ qua header `Host` ở giai đoạn thiết lập kết nối và chỉ dùng tên miền trên **URL (`localhost`)**.

Cụ thể có 2 điểm nghẽn xảy ra ngay tại tầng TLS:

1. **Sai lệch SNI (Server Name Indication) khiến Envoy từ chối kết nối:**
    
    - Khi mở kết nối HTTPS, `curl` lấy tên miền trên URL (`localhost`) đưa vào trường **SNI** của gói tin `ClientHello`.
        
    - Trên `istio-ingressgateway`, Envoy dựa vào SNI để chọn đúng listener filter chain và bộ chứng chỉ TLS đã khai báo trong Istio `Gateway` (`hosts: ["bookstore.local"]`). Vì nhận được SNI là `localhost` thay vì `bookstore.local`, Envoy không tìm thấy cấu hình khớp nên ngắt kết nối ngay từ bước TLS handshake (thường báo lỗi `SSL_ERROR_SYSCALL` hoặc `tlsv1 unrecognized name`).
        
2. **Lỗi xác thực tên miền trên chứng chỉ (Hostname Verification):**
    
    - `curl` luôn đối chiếu `Subject Alternative Name (SAN)` trong chứng chỉ máy chủ trả về với tên miền trên **URL** (`localhost`). Vì chứng chỉ được ký cho `bookstore.local`, `curl` sẽ chặn kết nối do không khớp với `localhost`.
        

### Cách khắc phục

Thay vì dùng `-H "Host: ..."`, bạn hãy dùng cờ **`--resolve`** để ánh xạ nội bộ tên miền `bookstore.local` về `127.0.0.1` và gọi thẳng tên miền đó trên URL:

Bash

```
curl -i --resolve bookstore.local:8443:127.0.0.1 --cacert certs/ca.crt https://bookstore.local:8443/productpage
```

**Tại sao lệnh này hoạt động (dù URL vẫn dính `:8443`)?**

- **Ở tầng TLS:** `curl` gửi đúng `SNI = bookstore.local` cho Envoy, nhận về chứng chỉ của `bookstore.local` và xác thực thành công với `certs/ca.crt`.
    
- **Ở tầng HTTP (Routing):** Dù `curl` gửi header `Host: bookstore.local:8443`, [[Istio]] `VirtualService` mặc định tự động cắt bỏ phần `:8443` trước khi so khớp với `hosts: ["bookstore.local"]`, nên request vẫn được định tuyến chính xác tới dịch vụ `productpage` (khác với tính năng `httpsRedirect` ở cổng HTTP vốn giữ nguyên chuỗi `:8080` khi tạo URL chuyển hướng).
    

**Xác nhận thành công:** Terminal trả về mã trạng thái `HTTP/2 200` (hoặc `HTTP/1.1 200 OK`) kèm mã nguồn HTML của trang Productpage. Nếu thêm cờ `-v` vào lệnh trên, bạn sẽ thấy log xác nhận `SSL certificate verify ok` với `subject: CN=bookstore.local`.