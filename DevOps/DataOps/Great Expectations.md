**Great Expectations (GX)** trong DataOps là một thư viện Python mã nguồn mở dùng để **kiểm thử chất lượng dữ liệu (Data Quality Testing), lập tài liệu (Documentation) và lập hồ sơ dữ liệu ([[Data Profiling]])** tự động trong các đường ống dữ liệu (Data Pipelines).

Nếu ví phần mềm có Unit Test / Integration Test (như JUnit, xUnit, Playwright) trong CI/CD thì Great Expectations đóng vai trò tương tự nhưng dành cho **dữ liệu** — giúp phát hiện dữ liệu bẩn, sai lệch hoặc thiếu hụt trước khi chúng làm hỏng báo cáo BI hay mô hình AI/ML ở hạ nguồn.

### Các chức năng cốt lõi của Great Expectations

- **Định nghĩa kỳ vọng dữ liệu (Expectations):** Cho phép viết các quy tắc kiểm tra dữ liệu dưới dạng hàm Python dễ đọc, lưu trữ thành file cấu hình (JSON/YAML) để quản lý phiên bản (Version Control) trên Git như code.
    
    - _Ví dụ:_ Cột `user_id` không được null (`expect_column_values_to_not_be_null`), cột `age` phải nằm trong khoảng 0–120 (`expect_column_values_to_be_between`), hoặc bảng phải có đủ 15 cột.
        
- **Tự động tạo hồ sơ dữ liệu (Automated Data Profiling):** Quét qua một tập dữ liệu mẫu để tự động sinh ra các bộ quy tắc (Expectation Suites) dựa trên phân phối thực tế của dữ liệu đó, giúp tiết kiệm thời gian viết test thủ công.
    
- **Tạo tài liệu dữ liệu sống (Data Docs):** Tự động xuất các quy tắc kiểm thử và kết quả chạy thực tế thành giao diện web HTML trực quan. Nhờ đó, cả Data Engineer, Data Analyst và bên Business đều biết rõ dữ liệu hiện tại đang sạch hay lỗi ở đâu.
    
- **Xác thực tự động (Validation & Checkpoints):** Tích hợp trực tiếp vào các công cụ điều phối luồng (Orchestrators như Apache Airflow, Dagster, Prefect) hoặc công cụ biến đổi dữ liệu (dbt, Spark, Pandas, PostgreSQL) để chặn luồng dữ liệu xấu ngay khi vừa phát sinh.
    

### Vị trí của Great Expectations trong kiến trúc DataOps

Trong một hệ thống Data Lakehouse hiện đại theo mô hình **Medallion (Bronze → Silver → Gold)**, GX thường đóng vai trò là các "trạm kiểm soát" (Quality Gates):

|**Giai đoạn**|**Vai trò của Great Expectations**|**Hành động khi dữ liệu lỗi**|
|---|---|---|
|**Ingestion → Bronze**|Kiểm tra schema cơ bản, định dạng file, số lượng bản ghi tối thiểu.|Cảnh báo (Alert) qua Slack/Email, giữ nguyên dữ liệu thô để debug.|
|**Bronze → Silver**|Kiểm tra tính toàn vẹn: khóa chính duy nhất, không null, đúng kiểu dữ liệu, giá trị hợp lệ.|**Ngắt pipeline (Fail fast)** hoặc đẩy các bản ghi lỗi sang vùng cách ly (Quarantine/Dead-letter table).|
|**Silver → Gold**|Kiểm tra logic nghiệp vụ tổng hợp (ví dụ: tổng doanh thu không âm, không sụt giảm bất thường so với hôm qua).|Chặn việc cập nhật lên Dashboard/BI hoặc kích hoạt rollback bảng Iceberg/Delta Lake.|

### Giá trị mang lại cho quy trình DataOps

1. **Ngăn chặn "Silent Data Failures":** Khác với code bị lỗi sẽ văng exception và dừng ngay, dữ liệu lỗi (như một cột đột nhiên toàn `NULL` hoặc sai đơn vị tiền tệ) thường vẫn chạy trót lọt qua pipeline nhưng cho ra kết quả phân tích sai lệch. GX bắt đứng các lỗi âm thầm này.
    
