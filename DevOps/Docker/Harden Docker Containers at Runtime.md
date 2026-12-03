### Use case thực tế về leo thang quyền (Container Escape)

Một kịch bản rất phổ biến trong thực tế xảy ra với các **CI/CD runner** (Jenkins, GitLab Runner) hoặc các tool quản lý/giám sát (Portainer, monitoring agent) được mount file `/var/run/docker.sock` từ máy host vào để container có thể tự build hoặc quản lý container khác:

1. **Xâm nhập ban đầu:** Ứng dụng web hoặc agent bên trong container bị dính một lỗ hổng thực thi mã từ xa (RCE — ví dụ lỗi upload file hoặc deserialization). Kẻ tấn công chiếm được shell bên trong container.
    
2. **Phát hiện đặc quyền bị hở:** Kẻ tấn công kiểm tra hệ thống file và thấy `/var/run/docker.sock` đang được mount vào container (hoặc container đang chạy với cờ `--privileged` / `CAP_SYS_ADMIN`).
    
3. **Thoát ra máy host (Privilege Escalation):** Vì giao tiếp được với Docker daemon của máy chủ thông qua Unix socket, kẻ tấn công chỉ cần tải hoặc dùng sẵn một image nhỏ (như `alpine`) để khởi chạy một container mới ngay trên máy host, nhưng mount toàn bộ thư mục gốc `/` của host vào bên trong:
    
    Bash
    
    ```
    docker -H unix:///var/run/docker.sock run -v /:/host -it alpine chroot /host sh
    ```
    
1. **Chiếm toàn quyền máy chủ:** Lệnh `chroot /host` chuyển thư mục gốc của shell về thẳng ổ đĩa thật của máy chủ với quyền `root`. Từ đây kẻ tấn công có thể thêm SSH public key vào `/root/.ssh/authorized_keys`, cài backdoor vào `crontab` hoặc đánh cắp toàn bộ database và secret của các container khác trên cùng node.

### 2. User `root` trong Container khác gì `root` ngoài Host?

Về mặt định danh trong nhân Linux, mặc định cả hai đều có **UID = 0** (trừ khi bạn bật tính năng _User Namespace remapping_ để ánh xạ UID 0 trong container sang một UID thường như 100000 ngoài host). Tuy nhiên, quyền lực thực tế của `root` trong container bị Linux Kernel bóp nghẹt bởi 4 lớp hàng rào cô lập:

|**Tiêu chí**|**root ngoài Host**|**root trong Container (mặc định)**|
|---|---|---|
|**Linux Capabilities**|Có toàn bộ ~41 quyền tối cao của kernel (nạp driver, đổi giờ hệ thống, mount ổ đĩa, thao tác mạng tầng thấp).|Chỉ giữ lại **14 quyền cơ bản** (đủ để cài gói, đổi quyền file, mở port); bị tước toàn bộ quyền đụng chạm tới phần cứng và kernel.|
|**Phạm vi nhìn thấy (Namespaces)**|Thấy toàn bộ tiến trình (`ps`), toàn bộ card mạng, toàn bộ ổ đĩa của máy chủ.|Chỉ thấy các tiến trình trong cùng container (`PID namespace`), file trong lớp `overlay2` (`Mount namespace`) và card mạng ảo (`Network namespace`).|
|**Lọc System Call (Seccomp & AppArmor)**|Được gọi trực tiếp mọi system call tới nhân Linux.|Bị profile `seccomp` mặc định của Docker chặn khoảng **44 system call nguy hiểm** (như `reboot`, `init_module`, `mount`, `kexec_load`).|
|**Giới hạn tài nguyên (Cgroups)**|Dùng không giới hạn CPU, RAM của phần cứng.|Bị giới hạn trần CPU, RAM, số lượng tiến trình tối đa nếu cấu hình `limits`.|

**Rủi ro chết người cần lưu ý:** Vì cùng mang **UID 0**, nếu bạn mount một thư mục của host vào container (ví dụ `-v /etc:/mnt/host-etc`), tiến trình `root` bên trong container **có toàn quyền đọc/ghi/xóa file trên thư mục đó y hệt `root` ngoài host**, vì kernel chỉ kiểm tra UID 0 trên hệ thống file mà không phân biệt tiến trình đến từ container hay host.

### 3. Truyền biến môi trường qua `docker run -e` thì `docker inspect` có đọc được không?

**Có — `docker inspect` đọc được toàn bộ dưới dạng văn bản thuần (plain-text), bất kể Dockerfile của image có khai báo `ENV` hay không.**

