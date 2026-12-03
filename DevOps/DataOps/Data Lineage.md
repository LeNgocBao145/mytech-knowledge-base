**Data Lineage (Phả hệ dữ liệu / Nguồn gốc dữ liệu)** trong DataOps là bản đồ theo dõi toàn bộ vòng đời của dữ liệu: **dữ liệu sinh ra từ đâu, đi qua những bước biến đổi nào, kết hợp với bảng nào, và cuối cùng đổ về báo cáo hay mô hình AI nào**.

Nếu ví dữ liệu như một sản phẩm trong chuỗi cung ứng, Data Lineage chính là mã QR truy xuất nguồn gốc từ trang trại (Source DB) qua nhà máy chế biến (Bronze → Silver → Gold) cho đến siêu thị (BI Dashboard).

### Hai cấp độ của Data Lineage

1. **Table-level Lineage (Cấp độ bảng):** Cho biết mối quan hệ phụ thuộc giữa các bảng hoặc view.
    
    - _Ví dụ trong dự án của bạn:_ Bảng `gold.gld_sales_summary` được tổng hợp từ `silver.slvr_sales_orders` và `silver.slvr_customers`, mà hai bảng này lại lấy nguồn từ `bronze.brnz_sales_orders` và `bronze.brnz_customers`.
        
2. **Column-level Lineage (Cấp độ cột):** Đi sâu hơn để theo dõi từng cột dữ liệu cụ thể qua các phép tính toán (JOIN, SUM, CASE WHEN, đổi tên cột).
    
    - _Ví dụ:_ Cột `net_revenue` trên Dashboard được tính từ `SUM(unit_price * order_qty - discount)` của bảng `Sales.SalesOrderDetail` trong `AdventureWorks2014`.
        

### Tại sao Data Lineage quan trọng trong DataOps?

- **Phân tích tác động trước khi sửa code (Impact Analysis):** Trước khi bạn sửa kiểu dữ liệu hoặc xóa một cột ở tầng `bronze`, Data Lineage cho biết ngay lập tức có bao nhiêu model ở `silver`/`gold` và bao nhiêu Dashboard phía dưới sẽ bị vỡ. Điều này giúp tránh việc deploy một PR nhỏ nhưng làm sập cả hệ thống báo cáo.
    
- **Truy vết nguyên nhân gốc rễ khi có sự cố (Root Cause Analysis):** Khi số liệu doanh thu trên biểu đồ bỗng nhiên bằng `0` hoặc bị nhân đôi, thay vì mở hàng chục file SQL để mò ngược lại, bạn chỉ cần nhìn vào sơ đồ Lineage để khoanh vùng chính xác bước transformation nào làm sai lệch dữ liệu.
    
- **Tuân thủ quy định và bảo mật dữ liệu (Data Governance & Compliance):** Giúp xác định dữ liệu nhạy cảm (PII như số điện thoại, email khách hàng trong bảng `brnz_customers`) đã bị sao chép hoặc lộ lọt sang những bảng công khai nào ở tầng dưới để kịp thời mã hóa hoặc phân quyền.
    
- **Tăng niềm tin cho người dùng cuối:** Data Analyst hoặc Business nhìn vào biểu đồ có thể biết ngay số liệu này lấy từ nguồn nào, được cập nhật lần cuối lúc mấy giờ và đã qua những bước làm sạch nào.
    

### Cách Data Lineage được tạo ra trong thực tế

- **Tự động sinh ra qua công cụ Transformation (dbt Docs):** Trong dự án dbt của bạn, mỗi khi bạn dùng hàm `{{ source(...) }}` và `{{ ref(...) }}`, dbt tự động dựng lên biểu đồ phụ thuộc (DAG / Lineage Graph). Bạn có thể xem trực tiếp giao diện này bằng lệnh `dbt docs generate && dbt docs serve`.
    
- **Thu thập qua chuẩn mở OpenLineage:** Các công cụ điều phối và xử lý như **Apache Airflow**, **Apache Spark**, **dbt** và **[[Great Expectations]]** đều hỗ trợ chuẩn **OpenLineage** để bắn metadata về mỗi lần chạy pipeline (input nào, output nào, pass/fail ra sao) về một trung tâm lưu trữ.
    
- **Nền tảng Data Catalog chuyên dụng:** Các công cụ như **DataHub**, **OpenMetadata**, **Atlan**, hoặc **Unity Catalog** (Databricks) sẽ gom toàn bộ metadata từ SQL Server, Airflow, dbt và Power BI/Tableau để vẽ nên bản đồ Lineage xuyên suốt từ đầu đến cuối hệ thống (End-to-End Lineage).

## Có công cụ hỗ trợ Create interactive lineage diagrams không?

**Có**, hiện có nhiều công cụ hỗ trợ tạo và tương tác trực tiếp với sơ đồ phả hệ dữ liệu (**Interactive Data Lineage Diagrams**) — cho phép bạn phóng to/thu nhỏ, click vào từng bảng hoặc từng cột để truy vết ngược lên nguồn (upstream) hay xuôi xuống báo cáo (downstream).

