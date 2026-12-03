### 1. Vì sao cài Jaeger qua add-on rồi vẫn phải cấu hình `extensionProviders`?

Việc chạy `./cluster/addons.sh jaeger` chỉ đơn thuần là **deploy Pod và [[Service]] của Jaeger** (nơi nhận và lưu trữ dữ liệu trace) vào cluster. Bản thân [[Istio]] và các Envoy sidecar lúc này vẫn chưa biết đến sự tồn tại của Jaeger.

Để tracing hoạt động, Istio tách biệt thành **3 bước độc lập**:

1. **Cài đặt Backend (Jaeger):** Dựng nơi nhận dữ liệu (chính là bước chạy add-on).
    
2. **Khai báo địa chỉ (`extensionProviders` trong `MeshConfig`):** Đây giống như việc lưu "danh bạ" cho Istio. Bạn phải khai báo tên provider (ví dụ: `jaeger`), giao thức giao tiếp và địa chỉ [[Service]] (`zipkin.istio-system.svc.cluster.local:9411`) để control plane (`istiod`) biết nơi đẩy cấu hình cho các Envoy proxy.
    
3. **Bật tính năng (`Telemetry` API):** Dù đã có trong danh bạ, mặc định Istio không gửi trace để tiết kiệm tài nguyên. Bạn cần tạo resource `Telemetry` gọi tên `jaeger` đã khai báo ở bước 2 và quy định tỷ lệ lấy mẫu (`randomSamplingPercentage`) để chính thức kích hoạt việc gửi span.
    

_(Tóm lại: Add-on là **dựng server**, `extensionProviders` là **khai báo địa chỉ server đó với Istio**, còn `Telemetry` là **bật công tắc gửi dữ liệu**)._

### 2. Zipkin là gì?

**Zipkin** (bạn gõ nhầm nhẹ thành _Zipskin_) là một hệ thống distributed tracing (theo dõi phân tán) mã nguồn mở rất phổ biến, ban đầu được phát triển bởi Twitter.

Trong ngữ cảnh của bài viết bạn đang đọc, chữ `zipkin` xuất hiện ở hai vai trò:

- **Là một chuẩn giao thức / định dạng dữ liệu (Zipkin API & B3 format):** Bên cạnh việc là một phần mềm độc lập, định dạng dữ liệu span của Zipkin và bộ HTTP headers của nó (`x-b3-traceid`, `x-b3-spanid`, `b3`...) đã trở thành chuẩn giao tiếp chung trong hệ sinh thái microservice.
    
- **Cầu nối tương thích với Jaeger:** Jaeger hỗ trợ nhận dữ liệu theo đúng định dạng của Zipkin. Khi bạn cài Jaeger add-on của Istio, nó tạo sẵn một Kubernetes Service tên là `zipkin` lắng nghe ở cổng `9411` (cổng mặc định của Zipkin). Do đó, trong cấu hình `extensionProviders` của Istio, bạn khai báo loại provider là `zipkin` để Envoy gửi dữ liệu theo chuẩn Zipkin sang cho Jaeger xử lý.

# Zipkin có giống OpenTelemetry không?

**Không hẳn — chúng thuộc hai tầng khác nhau, dù có liên quan mật thiết và tương thích với nhau.**

Cách phân biệt ngắn gọn nhất:

- **Zipkin** là một **hệ thống Tracing hoàn chỉnh (Backend + UI)** — nơi nhận, lưu trữ và hiển thị giao diện biểu đồ trace (tương tự như Jaeger).
    
- **OpenTelemetry (OTel)** là một **bộ chuẩn và công cụ thu thập dữ liệu (SDK + Collector)** — giúp ứng dụng/hệ thống tạo ra, chuẩn hóa và đẩy dữ liệu (không chỉ Traces mà còn cả Metrics và Logs) đi nơi khác. OTel **không có** database lưu trữ hay giao diện xem trace của riêng nó.
    

### So sánh trực diện Zipkin vs OpenTelemetry

|Tiêu chí|Zipkin|OpenTelemetry (OTel)|
|---|---|---|
|**Vai trò chính**|**Backend lưu trữ & UI** để xem trace (giống Jaeger).|**Chuẩn hóa & thu thập** dữ liệu (SDK, Agent, Collector).|
|**Phạm vi dữ liệu**|Chỉ làm **Tracing**.|Đủ cả 3 trụ cột: **Traces, Metrics, Logs**.|
|**Giao diện (UI)**|Có sẵn Web UI để tìm kiếm và xem biểu đồ span.|**Không có UI** (phải đẩy dữ liệu sang Jaeger, Zipkin, Tempo, Datadog...).|
|**Chuẩn Header**|Dùng chuẩn **B3** (`x-b3-traceid`, `b3`...).|Mặc định dùng chuẩn **W3C** (`traceparent`, `tracestate`), nhưng hỗ trợ cả B3.|

### Mối quan hệ thực tế trong hệ thống

Hai thằng này không loại trừ nhau mà thường **phối hợp với nhau**:

1. **Dùng OTel để thu thập, Zipkin (hoặc Jaeger) để hiển thị:** Bạn gắn thư viện OpenTelemetry vào code (hoặc dùng OTel Collector như bài viết có nhắc ở mục _What Changes in Production_), sau đó cấu hình OTel xuất (export) dữ liệu sang Zipkin hoặc Jaeger để xem trên giao diện.
    
2. **Trong Istio:** Istio hỗ trợ khai báo `extensionProviders` theo cả chuẩn `zipkin` (như bài lab đang dùng để gửi vào Jaeger) lẫn chuẩn `opentelemetry` (nếu bạn muốn Istio đẩy span sang một OTel Collector).