Sự khác nhau chỉ nằm ở nơi lưu trữ dữ liệu:

- **`ENV` trong Dockerfile:** Được đóng gói cố định vào metadata của **Image** (xem qua `docker image inspect`).
    
- **`-e` hoặc `--env-file` lúc `docker run`:** Được Docker daemon (`dockerd`) ghi thẳng vào file cấu hình trạng thái của **Container** đang chạy trên ổ đĩa host (`/var/lib/docker/containers/<id>/config.v2.json`).
    

Bất kỳ ai có quyền gọi API Docker đều có thể trích xuất ngay lập tức toàn bộ biến môi trường truyền qua `-e`:

Bash

```
docker inspect --format '{{json .Config.Env}}' <ten-container>
```

Ngoài ra, thông tin này còn lộ trong tệp `/proc/<PID>/environ` trên máy host. Vì lý do này, trong môi trường production, mật khẩu database hay API token không được truyền qua `-e` mà phải dùng **Docker Secrets** (mount dưới dạng file vào `/run/secrets/` nằm trên RAM `tmpfs`) hoặc Kubernetes Secrets dạng volume.

### 4. Các Linux Capabilities mặc định khi không dùng `cap_drop: [ALL]`

Linux chia nhỏ quyền lực tuyệt đối của `root` thành các mảnh quyền độc lập gọi là **Capabilities**. Khi chạy container mà không khai báo `cap_drop: [ALL]`, Docker tự động cấp sẵn **14 capabilities** sau cho tiến trình bên trong:

1. **`CAP_CHOWN`:** Thay đổi chủ sở hữu (UID/GID) của file.
    
2. **`CAP_DAC_OVERRIDE`:** Bỏ qua kiểm tra quyền đọc, ghi, thực thi (rwx) trên file.
    
3. **`CAP_FSETID`:** Giữ nguyên các bit đặc biệt SUID/SGID khi chỉnh sửa file.
    
4. **`CAP_FOWNER`:** Bỏ qua kiểm tra quyền chủ sở hữu khi thao tác metadata file (`chmod`, `utime`...).
    
5. **`CAP_MKNOD`:** Tạo các file thiết bị đặc biệt bằng lệnh `mknod`.
    
6. **`CAP_NET_RAW`:** Tạo RAW và PACKET socket (cho phép dùng `ping`, nhưng cũng cho phép kẻ tấn công nghe lén gói tin hoặc giả mạo ARP/MITM trong mạng nội bộ Docker).
    
7. **`CAP_SETGID`:** Thay đổi Group ID của tiến trình.
    
8. **`CAP_SETUID`:** Thay đổi User ID của tiến trình (thường dùng khi container khởi động bằng `root` ở entrypoint rồi tự hạ quyền xuống user thường).
    
9. **`CAP_SETFCAP`:** Gán file capabilities cho tệp thực thi.
    
10. **`CAP_SETPCAP`:** Sửa đổi tập capability của tiến trình.
    
11. **`CAP_NET_BIND_SERVICE`:** Cho phép tiến trình lắng nghe trên các cổng đặc quyền nhỏ hơn 1024 (như cổng 80, 443).
    
12. **`CAP_SYS_CHROOT`:** Cho phép gọi lệnh `chroot`.
    
13. **`CAP_KILL`:** Gửi tín hiệu `kill` tới các tiến trình khác trong cùng container.
    
14. **`CAP_AUDIT_WRITE`:** Ghi bản ghi vào hệ thống audit của kernel.
    

Với các ứng dụng web hiện đại (Node.js, Go, Java, Python) chạy dưới user non-root và lắng nghe ở các cổng lớn hơn 1024 (như 3000, 8080), ứng dụng **không cần bất kỳ capability nào trong số 14 quyền trên**. Việc cấu hình `cap_drop: [ALL]` (và chỉ `cap_add` lại đúng 1 quyền nếu thực sự cần, ví dụ `NET_BIND_SERVICE`) giúp loại bỏ hoàn toàn bề mặt tấn công mạng nội bộ như `CAP_NET_RAW`.


### Use case thực tế chứng minh tác dụng của `no-new-privileges:true`

Để hiểu `no-new-privileges:true`, cần hiểu cơ chế **SUID (Set-User-ID)** và **File Capabilities** của Linux:

Bình thường, khi một file thực thi được gắn bit SUID (`chmod u+s`, hiển thị chữ `s` thay vì `x` như `-rwsr-xr-x`) và thuộc sở hữu của `root`, **bất kỳ user thường nào chạy file đó cũng được nhân Linux tạm thời nâng quyền lên thành `root` (Effective UID = 0)** trong suốt thời gian lệnh chạy.

