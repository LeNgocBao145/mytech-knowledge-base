`**K8sPSPPrivilegedContainer**` là tên của một **ConstraintTemplate (mẫu chính sách)** trong **OPA Gatekeeper** (Open Policy Agent), dùng để **cấm tạo các container chạy ở chế độ đặc quyền (**`**privileged: true**`**)** trên Kubernetes.

Tên gọi này bắt nguồn từ việc cộng đồng Gatekeeper tái tạo lại các quy tắc của **Pod Security Policy (PSP)** — cơ chế bảo mật cũ đã bị Kubernetes khai tử từ bản v1.25 — dưới dạng chính sách Rego để tiếp tục sử dụng trên các cluster đời mới.

### Cách hoạt động của `K8sPSPPrivilegedContainer`

Khi một Pod được gửi lên Kubernetes API Server, OPA Gatekeeper Validating Webhook sẽ kiểm tra trường `securityContext.privileged` của tất cả `containers`, `initContainers`, và `ephemeralContainers`:

- **Nếu** `**privileged: true**`**:** Gatekeeper từ chối tạo Pod ngay lập tức (trừ khi Pod/Container đó nằm trong danh sách miễn trừ `exemptImages`).
    
- **Nếu** `**privileged: false**` **hoặc không khai báo:** Cho phép Pod đi qua.
    

### Cấu trúc gồm 2 phần trong GitOps

Để áp dụng `K8sPSPPrivilegedContainer`, bạn cần khai báo 2 tài nguyên YAML trong repo GitOps (thường đặt ở `base/policies/`):

#### 1. `ConstraintTemplate` (Định nghĩa logic bằng ngôn ngữ Rego)

```
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8spspprivilegedcontainer
spec:
  crd:
    spec:
      names:
        kind: K8sPSPPrivilegedContainer
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8spspprivilegedcontainer

        violation[{"msg": msg}] {
          c := input.review.object.spec.containers[_]
          c.securityContext.privileged
          msg := sprintf("Privileged container is not allowed: %v, securityContext: %v", [c.name, c.securityContext])
        }
        # (Tương tự cho initContainers và ephemeralContainers)
```

#### 2. `Constraint` (Áp dụng luật vào thực tế)

```
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sPSPPrivilegedContainer
metadata:
  name: psp-privileged-container
spec:
  enforcementAction: deny # Có thể đổi thành 'dryrun' hoặc 'warn' khi mới thử nghiệm
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
    excludedNamespaces:
      - kube-system       # Bỏ qua các system pods cần quyền đặc biệt (như AWS CNI, Karpenter)
      - istio-system
```

### Khi nào dùng `K8sPSPPrivilegedContainer` thay vì Pod Security Admission (PSA)?

Dù **PSA** (`pod-security.kubernetes.io/enforce: baseline` ở câu hỏi trước) cũng chặn `privileged: true`, các tổ chức vẫn dùng `K8sPSPPrivilegedContainer` của Gatekeeper khi cần **độ linh hoạt cao hơn**:

- **Ngoại lệ theo Image (**`**exemptImages**`**):** PSA chỉ loại trừ được ở cấp độ cả `Namespace` hoặc `User`. Trong khi đó, Gatekeeper cho phép bạn cấm toàn bộ namespace `monitoring` chạy privileged, **nhưng miễn trừ riêng** cho image `falcosecurity/falco:*` cần quyền truy cập kernel.
    
- **Áp dụng chọn lọc theo Label:** Chỉ ép buộc luật này lên các Pod có nhãn `compliance: pci-dss` thay vì toàn bộ namespace.
    
- **Thống nhất báo cáo vi phạm (Audit):** Gom chung luật cấm privileged container cùng hàng trăm luật tùy chỉnh khác (như bắt buộc gắn tag image, cấm dùng `latest`, bắt buộc có `resources.limits`) vào chung một bảng điều khiển của Gatekeeper.