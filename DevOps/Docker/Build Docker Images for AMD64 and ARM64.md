```
lengocbao@LAPTOP-FOCPGDVA:/mnt/d/Documents/devops-vn-blog/_resource/docker-advanced/04-multi-platform-images$ docker buildx imagetools inspect

ghcr.io/lengocbao145/task-api:1.0.0

Name: ghcr.io/lengocbao145/task-api:1.0.0

MediaType: application/vnd.oci.image.index.v1+json

Digest: sha256:54b86dac7496cae49cf41ca30bc9462be83483e22fb4f8897de1e75eaea5892d

Manifests:

Name: ghcr.io/lengocbao145/task-api:1.0.0@sha256:ac2ffccee28dfbca3a74ffa536b0fb274929c1c1dfd6c6010e8c007a4ecd2519

MediaType: application/vnd.oci.image.manifest.v1+json

Platform: linux/amd64

Name: ghcr.io/lengocbao145/task-api:1.0.0@sha256:acd167de1e351809d72ee728780513e247a177f751bf532636210ac92e1f9804

MediaType: application/vnd.oci.image.manifest.v1+json

Platform: linux/arm64

Name: ghcr.io/lengocbao145/task-api:1.0.0@sha256:d21dcb8370cc02465c616a2477108bf11f86228ff1e25248c2086b5f2caf435e

MediaType: application/vnd.oci.image.manifest.v1+json

Platform: unknown/unknown

Annotations:

vnd.docker.reference.digest: sha256:ac2ffccee28dfbca3a74ffa536b0fb274929c1c1dfd6c6010e8c007a4ecd2519

vnd.docker.reference.type: attestation-manifest

Name: ghcr.io/lengocbao145/task-api:1.0.0@sha256:1e29b236b80ad1ae0cc5219a016e1409d86498e6ab8ef88544086ed9ba912a18

MediaType: application/vnd.oci.image.manifest.v1+json

Platform: unknown/unknown

Annotations:

vnd.docker.reference.digest: sha256:acd167de1e351809d72ee728780513e247a177f751bf532636210ac92e1f9804

vnd.docker.reference.type: attestation-manifest

lengocbao@LAPTOP-FOCPGDVA:/mnt/d/Documents/devops-vn-blog$ docker run --privileged --rm tonistiigi/binfmt --install arm64

Unable to find image 'tonistiigi/binfmt:latest' locally

latest: Pulling from tonistiigi/binfmt

0c46aa6e9c41: Pull complete

56685a25fbf3: Pull complete

44136fa355b3: Already exists

76bf583f0cc9: Download complete

c9e92217fbff: Download complete

Digest: sha256:400a4873b838d1b89194d982c45e5fb3cda4593fbfd7e08a02e76b03b21166f0

Status: Downloaded newer image for tonistiigi/binfmt:latest

installing: arm64 OK

{

"supported": [

"linux/amd64",

"linux/amd64/v2",

"linux/amd64/v3",

"linux/arm64",

"linux/386"

],

"emulators": [

"WSLInterop",

"llvm-21-runtime.binfmt",

"python3.14",

"qemu-aarch64"

]

}

lengocbao@LAPTOP-FOCPGDVA:/mnt/d/Documents/devops-vn-blog$ docker buildx ls

NAME/NODE DRIVER/ENDPOINT STATUS BUILDKIT PLATFORMS

multi-platform* docker-container

\_ multi-platform0 \_ unix:///var/run/docker.sock running v0.35.1 linux/amd64 (+3), linux/arm64, linux/386

default docker

\_ default \_ default running v0.34.0 linux/amd64 (+3), linux/arm64
```

Hai mục `Platform: unknown/unknown` đó **không phải lỗi** do cấu hình giả lập `binfmt`/QEMU, mà là các **Attestation Manifest** (dữ liệu chứng thực nguồn gốc build — mặc định là SLSA Provenance) do Docker Buildx tự động tạo kèm cho từng kiến trúc khi push lên registry.

Cấu trúc của một OCI Image Index khi build bằng Buildx bản mới luôn gồm 2 nhóm manifest đi cặp với nhau:

- **2 Image Manifest thực tế (`linux/amd64` và `linux/arm64`):** Chứa các layer hệ điều hành và ứng dụng có thể chạy được.
    
- **2 Attestation Manifest (`unknown/unknown`):** Nhìn vào phần `Annotations` ngay bên dưới mỗi mục `unknown/unknown` trong output của bạn:
    
    - `vnd.docker.reference.type: attestation-manifest`: Xác định đây là file metadata JSON (ghi lại thông tin image được build từ môi trường nào, tham số build gì) chứ không phải container image thực thi.
        
    - `vnd.docker.reference.digest`: Trỏ thẳng về mã SHA256 của từng kiến trúc tương ứng (`sha256:ac2ffcce...` của `linux/amd64` và `sha256:acd167de...` của `linux/arm64`).
        