**Kịch bản tấn công thực tế:**

1. Bạn làm đúng chuẩn bảo mật ở Dockerfile: tạo user thường `appuser` (UID `1000`) để chạy ứng dụng Node.js/Python.
    
2. Tuy nhiên, trong base image (Debian/Ubuntu) vẫn còn sót các binary hệ thống có gắn bit SUID của `root` (ví dụ `/usr/bin/passwd`, `/bin/su`, `/usr/bin/newgrp`) hoặc một công cụ phụ trợ bị gán nhầm file capability (`setcap`).
    
3. Ứng dụng web của bạn bị dính lỗ hổng Command Injection. Kẻ tấn công chiếm được shell dưới quyền `appuser` (UID `1000`).
    
4. **Khi KHÔNG có `no-new-privileges:true`:** Kẻ tấn công tìm các file SUID (`find / -perm -4000 2>/dev/null`) và kích hoạt lỗi trong một binary SUID đó. Nhân Linux thấy bit SUID nên **nâng quyền tiến trình con từ UID `1000` lên UID `0` (`root`)** ngay bên trong container.
    
5. **Khi BẬT `no-new-privileges:true`:** Docker bật cờ `PR_SET_NO_NEW_PRIVS` trong nhân Linux cho tiến trình gốc của container (và kế thừa xuống mọi tiến trình con). Khi `appuser` cố chạy bất kỳ binary SUID hay file có capability nào, **nhân Linux phớt lờ hoàn toàn bit SUID** — tiến trình buộc phải chạy với đúng UID `1000` ban đầu, triệt tiêu hoàn toàn đường leo thang lên `root` qua binary phụ trợ.
    

### Các cấu hình này còn dùng được ở đâu ngoài Docker Compose?

Docker Compose thực chất chỉ là lớp vỏ khai báo (declarative) gọi xuống API của [[Docker Engine]] và chuẩn OCI Runtime. Mọi cấu hình này đều có mặt đồng nhất trên toàn bộ hệ sinh thái container:

|**Tính năng bảo mật**|**Docker Compose (docker-compose.yml)**|**Docker CLI (docker run)**|**Kubernetes (Pod / Deployment securityContext)**|
|---|---|---|---|
|**Chặn leo thang quyền SUID**|`security_opt: ["no-new-privileges:true"]`|`--security-opt no-new-privileges:true`|`allowPrivilegeEscalation: false`|
|**Khóa hệ thống file gốc**|`read_only: true`|`--read-only`|`readOnlyRootFilesystem: true`|
|**Vùng nhớ tạm trên RAM**|`tmpfs: ["/tmp:rw,noexec,nosuid"]`|`--tmpfs /tmp:rw,noexec,nosuid`|`volumes` dùng `emptyDir: { medium: Memory }`|
|**Tước bỏ Capabilities**|`cap_drop: ["ALL"]`|`--cap-drop ALL`|`capabilities: { drop: ["ALL"] }`|
|**Chạy bằng Non-root**|`user: "1000:1000"`|`--user 1000:1000`|`runAsNonRoot: true`, `runAsUser: 1000`|

Ở tầng thấp nhất (OCI Runtime Spec `config.json` của `runc`/`containerd`/Podman), chúng được dịch thành `process.noNewPrivileges: true`, `root.readonly: true` và mảng `process.capabilities`.

### Các cấu hình bảo mật Container Runtime quan trọng khác

Ngoài 4 lớp phòng thủ trên (`user`, `cap_drop`, `read_only` + `tmpfs`, `no-new-privileges`), một container chuẩn production thường kết hợp thêm 4 cấu hình runtime sau:

1. **Giới hạn số lượng tiến trình (`pids_limit`):**
    
    Ngăn chặn tấn công Fork Bomb (tiến trình bên trong tự nhân bản vô hạn làm cạn kiệt bảng tiến trình của nhân Linux khiến cả máy chủ host bị treo).
    
    YAML
    
    ```
    pids_limit: 100
    ```
    
2. **Profile lọc System Call (`seccomp`):**
    
    Chặn các lời gọi hệ thống nguy hiểm tới Linux Kernel mà ứng dụng web thông thường không bao giờ dùng tới (như `ptrace`, `mount`, `bpf`, `kexec_load`). Docker bật sẵn profile `default`, nhưng bạn có thể siết chặt hơn bằng file JSON tùy chỉnh qua `security_opt: - seccomp=./seccomp-profile.json` (trên K8s là `seccompProfile: { type: RuntimeDefault }`).
    
