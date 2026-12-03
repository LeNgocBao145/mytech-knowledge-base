Cờ `--server-side` kích hoạt tính năng **Server-Side Apply (SSA)** của Kubernetes. Thay vì để máy trạm (`kubectl`) tự tính toán sự thay đổi và lưu trạng thái vào annotation của object, toàn bộ quá trình merge (gộp) cấu hình và theo dõi quyền sở hữu trường dữ liệu sẽ do chính **Kubernetes API Server** đảm nhiệm.

### Tại sao bài viết trên trang yêu cầu `--server-side`?

Như trong bài viết có đề cập, các tệp CRD của Gateway API rất lớn. Nếu dùng `kubectl apply` thông thường (Client-Side Apply), Kubernetes phải sao chép toàn bộ nội dung file YAML đó nhét vào trường `metadata.annotations["kubectl.kubernetes.io/last-applied-configuration"]` của object.

Kubernetes giới hạn kích thước của annotation là **262,144 bytes (256 KB)**. Với những CRD đồ sộ như Gateway API, việc nhân đôi dữ liệu này sẽ làm vượt ngưỡng 256 KB và gây ra lỗi:`Too long: must have at most 262144 bytes`.

Khi thêm `--server-side`, API Server không cần dùng đến annotation `last-applied-configuration` nữa mà chuyển sang lưu metadata gọn nhẹ hơn nhiều vào trường `managedFields`, giúp cài đặt trơn tru.

### Khác biệt cốt lõi giữa Client-Side và Server-Side Apply

|**Đặc điểm**|**kubectl apply (Client-Side)**|**kubectl apply --server-side (Server-Side)**|
|---|---|---|
|**Nơi xử lý Merge**|Thực hiện ngay trên máy client (`kubectl`) trước khi gửi lên server.|Gửi thẳng manifest lên để `kube-apiserver` tự xử lý.|
|**Cách theo dõi thay đổi**|Lưu toàn bộ bản sao YAML vào annotation `last-applied-configuration`.|Theo dõi chi tiết từng trường (field-level) thông qua `metadata.managedFields`.|
|**Xung đột (Conflict)**|Ít cảnh báo; người apply sau thường âm thầm ghi đè lên thay đổi của người/controller trước.|Phát hiện xung đột chính xác. Nếu 2 bên (ví dụ: người dùng và [[Istio]] controller) cùng sửa 1 trường, server sẽ báo lỗi và yêu cầu dùng `--force-conflicts` để xác nhận ghi đè.|
|**Giới hạn kích thước**|Dễ chạm trần 256 KB của annotation với các CRD phức tạp.|Không bị giới hạn bởi annotation này.|

### Khi nào bạn nên dùng cờ này?

- **Cài đặt hoặc nâng cấp CRD lớn:** Bắt buộc dùng cho các bộ CRD như Gateway API, Cert-Manager, [[Istio]], Prometheus Operator...
    
- **Nhiều hệ thống cùng quản lý một resource:** Khi cả con người (qua GitOps/CI) và các Kubernetes Operator/Controller cùng can thiệp vào một object, SSA giúp ngăn chặn việc vô tình ghi đè cấu hình của nhau.

# Lưu toàn bộ bản sao YAML vào annotation là sao rồi giới hạn kích thước annotation nữa tôi chưa hiểu lắm flow khi kubectl apply như thế nào?

Khi bạn chạy `kubectl apply -f file.yaml` thông thường (**Client-Side Apply**), `kubectl` trên máy tính của bạn sẽ thực hiện một quy trình gọi là **3-way merge** (gộp 3 chiều). Để làm được điều này, nó cần biết cấu hình trong quá khứ trông như thế nào, nên nó đã "nhét" nguyên một bản sao của file YAML đó vào bên trong chính object trên Kubernetes.

### 1. Flow hoạt động của `kubectl apply` thông thường (Client-Side)

Giả sử bạn có một file `deployment.yaml` và chạy `kubectl apply -f deployment.yaml`. Quy trình diễn ra trên máy trạm của bạn qua 4 bước:

1. **Đọc cấu hình hiện tại (Live Object):** `kubectl` gọi API lên Kubernetes để tải object đang chạy thực tế về máy bạn.
    
2. **Đọc cấu hình lần trước (`last-applied-configuration`):** `kubectl` tìm trong phần `metadata.annotations` của object vừa tải về một khóa tên là `kubectl.kubernetes.io/last-applied-configuration`. Giá trị của khóa này chính là **chuỗi JSON chứa toàn bộ nội dung file YAML bạn đã apply ở lần trước**.
    
3. **Tính toán sự thay đổi (3-Way Merge):** Trên máy của bạn, `kubectl` so sánh 3 thứ:
    
    - File YAML mới bạn vừa sửa (Desired).
        
    - Bản sao lưu trong annotation lần trước (Last Applied).
        
    - Trạng thái thực tế trên cluster (Live — có thể đã bị HPA hoặc controller khác sửa thêm trường).
        
    - _Mục đích:_ Nếu lần trước file YAML có trường `replicas: 3`, lần này bạn xóa dòng đó khỏi file YAML, `kubectl` nhìn vào annotation lần trước thấy có `replicas: 3` nên biết bạn cố tình xóa, từ đó gửi lệnh xóa trường đó trên server.
        
4. **Cập nhật và lưu lại bản sao mới:** `kubectl` gửi bản vá (PATCH) lên API Server, đồng thời **ghi đè toàn bộ nội dung file YAML mới** (đã chuyển sang dạng chuỗi JSON một dòng) vào lại annotation `kubectl.kubernetes.io/last-applied-configuration` để dùng cho lần apply sau.
    