Vì file attestation không thuộc kiến trúc CPU hay hệ điều hành nào, chuẩn OCI bắt buộc đặt platform là `unknown/unknown`. Khi bạn hoặc Kubernetes chạy `docker pull ghcr.io/lengocbao145/task-api:1.0.0`, container runtime sẽ tự động bỏ qua 2 mục `unknown/unknown` này và chỉ tải đúng image khớp với CPU của máy chủ; còn các công cụ bảo mật (như Docker Scout, Trivy, Cosign) sẽ dùng chúng để kiểm tra chuỗi cung ứng phần mềm.

### Cách tắt `unknown/unknown` nếu muốn Image Index gọn 2 kiến trúc

Một số công cụ quản lý hoặc registry cũ không nhận diện được `attestation-manifest` và báo lỗi khi gặp `unknown/unknown`. Nếu muốn manifest list chỉ hiển thị đúng 2 nền tảng `linux/amd64` và `linux/arm64`, bạn thêm cờ `--provenance=false` khi build:

Bash

```
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --provenance=false \
  --sbom=false \
  --tag ghcr.io/lengocbao145/task-api:1.0.0 \
  --push ../02-image-optimization
```

Nếu muốn xem thử dữ liệu chứng thực bên trong 2 mục `unknown/unknown` hiện tại chứa thông tin gì, bạn có thể kiểm tra bằng lệnh:

Bash

```
docker buildx imagetools inspect ghcr.io/lengocbao145/task-api:1.0.0 --format '{{json .Provenance}}'
```

Các manifest mang nhãn `unknown/unknown` đó chứa dữ liệu **Provenance** (nguồn gốc build, bật mặc định) và **SBOM** (danh sách thư viện, bật qua `--sbom=true`), sinh ra để phục vụ trực tiếp cho các công cụ bảo mật và kiểm soát chuỗi cung ứng như **Trivy**, **Docker Scout**, **Cosign** và **Kyverno**.

Về mặt kỹ thuật, `unknown/unknown` không phải là một hệ điều hành hay kiến trúc CPU, mà chỉ là giá trị giữ chỗ bắt buộc của chuẩn OCI Image Index. Container runtime (`containerd`, `dockerd`) sẽ bỏ qua mục này khi kéo image về chạy, còn các công cụ bảo mật sẽ nhận diện thông qua annotation `vnd.docker.reference.type: attestation-manifest` để khai thác vào 3 việc chính:

- **Trivy / Grype (Quét lỗ hổng bảo mật):** Thay vì phải tải toàn bộ các layer image về giải nén để dò từng file, Trivy có thể đọc thẳng bảng kê khai gói phần mềm từ **SBOM** gắn kèm trên registry (`trivy image --sbom-sources oci ...`), giúp quét nhanh hơn và phát hiện chính xác các thư viện nhúng trong binary (như Go hoặc Rust).
    
- **Docker Scout / Registry UI:** Các giao diện quản lý registry dựa vào attestation manifest để hiển thị sẵn danh sách package, base image và các lỗ hổng CVE ngay trên trang web mà không cần chạy pipeline quét riêng.
    
- **Kyverno / OPA Gatekeeper + Cosign (Chặn image lạ vào K8s):** Admission Controller trên Kubernetes đọc dữ liệu **SLSA Provenance** bên trong manifest này để xác minh nguồn gốc trước khi cho phép tạo Pod — ví dụ chỉ cho phép deploy lên `prod` những image được build từ đúng repo GitHub và quy trình CI/CD nội bộ, chặn mọi image build chui từ máy cá nhân.

## Tại sao dùng build giả lập lại gặp các nhược điểm như Emulation has a cost. CPU-heavy package installation, compilation, and test steps can be much slower than native execution. It can also expose architecture-sensitive build scripts or native dependencies that were never tested on the target CPU so với Native build

Khi bạn bật `binfmt` và build image `linux/arm64` trên máy `x86_64` (như laptop WSL2 hiện tại), nhân Linux sẽ chặn mọi tiến trình `arm64` chạy bên trong container (`sh`, `apt-get`, `npm`, `gcc`...) và đẩy qua **QEMU user-mode** để dịch từng khối lệnh máy ARM64 sang x86_64 theo thời gian thực (Dynamic Binary Translation). Lớp phiên dịch trung gian này chính là nguyên nhân trực tiếp gây ra cả hai nhược điểm trên.

### 1. Tại sao chạy chậm hơn nhiều so với Native Build?