2. **Đóng vai trò như Data Contract (Hợp đồng dữ liệu):** File JSON chứa các Expectations chính là cam kết rõ ràng giữa đội đẩy dữ liệu (Upstream) và đội tiêu thụ dữ liệu (Downstream) về cấu trúc và chất lượng bảng.
    
3. **Tích hợp đa nguồn:** Hỗ trợ chạy kiểm thử trực tiếp trên nhiều engine khác nhau mà không cần kéo toàn bộ dữ liệu về máy local — từ Pandas, PySpark cho đến SQL (PostgreSQL, Snowflake, BigQuery, Redshift).

## Vậy là có cần dùng mấy cái schema test hay data test có trong DBT nếu đã dùng Great Expectation không?

**Có, vẫn rất nên dùng kết hợp cả hai**, chứ không nhất thiết phải bỏ cái này để dùng cái kia. Trong các kiến trúc DataOps hiện đại (như ELT trên Data Lakehouse), **dbt tests** và **Great Expectations (GX)** giải quyết hai bài toán kiểm thử ở những vị trí và góc độ khác nhau.

Việc chọn cái nào hoặc kết hợp ra sao phụ thuộc vào **vị trí của dữ liệu trong pipeline** và **độ phức tạp của quy tắc kiểm tra**.

### So sánh vai trò: dbt Tests vs. Great Expectations

|Tiêu chí|dbt Tests (Schema & Singular Tests)|Great Expectations (GX)|
|---|---|---|
|**Vị trí trong Pipeline**|Nằm **bên trong** lớp Transformation (Silver → Gold). Chỉ chạy sau khi dữ liệu đã được nạp vào Data Warehouse / Lakehouse SQL engine.|Nằm **xuyên suốt** từ đầu vào (Ingestion/Bronze), file thô (Parquet/CSV/JSON), Pandas/Spark dataframe cho đến các bảng SQL.|
|**Ngôn ngữ & Cách viết**|Khai báo bằng **YAML** (cho `unique`, `not_null`, `accepted_values`, `relationships`) hoặc viết bằng **SQL** thuần (Singular tests).|Viết bằng **Python** (hoặc cấu hình JSON), cung cấp sẵn hơn 300 hàm thống kê và kiểm tra nâng cao.|
|**Sức mạnh cốt lõi**|Kiểm tra **tính toàn vẹn quan hệ (Referential Integrity)**, logic nghiệp vụ SQL phức tạp (join nhiều bảng), và các quy tắc biến đổi dữ liệu.|Kiểm tra **phân phối thống kê** (mean, median, độ lệch chuẩn, quantile), **Profiling tự động**, và kiểm tra dữ liệu **trước khi nạp vào DB**.|
|**Trải nghiệm Dev & Tốc độ**|Cực nhẹ, chạy trực tiếp chung với `dbt build` / `dbt test`, không tốn thêm hạ tầng hay công cụ điều phối ngoài.|Cần setup môi trường Python, Checkpoint và lưu trữ metadata/Data Docs riêng.|

### Khi nào nên dùng cái nào?

#### 1. Dùng Great Expectations ở "Cổng vào" (Ingestion → Bronze / Silver)

dbt **không thể** kiểm tra một file CSV, JSON hay Parquet nằm trên S3/MinIO trước khi nó được load vào engine truy vấn (như Trino, Spark SQL, Snowflake, BigQuery).

- Dùng GX ở bước Ingestion (kết hợp Airflow/Dagster) để chặn ngay dữ liệu rác từ nguồn bên ngoài: sai định dạng cột, file rỗng, tỷ lệ null vượt quá 5%, hoặc phân phối dữ liệu bị lệch bất thường (Data Drift) so với ngày hôm qua.
    

#### 2. Dùng dbt Tests ở "Lớp biến đổi" (Silver → Gold)

