**Softmax có nhiệt độ** (Temperature Softmax) là biến thể của hàm Softmax chuẩn, thêm tham số vô hướng $T > 0$ để **điều chỉnh độ sắc nét (độ tập trung) hay độ phẳng (độ ngẫu nhiên)** của phân phối xác suất đầu ra.

## 1. Công thức toán học

Cho vector logits $z = (z_1, z_2, \dots, z_K) \in \mathbb{R}^K$ và nhiệt độ $T > 0$, xác suất của lớp thứ $i$ là:

$$P(y = i \mid z, T) = \frac{\exp(z_i / T)}{\sum_{j=1}^{K} \exp(z_j / T)}$$

- Khi **$T = 1$**, công thức trở về **Softmax chuẩn**.
    
- Về mặt nguồn gốc, dạng này tương đồng với **phân phối Boltzmann** trong cơ học thống kê (nếu coi $-z_i$ là mức năng lượng).

## 2. Nhiệt độ $T$ làm thay đổi phân phối như thế nào?

Chia mọi logit cho $T$ sẽ **co hoặc giãn khoảng cách tương đối giữa các logit** trước khi mũ hóa:

|**Vùng giá trị $T$**|**Hiệu ứng lên logits & xác suất**|**Hành vi thực tế**|
|---|---|---|
|**$T \to 0^+$** (rất thấp)|Phóng đại chênh lệch $z_i / T$; dồn gần như toàn bộ xác suất vào $\arg\max z_i$.|Gần với **greedy / argmax** (rất nhất quán, ít đa dạng).|
|**$0 < T < 1$**|Làm phân phối **sắc hơn** (giảm entropy).|Ưu tiên mạnh các lựa chọn có điểm cao, vẫn giữ chút dự phòng.|
|**$T = 1$**|Giữ nguyên thang logit gốc của mô hình.|Phân phối chuẩn theo huấn luyện.|
|**$T > 1$**|Thu hẹp chênh lệch; làm phân phối **phẳng hơn** (tăng entropy).|Tăng cơ hội cho các lựa chọn hạng dưới (sáng tạo hơn, nhưng dễ nhiễu/ảo giác hơn).|
|**$T \to \infty$**|Mọi $z_i / T \to 0$; tiến tới phân phối đều $1/K$.|Hoàn toàn ngẫu nhiên.|

## 3. Ví dụ số nhanh

Giả sử logits là $z = [3.0,\ 1.0,\ 0.2]$:

- **$T = 1.0$**: $\exp(z) \approx [20.09,\ 2.72,\ 1.22] \implies P \approx [0.836,\ 0.113,\ 0.051]$
    
- **$T = 0.5$** ($z/T = [6.0,\ 2.0,\ 0.4]$): $P \approx [0.978,\ 0.018,\ 0.004]$
    
- **$T = 2.0$** ($z/T = [1.5,\ 0.5,\ 0.1]$): $P \approx [0.606,\ 0.223,\ 0.171]$

## 4. Ứng dụng & lưu ý triển khai

- **Decoding trong LLM:** Kiểm soát độ bám sát vs. độ đa dạng khi lấy mẫu token (thường kết hợp với top-$k$ hoặc top-$p$).
    
- **Knowledge Distillation (Hinton et al.):** Dùng $T > 1$ trên cả logits teacher và student (kèm nhân hệ số $T^2$ cho gradient khi cần) để lộ "dark knowledge" — tức quan hệ tương đồng giữa các lớp phụ.
    
- **Ổn định số (Numerical Stability):** Luôn trừ $\max_j (z_j / T)$ trước khi tính $\exp$ để tránh tràn số (`overflow`/`NaN`), và xử lý riêng trường hợp $T = 0$ bằng `argmax` thay vì chia cho `0`.
    
- **Lưu ý khi huấn luyện:** Nếu áp dụng $T$ cố định khác $1$ trong lúc train mà không khớp thang gradient, độ lớn gradient theo tham số mô hình sẽ bị thay đổi (tỷ lệ nghịch với $T$ ở mức xấp xỉ).

## exp, logits là gì ?

**Logits** là các điểm số thô (chưa chuẩn hóa) do lớp cuối cùng của mô hình trả ra, còn `**exp**` là hàm mũ tự nhiên ex dùng để biến các điểm số đó thành số dương trước khi chuẩn hóa thành xác suất.

## 1. Logits là gì?

- **Bản chất:** Vector z=(z1​,z2​,…,zK​)∈RK — trong phân loại là điểm cho từng lớp, trong LLM là điểm cho từng token trong từ vựng.
    
- **Đặc điểm:** Có thể âm, bằng 0 hoặc dương; **không** nhất thiết có tổng bằng 1.
    
- **Tên gọi:** Xuất phát từ _log-odds_ (logit trong thống kê nhị phân: ln1−pp​); trong deep learning, tên này thường được dùng chung cho mọi vector điểm số trước Softmax.
    
- **Khi huấn luyện:** Hàm mất mát như `CrossEntropyLoss` thường nhận trực tiếp **logits** (tính `log-softmax` nội bộ) để ổn định số tốt hơn.

## 2. `exp` là gì và vì sao cần nó?

- **Định nghĩa:** exp(x)=ex, với e≈2.71828.
    
- **Vai trò trong Softmax:**
    
    1. 1.
        
        **Đưa về số dương:** ex>0 với mọi x∈R, nên chia cho tổng ∑j​ezj​ sẽ ra xác suất nằm trong (0,1) và tổng bằng 1.
        
    2. 2.
        
        **Khuếch đại chênh lệch:** Vì độ dốc tăng theo x, lớp có logit cao hơn sẽ chiếm tỷ trọng lớn hơn nhiều so với lớp thấp.
        
    3. 3.
        
        **Liên hệ với nhiệt độ** **T****:** Khi dùng ezi​/T, nhiệt độ càng nhỏ thì tỷ lệ giữa các ezi​/T càng bị kéo giãn mạnh.

## 3. Đường đi dữ liệu từ Logits đến Xác suất

1. 1.
    
    Mô hình xuất **logits** z (ví dụ [3.0, 1.0, 0.2]).
    
2. 2.
    
    _(Tùy chọn)_ Chia cho nhiệt độ T để được z/T.
    
3. 3.
    
    Áp dụng `**exp**` (thực tế thường trừ max trước để tránh tràn số `overflow`).
    
4. 4.
    
    Chia cho tổng để ra phân phối xác suất P.

## 4. Lưu ý thực tế

- **Tràn số (**`**overflow**` **/** `**underflow**`**):** `exp(1000)` là `inf`, dẫn tới `NaN` khi chia. Trong code nên dùng trick ổn định số exp(zi​−maxj​zj​) hoặc `log_softmax`.
    
- **Đừng nhầm với đầu ra sau** `**sigmoid**`**/**`**softmax**`**:** Nếu đã qua `softmax` rồi mà còn gọi `exp` nữa là sai ngữ cảnh (trừ khi bạn đang làm việc với `log_probs` và muốn chuyển ngược về xác suất).