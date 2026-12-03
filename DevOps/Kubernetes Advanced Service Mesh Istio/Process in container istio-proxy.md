### Cấu trúc tiến trình bên trong container `istio-proxy`

|**Container trong Pod**|**Tiến trình bên trong**|**Thời điểm tồn tại**|**Vai trò chính**|
|---|---|---|---|
|**`app`** (container ứng dụng)|Ứng dụng của bạn|Suốt vòng đời Pod|Xử lý logic nghiệp vụ.|
|**`istio-proxy`**|**`pilot-agent`** (`istio-agent`)|Suốt vòng đời Pod (**PID 1**)|Giữ kết nối gRPC tới `istiod`, xin/gia hạn chứng chỉ mTLS, giám sát Envoy.|
|**`istio-proxy`**|**`envoy`**|Suốt vòng đời Pod (Child process)|Chặn và định tuyến lưu lượng mạng vào/ra Pod theo quy tắc xDS.|

- **`pilot-agent` là tiến trình gốc (PID 1):** Khi Pod khởi động, Kubernetes chạy binary `pilot-agent` đầu tiên.
    
- **`envoy` là tiến trình con:** Ngay sau khi chạy, `pilot-agent` tự tạo tệp cấu hình khởi đầu (`bootstrap config`) và gọi lệnh khởi chạy `envoy` như một tiến trình con nằm cùng container.
    

### 2. Chiều giao tiếp thực tế giữa Pod và `istiod`

`istiod` **không** chủ động gọi API xuống Pod để tạo tiến trình hay đẩy cấu hình kiểu request thông thường. Chiều kết nối đi theo hướng ngược lại:

1. **Chủ động mở luồng gRPC hướng ra ngoài:** Ngay khi Pod vừa khởi động, `pilot-agent` dùng token của Kubernetes `ServiceAccount` gắn trên Pod để xác thực với `istiod`, sau đó mở và duy trì liên tục một **luồng kết nối gRPC hai chiều (persistent gRPC stream)** tới `istiod`.
    
2. **Đóng vai trò xDS Proxy nội bộ:** Thay vì để `envoy` giao tiếp trực tiếp với `istiod`, `envoy` kết nối cục bộ với `pilot-agent` qua Unix Domain Socket (`etc/istio/proxy/XDS`). Mọi thay đổi về `VirtualService`, `DestinationRule` hay `Gateway` được `istiod` đẩy qua luồng gRPC đang mở sẵn tới `pilot-agent`, rồi `pilot-agent` chuyển tiếp cho `envoy`.
    
3. **Cấp phát và xoay vòng chứng chỉ mTLS (SDS):** `pilot-agent` tự sinh khóa bí mật (private key) trong bộ nhớ, gửi yêu cầu ký chứng chỉ (CSR) lên `istiod`, nhận về chứng chỉ X.509 rồi nạp thẳng cho `envoy` và tự động gia hạn định kỳ trước khi chứng chỉ hết hạn.
    
4. **Giám sát và tắt an toàn:** Nếu tiến trình `envoy` gặp lỗi và dừng đột ngột, `pilot-agent` tự động khởi động lại `envoy` mà không làm sập Pod. Khi Pod nhận lệnh xóa (`SIGTERM`), `pilot-agent` giữ `envoy` hoạt động thêm một khoảng thời gian để xử lý nốt các kết nối đang mở trước khi thoát hẳn.
    

_(Ngoại lệ duy nhất không có container `istio-proxy` trong từng Pod là **Istio Ambient Mode** — chế độ không dùng sidecar của [[Istio]], khi đó việc xử lý mTLS tầng L4 được chuyển sang DaemonSet `ztunnel` chạy chung trên mỗi Node.)_