Khi dữ liệu đã nằm yên trong hệ thống và bạn đang dùng dbt để làm sạch, join bảng và tính toán chỉ số nghiệp vụ:

- Dùng **dbt generic tests** (`unique`, `not_null`, `relationships`) trong file `schema.yml` vì nó quá nhanh, gọn và gắn chặt với từng model SQL. Nếu một phép `LEFT JOIN` vô tình làm nhân đôi số dòng (fan-out), `dbt test` bắt lỗi này ngay lập tức với chi phí gần như bằng 0.
    
- Dùng **dbt singular tests** (file `.sql`) cho các bài toán nghiệp vụ cần join nhiều bảng (ví dụ: _Tổng tiền các item trong bảng `order_items` phải bằng `total_amount` trong bảng `orders`_). Viết cái này bằng SQL trong dbt tự nhiên hơn viết bằng Python trong GX rất nhiều.
    

#### 3. Dùng Great Expectations cho Kiểm thử thống kê & Báo cáo cho Non-tech

- Nếu bạn cần các bài test kiểu: _"Giá trị trung bình của cột `order_value` hôm nay phải nằm trong khoảng 50$ đến 80$"_ hoặc _"99% giá trị cột `latency` phải nhỏ hơn 200ms"_, GX làm tốt hơn dbt thuần rất nhiều (dù dbt có package `dbt-expectations` mô phỏng lại một phần của GX, nhưng vẫn không mạnh bằng GX gốc về mặt profiling).
    
- Nếu team Business hoặc QA cần một trang web **Data Docs** đẹp mắt, dễ đọc để nghiệm thu chất lượng dữ liệu hàng ngày mà không cần đọc log terminal của dbt, GX là lựa chọn vượt trội.
    

### Mô hình kết hợp thực tế (Best Practice)

Trong một luồng ELT chuẩn, bạn có thể phân vai như sau để không bị trùng lặp công sức (DRY):

1. **Tầng Raw / Bronze (Python / Spark + Great Expectations):** Kiểm tra schema file đầu vào, kiểm tra thống kê cơ bản, phát hiện bất thường nguồn dữ liệu.
    
2. **Tầng Silver / Gold (dbt + dbt Tests):** Dùng các test có sẵn của dbt (`unique`, `not_null`, `relationships`) để đảm bảo các model SQL sau khi transform không bị trùng khóa, mất dữ liệu hay sai logic nghiệp vụ.
    
3. **Tầng Gold đầu ra (Tùy chọn GX):** Chỉ dùng thêm GX ở bảng Gold cuối cùng nếu cần xuất báo cáo **Data Docs** tự động cho các bên liên quan hoặc theo dõi sự trôi dạt phân phối dữ liệu (Data Drift) phục vụ cho các mô hình Machine Learning.

## Checkpoint

Trong Great Expectations (GX), **Checkpoint** là thành phần **đóng gói và thực thi** quy trình kiểm thử dữ liệu trong môi trường tự động (Production), đồng thời điều phối các hành động tiếp theo dựa trên kết quả Pass hay Fail.

Nếu ví **Expectation Suite** là "bộ đề thi" (các quy tắc kiểm tra), **Batch** là "thí sinh" (lô dữ liệu cần kiểm tra), thì **Checkpoint** chính là **"hội đồng coi thi và chấm điểm"** — gom cả hai lại để chạy kiểm tra và xử lý kết quả.

### 3 nhiệm vụ cốt lõi của Checkpoint

1. **Kết nối Dữ liệu với Bộ quy tắc (Bind Batch + Expectation Suite):** Một bộ quy tắc có thể dùng cho nhiều bảng, hoặc một bảng cần chạy qua nhiều bộ quy tắc khác nhau. Checkpoint định nghĩa chính xác: _"Lấy lô dữ liệu A (ví dụ: bảng `orders` ngày hôm nay) và áp dụng bộ quy tắc B lên nó."_
    
