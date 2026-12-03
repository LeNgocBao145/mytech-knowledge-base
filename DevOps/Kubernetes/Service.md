`kube-proxy` (thành phần thực hiện cân bằng tải cho Kubernetes `Service`) **không hề biết cấu hình CPU/RAM của Pod mạnh hay yếu**. Nó chỉ đếm số lượng Endpoint (IP của Pod) và chia đều xác suất (Round-Robin hoặc ngẫu nhiên) theo đầu Pod:

$$\text{Tỷ lệ traffic vào v3} = \frac{\text{Số Pod v3}}{\text{Tổng số Pod (v1 + v3)}}$$

- Nếu bạn chạy **1 Pod v1 (cấu hình siêu mạnh)** + **1 Pod v3 (cấu hình yếu)**: Tổng cộng có 2 Pod $\rightarrow$ `Service` chia **50% traffic** vào v1 và **50% traffic** vào v3. Pod v3 yếu sẽ sập ngay lập tức vì gánh 50% tải, trong khi Pod v1 siêu mạnh lại ngồi chơi một nửa công suất.
    
- Để Pod v3 chỉ nhận **10% traffic**, tổng số Pod phải là 10 (trong đó có **9 Pod v1** và **1 Pod v3**: $\frac{1}{9 + 1} = 10\%$). Đây là sự lãng phí tài nguyên khổng lồ chỉ để phục vụ việc chia tỷ lệ traffic (Canary deployment).

# Nếu pod đã có port riêng rồi thì việc tạo service thì nó mở port ở đâu ở node trong cluster à như NodePort ?

**Không**, với `Service` mặc định (`ClusterIP`), Kubernetes **không mở port trên Node** — nó cấp một **IP ảo riêng của Service (ClusterIP)** cùng port của Service bên trong mạng cluster, rồi chuyển tiếp (NAT/DNAT qua `kube-proxy` hoặc `Cilium`/[[CNI]]) thẳng tới `<Pod IP>:<targetPort>`. Chỉ khi Bảo dùng **`NodePort`** (hoặc `hostPort` ở Pod), Node mới mở port vật lý trên interface của Node.

Để dễ hình dung sự khác nhau giữa **Pod port**, **`ClusterIP` Service**, và **`NodePort` Service**:

### 1. Pod có port riêng nghĩa là gì?

- Mỗi Pod có **IP riêng** trong mạng Pod của cluster.
    
- Container bên trong Pod listen ở một port cụ thể (ví dụ `6379` hoặc `8080`), chính là `targetPort` mà `Service` trỏ tới.
    
- **Vấn đề nếu không có `Service`:** Pod IP không cố định — khi Pod bị restart, reschedule sang node khác hoặc scale up/down, IP của Pod sẽ đổi, nên caller không thể hardcode Pod IP trực tiếp.
    

### 2. `Service` (`ClusterIP` — mặc định) hoạt động ở đâu?

- `Service` không phải là một process chạy trên Node hay Pod mà là một **đối tượng cấu hình mạng** trong Kubernetes.
    
- Khi tạo `Service` loại `ClusterIP` (ví dụ `port: 80`, `targetPort: 8080`):
    
    1. Control plane gán cho Service một **ClusterIP** (ví dụ `10.96.12.34`) chỉ có ý nghĩa trong mạng cluster.
        
    2. `kube-proxy` (hoặc [[CNI]] như [[Cilium]]/[[Calico]]) cập nhật rule mạng (`iptables` / `IPVS` / `eBPF`) trên các Node để khi có traffic tới `10.96.12.34:80`, nó được rewrite đích đến sang một trong các Pod đang match `selector` ở port `targetPort` (`8080`).
        
- **Trên Node có listen port này không?** Không có tiến trình nào mở port `80` trên Node để nhận traffic bên ngoài; các rule này xử lý gói tin đi qua tầng mạng của Node/cluster.
    

### 3. Khi nào port mới thực sự mở trên Node?

- **`type: NodePort`:** Kubernetes cấp thêm một port (mặc định dải `30000-32767`) và cấu hình rule trên **mọi Node** trong cluster. Bất kỳ ai gửi request tới `<Node IP>:<NodePort>` đều được forward vào `Service` rồi tới Pod.
    
- **`hostPort` trên container:** Map thẳng port của Node tới port của container trên đúng Node chứa Pod đó (ít dùng vì dễ xung đột port khi scheduler đặt Pod).
    

### Cách kiểm tra nhanh trên cluster

- Xem ClusterIP và port mapping của Service:
    
    Bash
    
    ```
    kubectl get svc <ten-service> -o wide
    ```
    
- Xem danh sách Endpoint (IP + port thật của các Pod) mà Service đang trỏ tới:
    
    Bash
    
    ```
    kubectl get endpoints <ten-service>
    ```
    

# Mạng cluster khác mạng pod ?

**Có**, trong mô hình mạng chuẩn của Kubernetes, **mạng Pod (Pod CIDR)** và **mạng Cluster / Service (Service CIDR)** là hai dải IP riêng biệt (cùng nằm trong cluster nhưng tách bạch vai trò), còn **mạng Node (Node subnet)** là lớp mạng hạ tầng máy chủ bên dưới.

Chào Bảo, để dễ phân biệt khi đi sâu vào network của K8s:

### 1. Mạng Pod (Pod CIDR)

- **Là gì:** Dải IP cấp cho từng Pod (mỗi Pod một IP riêng, các container chung 1 Pod dùng chung network namespace nên dùng chung IP đó).
    
- **Do ai cấp/quản lý:** [[CNI]] plugin (`Flannel`, `Calico`, `Cilium`, `AWS VPC CNI`...).
    
- **Đặc điểm:** IP động — Pod chết hoặc tạo mới sẽ nhận IP mới. Pod ở Node A có thể gọi thẳng tới Pod IP ở Node B (thường không cần NAT nếu [[CNI]] cấu hình routed/overlay chuẩn).
    

### 2. Mạng Service / ClusterIP (Service CIDR)

- **Là gì:** Dải IP ảo dành riêng cho các `Service` (mặc định `ClusterIP`).
    
- **Do ai cấp/quản lý:** Kubernetes API Server / Controller Manager (`--service-cluster-ip-range`), còn việc rewrite gói tin sang Pod IP do `kube-proxy` hoặc [[CNI]] đảm nhiệm.
    
- **Đặc điểm:** Không có container hay interface nào gắn trực tiếp với IP này — nó chỉ là **VIP (Virtual IP)** tồn tại trong các rule routing/NAT (`iptables`, `IPVS`, `eBPF`). Nhờ vậy caller có một địa chỉ cố định dù danh sách Pod phía sau thay đổi liên tục.
    

### 3. Mạng Node (Node Network)

- **Là gì:** Mạng của các máy ảo / máy vật lý / EC2 instance đóng vai trò làm Worker/Control-plane Node.
    
- **Đặc điểm:** IP của Node thuộc dải mạng hạ tầng (VPC subnet hoặc LAN), dùng cho SSH, kubelet giao tiếp với API Server, và làm tầng vận chuyển gói tin giữa các Node khi Pod ở hai Node khác nhau nói chuyện với nhau.
    

### Cách xem nhanh các dải IP này trên cluster

- Xem IP của các Node:
    
    Bash
    
    ```
    kubectl get nodes -o wide
    ```
    
- Xem dải Service CIDR (hoặc kiểm tra qua config cluster):
    
    Bash
    
    ```
    kubectl cluster-info dump | grep -m 1 service-cluster-ip-range
    ```