3. **Mandatory Access Control (`AppArmor` hoặc `SELinux`):**
    
    Áp đặt chính sách kiểm soát truy cập bắt buộc ở tầng kernel để giới hạn cụ thể tiến trình được phép đọc/ghi đường dẫn nào, mở loại socket nào — ngay cả khi tiến trình đó đang chạy với UID `0`.
    
4. **Giới hạn tài nguyên & Cô lập mạng (`mem_limit`, `cpus`, `internal: true`):**
    
    Đặt trần RAM/CPU để tránh một container bị rò rỉ bộ nhớ làm sập cả node, đồng thời đưa các service nội bộ (database, cache, worker) vào mạng `internal: true` (hoặc chặn egress bằng Kubernetes `NetworkPolicy`) để container bị xâm nhập không thể mở kết nối reverse shell ra internet.

## `/dev/shm`
`/dev/shm` (_Device Shared Memory_) là một hệ thống file ảo nằm hoàn toàn trên RAM (`tmpfs`), đóng vai trò là hạ tầng **giao tiếp liên tiến trình tốc độ cao (POSIX Shared Memory & IPC)** tiêu chuẩn của nhân Linux.

### 1. `/dev/shm` dùng để làm gì?

Thông thường, khi hai tiến trình muốn trao đổi dữ liệu lớn, chúng phải gửi qua network socket, pipe (dữ liệu bị copy hai lần qua vùng nhớ của kernel) hoặc ghi ra ổ đĩa (rất chậm). Với `/dev/shm`, nhiều tiến trình có thể ánh xạ cùng một vùng RAM vào không gian địa chỉ của nhau thông qua hàm `shm_open()` và `mmap()` để đọc/ghi trực tiếp với tốc độ bộ nhớ vật lý.

Rất nhiều phần mềm phổ biến sẽ lỗi ngay lập tức nếu thiếu `/dev/shm`:

- **PostgreSQL:** Dùng `/dev/shm` cho cơ chế `dynamic_shared_memory_type = posix` khi thực thi truy vấn song song (Parallel Query). Nếu `/dev/shm` bị khóa ghi hoặc quá nhỏ, PostgreSQL sẽ báo lỗi `could not resize shared memory segment`.
    
- **Trình duyệt Headless (Chromium, Playwright, Puppeteer):** Dùng `/dev/shm` để chia sẻ bộ đệm khung hình và dữ liệu giữa tiến trình chính với các tiến trình render tab (đây cũng là lý do chạy Playwright trong Docker hay bị crash vì mức mặc định 64MB của `/dev/shm` quá nhỏ).
    
- **Python (`multiprocessing`, PyTorch) & C/C++:** Thư viện chuẩn của Linux (`glibc`) lưu các khóa đồng bộ tiến trình (POSIX semaphores qua `sem_open()`) và các tensor dùng chung giữa các worker trực tiếp dưới dạng file trong `/dev/shm`.
    

### 2. Tại sao biết có rủi ro nhưng Docker vẫn tạo mặc định?

Docker chấp nhận đánh đổi và tự động gắn `/dev/shm` cho mọi container vì 3 lý do kỹ thuật:

1. **Tính tương thích với chuẩn POSIX:** Nếu tắt mặc định `/dev/shm`, hàng loạt database, worker queue và runtime ngôn ngữ sẽ sập ngay lúc khởi động do các lời gọi `sem_open` / `shm_open` trong thư viện C chuẩn bị từ chối.
    
2. **Đã cô lập theo từng container (`IPC Namespace`):** Mỗi container có một vùng `/dev/shm` tách biệt hoàn toàn với máy chủ host và các container khác (trừ khi bạn cố tình cấu hình `ipc: host`), nên không xảy ra rủi ro container này đọc trộm RAM của container kia. Ngoài ra, Docker giới hạn cứng dung lượng mặc định ở **64MB** để ngăn một container ghi đầy `/dev/shm` làm cạn kiệt RAM của máy host.
    
3. **Bản chất lỗ hổng khi hardening:** Trên các bản Docker hiện đại, `/dev/shm` mặc định đã được gắn kèm cờ `noexec,nosuid,nodev` (không cho phép thực thi trực tiếp file nhị phân). Tuy nhiên, vì nó vẫn cho phép ghi (`rw`) ngay cả khi bạn bật `read_only: true`, kẻ tấn công tuy không chạy trực tiếp được `./malware` nhưng vẫn có thể ghi file script vào `/dev/shm` rồi kích hoạt qua trình thông dịch sẵn có (ví dụ `sh /dev/shm/payload.sh` hoặc `python3 /dev/shm/exploit.py`).
    

