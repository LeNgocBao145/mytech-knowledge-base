## `Dockerfile` có bắt buộc phải có `# syntax=docker/dockerfile:1.7` ở dòng đầu khi mà dùng BuildKit để build image không?

**Không bắt buộc.** Khi bật BuildKit, Docker vẫn tự động sử dụng trình phân tích cú pháp (frontend) mặc định được tích hợp sẵn bên trong phiên bản Docker Engine bạn đang cài mà không cần dòng chỉ thị đó.

Tuy nhiên, việc thêm `# syntax=docker/dockerfile:1` (hoặc một phiên bản cụ thể như `1.7`) ở dòng đầu tiên mang lại các lợi ích quan trọng sau:

- **Tách rời phiên bản Dockerfile khỏi Docker Engine:** BuildKit sẽ tự động kéo (pull) image chứa cú pháp Dockerfile mới nhất từ Docker Hub về để biên dịch. Nhờ đó, bạn có thể dùng các tính năng mới của Dockerfile ngay cả trên các máy chủ hoặc hệ thống CI/CD đang chạy phiên bản Docker cũ.
    
- **Khóa phiên bản cú pháp (Reproducibility):** Chỉ định rõ phiên bản (ví dụ `1.7` hoặc `1` để nhận các bản vá lỗi trong nhánh 1.x) giúp đảm bảo file build hoạt động đồng nhất trên mọi môi trường, tránh lỗi cú pháp khi đổi máy build.
    
- **Mở khóa các tính năng nâng cao của BuildKit:** Một số cờ (flag) và lệnh mới yêu cầu phiên bản frontend tương ứng mới hoạt động (ví dụ: `RUN --mount=type=cache`, `RUN --mount=type=secret`, `COPY --link`, `COPY --exclude`, hoặc cú pháp `HEREDOC` nhiều dòng). Nếu Docker Engine mặc định của bạn quá cũ, thiếu dòng `# syntax=...` sẽ khiến quá trình build báo lỗi không hiểu cú pháp.
    

**Khi nào bạn có thể bỏ qua dòng này?**

- Khi Dockerfile của bạn chỉ dùng các lệnh cơ bản truyền thống (`FROM`, `RUN`, `COPY`, `ENV`, `CMD`, v.v.).
    
- Khi môi trường build của bạn bị ngắt kết nối internet hoàn toàn (air-gapped) và không có sẵn image `docker/dockerfile` được cache từ trước.
    

**Lưu ý nhỏ:** Nếu có sử dụng, dòng `# syntax=...` **bắt buộc phải nằm ở dòng đầu tiên** của file (dòng số 1, không có dòng trống hay comment khác phía trên), nếu không BuildKit sẽ coi nó như một comment thông thường và bỏ qua.

## `docker/dockerfile` là 1 image ?

**Đúng vậy.** `docker/dockerfile` thực chất là một **Docker image** chính thức được lưu trữ trên Docker Hub (tương tự như image `ubuntu`, `nginx`, hay `node`).

Image này không dùng để chạy ứng dụng web hay database như bình thường, mà bên trong nó chỉ chứa **một file nhị phân (binary) duy nhất** đóng vai trò là **BuildKit Frontend** (trình phân tích cú pháp Dockerfile).

Cơ chế hoạt động khi bạn đặt `# syntax=docker/dockerfile:1.7` ở đầu file diễn ra như sau:

1. **Pull image:** BuildKit đọc dòng đầu tiên, nhận diện tên image là `docker/dockerfile:1.7` và tiến hành tải (pull) image này từ Docker Hub về máy (nếu chưa có trong cache cục bộ).
    
2. **Khởi chạy tạm thời:** BuildKit chạy image này dưới dạng một tiến trình cô lập (sandbox) và gửi toàn bộ nội dung file `Dockerfile` của bạn vào cho nó.
    
3. **Biên dịch (Compile):** File binary bên trong image `docker/dockerfile:1.7` sẽ đọc, kiểm tra lỗi cú pháp, và dịch `Dockerfile` của bạn thành một đồ thị các bước thực thi cấp thấp gọi là **LLB (Low-Level Builder)** để nhân của BuildKit tiến hành build ra image cuối cùng.
    