### 2. Tại sao lại dính giới hạn kích thước Annotation?

Hãy tưởng tượng một object trên Kubernetes được lưu vào cơ sở dữ liệu **etcd** giống như một tờ giấy hồ sơ:

- Phần thân tờ giấy (`spec`) chứa cấu hình của object (ví dụ định nghĩa của một CustomResourceDefinition - CRD).
    
- Phần ghi chú ở lề (`metadata.annotations`) chỉ dùng để lưu các thông tin phụ trợ ngắn gọn. Vì vậy, Kubernetes đặt ra quy tắc cứng: **Tổng dung lượng của tất cả annotations trên một object không được vượt quá 262,144 bytes (256 KB)**.
    

**Chuyện gì xảy ra với CRD của Gateway API (như trong bài viết)?**

- Một file CRD của Gateway API (ví dụ `httproutes.gateway.networking.k8s.io`) chứa hàng nghìn dòng schema kiểm tra dữ liệu (OpenAPI v3 schema). Bản thân phần `spec` của nó đã nặng khoảng **200 KB - 300 KB**.
    
- Khi bạn chạy `kubectl apply` thường, `kubectl` lấy nguyên 300 KB nội dung đó, nén thành 1 chuỗi JSON và nhét vào `metadata.annotations["kubectl.kubernetes.io/last-applied-configuration"]`.
    
- Lúc này, phần ghi chú (`annotations`) phình to lên 300 KB, vượt trần **256 KB** cho phép →→ API Server từ chối nhận và báo lỗi `metadata.annotations: Too long: must have at most 262144 bytes`.
    

### 3. Flow khi thêm `--server-side` giải quyết chuyện này thế nào?

Khi chạy `kubectl apply --server-side -f file.yaml`:

1. `kubectl` trên máy bạn **không tải object về, không tính toán diff, và tuyệt đối không tạo annotation `last-applied-configuration`**. Nó chỉ gửi thẳng file YAML lên Kubernetes API Server.
    
2. **API Server** tự đối chiếu file YAML mới với trạng thái hiện tại trong etcd và gộp (merge) trực tiếp trên server.
    
3. Thay vì lưu cả một cục chuỗi JSON khổng lồ vào `annotations`, API Server chỉ ghi danh sách tên các trường (field names) mà bạn sở hữu vào `metadata.managedFields` (chỉ tốn vài trăm bytes đến vài KB).

## Object mà gọi api k8s tải về là 1 file .yml hay sao và sau khi so sánh xong file đó lưu ở máy local mãi hay bị xóa?

Không phải file `.yml` lưu trên ổ cứng của bạn. Thực chất, `kubectl` gửi một **HTTP GET request** lên Kubernetes API Server, nhận về một chuỗi dữ liệu định dạng **JSON** trực tiếp trong **bộ nhớ tạm (RAM)** của tiến trình `kubectl`, tính toán xong rồi giải phóng ngay lập tức khi lệnh kết thúc — hoàn toàn không lưu file nào xuống ổ cứng máy local.

### Chi tiết những gì thực sự diễn ra trong RAM của máy bạn

1. **Giao tiếp hoàn toàn bằng JSON qua HTTP API:** Kubernetes API Server không "nói chuyện" bằng YAML. File `.yaml` bạn viết ở local thực chất chỉ là giao diện cho con người dễ đọc. Ngay khi bạn gõ `kubectl apply -f app.yaml`:
    
    - `kubectl` đọc file `app.yaml` trên ổ cứng của bạn và chuyển đổi (parse) nó thành **JSON trong RAM**.
        
    - `kubectl` gửi yêu cầu `GET /apis/apps/v1/namespaces/default/deployments/ten-app` lên API Server và nhận về cấu hình hiện tại của object dưới dạng **JSON** (cũng nằm trong RAM).
        
2. **So sánh (3-way merge) trong RAM:**
    
    - `kubectl` lấy chuỗi JSON nằm trong trường `metadata.annotations["kubectl.kubernetes.io/last-applied-configuration"]` của object vừa tải về.
        
    - Nó so sánh 3 cấu trúc dữ liệu (Local JSON mới, Last-Applied JSON cũ, và Live JSON hiện tại) ngay trong bộ nhớ RAM để tìm ra phần chênh lệch (patch).
        
3. **Gửi bản vá và giải phóng bộ nhớ:**
    
    - `kubectl` gửi yêu cầu `PATCH` (chứa phần thay đổi + chuỗi JSON mới của file local để cập nhật vào annotation `last-applied-configuration`) lên API Server.
        
    - API Server lưu object đã cập nhật vào cơ sở dữ liệu **etcd** trên server.
        
    - Tiến trình `kubectl` trên máy bạn kết thúc, toàn bộ dữ liệu JSON trong RAM biến mất sạch. Trên ổ cứng của bạn chỉ có duy nhất file gốc của bạn (và một ít file cache schema API ở thư mục `~/.kube/cache` để `kubectl` chạy nhanh hơn, chứ không lưu trạng thái các object bạn đã apply).
        

### Tại sao thiết kế này lại quan trọng?

Vì không lưu trạng thái ở máy local của bất kỳ ai, nên hôm nay **bạn** ngồi ở máy A chạy `kubectl apply`, ngày mai **đồng nghiệp** của bạn ngồi ở máy B pull code về và chạy `kubectl apply` trên cùng một file đó thì `kubectl` vẫn biết chính xác lần trước bạn đã apply những gì (nhờ đọc lại annotation đang nằm trên server).

Và cũng chính vì phải nhét bản sao JSON đó lên server (vào `annotations`) để chia sẻ cho mọi người dùng chung, nên mới sinh ra giới hạn 256 KB và cần tới `--server-side` để khắc phục.

