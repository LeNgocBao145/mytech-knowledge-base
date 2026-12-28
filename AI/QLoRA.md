Trong **QLoRA**, **lan truyền ngược gradient** (backpropagation) diễn ra qua **mạng nền đã lượng tử hóa 4-bit (NF4)** để tính gradient cho **các tham số LoRA (cập nhật trọng số)**, **nhưng hoàn toàn không cập nhật trọng số nền** (và không cần tính gradient cho trọng số nền).

Nói ngắn gọn: trọng số nền 4-bit chỉ đóng vai trò **cầu dẫn tín hiệu** ở lượt ngược, còn nơi nhận cập nhật thực sự là các ma trận $A, B$ của LoRA.

## 1. Forward pass: NF4 được dequantize "vừa đủ lúc dùng"

Giả sử một lớp tuyến tính gốc có trọng số $W_0$ (bị đóng băng, lưu ở định dạng **NF4** 4-bit kèm hệ số scale). Khi có input $x$:

$$h = W_0 x + \frac{\alpha}{r} B A x$$

- Nhánh nền $W_0$ được **dequantize tạm thời** sang kiểu tính toán (thường là `BF16` hoặc `FP16`) theo từng block/tensor để nhân với $x$, rồi giải phóng bản giải nén ngay sau đó nhằm tiết kiệm VRAM.
    
- Nhánh LoRA gồm hai ma trận rank thấp $A \in \mathbb{R}^{r \times d_{\text{in}}}$ và $B \in \mathbb{R}^{d_{\text{out}} \times r}$ (với $r \ll d$) giữ ở độ chính xác cao (`BF16`/`FP32` tùy cấu hình) và có `requires_grad = True`.

## 2. Backward pass: Gradient đi đâu và dừng ở đâu?

Áp dụng quy tắc chuỗi (chain rule) cho loss $\mathcal{L}$:

1. **Gradient theo input của lớp (****$\nabla_x \mathcal{L}$****):**
    
    $$\nabla_x \mathcal{L} = W_0^{\top} \nabla_h \mathcal{L} + \frac{\alpha}{r} A^{\top} B^{\top} \nabla_h \mathcal{L}$$
    
    - Tín hiệu này **bắt buộc** phải đi qua $W_0$ (dạng dequantize tạm thời) để tiếp tục lan truyền ngược về các lớp trước đó.
        
    - Vì $W_0$ có `requires_grad = False`, PyTorch/framework **không cấp phát bộ nhớ lưu** **$\nabla_{W_0} \mathcal{L}$**.
    
2. **Gradient theo tham số LoRA (được giữ và tối ưu):**
    
    $$\nabla_B \mathcal{L} = \frac{\alpha}{r} (\nabla_h \mathcal{L}) (Ax)^{\top}, \qquad \nabla_A \mathcal{L} = \frac{\alpha}{r} B^{\top} (\nabla_h \mathcal{L}) x^{\top}$$
    
    - Chỉ $\nabla_A \mathcal{L}$ và $\nabla_B \mathcal{L}$ được tích lũy để optimizer (thường là Paged AdamW) cập nhật $A$ và $B$.

## 3. Vì sao không bị "đứt gradient" dù trọng số nền chỉ có 4-bit?

- **Lượng tử hóa ở đây là tĩnh (frozen quantization), không phải STE cho trọng số nền:** Bạn không học lại $W_0$, nên không cần ước lượng đạo hàm của hàm lượng tử hóa theo $W_0$.
    
- **Phép nhân ma trận vẫn khả vi theo** **$x$****:** Khi dequantize $W_0$ về `BF16` ở bước tính, $h_{\text{base}} = \text{dequant}(W_0) x$ là phép nhân tuyến tính bình thường theo $x$, nên $\partial h_{\text{base}} / \partial x = \text{dequant}(W_0)^{\top}$.
    
- **Sai số lượng tử hóa chỉ là nhiễu lên đường truyền:** NF4 giảm sai số so với INT4 thông thường nhờ khớp phân phối chuẩn của trọng số; nếu $W_0$ bị lượng tử hóa quá thô, $\nabla_x \mathcal{L}$ sẽ lệch hướng và làm fine-tune kém ổn định.

## 4. Điểm khác biệt thực tế cần lưu ý khi chạy

- **Tiết kiệm VRAM chủ yếu ở trọng số & optimizer states:** Trọng số nền nằm gọn ở 4-bit (kèm double quantization cho scale), còn activation vẫn cần quản lý bằng gradient checkpointing nếu sequence dài.
    
- **Dequantize compute dtype (**`**BF16**`**):** Dùng `BF16` thay vì `FP16` giúp giảm nguy cơ tràn/underflow khi cộng dồn activation và gradient trên các mô hình lớn.
    
- **Không nhầm với QAT:** QLoRA giữ nguyên trọng số nền 4-bit trong suốt quá trình train; nếu muốn ép mô hình học cách chịu đựng lượng tử hóa ở cả forward/backward cho chính trọng số cập nhật thì đó là bài toán Quantization-Aware Training.