Chính vì cơ chế "đóng gói trình biên dịch thành một image" này mà bạn có thể dùng các cú pháp Dockerfile mới nhất trên một bản Docker cũ, hoặc thậm chí tự viết một image frontend riêng để build từ các định dạng file khác (như JSON, YAML, hoặc Earthfile) thay vì dùng cú pháp `Dockerfile` truyền thống.

## `--load` puts the completed single-platform image into the local Docker image store. ủa build bình thường cũng lưu vào local mà ?

**Đúng vậy, lệnh `docker build` mặc định tự động lưu vào local**, nên bình thường bạn không cần gõ `--load`. Cờ `--load` chỉ thực sự cần thiết khi bạn dùng **`docker buildx build` với một builder tách biệt** (như driver `docker-container`).

Sự khác biệt nằm ở **nơi bộ máy build đang chạy**:

- **1. Khi chạy `docker build` mặc định (driver `docker`):** Bộ máy BuildKit nằm ngay bên trong Docker Daemon của máy bạn. Image build xong sẽ được nạp thẳng vào kho chứa local (`docker images`). Ở chế độ này, `--load` được bật ngầm định.
    
- **2. Khi chạy `docker buildx build` với builder mới (driver `docker-container`):** Để dùng các tính năng nâng cao của Buildx (như build đa nền tảng `linux/amd64,linux/arm64` hoặc export cache ra bên ngoài), bạn thường phải tạo một builder mới (`docker buildx create --use`). Builder này thực chất là **một container độc lập** nằm tách biệt với Docker Daemon chính.
    
    - Khi build xong, image nằm kẹt bên trong container builder đó chứ **không tự động nhảy ra danh sách `docker images` trên máy bạn** (tránh làm rác máy khi bạn chỉ đang build để đẩy thẳng lên registry bằng `--push`).
        
    - Nếu muốn lấy image đó ra máy để chạy thử (`docker run`), bạn bắt buộc phải thêm cờ `--load` để yêu cầu Buildx đóng gói và nạp ngược nó vào kho chứa local.
        

**Tóm tắt cách dùng:**

- `docker build -t my-app .` →→ Không cần `--load` (tự động có).
    
- `docker buildx build --load -t my-app .` →→ Cần `--load` nếu bạn đang dùng custom builder (`docker-container`) và muốn thấy image khi gõ `docker images`.
    
- _Lưu ý:_ `--load` chỉ hỗ trợ **1 kiến trúc (single-platform)** tại một thời điểm (ví dụ chỉ `amd64` hoặc chỉ `arm64`), vì kho chứa Docker local truyền thống không hỗ trợ lưu đồng thời nhiều kiến trúc dưới cùng một tên tag.

```
# syntax=docker/dockerfile:1.7

FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN --mount=type=cache,target=/root/.npm \

    --mount=type=secret,id=npmrc,target=/root/.npmrc,required=false \

    npm ci --omit=dev

  

FROM node:22-alpine

WORKDIR /app

COPY --from=dependencies /app/node_modules ./node_modules

COPY src ./src

USER node

CMD ["node", "src/index.js"]
```

Tất cả các đường dẫn nằm sau từ khóa **`target=`** (như `/root/.npm` và `/root/.npmrc`) đều là **đường dẫn nằm bên trong container đang chạy quá trình build** (tức là trong môi trường của `node:22-alpine`), **không phải** trên máy host của bạn.

Cơ chế mount của BuildKit nối dữ liệu từ máy host/bộ nhớ đệm vào bên trong môi trường build của `node:22-alpine` như sau:

- **`--mount=type=cache,target=/root/.npm`:**
    
    - **`target=/root/.npm`**: Đây là thư mục mặc định mà lệnh `npm` bên trong container `node:22-alpine` (đang chạy dưới quyền `root`) tìm đến để đọc và lưu cache các gói tải về.
        
    - **Nguồn dữ liệu (Source)**: Nằm ở khu vực quản lý cache nội bộ của BuildKit trên máy host (hoặc bên trong container builder). Nhờ mount vào `/root/.npm`, lần build sau `npm ci` không phải tải lại thư viện từ internet, và thư mục cache này cũng không bị đóng gói làm phình dung lượng image cuối cùng.
        
