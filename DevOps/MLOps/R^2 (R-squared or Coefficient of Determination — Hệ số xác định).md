- **Ý nghĩa:** Cho biết mô hình của bạn **giải thích được bao nhiêu phần trăm sự biến thiên** của dữ liệu thực tế, so với việc bạn chỉ đoán bừa bằng giá trị trung bình ($\bar{y}$) của cả tập dữ liệu.
    
- **Công thức:**
    
    $$R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2} = 1 - \frac{\text{MSE}_{\text{model}}}{\text{Variance}_{\text{data}}}$$
    
- **Đặc điểm & Cách đọc (Thường nằm trong khoảng từ** **$0$** **đến** **$1$****):**
    
    - **$R^2 = 1$** **(100%):** Mô hình dự đoán khớp hoàn hảo mọi điểm dữ liệu.
        
    - **$R^2 = 0.85$****:** Mô hình giải thích được **85%** biến động của dữ liệu đầu ra (15% còn lại là nhiễu hoặc do thiếu đặc trưng đầu vào).
        
    - **$R^2 = 0$****:** Mô hình vô dụng — độ chính xác chỉ ngang bằng việc lấy trung bình cộng của tất cả đáp án để đoán cho mọi trường hợp.
        
    - **$R^2 < 0$** **(Số âm):** Mô hình dự đoán còn tệ hơn cả việc đoán bừa bằng giá trị trung bình (thường xảy ra khi mô hình bị overfit nặng hoặc áp dụng sai trên tập test).