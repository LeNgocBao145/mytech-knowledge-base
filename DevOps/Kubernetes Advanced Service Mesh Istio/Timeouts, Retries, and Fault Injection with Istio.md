# Giới hạn kiến trúc bên trong **Envoy**

Các HTTP filter chạy nối tiếp nhau theo thứ tự cố định, trong đó bộ lọc tạo độ trễ (`fault filter`) đứng **trước** bộ lọc đếm giờ (`router`). Vì vậy, đồng hồ đếm `timeout` chỉ bắt đầu bấm giờ **sau khi** thời gian `delay` đã chạy xong hoàn toàn.

### 1. Giải mã cơ chế: Điều gì xảy ra bên trong Envoy?

Trong [[Istio]], cấu hình `VirtualService` của một dịch vụ (ví dụ `reviews`) thực chất được `istiod` đẩy vào **Envoy sidecar của service gọi nó** (tức là outbound Envoy của `productpage`).

Nếu bạn cấu hình cả `delay: 5s` lẫn `timeout: 2s` trên cùng `VirtualService` của `reviews`, cả hai quy tắc này sẽ nằm chung trong một chuỗi xử lý (filter chain) của `productpage` Envoy theo đúng thứ tự sau:

1. **Bước 1 — Chạy `envoy.filters.http.fault` (Tạo độ trễ):** Khi `productpage` gửi request gọi `reviews`, gói tin chạm vào `fault filter` đầu tiên. Envoy giữ request đứng yên tại đây đủ **5 giây**. Trong suốt 5 giây này, request chưa đi tới bộ định tuyến nên **đồng hồ timeout chưa hề chạy**.
    
2. **Bước 2 — Chạy `envoy.filters.http.router` (Định tuyến & Bấm giờ timeout):** Hết 5 giây, `fault filter` mới thả request đi tiếp sang `router`. Lúc này `router` mới bắt đầu **bấm đồng hồ đếm ngược 2 giây** và đẩy request qua mạng tới Pod `reviews`.
    
3. **Kết quả phản tác dụng:** Nếu `reviews` xử lý thực tế mất `0.1s` rồi trả về, `router` thấy `0.1s < 2s` nên trả về **`200 OK`**. Dù tổng thời gian thực tế lên tới `5.1s`, tính năng `timeout: 2s` hoàn toàn không bao giờ kích hoạt.
    

### 2. Tại sao phải đặt `delay` ở hop tiếp theo (`ratings`)?

Trong kiến trúc Bookinfo, luồng gọi diễn ra qua 2 chặng (hop): **`productpage` → `reviews` → `ratings`**. Để ép đồng hồ `timeout` của chặng trước phải đếm cả thời gian `delay` của chặng sau, bạn buộc phải tách hai cấu hình này sang **hai Envoy sidecar khác nhau**:

- Đặt **`timeout: 2s`** trên route tới **`reviews`** → Quy tắc này nằm ở **Envoy của `productpage`**.
    
- Đặt **`delay: 5s`** trên route tới **`ratings`** → Quy tắc này nằm ở **Envoy của `reviews`**.
    

Luồng thời gian thực tế lúc này sẽ diễn ra như sau:

1. **`t = 0.0s` (`productpage` gọi `reviews`):** Request đi qua `router` trên Envoy của `productpage`. Đồng hồ **`timeout: 2s` chính thức bắt đầu đếm** và request được gửi sang `reviews`.
    
2. **`t = 0.05s` (`reviews` gọi `ratings`):** Code bên trong `reviews` gọi tiếp sang `ratings`. Request này đi vào `fault filter` trên Envoy của `reviews` và bị **giữ đứng yên 5 giây** trước khi được phép gửi tới `ratings`.
    
3. **`t = 2.0s` (Timeout kích hoạt):** Lúc này `reviews` vẫn đang bị kẹt ở bước chờ `ratings` (mới trôi qua `1.95s` trên tổng `5s` delay) nên chưa thể trả lời `productpage`. Ở phía ngoài, đồng hồ trên `router` của `productpage` đã chạm mốc **2 giây**, lập tức ngắt kết nối và trả về lỗi **`504 Gateway Timeout`** (`upstream request timeout`).
    

|**Cách cấu hình**|**Vị trí thực thi trong Envoy**|**Thời điểm bắt đầu đếm timeout: 2s**|**Kết quả khi gọi productpage**|
|---|---|---|---|
|**`delay: 5s` + `timeout: 2s`** cùng nằm trên `reviews`|Chung 1 Envoy (`productpage`)|Sau khi 5s delay đã kết thúc|Trả về **`200 OK`** sau ~5.1s (Timeout vô tác dụng)|
|**`timeout: 2s`** trên `reviews`, **`delay: 5s`** trên `ratings`|Tách 2 Envoy (`productpage` đếm giờ, `reviews` chịu trễ)|Ngay khi `productpage` bắt đầu gọi `reviews`|Ngắt kết nối đúng tại mốc **2.0s**, trả về **`504 Gateway Timeout`**|