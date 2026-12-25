**Hyperparameters (Siêu tham số)** là các cấu hình điều khiển quá trình học và cấu trúc của mô hình mà kỹ sư phải **thiết lập thủ công (hoặc qua thuật toán tìm kiếm) trước khi quá trình huấn luyện bắt đầu**. Chúng hoàn toàn khác với **Parameters (Tham số nội tại)** — những con số do chính mô hình tự tính toán và cập nhật trong lúc học từ dữ liệu.

| **Tiêu chí**           | **Parameters (Tham số mô hình)**                                                          | **Hyperparameters (Siêu tham số)**                                                     |
| ---------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Ai thiết lập?**      | **Mô hình tự học** thông qua thuật toán tối ưu (Gradient Descent, chia nhánh cây).        | **Con người thiết lập** (hoặc công cụ AutoML/Optuna chọn) trước khi bấm chạy train.    |
| **Thời điểm thay đổi** | Cập nhật liên tục qua từng bước (step/epoch) trong suốt quá trình huấn luyện.             | Giữ cố định trong suốt một lần chạy huấn luyện.                                        |
| **Lưu trữ ở đâu?**     | Nằm bên trong file trọng số mô hình xuất ra (`.pkl`, `.pt`, `.safetensors`).              | Lưu trong file cấu hình thử nghiệm (`config.yaml`, `mlflow` params, `args`).           |
| **Ví dụ cụ thể**       | Trọng số $W$ và độ lệch $b$ trong mạng nơ-ron; ngưỡng chia tại mỗi nút của Decision Tree. | `learning_rate`, `batch_size`, `epochs`, `max_depth`, `n_estimators`, LoRA `rank (r)`. |

### Ví dụ Hyperparameters theo từng cấp độ mô hình

- **Traditional ML (XGBoost, Random Forest):**
    
    - `n_estimators`: Số lượng cây quyết định được tạo ra.
        
    - `max_depth`: Độ sâu tối đa của mỗi cây (quá sâu dễ gây học vẹt/Overfitting).
        
    - `learning_rate` (eta): Mức độ đóng góp của mỗi cây mới vào kết quả chung.
        
    
- **Deep Learning (PyTorch, CNN, Transformer):**
    
    - `learning_rate`: Kích thước bước nhảy khi cập nhật trọng số theo đạo hàm (quan trọng nhất).
        
    - `batch_size`: Số lượng mẫu dữ liệu đưa vào GPU xử lý cùng lúc trong một bước cập nhật.
        
    - `epochs`: Số lần mô hình duyệt qua toàn bộ tập dữ liệu huấn luyện.
        
    - `dropout_rate`: Tỷ lệ ngẫu nhiên tắt các nơ-ron để chống học vẹt.
        
    
- **LLM Fine-tuning (LoRA / QLoRA) & Inference:**
    
    - _Lúc Fine-tune:_ `lora_r` (bậc của ma trận phân rã — quyết định số lượng tham số cần học thêm), `lora_alpha` (hệ số khuếch đại trọng số LoRA), `max_seq_length`.
        
    - _Lúc Inference (thường gọi là Sampling/Generation Parameters):_ `temperature` (độ sáng tạo/ngẫu nhiên khi chọn token), `top_p`, `max_tokens`.
        
    

### Quy trình tối ưu hóa (Hyperparameter Tuning) trong MLOps

Trong [[pipeline]] MLOps, kỹ sư thường dùng thư viện như **Optuna**, **Ray Tune** hoặc **Hyperopt** để tự động chạy nhiều thử nghiệm (trials) với các tổ hợp siêu tham số khác nhau (qua **Random Search** hoặc **Bayesian Optimization**). Toàn bộ bộ siêu tham số kèm chỉ số đánh giá tương ứng của từng lần chạy sẽ được ghi lại vào **MLflow Tracking** hoặc **Weights & Biases** để truy vết và chọn ra cấu hình tốt nhất.