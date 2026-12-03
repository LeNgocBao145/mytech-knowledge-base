# Panic mode

**Panic mode** (trong Envoy/[[Istio]] là cơ chế kiểm soát qua `healthyPanicThreshold` / `outlierDetection.minHealthPercent`) là **van an toàn ngăn load balancer làm rỗng hoàn toàn pool endpoint**, buộc Envoy bỏ qua trạng thái "không khỏe mạnh" và tiếp tục chia tải cho toàn bộ endpoint khi số lượng endpoint lành mạnh rớt xuống quá thấp.

- **Bài toán panic mode giải quyết:** Khi `outlierDetection` đá dần các Pod lỗi ra khỏi pool, nếu quá nhiều Pod bị loại (hoặc toàn bộ Pod đều có lỗi ngắt quãng), pool có thể cạn sạch endpoint. Khi đó sidecar không còn đích đến nào và trả về hàng loạt `503 UH` (`no_healthy_upstream`).
    
- **Cách panic mode hoạt động:** Nếu tỷ lệ endpoint khỏe mạnh thấp hơn ngưỡng panic (mặc định của Envoy là **50%**), Envoy sẽ chuyển sang panic mode: thay vì drop ngay lập tức vì "không có endpoint healthy", nó rải request đều cho **tất cả** endpoint hiện có. Mục tiêu là giữ cơ hội thành công cho một phần request thay vì sập/lỗi 100% toàn bộ request.
    
- **Điểm mấu chốt trong [[Istio]] (`DestinationRule`):** [[Istio]] ánh xạ cấu hình này qua `outlierDetection.minHealthPercent`, nhưng **mặc định là `0`** (tức là **tắt panic mode**). Khi kiểm tra cấu hình cluster trên sidecar bằng `istioctl proxy-config cluster ... -o json`, phần `"healthyPanicThreshold": {}` rỗng chính là dấu hiệu cho thấy ngưỡng panic đang ở `0`.
    

### So sánh khi bật panic mode vs tắt panic mode (như cấu hình strict trong bài)

- **Khi tắt panic mode (`minHealthPercent: 0`):** Nếu cấu hình gắt như `consecutive5xxErrors: 1` và `maxEjectionPercent: 100` trên cụm toàn Pod lỗi, cả hai Pod đều bị eject và mọi request tiếp theo sẽ dính `503 UH` ngay tại sidecar cho đến khi hết thời gian phạt.
    
- **Khi bật panic mode (ví dụ `minHealthPercent: 50`):** Khi tỷ lệ endpoint `OK` rơi xuống dưới **50%**, Envoy không khóa cứng toàn bộ traffic ở tầng sidecar nữa mà vẫn đẩy traffic qua các endpoint sẵn có (chấp nhận tỷ lệ lỗi tương ứng với độ hỏng của Pod, thay vì lỗi 100% do rỗng pool).
    

Tuy nhiên, panic mode chỉ là **lớp chống rỗng pool**, không sửa được bản chất service lỗi hàng loạt — nếu toàn bộ replica đều lỗi build, chiến lược đúng vẫn là canary/rollback thay vì dựa vào outlier detection.

# Cái này có giống PDB trong k8s ?

**Không, hai cơ chế này giải quyết hai bài toán hoàn toàn khác nhau ở hai tầng khác nhau** — một cái bảo vệ số lượng Pod còn sống khi hạ tầng bảo trì, còn một cái quyết định cách chia traffic khi ứng dụng đang lỗi.

Chào Bảo, dù cả hai đều có ngưỡng "tối thiểu" để tránh dịch vụ chết sạch, cơ chế vận hành của **Panic Mode (Istio/Envoy)** và **[[PodDisruptionBudget]] - PDB (Kubernetes)** ngược nhau về bản chất:

|Tiêu chí|Panic Mode (`minHealthPercent` / `healthyPanicThreshold`)|PodDisruptionBudget (`PDB`)|
|---|---|---|
|**Tầng hoạt động**|**Data plane / Load balancer** (Envoy sidecar).|**Control plane / Cluster management** (Kubernetes API).|
|**Tình huống kích hoạt**|Pod **đang chạy** nhưng trả lỗi (5xx/timeout) và bị Outlier Detection đá dần khỏi pool.|Quản trị viên/hệ thống chủ động **xóa hoặc di dời Pod** ([[drain node]], scale down, nâng cấp cluster).|
|**Hành động thực thi**|**Bỏ qua trạng thái lỗi**, xả traffic vào _tất cả_ Pod (kể cả Pod đang bị đánh dấu unhealthy) để tránh rỗng pool.|**Chặn lệnh xóa Pod** (từ chối API eviction) để giữ lại đủ số Pod tối thiểu đang chạy.|
|**Tác động lên Pod**|Không ngăn Pod bị restart hay bị xóa; chỉ thay đổi cách định tuyến request.|Bảo vệ vòng đời vật lý của Pod trong cluster.|

