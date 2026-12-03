- **Mozilla SOPS (Secrets OPerationS):** Là công cụ CLI mã hóa file cấu hình (YAML, JSON, ENV, INI). Điểm đặc trưng nhất của SOPS cho GitOps là **chỉ mã hóa phần giá trị (value), giữ nguyên phần tên trường (key) ở dạng plaintext** (ví dụ: `DB_PASSWORD: ENC[AES256_GCM,data:...,type:str]`). Nhờ vậy bạn vẫn đọc được `git diff` khi review PR mà không làm lộ dữ liệu nhạy cảm.
    
- **Backed by KMS / age / PGP (Cơ chế khóa chủ):** SOPS dùng mã hóa phong bì (envelope encryption) — tự sinh một khóa ngẫu nhiên để mã hóa nội dung file, sau đó dùng **khóa chủ (Master Key)** của bạn để khóa chính cái khóa ngẫu nhiên đó lại. Khóa chủ này có thể lấy từ 3 nguồn:
    
    - **KMS (Cloud Key Management Service):** Dùng dịch vụ quản lý khóa của cloud như AWS KMS, GCP Cloud KMS, Azure Key Vault (xác thực qua IAM Role/Service Account, không cần quản lý file key thủ công).
        
    - **age:** Công cụ mã hóa hiện đại, gọn nhẹ dùng cặp khóa Public/Private (thay thế cho PGP vì cú pháp đơn giản và dễ tích hợp CI/CD hơn nhiều).
        
    - **PGP (GPG):** Chuẩn mã hóa cặp khóa công khai/bí mật truyền thống.
        
- **KSOPS (Kustomize SOPS):** Là một plugin cho Kustomize. Vì bản thân `kustomize build` không tự biết đọc file mã hóa của SOPS, nên khi tích hợp KSOPS vào container `argocd-repo-server` (kèm quyền truy cập KMS hoặc private key `age`/`PGP`), [[ArgoCD]] sẽ tự động giải mã file SOPS thành manifest `kind: Secret` hoàn chỉnh ngay trong quá trình render.

### Thực tế thời điểm tiêm (inject) Secret: Không chỉ có "Compile" và "Runtime"

Nếu chia dòng đời của một secret trong Kubernetes GitOps, thực chất có **3 thời điểm** khác nhau chứ không phải chỉ có 2:

#### Giai đoạn 1: Lúc Render Manifest ("Compile time" của GitOps — trước khi chạm vào K8s API)

- **Đại diện:** **SOPS + KSOPS** (hoặc `helm-secrets`).
    
- **Cơ chế:** Việc giải mã diễn ra **ngay trên `argocd-repo-server`** lúc ArgoCD chạy `kustomize build`. Kết quả ArgoCD đẩy lên K8s API Server là một object `kind: Secret` hoàn chỉnh (chứa chuỗi Base64) và lưu thẳng vào `etcd`.
    

#### Giai đoạn 2: Lúc Cluster Reconcile (Trong Cluster — trước khi Pod chạy)

- **Đại diện:** **Sealed Secrets**, **ESO (External Secrets Operator)** và cả **Vault Secrets Operator (VSO)**.
    
- **Cơ chế:** **Không phải tiêm lúc compile.** Lúc ArgoCD sync, thứ được đẩy lên cluster chỉ là một Custom Resource vỏ bọc (`SealedSecret`, `ExternalSecret`, hoặc `VaultStaticSecret`) — **chưa hề có `kind: Secret` thật**.
    
    - Sau đó, các Controller chạy ngầm bên trong K8s cluster (lúc cluster đang vận hành) mới bắt đầu làm việc: _Sealed Secrets Controller_ dùng private key trong cluster để giải mã, còn _ESO / VSO_ gọi API ra kho ngoài (AWS Secrets Manager, Vault...) để kéo dữ liệu về, rồi **đẻ ra object `kind: Secret` chuẩn lưu vào `etcd`**.
        
    - Từ góc nhìn của **Pod**, nó vẫn lấy secret theo cách truyền thống của K8s (đọc từ `Secret` trong `etcd` thông qua `envFrom` hoặc `volumeMounts`).
        

#### Giai đoạn 3: Lúc Pod khởi chạy (Workload / Pod Runtime — bỏ qua `etcd`)

- **Đại diện:** **HashiCorp Vault Agent (Sidecar/Init Container)** và **Kubernetes Secrets Store CSI Driver** (hỗ trợ Vault, AWS, GCP, Azure).
    
- **Cơ chế:** Không tạo ra object `kind: Secret` trong `etcd`. Khi Pod được schedule và bắt đầu chạy (**Pod runtime**), một Init/Sidecar container (như Vault Agent) hoặc CSI Driver sẽ dùng ServiceAccount của Pod để xác thực trực tiếp với Vault/Cloud, lấy secret và **mount thẳng thành file vào RAM (`tmpfs` / `emptyDir` memory)** của container ứng dụng.
    

_(Lưu ý nhỏ ở câu trích dẫn của bạn: Trong hệ sinh thái HashiCorp Vault có 2 cách dùng — **Vault Agent** là tiêm ở **Pod runtime** như Giai đoạn 3, còn **Vault Secrets Operator (VSO)** thì cơ chế lại giống hệt **ESO** ở Giai đoạn 2)._

