### Kiến trúc Docker Engine và vị trí của Container Runtime

Khi bạn chạy lệnh `docker run`, yêu cầu đi qua 4 tầng kiến trúc tách biệt trước khi chạm tới nhân hệ điều hành:

Plaintext

```
[Docker CLI] ──(REST API)──▶ [dockerd] ──(gRPC)──▶ [containerd] ──(OCI)──▶ [runc] ──▶ [Linux Kernel]
                                                    (High-level            (Low-level
                                                     Runtime)               Runtime)
```

- **`dockerd` (Docker Daemon):** Lớp quản lý cấp cao nhất. Nó tiếp nhận lệnh từ CLI, xử lý build image ([[BuildKit]]), quản lý Docker network, volume và cung cấp REST API. Bản thân `dockerd` không trực tiếp tạo hay chạy container.
    
- **`containerd` (High-level Container Runtime):** Quản lý toàn bộ vòng đời của container trên một node — bao gồm kéo/đẩy image từ registry, giải nén layer lưu trữ, gắn network interface và giám sát tiến trình container. _(Đây cũng là lý do Kubernetes giao tiếp thẳng với `containerd` thông qua CRI mà không cần cài `dockerd` trên worker node)._
    
- **`runc` (Low-level OCI Container Runtime):** Thành phần trực tiếp tạo ra container. `runc` đọc cấu hình chuẩn OCI, gọi các system call tới **Linux Kernel** để dựng `namespaces` (cô lập PID, network, mount), áp đặt giới hạn tài nguyên `cgroups`, gắn bộ lọc `seccomp`/`AppArmor`, khởi chạy tiến trình chính của ứng dụng rồi tự thoát ra.
    

Trong giao tiếp hàng ngày, nhiều người gọi chung cả cụm Docker Engine là "container runtime", nhưng khi thiết kế hoặc gỡ lỗi hạ tầng Kubernetes/Linux, bạn cần phân biệt rõ `dockerd` với hai lớp runtime bên dưới là `containerd` và `runc`.