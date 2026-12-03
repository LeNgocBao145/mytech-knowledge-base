### Tạo lại `ServiceAccount` và Token trên cluster đích (`prod` / `staging`)

Dù đăng ký khai báo (declarative) trên [[ArgoCD]], cluster đích vẫn cần một `ServiceAccount` và `Secret` token để ArgoCD xác thực. Trong thực tế, bước này được chạy tự động bởi Terraform/Ansible lúc khởi tạo cluster.

3. **Tạo `ServiceAccount` và long-lived `Secret` token trên cluster `prod` (chạy tương tự nếu muốn làm cả `staging`):**
    
    Bash
    
    ```
    kubectl --context=prod apply -f - <<EOF
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: argocd-manager
      namespace: kube-system
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
      name: argocd-manager-role-binding
    roleRef:
      apiGroup: rbac.authorization.k8s.io
      kind: ClusterRole
      name: cluster-admin
    subjects:
      - kind: ServiceAccount
        name: argocd-manager
        namespace: kube-system
    ---
    apiVersion: v1
    kind: Secret
    metadata:
      name: argocd-manager-token
      namespace: kube-system
      annotations:
        kubernetes.io/service-account.name: argocd-manager
    type: kubernetes.io/service-account-token
    EOF
    ```
    
    _Kiểm tra:_ Chạy `kubectl --context=prod get secret argocd-manager-token -n kube-system` — Secret hiển thị `TYPE: kubernetes.io/service-account-token` và `DATA: 3` (gồm `ca.crt`, `namespace`, `token`).
    

### Phần 3: Tạo Cluster Secret khai báo (Declarative) & Mã hóa bằng `kubeseal`

4. **Trích xuất Token, CA certificate và tạo file manifest `prod-cluster-secret.yaml` kèm `labels` và `annotations`:**
    
    Bash
    
    ```
    PROD_TOKEN=$(kubectl --context=prod get secret argocd-manager-token -n kube-system -o jsonpath='{.data.token}' | base64 -d)
    PROD_CA=$(kubectl --context=prod get secret argocd-manager-token -n kube-system -o jsonpath='{.data.ca\.crt}')
    PROD_SERVER="https://$(minikube ip -p prod):8443"
    
    cat <<EOF > prod-cluster-secret.yaml
    apiVersion: v1
    kind: Secret
    metadata:
      name: prod-cluster
      namespace: argocd
      labels:
        argocd.argoproj.io/secret-type: cluster
        environment: prod
      annotations:
        values.region: ap-southeast-1
        values.replicas: "3"
    type: Opaque
    stringData:
      name: prod
      server: ${PROD_SERVER}
      config: |
        {
          "bearerToken": "${PROD_TOKEN}",
          "tlsClientConfig": {
            "insecure": false,
            "caData": "${PROD_CA}"
          }
        }
    EOF
    ```
    
    _Kiểm tra:_ Chạy `head -n 20 prod-cluster-secret.yaml` thấy `server` đã điền đúng IP nội bộ (`[https://192.168.67.2:8443](https://192.168.67.2:8443)`), `bearerToken` và `caData` đã được điền đầy đủ.
    
5. **Mã hóa Secret bằng `kubeseal` (đã cài ở đầu buổi) để commit lên Git chuẩn GitOps:**_(Nếu chỉ muốn test nhanh trên local mà chưa đẩy lên Git, bạn có thể `kubectl apply -f prod-cluster-secret.yaml` trực tiếp; còn để commit lên repo Git an toàn thì mã hóa qua `kubeseal`:)_
    
    Bash
    
    ```
    kubeseal --context=minikube --format=yaml < prod-cluster-secret.yaml > prod-cluster-sealedsecret.yaml
    rm -f prod-cluster-secret.yaml
    kubectl --context=minikube apply -f prod-cluster-sealedsecret.yaml
    ```
    
    _Kiểm tra:_ Chạy `argocd cluster list` — cluster `prod` tự động xuất hiện trong danh sách của ArgoCD mà không cần đụng tới lệnh `argocd cluster add`. File `prod-cluster-sealedsecret.yaml` có thể commit thẳng lên Git để ArgoCD tự quản lý chính các cluster của nó.
    

### Phần 4: Đọc Per-cluster values (`labels` & `annotations`) trong `ApplicationSet`

Khi đã gắn `labels` và `annotations` lên Cluster `Secret`, **Cluster Generator** của `ApplicationSet` tự động đọc toàn bộ metadata này làm biến đầu vào cho từng cluster:

YAML

```
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: book-info-per-cluster
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - clusters:
        selector:
          matchLabels:
            # Chỉ chọn các cluster có label environment (loại bỏ in-cluster)
            environment: prod
  template:
    metadata:
      name: 'book-info-{{ .metadata.labels.environment }}'
    spec:
      project: default
      source:
        repoURL: 'https://github.com/VersusControl/devops-vn-blog'
        targetRevision: HEAD
        path: '_resource/argocd-series/06-kustomize/book-info/overlays/{{ .metadata.labels.environment }}'
        # Nếu dùng Helm chart, bạn có thể truyền thẳng annotation vào Helm values:
        # helm:
        #   parameters:
        #     - name: region
        #       value: '{{ index .metadata.annotations "values.region" }}'
        #     - name: replicaCount
        #       value: '{{ index .metadata.annotations "values.replicas" }}'
      destination:
        name: '{{ .name }}'
        namespace: 'book-info-{{ .metadata.labels.environment }}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

**Lưu ý cú pháp khi đọc `annotations` có dấu chấm (`.`):**

- Nếu dùng **`goTemplate: true`** (chuẩn của ArgoCD v3.x hiện tại của bạn), tên key có dấu chấm như `values.region` phải gọi qua hàm `index`: `{{ index .metadata.annotations "values.region" }}` (nếu viết `.metadata.annotations.values.region`, Go template sẽ hiểu nhầm `values` là một object lồng nhau và báo lỗi).
    
- Nếu không bật `goTemplate: true` (dùng fasttemplate cũ), bạn viết trực tiếp `{{metadata.annotations.values.region}}`.