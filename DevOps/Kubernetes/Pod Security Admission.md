```
# gitops-repo/environments/banking-compliance/pci-namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
	name: pci
	labels:
	
		pod-security.kubernetes.io/enforce: baseline
		
		pod-security.kubernetes.io/enforce-version: v1.32
		
		# We are setting these to our _desired_ `enforce` level.
		
		pod-security.kubernetes.io/audit: restricted
		
		pod-security.kubernetes.io/audit-version: v1.32
		
		pod-security.kubernetes.io/warn: restricted
		
		pod-security.kubernetes.io/warn-version: v1.32
```

# Đây là tính năng bật pod security thông qua label ? Tôi tưởng mình dùng securityContext ?

Đúng vậy, đoạn YAML trên sử dụng tính năng tích hợp sẵn của Kubernetes là **Pod Security Admission (PSA)**. Hai khái niệm này không thay thế nhau mà đóng vai trò **bổ trợ ở 2 tầng khác nhau**:

- `**securityContext**` **(Nằm ở Pod/Container):** Là **cấu hình thực thi** — bạn tự khai báo Pod này sẽ chạy với `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, hay `allowPrivilegeEscalation: false`.
    
- **Pod Security Admission Labels (Nằm ở Namespace):** Là **bộ luật kiểm duyệt (Guardrail)** do Platform/Security Team đặt ra để ép buộc mọi Pod tạo trong namespace `pci` _bắt buộc phải_ cấu hình `securityContext` đạt chuẩn, nếu không sẽ bị từ chối hoặc cảnh báo.
    

### Cách hoạt động của 3 chế độ (Modes) và 3 cấp độ (Levels)

Kubernetes chia tiêu chuẩn bảo mật Pod thành 3 cấp độ từ lỏng đến chặt:

1. 1.
    
    `**privileged**`: Không giới hạn gì (cho phép chạy root, truy cập host network/filesystem).
    
2. 2.
    
    `**baseline**`: Ngăn chặn các hành vi leo thang đặc quyền rõ rệt (cấm `hostNetwork`, `hostPID`, `privileged: true`...), nhưng vẫn cho phép chạy container bằng user root mặc định.
    
3. 3.
    
    `**restricted**`: Tiêu chuẩn chặt nhất — bắt buộc `securityContext` phải chạy non-root (`runAsNonRoot: true`), drop toàn bộ capabilities (`drop: ["ALL"]`), chặn `allowPrivilegeEscalation: false`, và bật `seccompProfile`.
    

Trong file `pci-namespace.yaml` của bạn, hệ thống đang áp dụng chiến lược **chuyển đổi an toàn (Progressive Rollout)** bằng 3 hành động khác nhau:

|Label trên Namespace|Cấp độ áp dụng|Hành vi của Kubernetes API Server khi tạo/cập nhật Pod|
|---|---|---|
|`enforce: baseline`|**Baseline**|**Chặn thẳng tay (Reject)** nếu Pod vi phạm chuẩn `baseline` (ví dụ: cố tình bật `privileged: true`).|
|`warn: restricted`|**Restricted**|Cho phép Pod chạy (nếu đạt `baseline`), nhưng trả về **dòng cảnh báo màu vàng** trên CLI/[[ArgoCD]] nếu `securityContext` chưa đạt chuẩn `restricted`.|
|`audit: restricted`|**Restricted**|Ghi lại sự kiện vi phạm chuẩn `restricted` vào **Kubernetes Audit Logs** để đội bảo mật theo dõi trước khi nâng `enforce` từ `baseline` lên `restricted`.|

_(Các nhãn_ `_-version: v1.32_` _dùng để ghim bộ quy tắc theo đúng phiên bản Kubernetes v1.32, tránh việc sau này nâng cấp cluster lên v1.33+ thì luật mới tự động chặt hơn làm sập app cũ)._

### Ví dụ thực tế: `securityContext` cần viết gì để vượt qua nhãn `restricted`?

Nếu sau này bạn đổi `enforce: baseline` thành `enforce: restricted` cho namespace `pci`, một Pod bình thường sẽ bị từ chối tạo mới trừ khi trong Deployment/Pod có cấu hình `securityContext` tối thiểu như sau:

YAML

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: pci
spec:
  template:
    spec:
      # 1. SecurityContext cấp độ Pod
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: app
          image: payment-service:1.0.0
          # 2. SecurityContext cấp độ Container
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL
```

### Tóm lại

- **Developer** viết `securityContext` trong Deployment của ứng dụng để làm cho Pod an toàn.
    
- **Platform/DevOps** gắn nhãn `pod-security.kubernetes.io/*` lên `Namespace` để kiểm tra xem Developer có thực sự viết `securityContext` đúng chuẩn hay không.