- **Chi phí dịch mã lệnh theo thời gian thực:** CPU của bạn hiểu tập lệnh `x86_64` (CISC), còn container đích chứa mã máy `aarch64` (RISC). QEMU phải đọc từng khối lệnh ARM, dịch sang chuỗi lệnh x86 tương đương, đồng thời giả lập bộ thanh ghi (registers) và quy tắc đồng bộ bộ nhớ khác nhau giữa hai kiến trúc. Một lệnh ARM sau khi dịch có thể phình thành nhiều lệnh x86.
    
- **Nhân bản độ trễ qua hàng nghìn tiến trình con:** Trong lúc cài gói (`apt-get`, `npm install`, `pip install`) hoặc biên dịch mã nguồn (`gcc`, `rustc`, `javac`), hệ thống liên tục tạo và hủy hàng nghìn tiến trình ngắn để giải nén (`tar`/`gzip`), phân tích cú pháp và tối ưu mã. Bộ đệm dịch mã (JIT translation cache) của QEMU bị làm mới liên tục, khiến các bước nặng CPU thường chậm hơn từ **5 đến 20 lần** so với chạy trực tiếp trên chip ARM thật.
    

### 2. Tại sao dễ bộc lộ lỗi script và thư viện native?

- **Build script viết cứng cho kiến trúc `x86_64`:** Khi chạy trong container giả lập `arm64`, lệnh `uname -m` trả về `aarch64` thay vì `x86_64`. Nhiều Dockerfile tải công cụ bằng URL viết cứng `*-linux-amd64.tar.gz` (gây lỗi `Exec format error` khi thực thi) hoặc dùng biến động nhưng tác giả của công cụ đó chưa từng phát hành bản build cho `arm64`.
    
- **Thư viện Native (C/C++ bindings) thiếu bản dựng sẵn:** Các thư viện như `sharp`, `bcrypt`, `sqlite3` (Node.js) hay `numpy`, `cryptography` (Python) thường phân phối sẵn file binary cho `x86_64`. Khi sang `arm64`, nếu không có file dựng sẵn, trình quản lý gói sẽ rơi về cơ chế **tự biên dịch lại từ mã nguồn C/C++** — vừa tốn hàng chục phút chạy dưới QEMU, vừa dễ gãy build nếu mã C đó dùng tập lệnh phần cứng riêng của Intel (`SSE`/`AVX`) hoặc giả định hành vi phụ thuộc CPU (ví dụ: kiểu `char` mặc định có dấu trên x86 nhưng không dấu trên ARM).
    
- **Khác biệt ngầm của QEMU user-mode:** Một số runtime quản lý bộ nhớ và đa luồng ở mức thấp (như một số phiên bản JVM, Go race detector hoặc các system call mới như `io_uring`) đôi khi gặp lỗi treo hoặc `segmentation fault` khi chạy giả lập qua QEMU dù vẫn hoạt động ổn định trên phần cứng ARM thật.
    

### 3. So sánh với Native Build và cách xử lý thực tế trên CI/CD

Trong môi trường production, người ta thường chỉ dùng giả lập QEMU để test nhanh ở máy cá nhân. Trên hệ thống CI/CD chính thức, có hai cách thay thế để đạt tốc độ native và loại bỏ hoàn toàn rủi ro giả lập:

|**Phương pháp**|**Cơ chế hoạt động**|**Tốc độ build**|**Rủi ro tương thích**|
|---|---|---|---|
|**Giả lập QEMU (`binfmt`)**|Chạy toàn bộ container `arm64` trên CPU `x86_64` qua lớp dịch QEMU.|Rất chậm (chậm hơn 5–20 lần ở bước compile/install).|Cao (dễ dính lỗi syscall của QEMU, biên dịch lại native addon).|
|**Cross-Compilation**|Chạy trình biên dịch ở tốc độ native trên `x86_64` (`--platform=$BUILDPLATFORM`), xuất ra binary `arm64` rồi copy sang stage đích.|Nhanh (100% tốc độ native).|Thấp (rất mượt với Go, Rust; phức tạp hơn với C/C++ hoặc Python).|
|**Native Build đa node**|Gắn đồng thời 1 máy `amd64` và 1 máy `arm64` thật (ví dụ AWS Graviton) vào chung một `docker buildx` builder.|Nhanh (100% tốc độ native cho cả hai kiến trúc).|Bằng 0 (chạy trực tiếp trên phần cứng và kernel thật của từng kiến trúc).|

Với các ngôn ngữ biên dịch ra binary độc lập như Go hoặc Rust, bạn chỉ cần thêm `--platform=$BUILDPLATFORM` ở stage `builder` và truyền biến `TARGETARCH` vào lệnh biên dịch để bỏ qua QEMU hoàn toàn mà vẫn xuất được image đa nền tảng trên một máy duy nhất.