- **`--mount=type=secret,id=npmrc,target=/root/.npmrc,required=false`:**
    
    - **`target=/root/.npmrc`**: Đây là đường dẫn file cấu hình mà `npm` bên trong `node:22-alpine` sẽ đọc để lấy token xác thực (nếu bạn dùng private npm registry).
        
    - **Nguồn dữ liệu (Source)**: Nằm trên máy host của bạn, được truyền vào thông qua cờ dòng lệnh lúc build, ví dụ:
        

Bash

```
docker build --secret id=npmrc,src=$HOME/.npmrc -t my-app .
```

- BuildKit sẽ lấy file trên máy host (`src=...`), gắn tạm thời vào đường dẫn `/root/.npmrc` bên trong container đúng lúc chạy lệnh `RUN npm ci`, sau đó **gỡ bỏ ngay lập tức** nên thông tin bí mật (token/password) sẽ không bao giờ bị lưu lại trong các layer của image.

```
lengocbao@LAPTOP-FOCPGDVA:/mnt/d/Documents/devops-vn-blog/_resource/docker-advanced/02-image-optimization$ docker history task-api-optimized:local
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
69b47ba5776a   11 hours ago   CMD ["node" "dist/index.js"]                    0B        buildkit.dockerfile.v0
<missing>      11 hours ago   USER node                                       0B        buildkit.dockerfile.v0
<missing>      11 hours ago   COPY /app/dist ./dist # buildkit                16.4kB    buildkit.dockerfile.v0
<missing>      11 hours ago   RUN /bin/sh -c npm ci --omit=dev # buildkit     2.7MB     buildkit.dockerfile.v0
<missing>      11 hours ago   COPY package*.json ./ # buildkit                16.4kB    buildkit.dockerfile.v0
<missing>      11 hours ago   ENV NODE_ENV=production                         0B        buildkit.dockerfile.v0
<missing>      12 hours ago   WORKDIR /app                                    8.19kB    buildkit.dockerfile.v0
```

Dấu `# buildkit` trong cột `CREATED BY` là **chữ ký/nhãn đánh dấu (metadata marker) do chính BuildKit tự động gắn thêm** vào lịch sử của layer lúc biên dịch, không phải nội dung có sẵn trong file `Dockerfile` của bạn.

Cơ chế này hoạt động như sau:

- **Phân biệt bộ máy build:** Trước đây, bộ build cũ của Docker (Legacy Builder) chỉ ghi nguyên văn lệnh Dockerfile vào trường `created_by` trong metadata của image (ví dụ: `/bin/sh -c #(nop) COPY file:... in ./`). Khi chuyển sang **BuildKit**, nó tự động nối thêm hậu tố `# buildkit` vào cuối các lệnh thực thi (`RUN`, `COPY`, `ADD`) và ghi `buildkit.dockerfile.v0` vào cột `COMMENT` để đánh dấu rằng layer này được tạo ra bởi BuildKit.
    
- **Lý do các dòng `CMD`, `USER`, `ENV`, `WORKDIR` không có `# buildkit`:** Những lệnh này **không tạo ra layer dữ liệu (filesystem diff)** mới (trừ `WORKDIR` chỉ tạo thư mục rỗng), mà chỉ chỉnh sửa trực tiếp phần cấu hình JSON (Image Config) của image nên BuildKit giữ nguyên chuỗi mô tả chuẩn của OCI image spec.
    
- **Mục đích kỹ thuật:** Chuỗi mô tả này không ảnh hưởng gì đến lúc chạy container — nó chỉ đóng vai trò là chuỗi định danh (cache key) giúp BuildKit tính toán hash để nhận diện và tái sử dụng layer cache ở những lần build sau, đồng thời giúp người kiểm tra image (`docker history`) biết ngay image này được build bằng BuildKit chứ không phải Legacy Builder.

