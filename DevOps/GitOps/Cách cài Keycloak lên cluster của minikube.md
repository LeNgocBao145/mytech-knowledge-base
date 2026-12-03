## Hướng dẫn cài [[keycloak]] dùng [[Helm]], thêm domain ảo, tự kí cert

Quy trình dưới đây gom gọn toàn bộ việc tạo chứng chỉ tự ký, khai báo domain ảo `keycloak.local` và triển khai Keycloak lên Minikube bằng Helm chart `codecentric/keycloakx`:

### 1. Bật Ingress và tạo chứng chỉ TLS tự ký

1. Bật Ingress Controller trên Minikube và tạo namespace `keycloak`:
    
    Bash
    
    ```
    minikube addons enable ingress
    kubectl create namespace keycloak
    ```
    
2. Sinh khóa bí mật (`keycloak.key`) và chứng chỉ tự ký (`keycloak.crt`) có kèm trường `SAN` cho domain ảo `keycloak.local`:
    
    Bash
    
    ```
    openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
      -keyout keycloak.key -out keycloak.crt \
      -subj "/CN=keycloak.local" \
      -addext "subjectAltName=DNS:keycloak.local"
    ```
    
3. Nạp chứng chỉ vào Kubernetes Secret (cho Ingress của Keycloak) và ConfigMap `argocd-tls-certs-cm` (để Argo CD tin tưởng chứng chỉ này):
    
    Bash
    
    ```
    kubectl create secret tls keycloak-tls \
      --cert=keycloak.crt --key=keycloak.key -n keycloak
    
    kubectl create configmap argocd-tls-certs-cm -n argocd \
      --from-file=keycloak.local=keycloak.crt \
      --dry-run=client -o yaml | kubectl apply -f -
    ```
    
    _Kiểm tra:_ Chạy `kubectl get secret keycloak-tls -n keycloak` thấy loại `kubernetes.io/tls`.
    

### 2. Cài đặt Keycloak bằng Helm

1. Thêm repository Helm của `codecentric` và cập nhật danh sách chart:
    
    Bash
    
    ```
    helm repo add codecentric https://codecentric.github.io/helm-charts
    helm repo update
    ```
    
2. Tạo file cấu hình `keycloak-values.yaml` (chạy chế độ `start-dev`, giới hạn RAM `768Mi` cho Minikube và gắn Ingress với domain `keycloak.local`):
    
    Bash
    
    ```
    cat <<EOF > keycloak-values.yaml
    replicas: 1
    
    command:
      - "/opt/keycloak/bin/kc.sh"
      - "start-dev"
    
    http:
      relativePath: "/"
    
    extraEnv: |
      - name: KC_BOOTSTRAP_ADMIN_USERNAME
        value: admin
      - name: KC_BOOTSTRAP_ADMIN_PASSWORD
        value: admin
      - name: KC_HOSTNAME
        value: https://keycloak.local
      - name: KC_PROXY_HEADERS
        value: xforwarded
      - name: KC_HTTP_ENABLED
        value: "true"
      - name: JAVA_OPTS_APPEND
        value: "-Xmx512m"
    
    resources:
      requests:
        memory: "512Mi"
      limits:
        memory: "768Mi"
    
    ingress:
      enabled: true
      ingressClassName: nginx
      rules:
        - host: keycloak.local
          paths:
            - path: /
              pathType: Prefix
      tls:
        - secretName: keycloak-tls
          hosts:
            - keycloak.local
    EOF
    ```
    
3. Triển khai Keycloak vào namespace `keycloak`:
    
    Bash
    
    ```
    helm upgrade --install keycloak codecentric/keycloakx \
      -n keycloak \
      -f keycloak-values.yaml
    ```
    
    _Kiểm tra:_ Chạy `kubectl get pods,ingress -n keycloak -w` đợi đến khi pod `keycloak-0` đạt trạng thái `1/1 Running`.
    

### 3. Cấu hình định tuyến cho Domain ảo (`keycloak.local`)

Để cả trình duyệt trên máy thật lẫn pod `argocd-server` bên trong cụm đều gọi được `[https://keycloak.local](https://keycloak.local)`, cần mở đường theo cả 2 chiều:

1. **Chiều từ máy thật (Windows / WSL2) vào Ingress:**
    
    - Thêm dòng sau vào file `C:\Windows\System32\drivers\etc\hosts` (mở Notepad bằng quyền Administrator) và `/etc/hosts` (trong WSL2):
        

Plaintext

```
<ip của wsl2> keycloak.local
```

- Mở một cửa sổ terminal riêng, chạy lệnh sau và giữ nguyên cửa sổ đó để ánh xạ cổng `443` của Ingress ra `127.0.0.1`:
    

Bash

```
minikube tunnel
```

2. **Chiều từ bên trong Cluster (`argocd-server`) tới Ingress:** Tiêm trực tiếp bản ghi DNS nội bộ (`hostAliases`) vào deployment `argocd-server` để pod trỏ `keycloak.local` thẳng về ClusterIP của [[Ingress Controller]]:
    
    Bash
    
    ```
    INGRESS_IP=$(kubectl get svc ingress-nginx-controller -n ingress-nginx -o jsonpath='{.spec.clusterIP}')
    
    kubectl patch deployment argocd-server -n argocd --type merge -p "
    spec:
      template:
        spec:
          hostAliases:
            - ip: \"$INGRESS_IP\"
              hostnames:
                - \"keycloak.local\"
    "
    ```
    
3. **Kiểm tra thông mạng hai chiều:**
    
    - **Từ máy thật:** Mở trình duyệt truy cập **`[https://keycloak.local](https://keycloak.local)`** (bỏ qua cảnh báo chứng chỉ tự ký), bấm **Administration Console** và đăng nhập bằng `admin` / `admin`.
        
    - **Từ bên trong pod Argo CD:** Chạy lệnh kiểm tra kết nối HTTPS nội bộ:
        

Bash

```
kubectl exec -n argocd deploy/argocd-server -- curl -sI https://keycloak.local/realms/master | head -n 1
```

```
 Kết quả trả về `HTTP/2 200` xác nhận chứng chỉ TLS và domain ảo đã thông suốt hoàn toàn giữa Argo CD và Keycloak.
```

Nếu `minikube tunnel` không hoạt động. Hãy chạy lệnh

**Truyền trực tiếp đường dẫn `kubeconfig` của user hiện tại vào lệnh `sudo kubectl`:** Biến `${KUBECONFIG:-$HOME/.kube/config}` sẽ được shell mở rộng thành `/home/lengocbao/.kube/config` trước khi chuyển sang quyền `sudo`:

Bash

```
sudo kubectl --kubeconfig="${KUBECONFIG:-$HOME/.kube/config}" port-forward -n ingress-nginx svc/ingress-nginx-controller 443:443 --address 0.0.0.0
```

_Xác nhận:_ Nhập mật khẩu WSL2 (nếu được hỏi) và thấy terminal in ra dòng `Forwarding from 0.0.0.0:443 -> 443` rồi giữ nguyên trạng thái chờ là thành công.