## Vậy với dự án thực tế người ta dùng gì ?

Trong thực tế sản xuất (production), các team gần như **không dùng giả lập QEMU** trên CI/CD mà chọn một trong 4 giải pháp sau tùy thuộc vào hạ tầng server đích và ngôn ngữ lập trình của dự án:

1. **Chỉ build 1 kiến trúc duy nhất (Phổ biến nhất nếu chưa dùng server ARM)** Nếu toàn bộ cluster Kubernetes hoặc cloud VM của bạn chạy chip `x86_64` (`linux/amd64`), pipeline chỉ build đúng `linux/amd64` trên runner x86 tiêu chuẩn. Lập trình viên dùng Mac Apple Silicon (ARM64) sẽ chạy container `amd64` ở máy local thông qua lớp dịch Rosetta 2 có sẵn trên Docker Desktop / OrbStack thay vì ép CI phải build thêm bản `arm64`.
    
2. **Tách job song song theo kiến trúc trên CI + gộp Manifest (Chuẩn mực trên GitHub Actions / GitLab CI)** Khi cần hỗ trợ cả hai kiến trúc (ví dụ chạy cluster tiết kiệm chi phí trên AWS Graviton ARM64 nhưng vẫn giữ tương thích x86), CI sẽ chạy 2 job song song trên **2 runner phần cứng thật**, push lên registry 2 tag tạm, rồi dùng một bước nhẹ để gộp lại thành 1 tag chung:
    
    Bash
    
    ```
    # Job 1 chạy trên runner x86_64 thật (vd: ubuntu-latest) -> push tag -amd64
    # Job 2 chạy trên runner arm64 thật (vd: ubuntu-24.04-arm) -> push tag -arm64
    
    # Job 3 gộp 2 manifest thành 1 multi-platform image duy nhất:
    docker buildx imagetools create \
      -t ghcr.io/org/app:1.0.0 \
      ghcr.io/org/app:1.0.0-amd64 \
      ghcr.io/org/app:1.0.0-arm64
    ```
    
    Cả hai bản build đều đạt 100% tốc độ phần cứng thật, không cần cài `binfmt`/QEMU và không phải tự bảo trì server build.
    
3. **Cross-Compilation ngay trong Dockerfile (`--platform=$BUILDPLATFORM` — Tối ưu cho Go, Rust)** Với các ngôn ngữ hỗ trợ biên dịch chéo tốt, stage biên dịch chạy trực tiếp trên CPU thật của máy build (`$BUILDPLATFORM`) để xuất ra binary cho kiến trúc đích (`$TARGETARCH`), sau đó chỉ việc `COPY` file binary sang stage chạy ứng dụng (bước `COPY` không thực thi tiến trình nên không tốn chi phí giả lập):
    
    Dockerfile
    
    ```
    FROM --platform=$BUILDPLATFORM golang:1.23-alpine AS builder
    ARG TARGETOS TARGETARCH
    WORKDIR /src
    COPY . .
    RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /app .
    
    FROM gcr.io/distroless/static-debian12
    COPY --from=builder /app /app
    ENTRYPOINT ["/app"]
    ```
    
4. **Gắn nhiều node thật vào chung một Buildx Builder hoặc dùng Remote Builder (Docker Build Cloud / Depot.dev)** Với các dự án Node.js, Python, Java có nhiều thư viện native C/C++ mà không muốn tách nhiều job CI, team thường dựng sẵn 1 máy EC2 `x86_64` và 1 máy EC2 `Graviton (arm64)` chạy BuildKit daemon, sau đó nối cả hai vào chung một builder (`docker buildx create --append`). Khi gọi lệnh build đa nền tảng, [[BuildKit]] tự điều phối từng kiến trúc về đúng máy chủ vật lý tương ứng. Các team nhỏ thường thuê dịch vụ **Docker Build Cloud** hoặc **Depot.dev** để dùng sẵn cặp máy chủ native này kèm bộ nhớ đệm layer dùng chung giữa mọi lần build.
    

|Tình huống dự án|Giải pháp thực tế nên chọn|
|---|---|
|Server prod chỉ chạy `x86_64`|Chỉ build `linux/amd64`, bỏ qua multi-arch.|
|Service viết bằng Go hoặc Rust|Cross-compile bằng `--platform=$BUILDPLATFORM` trên 1 runner x86.|
|Service Node.js / Python / Java dùng GitHub Actions|Chạy matrix `ubuntu-latest` + `ubuntu-24.04-arm`, gộp bằng `imagetools create`.|
|Hệ thống nhiều microservice, tần suất build cao|Dùng Remote Builder (Docker Build Cloud / Depot.dev) hoặc self-host [[BuildKit]] đa node.|