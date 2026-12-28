**Data Profiling** là quá trình quét, phân tích và thống kê tổng quan một tập dữ liệu để hiểu rõ cấu trúc, nội dung, phân phối và các bất thường ẩn bên trong trước khi đưa vào thiết kế pipeline, biến đổi hay xây dựng luật kiểm thử. Có thể hình dung nó giống như bước **"khám sức khỏe tổng quát"** cho dữ liệu.

### 3 khía cạnh chính của Data Profiling

- **Khám phá cấu trúc (Structure Discovery):** Kiểm tra định dạng và tính nhất quán của dữ liệu — kiểu dữ liệu thực tế có khớp schema không, mẫu chuỗi có đúng chuẩn không (VD: cột `phone` có lẫn chữ cái, cột `date` có bị trộn giữa `DD/MM/YYYY` và `MM/DD/YYYY`).
    
- **Khám phá nội dung (Content Discovery):** Thống kê chi tiết từng cột để tìm lỗi và giá trị ngoại lai (outliers):
    
    - Tỷ lệ giá trị rỗng (`null` / `empty`).
        
    - Số lượng giá trị duy nhất (`distinct count` / cardinality) và tỷ lệ trùng lặp.
        
    - Các chỉ số thống kê: `min`, `max`, `mean`, `median`, độ lệch chuẩn, phân vị (quantiles) và top các giá trị xuất hiện nhiều nhất.
    
- **Khám phá mối quan hệ (Relationship Discovery):** Xác định các khóa chính (Primary Key) tiềm năng, mối liên hệ khóa ngoại (Foreign Key) giữa các bảng, hoặc phát hiện các cột phụ thuộc lẫn nhau (VD: `total_price = quantity * unit_price`).

### Vai trò của Data Profiling trong DataOps

- **Khám phá dữ liệu mới nhanh chóng:** Giúp kỹ sư dữ liệu hiểu bảng dữ liệu lạ mà không cần viết hàng chục câu `SELECT COUNT`, `GROUP BY` thủ công.
    
- **Tự động sinh luật kiểm thử (Baseline cho Data Quality):** Các công cụ như **[[Great Expectations]]** dùng kết quả Data Profiling trên tập dữ liệu chuẩn để tự động gợi ý các expectation ban đầu (VD: cột `age` luôn nằm trong khoảng `18–80`, tỷ lệ null `< 1%`).
    
- **Phát hiện Data Drift & giảm lỗi pipeline:** So sánh bản profile theo từng ngày/tuần giúp phát hiện sớm khi phân phối dữ liệu đột ngột thay đổi (VD: tỷ lệ null tăng vọt từ 0.5% lên 25% do lỗi API đầu nguồn).

### Công cụ phổ biến

- **Python / Notebook:** `ydata-profiling` (trước đây là `pandas-profiling`), `Sweetviz`, `Great Expectations Profiler`.
    
- **SQL / DataOps:** `dbt-profiler`, `Recce` (profile diff giữa nhánh PR và production), `Soda`, `DataHub` / `OpenMetadata` (tích hợp sẵn profiler trên Data Catalog).