## Why a dedicated serving engine?

When you call `model.generate()` in a plain PyTorch script, each request occupies the GPU entirely while it runs and all other requests wait. As soon as traffic exceeds one request per second, this becomes a bottleneck.

## vLLM solves this with two core mechanisms.

**PagedAttention.** During autoregressive generation the model maintains a KV-cache (key-value pairs for every token in the context). In standard implementations this cache is pre-allocated as one large contiguous block per sequence, wasting memory on padding. PagedAttention manages the KV-cache in small non-contiguous pages, the same idea as virtual memory in operating systems. This reduces memory waste and allows the GPU to hold more concurrent sequences.

**Continuous batching.** Instead of waiting for a fixed batch to be fully assembled before running the GPU, vLLM adds newly arrived requests to the running batch at every generation step. Sequences that finish early free their memory immediately and their slot is filled by the next waiting request. GPU utilisation stays high regardless of variable request lengths.

Together these two mechanisms allow vLLM to serve 10-20x more requests per second than a naive implementation on the same hardware.

## **Tại sao phải cài NVIDIA Container Toolkit? Docker bình thường không truy cập được GPU à?**

**Đúng, mặc định Docker KHÔNG truy cập được GPU.**

- Container chạy trong môi trường cô lập (namespaces, cgroups) và chỉ thấy CPU, RAM, disk mặc định. [[Docker Engine]] không tự biết cách đưa GPU và driver NVIDIA từ máy host vào trong container.
- **NVIDIA Container Toolkit** là phần cầu nối (container runtime hook) giúp khi bạn chạy `docker run --gpus all ...`, Docker sẽ tự động:
    1. Gắn các device GPU từ host (như `/dev/nvidia0`, `/dev/nvidiactl`, `/dev/nvidia-uvm`,...) vào trong container.
    2. Mount các thư viện driver NVIDIA từ host vào container để vLLM/PyTorch bên trong có thể giao tiếp được với GPU thật.

## Note that the model name exposed by vLLM is /models (the local path it was given at startup), not Qwen/Qwen3.5-9B. You can confirm this by calling the models endpoint: curl https://YOUR_SERVICE_URL/v1/models là sao ?

Đoạn thông báo này giải thích một lỗi cực kỳ phổ biến khi gọi API của vLLM trong trường hợp bạn **tải sẵn trọng số (weights) model về ổ đĩa cục bộ** (hoặc mount vào container tại thư mục `/models`) thay vì truyền thẳng tên repo từ Hugging Face (`Qwen/Qwen3.5-9B`).

### 1. Chuyện gì xảy ra bên trong vLLM?

Mặc định, khi khởi động vLLM bằng tham số `--model <giá_trị>`, vLLM sẽ lấy **chính xác chuỗi** `**<giá_trị>**` **đó** làm tên định danh (`id`) của model trên API server:

- **Cách 1 (Tải trực tiếp từ Hugging Face):** Bạn chạy `vllm serve Qwen/Qwen3.5-9B` → vLLM đặt tên model trên API là `"Qwen/Qwen3.5-9B"`.
    
- **Cách 2 (Load từ thư mục local trong container):** Để tránh phải tải lại 18 GB mỗi lần container khởi động (ví dụ khi deploy lên Cloud Run hoặc ECS), người ta thường đóng gói sẵn hoặc mount bộ model vào thư mục `/models` và chạy `vllm serve /models` → Lúc này vLLM lấy luôn chuỗi đường dẫn `**"/models"**` làm tên model!
    

### 2. Hậu quả khi gọi API nếu không chú ý

Khi bạn gửi request từ client (OpenAI SDK, LangChain, Curl...) sang endpoint `/v1/chat/completions`:

- Nếu bạn truyền `"model": "Qwen/Qwen3.5-9B"`, vLLM sẽ từ chối và trả về lỗi `**404 Not Found: The model Qwen/Qwen3.5-9B does not exist**`.
    
- Bạn bắt buộc phải truyền đúng tên mà vLLM đang expose là `**"model": "/models"**`.
    

### 3. Ý nghĩa của lệnh `curl https://YOUR_SERVICE_URL/v1/models`

Endpoint `GET /v1/models` (chuẩn OpenAI API) dùng để **hỏi server xem hiện tại nó đang phục vụ những model nào và tên định danh chính xác của chúng là gì**.

Khi bạn chạy lệnh `curl` đó, server sẽ trả về một JSON có dạng:

JSON

```
{
  "object": "list",
  "data": [
    {
      "id": "/models",
      "object": "model",
      "owned_by": "vllm"
    }
  ]
}
```

Giá trị nằm ở trường `**"id"**` chính là chuỗi chính xác bạn phải điền vào tham số `model="..."` trong code gọi API của mình. _(Ngoài ra, nếu muốn tên đẹp hơn lúc khởi động vLLM, bạn có thể truyền thêm cờ_ `_--served-model-name Qwen/Qwen3.5-9B_` _để ép vLLM hiển thị tên chuẩn thay vì đường dẫn thư mục)._

### `torch.compile` and CUDA graph capture là gì?

Cả `**torch.compile**` và **CUDA Graph capture** đều là các kỹ thuật tăng tốc thực thi mô hình AI bằng cách cắt giảm chi phí điều phối (overhead) giữa CPU và GPU, nhưng chúng hoạt động ở hai tầng khác nhau:

### 1. Bối cảnh vấn đề: Tại sao GPU nhanh nhưng vẫn bị chậm?

Trong chế độ chạy mặc định của PyTorch (**Eager mode**):

1. 1.
    
    Python trên CPU đọc từng dòng code (`x = linear(x)`, `x = relu(x)`...).
    