Tùy vào quy mô dự án (đặc biệt là stack **dbt + Airflow + SQL Server** bạn đang làm) và nhu cầu (miễn phí self-host hay doanh nghiệp), các công cụ này được chia thành 3 nhóm chính:

### 1. Công cụ tích hợp sẵn & Nhẹ (Dùng ngay cho dự án dbt / Airflow hiện tại)

- **dbt Docs (Tích hợp sẵn trong dbt):**
    
    - **Tính năng:** Chỉ cần chạy `dbt docs generate` và `dbt docs serve`, dbt tự động dựng lên một trang web có sơ đồ DAG tương tác ở cấp độ bảng/model dựa trên các hàm `{{ ref() }}` và `{{ source() }}`. Bạn có thể lọc theo tag, chọn xem chỉ upstream (`+model_name`) hoặc downstream (`model_name+`), và xem mô tả từng cột.
        
    - **Hạn chế:** Chỉ hiển thị được phần bên trong dbt (không thấy các task Airflow bên ngoài hay dashboard Power BI/Tableau phía sau) và chưa hỗ trợ vẽ đường nối tới từng cột (column-level lineage) ở bản mã nguồn mở.
        
- **Marquez (Open-Source — Chuẩn OpenLineage):**
    
    - **Tính năng:** Là giao diện web tham chiếu chính thức của chuẩn **OpenLineage**. Bạn chỉ cần cài provider `apache-airflow-providers-openlineage` vào Airflow và cấu hình biến môi trường trỏ về Marquez. Mỗi khi DAG chạy, Marquez tự động vẽ biểu đồ tương tác nối liền các job của Airflow với các bảng dữ liệu đầu vào/đầu ra.
        
    - **Phù hợp:** Rất gọn nhẹ để chạy bằng Docker Compose chung với cụm Airflow + dbt của bạn.
        

### 2. Nền tảng Data Catalog Mã nguồn mở (Hỗ trợ Column-level Lineage)

Nếu bạn muốn sơ đồ tương tác sâu tới **từng cột (Column-level Lineage)** và gom chung cả SQL Server, Airflow, dbt, [[Great Expectations]] lẫn BI tool vào một bản đồ duy nhất:

- **OpenMetadata (Open-Source):**
    
    - **Tính năng:** Cung cấp giao diện kéo-thả/tương tác cực kỳ trực quan, hỗ trợ truy vết tới từng cột (column-level), xem tác động thay đổi (Impact Analysis), và cho phép chỉnh sửa thủ công các đường nối ngay trên UI nếu có bước xử lý ngoài luồng. Hỗ trợ sẵn connector cho MSSQL, dbt, Airflow và [[Great Expectations]].
        
- **DataHub (Open-Source — phát triển bởi LinkedIn):**
    
    - **Tính năng:** Hỗ trợ biểu đồ tương tác đa tầng (từ hệ thống →→ bảng →→ cột), tự động phân tích câu lệnh SQL để vẽ luồng dữ liệu giữa các cột và hiển thị trạng thái kiểm thử chất lượng dữ liệu ngay trên từng node.
        

### 3. Công cụ chuyên phân tích SQL & Thương mại (Enterprise)

- **Gudu SQLFlow:** Công cụ chuyên biệt để phân tích mã SQL (bao gồm cả Stored Procedure phức tạp của T-SQL / SQL Server, file dbt manifest) và xuất ra sơ đồ tương tác chi tiết tới từng cột, từng biểu thức tính toán (`JOIN`, `UNION`, `CASE WHEN`). Có bản web dùng thử nhanh bằng cách dán trực tiếp code SQL vào.
    
- **Nhóm nền tảng Enterprise SaaS:** **Atlan**, **Microsoft Purview** (tích hợp sâu hệ sinh thái SQL Server / Azure / Power BI), **Collibra**, và **IBM watsonx.data intelligence (Manta)** — dành cho doanh nghiệp lớn cần tự động quét toàn bộ hạ tầng dữ liệu và quản trị phân quyền.
    

### Bảng tóm tắt lựa chọn nhanh

|Công cụ|Chi phí / License|Mức độ chi tiết|Phù hợp nhất khi|
|---|---|---|---|
|**dbt Docs**|Miễn phí (Có sẵn)|Cấp độ bảng (Table-level)|Muốn xem nhanh luồng các model trong dự án `dbt` ngay lập tức.|
|**Marquez**|Miễn phí (OSS)|Cấp độ bảng & Job|Muốn kết nối luồng chạy giữa **Airflow + dbt** qua chuẩn OpenLineage.|
|**OpenMetadata / DataHub**|Miễn phí (OSS)|**Cấp độ cột (Column-level)**|Xây dựng hệ thống Data Catalog hoàn chỉnh, nối từ DB nguồn tới BI.|
|**Gudu SQLFlow**|Thương mại (Có bản thử)|**Cấp độ cột & Code SQL**|Cần dịch ngược các Stored Procedure T-SQL phức tạp thành sơ đồ.|

