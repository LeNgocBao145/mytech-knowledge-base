**Annotations (`metadata.annotations`)** trong Kubernetes là các **cặp `key: value` dùng để gắn metadata bổ sung (thông tin mô tả, cấu hình, ghi chú) lên các object của K8s** (`Pod`, `Service`, `Ingress`, `Deployment`...). Khác với `labels` dùng để **lọc và chọn đối tượng** (qua `selector`), `annotations` **không dùng để chọn/nhóm object** mà để **lưu thông tin cho con người đọc hoặc cho các controller, công cụ bên thứ ba ([[Ingress controller]], Prometheus, cert-manager, [[ArgoCD]]...) đọc và hành động theo**.

Chào Bảo, đi thẳng vào 4 câu hỏi của Bảo:

### 1. Annotations là gì?

- Là một map dạng `key: string_value` nằm dưới `metadata.annotations` trong file manifest YAML/JSON của bất kỳ resource nào trong Kubernetes.
    
- Giá trị có thể dài, chứa ký tự đặc biệt, JSON string hoặc URL — những thứ mà `labels` không cho phép hoặc không phù hợp để chứa.
    

YAML

```
metadata:
  name: my-service
  labels:
    app: my-service          # Dùng để selector / lọc
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "9102"
    team-owner: "platform-team"
    description: "Service xử lý thanh toán chính"
```

### 2. Dùng để làm gì?

- **Cấu hình hành vi cho controller / addon:** Ví dụ gắn annotation lên `Ingress` để NGINX Ingress Controller bật rewrite URL, rate limit, hoặc lên `Service` để cloud provider tạo Internal Load Balancer / NLB.
    
- **Tích hợp monitoring, logging, gitops, cert:** `prometheus.io/*`, `cert-manager.io/cluster-issuer`, `argocd.argoproj.io/sync-wave`.
    
- **Ghi chú vận hành & truy vết:** Lưu commit SHA, ticket Jira, người/tool tạo resource, lý do thay đổi cấu hình (đặc biệt hữu ích khi xem `kubectl rollout history` hoặc audit).
    

### 3. Giải quyết vấn đề gì?

- **Tránh làm "ô nhiễm" `labels`:** Nếu nhét mọi thông tin cấu hình hay mô tả vào `labels`, `labels` sẽ phình to và gây nhầm lẫn giữa metadata phục vụ `selector` với thông tin phụ trợ.
    
- **Mở rộng tính năng mà không phải sửa schema cốt lõi của K8s:** Các công cụ bên thứ ba hoặc cloud provider có thể gắn chỉ thị riêng lên resource chuẩn của K8s mà không cần tạo CRD mới cho mọi tùy chọn nhỏ.
    
- **Tăng khả năng quan sát (observability & audit):** Khi sự cố xảy ra, kỹ sư có thể đọc nhanh annotation để biết ai/hệ thống nào deploy, phiên bản build nào, hoặc có đang bị tắt/bật tính năng đặc biệt nào không.
    

### 4. Sẽ ra sao nếu không có annotations?

Kubernetes **vẫn chạy bình thường**, nhưng hệ thống sẽ gặp các bất tiện và hạn chế sau:

- **Mất khả năng tùy biến sâu qua các công cụ tích hợp:** Nhiều tính năng của [[Ingress Controller]], Cloud Load Balancer, Prometheus scraper hay cert-manager phụ thuộc trực tiếp vào annotation sẽ không kích hoạt được hoặc phải cấu hình vòng vo ở nơi khác.
    
- **Khó truy vết và vận hành:** Thiếu thông tin ngữ cảnh (owner, commit, ghi chú deploy, lý do tạm ngưng/điều chỉnh) khiến việc debug và audit mất nhiều thời gian hơn.
    
- **Dễ lạm dụng `labels`:** Người dùng có xu hướng nhét thông tin mô tả vào `labels`, làm rối logic `selector` và quản lý tag.
    

### Mẹo kiểm tra nhanh trên cluster

Xem toàn bộ annotations của một resource:

Bash

```
kubectl get pod <ten-pod> -o jsonpath='{.metadata.annotations}'
```

Hoặc xem chi tiết trong `kubectl describe`:

Bash

```
kubectl describe svc <ten-service>
```