### So sánh nhanh kiến trúc 4 công cụ

|Công cụ|Thời điểm giải mã / lấy dữ liệu|Có tạo K8s `Secret` trong `etcd`?|Cách ứng dụng (Pod) nhận Secret|
|---|---|---|---|
|**SOPS + KSOPS**|**Render time** (trên `argocd-repo-server`)|**Có** (ArgoCD apply trực tiếp)|Đọc từ K8s `Secret` (Env hoặc Volume)|
|**Sealed Secrets**|**Cluster Reconcile** (Controller giải mã)|**Có** (Controller sinh ra từ `SealedSecret`)|Đọc từ K8s `Secret` (Env hoặc Volume)|
|**ESO / Vault Secrets Operator**|**Cluster Reconcile** (Controller kéo từ API ngoài)|**Có** (Controller sinh ra từ CRD)|Đọc từ K8s `Secret` (Env hoặc Volume)|
|**Vault Agent / CSI Driver**|**Pod Runtime** (lúc container khởi động)|**Không** (nằm thẳng trên RAM của Pod)|Đọc file từ volume ảo (`tmpfs`) trong Pod|

**Khi nào cần tới Pod Runtime Injection (Vault Agent / CSI)?** Với đa số hệ thống, dùng **ESO** hoặc **Sealed Secrets** (tạo ra K8s `Secret`) đã đủ an toàn nếu `etcd` được bật Encryption at Rest và phân quyền RBAC chặt. Bạn chỉ thực sự cần tiêm ở **Pod runtime** khi hệ thống yêu cầu **Zero-etcd** (tuyệt đối không cho phép secret nằm trong database của K8s) hoặc cần **Dynamic Secrets** (ví dụ: Vault tự tạo user/password PostgreSQL sống trong 15 phút riêng cho từng Pod và tự hủy khi Pod tắt).

## SOPS + KSOPS chỉ hoạt động với application dùng kustomize chứ không hoạt động với helm ?

Đúng vậy — bản thân **KSOPS** (_Kustomize SOPS_) là một plugin viết riêng cho Kustomize nên chỉ chạy trong pipeline của `kustomize build`, không chạy trực tiếp với `helm template` thuần túy.

Tuy nhiên, nếu bạn dùng **Helm** trên ArgoCD mà vẫn muốn mã hóa secret bằng **Mozilla SOPS**, có 2 cách chuẩn để giải quyết:

### 1. Dùng `helm-secrets` (Giải pháp thuần Helm, tương đương KSOPS)

Thay vì KSOPS, hệ sinh thái Helm có plugin **`helm-secrets`** làm đúng nhiệm vụ giải mã file SOPS trước khi Helm render chart:

- **Cách hoạt động:** Bạn mã hóa file values (ví dụ `secrets.yaml`) bằng `sops`. Trong manifest `Application` của ArgoCD, bạn khai báo đường dẫn kèm tiền tố `secrets://` trong `valueFiles`:
    
    YAML
    
    ```
    source:
      repoURL: https://github.com/org/repo.git
      path: charts/my-app
      helm:
        valueFiles:
          - values.yaml
          - secrets://secrets.yaml
    ```
    
- **Yêu cầu hạ tầng:** Container `argocd-repo-server` (hoặc sidecar CMP — Config Management Plugin) cần được cài sẵn binary `sops`, plugin `helm-secrets`, và quyền truy cập khóa chủ (KMS / `age` / PGP).
    

### 2. Bọc Helm bên trong Kustomize (Dùng tiếp KSOPS)

Kustomize có sẵn tính năng render Helm chart thông qua trường `helmCharts` trong file `kustomization.yaml`. Cách này cho phép bạn dùng **KSOPS** cho cả ứng dụng triển khai bằng Helm:

- **Cách hoạt động:** File `kustomization.yaml` vừa gọi Helm chart để sinh ra các resource (Deployment, Service...), vừa gọi `generators` trỏ tới **KSOPS** để giải mã file `Secret` riêng lẻ và gộp chung vào một luồng output duy nhất.
    
- **Yêu cầu hạ tầng:** Cần bật cờ `--enable-helm` cho Kustomize trong ArgoCD (qua `kustomize.buildOptions` trong `argocd-cm`) bên cạnh plugin KSOPS.
    

### So sánh nhanh 3 cách kết hợp SOPS với ArgoCD

|Phương án|Engine render chính|Thứ được mã hóa bằng SOPS|Phù hợp nhất khi|
|---|---|---|---|
|**Kustomize + KSOPS**|Kustomize|Toàn bộ manifest `kind: Secret` (hoặc `SecretGenerator`)|Repo quản lý bằng Kustomize thuần.|
|**Helm + `helm-secrets`**|Helm|File `secrets.yaml` (Helm values)|Repo dùng Helm chart thuần, muốn tiêm secret trực tiếp vào biến `{{ .Values... }}` của chart.|
|**Kustomize (`helmCharts`) + KSOPS**|Kustomize (gọi Helm bên trong)|Manifest `kind: Secret` tách rời khỏi chart|Dùng Helm chart có sẵn (third-party) nhưng muốn quản lý secret và patch đồng nhất qua Kustomize.|