### 3. Cách siết chặt `/dev/shm` trong Docker Compose

Với các stateless REST API thông thường (như Node.js, Go, Java không dùng shared memory đa tiến trình), bạn có thể ghi đè cấu hình mount mặc định của `/dev/shm` sang chế độ **chỉ đọc (`ro`)** ngay trong `docker-compose.yml`:

YAML

```
services:
  api:
    image: task-api:1.0.0
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=32m
      - /dev/shm:ro,noexec,nosuid,nodev
```

_(Lưu ý: Nếu ứng dụng của bạn có sử dụng POSIX semaphores hoặc đa tiến trình và báo lỗi `Read-only file system` khi đổi sang `ro`, hãy giữ lại quyền ghi nhưng thu hẹp kích thước tối đa xuống mức vừa đủ dùng: `- /dev/shm:rw,noexec,nosuid,nodev,size=16m`.)_

### /dev/shm giống không gian lưu trữ trung gian tạm cho context switching giữa 2 tiến trình ?

Hai khái niệm này thực chất phục vụ hai mục đích hoàn toàn khác nhau trong hệ điều hành: **`/dev/shm` là vùng RAM dùng chung để trao đổi dữ liệu nghiệp vụ giữa các tiến trình (IPC)**, còn **Context Switching là cơ chế lưu/nạp trạng thái CPU của nhân hệ điều hành (Kernel)** và không hề đi qua `/dev/shm`.

Sự khác biệt nằm ở cơ chế quản lý bộ nhớ của Linux:

1. **Cách `/dev/shm` hoạt động (Chia sẻ dữ liệu qua `mmap`):** Mặc định, nhân Linux cô lập không gian địa chỉ ảo (Virtual Address Space) của từng tiến trình — tiến trình A không thể đọc trực tiếp biến nằm trong RAM của tiến trình B. Khi cả hai cùng mở một file trong `/dev/shm` (hệ thống file ảo `tmpfs` trên RAM) và gọi system call `mmap()`, kernel sẽ ánh xạ vùng địa chỉ ảo của cả hai tiến trình trỏ vào **cùng một tập các trang RAM vật lý (physical page frames)**. Nhờ đó, tiến trình A ghi dữ liệu vào vùng nhớ này thì tiến trình B đọc được ngay lập tức mà không cần sao chép dữ liệu qua nhân hệ điều hành (zero-copy).
    
2. **Cách Context Switching hoạt động (Lưu trạng thái CPU):** Khi CPU chuyển từ việc chạy tiến trình A sang tiến trình B, nhân Linux cần lưu lại tiến độ thực thi dở dang của tiến trình A (giá trị các thanh ghi CPU, Program Counter trỏ tới dòng lệnh kế tiếp, Stack Pointer...) vào cấu trúc **PCB (Process Control Block)** nằm trong vùng nhớ nội bộ của **Kernel Space**, sau đó nạp PCB của tiến trình B lên CPU. Quá trình này hoàn toàn không dùng tới `/dev/shm` hay bất kỳ hệ thống file nào.
    

|Tiêu chí|`/dev/shm` (POSIX Shared Memory)|Context Switching|
|---|---|---|
|**Mục đích chính**|Trao đổi dữ liệu ứng dụng giữa các tiến trình (IPC).|Chia sẻ thời gian xử lý của CPU giữa các tiến trình/luồng.|
|**Dữ liệu lưu trữ**|Dữ liệu của ứng dụng (buffer khung hình, bộ nhớ đệm DB, semaphore).|Trạng thái phần cứng của tiến trình (thanh ghi CPU, con trỏ lệnh, bảng phân trang).|
|**Vị trí trong RAM**|Vùng `tmpfs` được ánh xạ vào **User Space** của các tiến trình tham gia.|Cấu trúc PCB nằm hoàn toàn trong **Kernel Space**.|

Thực tế, dùng `/dev/shm` còn giúp **giảm bớt số lần Context Switch** so với giao tiếp qua pipe hoặc socket: thay vì phải gọi system call `write()` và `read()` (mỗi lần gọi đều buộc CPU chuyển ngữ cảnh từ User Mode sang Kernel Mode để copy dữ liệu), hai tiến trình có thể đọc/ghi thẳng vào vùng RAM dùng chung ngay tại User Mode.