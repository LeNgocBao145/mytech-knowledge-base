- **Ý nghĩa:** Đo lường mức độ chênh lệch trung bình (đã bình phương) giữa **giá trị thực tế (****$y_i$****)** và **giá trị mô hình dự đoán (****$\hat{y}_i$****)**.
    
- **Công thức:**
    
    $$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
    
- **Đặc điểm & Cách đọc:**
    
    - **Càng nhỏ càng tốt** ($\text{MSE} = 0$ là dự đoán chính xác tuyệt đối 100%).
        
    - **Nhạy cảm với giá trị ngoại lai (Outliers):** Vì sai số bị **bình phương lên**, một điểm dự đoán lệch nhiều (ví dụ lệch 10 đơn vị $\rightarrow 10^2 = 100$) sẽ bị phạt nặng gấp 100 lần so với điểm lệch 1 đơn vị ($1^2 = 1$). Điều này ép mô hình không được phép mắc các sai số quá lớn.
        
    - **Nhược điểm về đơn vị:** Đơn vị của MSE bị bình phương (ví dụ dự đoán giá nhà theo đơn vị _tỷ đồng_, thì MSE có đơn vị là _tỷ đồng²_), nên hơi khó hình dung trực tiếp độ lệch thực tế. Vì vậy người ta hay lấy căn bậc hai của nó là **RMSE** ($\sqrt{\text{MSE}}$) để đưa về lại đúng đơn vị gốc.