2. **Thực thi quá trình xác thực (Run Validation):** Chạy các câu lệnh kiểm tra trên engine thực thi (Pandas, Spark, PostgreSQL, BigQuery...) và thu về kết quả chi tiết (tỷ lệ đạt, số dòng lỗi, danh sách các giá trị vi phạm).
    
3. **Kích hoạt chuỗi hành động hậu kiểm (Trigger Action List):** Ngay khi chấm điểm xong, Checkpoint tự động chạy một danh sách các hành động (Actions) đã cấu hình sẵn mà bạn không cần viết thêm code xử lý thủ công:
    
    - Lưu kết quả kiểm thử (`ValidationResult`) vào kho lưu trữ (S3, GCS, local disk).
        
    - Tự động render lại trang web tài liệu **Data Docs** để cập nhật trạng thái mới nhất.
        
    - Gửi cảnh báo tức thì qua **Slack, Microsoft Teams, Email, hoặc PagerDuty** nếu dữ liệu bị Fail.
        
    - Cập nhật metric lên hệ thống giám sát (Prometheus/Grafana/Datadog).
        

### Cách Checkpoint hoạt động trong thực tế (Ví dụ code GX 1.x)

Thay vì phải viết hàng chục dòng code lặp đi lặp lại mỗi lần chạy pipeline trong Airflow hay Dagster, bạn chỉ cần định nghĩa Checkpoint một lần và gọi `.run()`:

Python

```
import great_expectations as gx

context = gx.get_context()

# 1. Lấy Batch Definition (dữ liệu) và Expectation Suite (bộ luật)
batch_definition = context.data_sources.get("postgres_db").get_asset("orders").get_batch_definition("daily_batch")
suite = context.suites.get("orders_quality_suite")

# 2. Tạo Validation Definition (gắn dữ liệu với bộ luật)
validation_def = gx.ValidationDefinition(
    data=batch_definition,
    suite=suite,
    name="validate_daily_orders"
)
context.validation_definitions.add(validation_def)

# 3. Tạo Checkpoint (đóng gói Validation + Hành động hậu kiểm)
checkpoint = gx.Checkpoint(
    name="orders_production_checkpoint",
    validation_definitions=[validation_def],
    actions=[
        gx.checkpoint.UpdateDataDocsAction(name="update_docs"),
        gx.checkpoint.SlackNotificationAction(
            name="notify_slack",
            slack_webhook="${SLACK_WEBHOOK_URL}",
            notify_on="failure" # Chỉ báo động khi dữ liệu lỗi
        )
    ]
)
context.checkpoints.add(checkpoint)

# 4. Thực thi trong Pipeline (Airflow / Dagster / Cron)
result = checkpoint.run()

if not result.success:
    raise ValueError("Dữ liệu bảng orders không đạt chuẩn! Dừng pipeline.")
```

### Tại sao không chạy thẳng `validator.validate()` mà phải dùng Checkpoint?

- **Tái sử dụng và Quản lý tập trung:** Cấu hình của Checkpoint được lưu thành file JSON trong thư mục dự án GX (có thể push lên Git). Khi muốn thêm kênh nhận thông báo hoặc thêm một bảng nữa vào cùng đợt kiểm tra, bạn chỉ sửa cấu hình Checkpoint thay vì sửa code logic của pipeline.
    
- **Chạy nhiều Validation cùng lúc:** Một Checkpoint có thể ôm nhiều `ValidationDefinition` (ví dụ: kiểm tra đồng thời 5 bảng trong tầng Silver) và trả về một kết quả tổng hợp duy nhất (`result.success` chỉ `True` khi cả 5 bảng đều đạt).
    
- **Tách biệt giữa Development và Production:** Lúc dev/explore dữ liệu trên Jupyter Notebook, bạn dùng `batch.validate(expectation)` để test nhanh. Nhưng khi đưa lên môi trường Production chạy định kỳ mỗi đêm, **Checkpoint** là chuẩn mực bắt buộc để đảm bảo tính tự động hóa, ghi log lịch sử và cảnh báo sự cố.