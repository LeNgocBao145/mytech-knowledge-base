**Imperative style (Phong cách mệnh lệnh)** và **Declarative style (Phong cách khai báo)** là hai tư duy (paradigm) cốt lõi trong lập trình và quản trị hệ thống, khác nhau ở cách bạn giao tiếp với máy tính để giải quyết vấn đề:

- **Imperative style — Tập trung vào "LÀM NHƯ THẾ NÀO" (HOW):** Bạn ra lệnh cho máy tính từng bước một (step-by-step) để thay đổi trạng thái (state) của chương trình cho đến khi đạt kết quả.
    
- **Declarative style — Tập trung vào "MUỐN CÁI GÌ" (WHAT):** Bạn chỉ cần mô tả kết quả cuối cùng (desired state) mà mình mong muốn. Cách thức thực thi bên dưới do ngôn ngữ, framework hoặc engine tự lo.
    

Một hình dung đơn giản trong đời thực: **Imperative** giống như việc bạn chỉ đường cho tài xế từng ngã rẽ (_"Đi thẳng 500m, rẽ trái ở ngã tư, đi tiếp 200m rồi dừng"_), còn **Declarative** giống như việc bạn đặt xe công nghệ (_"Đưa tôi đến 227 Nguyễn Văn Cừ"_ — tài xế tự quyết định lộ trình tối ưu).

## Bảng so sánh chi tiết

|Tiêu chí|Imperative Style (Mệnh lệnh)|Declarative Style (Khai báo)|
|---|---|---|
|**Trọng tâm tư duy**|**How** — Quy trình, thuật toán, từng bước thực hiện.|**What** — Trạng thái đích, kết quả đầu ra mong muốn.|
|**Luồng điều khiển (Control Flow)**|Tường minh: dùng vòng lặp (`for`, `while`), câu lệnh rẽ nhánh (`if/else`).|Ẩn đi (abstracted): hệ thống bên dưới tự xử lý luồng chạy.|
|**Quản lý trạng thái (State)**|Thường xuyên thay đổi trực tiếp biến và trạng thái (mutable state).|Hạn chế thay đổi trực tiếp; hướng tới tính bất biến (immutable).|
|**Tính lũy đẳng (Idempotency)**|Thấp — chạy lại cùng một chuỗi lệnh nhiều lần có thể gây lỗi hoặc sai lệch dữ liệu.|Cao — chạy 1 lần hay 100 lần đều hội tụ về đúng một trạng thái đích.|
|**Khả năng đọc & mở rộng**|Dễ hiểu với logic ngắn, nhưng nhanh chóng rối rắm (spaghetti code) khi hệ thống lớn.|Ngắn gọn, thể hiện rõ ý định nghiệp vụ, dễ bảo trì ở quy mô lớn.|
|**Khả năng kiểm soát & Debug**|Kiểm soát sát phần cứng/bộ nhớ; dễ debug từng dòng lệnh bằng breakpoint.|Khó kiểm soát tối ưu vi mô; khi framework/engine gặp lỗi bên dưới sẽ khó debug hơn.|
|**Công cụ & Ngôn ngữ tiêu biểu**|C, C++, Java/Python truyền thống, Bash script, jQuery, DOM API thuần.|SQL, HTML/CSS, React, Jetpack Compose, Terraform, Kubernetes YAML, [[ArgoCD]].|

## Ví dụ minh họa thực tế

### 1. Trong lập trình ứng dụng (Lọc số chẵn và nhân đôi)

**Imperative:** Bạn phải tự tạo mảng rỗng, tự quản lý biến đếm vòng lặp, tự kiểm tra điều kiện và tự thêm phần tử vào mảng.

JavaScript

```
const numbers = [1, 2, 3, 4, 5];
const result = [];

for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] % 2 === 0) {
    result.push(numbers[i] * 2);
  }
}
```

**Declarative:** Bạn mô tả dữ liệu đầu ra cần thỏa mãn hai điều kiện: lọc số chẵn và biến đổi giá trị.

JavaScript

```
const numbers = [1, 2, 3, 4, 5];
const result = numbers
  .filter(n => n % 2 === 0)
  .map(n => n * 2);
```

### 2. Trong triển khai hạ tầng & DevOps (Chạy 3 bản sao Nginx)

**Imperative:** Bạn gõ từng lệnh hành động trực tiếp lên cluster. Nếu chạy lại lệnh `create` lần thứ hai, hệ thống sẽ báo lỗi vì tài nguyên đã tồn tại.

Bash

```
kubectl create deployment web --image=nginx
kubectl scale deployment web --replicas=3
```

**Declarative:** Bạn khai báo trạng thái mong muốn trong file cấu hình. Hệ thống (Kubernetes Controller) sẽ tự đối chiếu trạng thái hiện tại với file này để tạo mới, giữ nguyên hoặc tự phục hồi (self-healing) sao cho luôn đủ 3 replicas.

YAML

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx
```

Trong thực tế phát triển phần mềm hiện đại, hai phong cách này không loại trừ nhau mà bổ trợ cho nhau: **Declarative** thống trị ở tầng giao diện (React, Jetpack Compose), truy vấn dữ liệu (SQL) và quản lý hạ tầng/GitOps nhờ tính dễ đọc và tự động đồng bộ trạng thái; trong khi **Imperative** vẫn không thể thay thế ở tầng xử lý thuật toán lõi, tối ưu hiệu năng hệ thống thấp, hoặc viết các script tự động hóa tác vụ tuần tự nhanh gọn. Thực chất, mọi hệ thống Declarative đều được xây dựng dựa trên một lớp engine chạy bằng code Imperative bên dưới.