### Ví dụ để thấy sự khác biệt rõ nhất

- **Với PDB (`minAvailable: 2` trên 3 Pod):** Khi Bảo chạy `kubectl drain node-1`, Kubernetes thấy nếu tắt thêm Pod trên node này thì chỉ còn 1 Pod chạy →→ Kubernetes **từ chối không cho tắt Pod** cho đến khi có Pod thay thế.
    
- **Với Panic Mode (`minHealthPercent: 50` trên 3 Pod):** Cả 3 Pod vẫn đang `Running` trong K8s, nhưng 2 Pod dính lỗi 500 và bị Envoy eject khỏi pool. Tỷ lệ khỏe mạnh tụt xuống còn 1/3≈33%1/3≈33% (dưới ngưỡng 50%) →→ Envoy vào **panic mode** và tiếp tục chia request đều cho cả 3 Pod (thay vì dồn 100% traffic làm sập nốt Pod thứ 3 còn lại hoặc trả `503 UH` khi cả 3 đều lỗi).
    

Nói ngắn gọn: **PDB ngăn chặn việc mất Pod chủ động**, còn **Panic mode ngăn chặn việc Envoy tự "tắt đường" routing** khi quá nhiều Pod bị lỗi bị động.

# Tại sao không đặt traffic policy ở VirtualService luôn?

Vì **routing (chọn đích đến)** và **load balancing / connection policy (cách giao tiếp với đích đến đó)** thuộc về **hai đối tượng cấu hình (Envoy xDS) và hai quyền sở hữu (ownership) hoàn toàn khác nhau**.

Chào Bảo, có 3 lý do kiến trúc cốt lõi khiến Istio tách `trafficPolicy` sang `DestinationRule` thay vì nhét chung vào `VirtualService`:

### 1. Ánh xạ trực tiếp sang kiến trúc của Envoy (`Route` vs `Cluster`)

Bên dưới Istio, cấu hình được dịch ra 2 thành phần tách biệt của Envoy proxy:

- **`VirtualService` →→ Envoy `RouteConfiguration`:** Quyết định request khớp với URL/Header nào thì rẽ vào **Cluster** nào (tương đương `host` + `subset`), kèm theo hành vi trên từng request (`timeout`, `retries`, `fault`).
    
- **`DestinationRule` →→ Envoy `Cluster`:** Định nghĩa chính sách vận hành của bản thân cụm endpoint đích đó (`loadBalancer`, `connectionPool`, `outlierDetection`, `tls`).
    

Trong Envoy, các thuộc tính như `outlierDetection` hay `connectionPool` là thuộc tính của **Cluster** (nhóm các IP Pod), không phải của từng đường định tuyến (Route). Một Cluster có thể được nhiều Route khác nhau trỏ tới — nếu đặt `trafficPolicy` trong `VirtualService`, cùng một đích đến sẽ bị cấu hình chồng chéo hoặc xung đột mỗi khi có nhiều `VirtualService` cùng gọi tới nó.

### 2. Tái sử dụng và tránh lặp cấu hình (DRY)

Một service đích (ví dụ `payment-service`) thường nhận traffic từ nhiều nguồn khác nhau:

- Từ Ingress Gateway đi vào (cấu hình ở `VirtualService` của gateway).
    
- Từ `order-service` hoặc `cart-service` gọi nội bộ (có thể dùng default routing hoặc một `VirtualService` khác).
    

Nếu đặt `outlierDetection`, `connectionPool` hay `mTLS` trong `VirtualService`, Bảo sẽ phải khai báo lặp lại toàn bộ chính sách bảo vệ của `payment-service` ở mọi `VirtualService` gọi tới nó. Khi tách sang `DestinationRule` gắn với `host: payment-service`, **mọi caller trong mesh đều tự động thừa hưởng chung một chính sách kết nối và circuit breaking** mà không cần chạm vào `VirtualService`.

### 3. Phân tách quyền sở hữu (Separation of Concerns) trong team lớn

- **Team sở hữu `DestinationRule` (Service Owner):** Người viết ra `payment-service` hiểu rõ nhất service của mình chịu được bao nhiêu connection tối đa (`connectionPool`), lỗi 5xx như thế nào thì nên eject (`outlierDetection`), và có những phiên bản (`subsets: v1, v2`) nào. Họ quản lý `DestinationRule` của chính service đó.
    
- **Team sở hữu `VirtualService` (Traffic / Product / Platform Owner):** Người điều phối luồng nghiệp vụ quyết định chia 10% traffic sang `v2` (`weight`), tăng `timeout` cho riêng endpoint `/export-report`, hoặc inject lỗi để chạy chaos testing mà không làm thay đổi giới hạn an toàn của backend.
    

Ngoài ra, ngay cả khi hệ thống **không tạo bất kỳ `VirtualService` nào**, Istio vẫn tự dùng routing mặc định của Kubernetes Service và áp dụng ngay `DestinationRule` (circuit breaking, outlier detection, load balancer) cho service đó.