```
lengocbao@LAPTOP-FOCPGDVA:/mnt/d/Documents/devops-vn-blog/_resource/docker-advanced/02-image-optimization$ docker history task-api-optimized:local
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
69b47ba5776a   11 hours ago   CMD ["node" "dist/index.js"]                    0B        buildkit.dockerfile.v0
<missing>      11 hours ago   USER node                                       0B        buildkit.dockerfile.v0
<missing>      11 hours ago   COPY /app/dist ./dist # buildkit                16.4kB    buildkit.dockerfile.v0
<missing>      11 hours ago   RUN /bin/sh -c npm ci --omit=dev # buildkit     2.7MB     buildkit.dockerfile.v0
<missing>      11 hours ago   COPY package*.json ./ # buildkit                16.4kB    buildkit.dockerfile.v0
<missing>      11 hours ago   ENV NODE_ENV=production                         0B        buildkit.dockerfile.v0
<missing>      12 hours ago   WORKDIR /app                                    8.19kB    buildkit.dockerfile.v0
<missing>      7 days ago     CMD ["node"]                                    0B        buildkit.dockerfile.v0
<missing>      7 days ago     ENTRYPOINT ["docker-entrypoint.sh"]             0B        buildkit.dockerfile.v0
<missing>      7 days ago     COPY docker-entrypoint.sh /usr/local/bin/ # …   20.5kB    buildkit.dockerfile.v0
<missing>      7 days ago     RUN /bin/sh -c apk add --no-cache --virtual …   5.48MB    buildkit.dockerfile.v0
<missing>      7 days ago     ENV YARN_VERSION=1.22.22                        0B        buildkit.dockerfile.v0
<missing>      7 days ago     RUN /bin/sh -c addgroup -g 1000 node     && …   163MB     buildkit.dockerfile.v0
<missing>      7 days ago     ENV NODE_VERSION=22.23.5                        0B        buildkit.dockerfile.v0
<missing>      13 days ago    CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      13 days ago    ADD alpine-minirootfs-3.24.4-x86_64.tar.gz /…   9.09MB    buildkit.dockerfile.v0
```

Những dòng có thời gian `7 days ago` và `13 days ago` chính là **lịch sử các layer kế thừa từ base image `FROM node:22-alpine`** (và xa hơn nữa là `FROM alpine:3.24.4` mà team Node.js dùng để build ra image `node:22-alpine`).

Khi bạn khai báo `FROM node:22-alpine` ở đầu Dockerfile, image cuối cùng của bạn (`task-api-optimized:local`) được xếp chồng lên trên toàn bộ cấu trúc có sẵn của image gốc đó, bao gồm 3 tầng lịch sử từ dưới lên trên:

- **Tầng 1 — Base OS (`13 days ago`):**
    
    - `ADD alpine-minirootfs-3.24.4-x86_64.tar.gz /` (9.09 MB) và `CMD ["/bin/sh"]`
        
    - Đây là các bước do team **Alpine Linux** tạo ra khi đóng gói image `alpine` gốc cách đây 13 ngày.
        
- **Tầng 2 — Base Runtime (`7 days ago`):**
    
    - `ENV NODE_VERSION=22.23.5`, `RUN addgroup -g 1000 node && ...` (163 MB — tải và biên dịch Node.js), `ENV YARN_VERSION=1.22.22`, `COPY docker-entrypoint.sh ...`
        
    - Đây là các bước trong chính `Dockerfile` của team **Docker Official Images (Node.js)** khi họ build image `node:22-alpine` cách đây 7 ngày (đã được ghi đè lại bởi các lệnh `ENV`, `WORKDIR`, `CMD` ở tầng trên cùng của bạn).
        
- **Tầng 3 — Application (`11–12 hours ago`):**
    
    - Từ `WORKDIR /app` trở lên tới `CMD ["node" "dist/index.js"]`
        
    - Đây mới là các bước được sinh ra từ file `Dockerfile` của riêng bạn khi chạy lệnh `docker build`.
        

Bạn có thể kiểm chứng điều này bằng cách chạy lệnh `docker history node:22-alpine` — danh sách trả về sẽ trùng khớp hoàn toàn với phần nửa dưới (từ mốc `7 days ago` đến `13 days ago`) trong bảng history của image `task-api-optimized:local`.