2. 2.
    
    Với **mỗi phép toán nhỏ**, CPU phải gửi một lệnh khởi chạy kernel (kernel launch) qua PCIe xuống GPU.
    
3. 3.
    
    GPU thực thi phép toán đó cực nhanh (vài micro giây), nhưng lại phải ngồi chờ CPU gửi lệnh tiếp theo, đồng thời phải đọc/ghi dữ liệu trung gian qua lại bộ nhớ VRAM liên tục sau từng phép tính lẻ tẻ.
    

Với các mô hình nhỏ hoặc lúc sinh từng token một (decode phase trong LLM), **CPU gửi lệnh không kịp cho GPU chạy** (hiện tượng _CPU-bound / kernel launch overhead_).

### 2. `torch.compile` là gì? (Tối ưu ở tầng Biên dịch & Gộp phép toán)

`torch.compile` là trình biên dịch JIT (Just-In-Time) tích hợp sẵn từ PyTorch 2.0 (sử dụng TorchDynamo + TorchInductor). Nó đóng vai trò như một **trình tối ưu hóa code** trước khi gửi xuống GPU:

- **Gộp nhân tính toán (Kernel Fusion):** Thay vì gọi riêng 3 kernel `Nhân ma trận -> Cộng bias -> Kích hoạt GeLU` và ghi kết quả trung gian ra VRAM 3 lần, `torch.compile` biên dịch chúng thành **1 kernel Triton/CUDA duy nhất**. Dữ liệu được giữ ngay trong thanh ghi (registers/SRAM) siêu nhanh của GPU.
    
- **Tối ưu đồ thị tính toán (Graph Optimization):** Loại bỏ các phép toán thừa, sắp xếp lại thứ tự bộ nhớ để tận dụng tối đa băng thông phần cứng.
    
- **Đánh đổi:** Mất thời gian "khởi động làm nóng" (warm-up / compile time) ở lần chạy đầu tiên (từ vài chục giây đến vài phút) để sinh mã máy, nhưng các lần chạy sau nhanh hơn đáng kể.
    

### 3. CUDA Graph Capture là gì? (Tối ưu ở tầng Phần cứng & Giao tiếp CPU–GPU)

**CUDA Graph** là tính năng cấp thấp của NVIDIA CUDA driver. Nó hoạt động giống như một **máy quay băng ghi hình lại toàn bộ chuỗi lệnh GPU**:

- **Cơ chế hoạt động:**
    
    1. 1.
        
        **Giai đoạn Capture (Ghi hình):** Chạy thử mô hình 1 lần với một kích thước đầu vào cố định (ví dụ `batch_size = 4`). CUDA driver ghi lại toàn bộ hàng trăm/hàng nghìn kernel launches và mối quan hệ phụ thuộc giữa chúng thành một **đồ thị tĩnh (DAG)** nằm sẵn trong bộ nhớ GPU.
        
    2. 2.
        
        **Giai đoạn Replay (Phát lại):** Ở các lượt sinh token tiếp theo, CPU không cần chạy từng dòng Python để gửi hàng nghìn lệnh nữa, mà chỉ cần gọi **1 lệnh duy nhất** (`cudaGraphLaunch`) để kích hoạt toàn bộ đồ thị đó chạy một mạch trên GPU.
        
    
- **Đánh đổi (Rất quan trọng với card 8GB VRAM như RTX 5050):**
    
    1. 1.
        
        **Tốn thêm VRAM:** CUDA Graph bắt buộc cấp phát sẵn các vùng nhớ tĩnh (static memory pools) cho từng mức `batch_size` được capture. Với vLLM, quá trình capture nhiều mức batch size lúc khởi động có thể ngốn thêm **0.5 – 1.5 GB VRAM** — đây chính là lý do cờ `--enforce-eager` trong vLLM giúp tắt CUDA Graph để cứu VRAM cho card 8GB.
        
    2. 2.
        
        **Cứng nhắc về kích thước (Static shapes):** Đồ thị đã ghi hình với `batch_size = 4` thì chỉ chạy được cho đúng `batch_size = 4`; nếu kích thước tensor thay đổi linh hoạt liên tục thì phải capture nhiều đồ thị cho các mức kích thước khác nhau (padding).
        
    

### 4. So sánh nhanh & Cách chúng phối hợp trong vLLM

|Tiêu chí|`torch.compile`|CUDA Graph Capture|
|---|---|---|
|**Tầng hoạt động**|Trình biên dịch PyTorch / Triton|NVIDIA CUDA Driver / Runtime|
|**Cách tăng tốc chính**|**Gộp nhiều phép toán nhỏ thành ít kernel hơn** (giảm đọc/ghi VRAM).|**Gộp hàng nghìn lệnh gọi từ CPU thành 1 lệnh duy nhất** (triệt tiêu độ trễ CPU).|
|**Tính linh hoạt**|Hỗ trợ hình dạng động (dynamic shapes) tốt hơn.|Bắt buộc kích thước bộ nhớ và tensor cố định (static).|
|**Chi phí lúc khởi động**|Tốn CPU/thời gian biên dịch mã máy.|Tốn thêm **VRAM** để giữ các vùng nhớ tĩnh được capture.|

Trong **vLLM** hiện đại, cả hai được dùng kết hợp theo tầng: đầu tiên `**torch.compile**` tối ưu và gộp các phép toán bên trong từng layer của Qwen3.5, sau đó **CUDA Graph** "đóng băng" toàn bộ chuỗi kernel đã tối ưu đó thành một đồ thị duy nhất để bước sinh từng token đạt tốc độ tối đa.