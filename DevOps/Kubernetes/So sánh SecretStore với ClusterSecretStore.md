

Trong **External Secrets Operator (ESO)**, cả `SecretStore` và `ClusterSecretStore` đều dùng để cấu hình thông tin kết nối và xác thực tới kho secret bên ngoài (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager...), nhưng khác nhau cốt lõi ở **phạm vi hoạt động (Scope)** và **mức độ cô lập bảo mật**.

| Tiêu chí                                     | `SecretStore`                                                                                                   | `ClusterSecretStore`                                                                                                |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Phạm vi (Scope)**                          | **Namespaced** — chỉ tồn tại trong một namespace cụ thể.                                                        | **Cluster-scoped** — tồn tại ở cấp toàn cluster (không có `metadata.namespace`).                                    |
| **Phạm vi gọi từ `ExternalSecret`**          | Chỉ các `ExternalSecret` nằm **cùng namespace** mới tham chiếu được.                                            | Mọi `ExternalSecret` ở **bất kỳ namespace nào** cũng có thể tham chiếu.                                             |
| **Tham chiếu Secret xác thực (`secretRef`)** | Secret chứa credential (AWS key, Vault token...) phải nằm **cùng namespace** và không cần khai báo `namespace`. | Bắt buộc phải chỉ định rõ trường `namespace` cho Secret chứa credential (thường đặt tập trung ở namespace của ESO). |
| **Kiểm soát truy cập**                       | Cô lập chặt chẽ mặc định theo ranh giới namespace của Kubernetes.                                               | Mở mặc định cho toàn bộ namespace; cần dùng `spec.conditions` nếu muốn giới hạn namespace được phép dùng.           |
| **Mục đích sử dụng**                         | Phân tách quyền hạn theo từng team, từng ứng dụng hoặc từng môi trường.                                         | Dùng chung một cấu hình kết nối hạ tầng tập trung cho toàn bộ cluster.                                              |

### Khác biệt trong khai báo YAML

**1. Cách khai báo kho kết nối (`secretRef`):** Ở `ClusterSecretStore`, vì bản thân resource không thuộc namespace nào nên mọi tham chiếu tới K8s `Secret` để xác thực đều bắt buộc có trường `namespace`:

YAML

```
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: global-aws-secrets
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-southeast-1
      auth:
        secretRef:
          accessKeyIDSecretRef:
            name: aws-credentials
            namespace: external-secrets # Bắt buộc phải có ở ClusterSecretStore
            key: access-key
```

**2. Cách `ExternalSecret` trỏ tới Store:** Khi sử dụng trong `ExternalSecret`, nếu dùng `ClusterSecretStore`, bạn phải khai báo rõ `kind: ClusterSecretStore` trong `secretStoreRef` (nếu bỏ qua `kind`, ESO mặc định tìm `SecretStore` trong cùng namespace):

YAML

```
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-db-secret
  namespace: backend
spec:
  secretStoreRef:
    name: global-aws-secrets
    kind: ClusterSecretStore # Mặc định là SecretStore nếu không ghi
```

### Khi nào nên chọn loại nào?

- **Chọn `SecretStore`** khi vận hành hệ thống **multi-tenant** hoặc nhiều team dùng chung một cluster: mỗi team dùng một IAM Role / Vault AppRole riêng biệt và đặt ngay trong namespace của mình. Điều này ngăn chặn rủi ro một developer ở namespace `app-a` vô tình (hoặc cố ý) tạo `ExternalSecret` trỏ vào `ClusterSecretStore` để kéo secret thuộc về `app-b`.
    
- **Chọn `ClusterSecretStore`** khi hệ thống được quản lý tập trung bởi một team (hoặc trong môi trường dev/staging nội bộ), giúp tránh việc phải lặp đi lặp lại cùng một cấu hình kết nối tới Vault/AWS ở hàng chục namespace khác nhau. Nếu vẫn muốn dùng `ClusterSecretStore` nhưng cần giới hạn phạm vi trên production, bạn có thể thêm block `spec.conditions` để chỉ định danh sách `namespaces` hoặc `namespaceSelector` được phép truy cập.