**Dimensional Modeling** (Mô hình hóa đa chiều) là một kỹ thuật thiết kế cơ sở dữ liệu được tối ưu hóa riêng cho việc **truy vấn và phân tích dữ liệu** (OLAP - Online Analytical Processing) trong Data Warehouse, thay vì tối ưu cho việc ghi/sửa giao dịch hàng ngày (OLTP).

Kỹ thuật này (do Ralph Kimball phổ biến) tổ chức dữ liệu thành hai loại bảng chính: **Fact** (sự kiện đo lường bằng số như doanh thu, số lượng) và **Dimension** (ngữ cảnh mô tả cho con số đó như ai mua, mua lúc nào, ở đâu). **Star Schema** chính là cấu trúc phổ biến nhất của Dimensional Modeling.

### 1. Dimensional Modeling giải quyết vấn đề gì?

Dữ liệu thô từ các hệ thống vận hành (app bán hàng, ERP, CRM) thường được thiết kế theo chuẩn **3NF (Third Normal Form)** — chia nhỏ thành hàng chục, hàng trăm bảng để tránh trùng lặp dữ liệu khi ghi. Điều này tạo ra các vấn đề lớn khi phân tích:

- **Truy vấn quá phức tạp và chậm:** Để tính doanh thu theo khu vực, bạn phải viết câu SQL `JOIN` 8–10 bảng trung gian lại với nhau.
    
- **Ngôn ngữ kỹ thuật xa rời nghiệp vụ:** Tên bảng và cấu trúc dữ liệu phản ánh cách lập trình viên xây app (ví dụ: `tbl_ord_hdr`, `tbl_cust_attr_map`), khiến người làm kinh doanh (Business User) không thể tự hiểu hay tự kéo báo cáo.
    
- **Không lưu được lịch sử thay đổi (Slowly Changing Dimensions - SCD):** Trong hệ thống vận hành, khi khách hàng chuyển từ "Hà Nội" vào "TP.HCM", dữ liệu cũ bị ghi đè. Nếu phân tích doanh thu theo vùng, toàn bộ lịch sử mua hàng tại Hà Nội của khách đó sẽ bị tính nhầm sang TP.HCM.
    

### 2. Vai trò cốt lõi trong kiến trúc dữ liệu

1. **Cầu nối giữa Kỹ thuật và Nghiệp vụ:** Chuyển đổi dữ liệu thô rối rắm thành các thực thể dễ hiểu với con người (Khách hàng, Sản phẩm, Đơn hàng), giúp BI Analyst và Business User dễ dàng tư duy phân tích (cắt lát dữ liệu - Slice & Dice).
    
2. **Chuẩn hóa định nghĩa chỉ số (Metric Consistency):** Đảm bảo toàn công ty dùng chung một định nghĩa về "Doanh thu thuần" hay "Khách hàng active", tránh tình trạng phòng Marketing báo cáo một số, phòng Tài chính báo cáo một số khác.
    
3. **Bảo toàn ngữ cảnh lịch sử:** Thông qua các kỹ thuật SCD (như SCD Type 2), nó ghi lại chính xác trạng thái của khách hàng/sản phẩm tại đúng thời điểm giao dịch xảy ra.
    
4. **Tạo nền tảng vững chắc cho lớp Serving (OBT) & BI:** Đóng vai trò là bộ khung xương chuẩn mực để các công cụ BI (PowerBI, Tableau) kết nối hoặc để sinh ra các bảng OBT phục vụ báo cáo tốc độ cao.
    

### 3. Nếu KHÔNG có Dimensional Modeling thì sẽ ra sao?

Nếu bỏ qua bước này và kết nối thẳng công cụ báo cáo (BI) vào dữ liệu thô (hoặc tầng Silver vừa làm sạch sơ bộ):

- **Hỗn loạn định nghĩa (Data Chaos):** Mỗi người làm báo cáo sẽ tự viết một câu SQL `JOIN` khác nhau. Kết quả là trên cùng một cuộc họp, hai phòng ban đưa ra hai con số doanh thu lệch nhau và không ai biết số nào đúng.
    
- **Bẫy nhân bản dữ liệu (Fan-out / Chasm Trap):** Việc tự nối các bảng vận hành có quan hệ nhiều-nhiều (many-to-many) rất dễ làm nhân đôi, nhân ba giá trị doanh thu mà người viết query không hề hay biết.
    
- **Quá tải hệ thống vận hành & Chi phí Cloud tăng vọt:** Các câu query `JOIN` chằng chịt chạy lặp đi lặp lại mỗi khi có người mở dashboard sẽ làm treo database vận hành (nếu query trực tiếp) hoặc đốt ngân sách tính toán trên Cloud Data Warehouse.
    
- **Gánh nặng bảo trì khổng lồ cho Data Engineer:** Bất cứ khi nào hệ thống nguồn thêm một cột hoặc đổi cấu trúc bảng, hàng chục báo cáo phía sau sẽ sập đồng loạt vì không có lớp đệm (Dimensional Model) đứng ra hấp thụ và chuẩn hóa thay đổi.

## Kiến trúc Data Warehouse hiện đại có 3 cấu trúc phổ biến

Mỗi loại giải quyết một bài toán đặc thù về quy mô và độ phức tạp của dữ liệu.
### 1. Snowflake Schema (Lược đồ bông tuyết)

Đây là biến thể chuẩn hóa của Star Schema. Thay vì dồn hết thông tin mô tả vào một bảng Dimension phẳng, các bảng Dimension lớn được **tách nhỏ thành nhiều bảng phụ** phân cấp theo chuẩn 3NF.

- **Ví dụ:** Trong Star Schema, bảng `Dim_Product` chứa luôn cả `Category_Name` và `Department_Name`. Trong Snowflake Schema, `Dim_Product` chỉ giữ `Category_ID` nối sang `Dim_Category`, rồi từ đó nối tiếp sang `Dim_Department`.
    
- **Ưu điểm:** Tiết kiệm dung lượng lưu trữ (không lặp lại tên danh mục hàng triệu lần), dễ cập nhật khi tên danh mục thay đổi.
    
- **Nhược điểm:** Câu lệnh SQL phải `JOIN` qua nhiều tầng hơn, làm chậm tốc độ truy vấn và khó hiểu hơn với người dùng BI. Ngày nay ít được dùng vì chi phí lưu trữ đã rất rẻ.
    

### 2. Galaxy Schema / Fact Constellation (Lược đồ thiên hà)

Khi doanh nghiệp lớn lên với nhiều quy trình nghiệp vụ khác nhau, một bảng Fact là không đủ. **Galaxy Schema** bao gồm **nhiều bảng Fact** cùng chia sẻ chung một tập hợp các bảng Dimension (gọi là **Conformed Dimensions**).

- **Ví dụ:** Doanh nghiệp có 2 bảng sự kiện là `Fact_Sales` (Bán hàng) và `Fact_Inventory` (Tồn kho). Cả hai bảng này cùng nối chung tới `Dim_Product`, `Dim_Store`, và `Dim_Date`.
    
- **Ưu điểm:** Đây là tiêu chuẩn thực tế của các Data Warehouse cấp doanh nghiệp (Enterprise DWH). Nó cho phép phân tích chéo giữa các bộ phận (ví dụ: so sánh lượng hàng bán ra với lượng hàng tồn kho cùng kỳ) trên cùng một hệ quy chiếu chuẩn xác.
    
- **Nhược điểm:** Thiết kế phức tạp, đòi hỏi sự thống nhất cao về định nghĩa Dimension giữa các team trước khi xây dựng.
    

### 3. Data Vault (Data Vault 2.0)

Dù không thuộc trường phái Dimensional Modeling cổ điển của Ralph Kimball, **Data Vault** (do Dan Linstedt phát triển) là cấu trúc thay thế cực kỳ phổ biến ở tầng lõi (thường nằm giữa Silver và Gold, hoặc thay thế Star Schema ở các tập đoàn lớn như ngân hàng, viễn thông).

Cấu trúc này chia dữ liệu thành 3 loại bảng:

- **Hub:** Chỉ lưu danh sách các khóa định danh nghiệp vụ duy nhất (ví dụ: Mã khách hàng, Mã hợp đồng).
    
- **Link:** Lưu mối quan hệ nhiều-nhiều giữa các Hub (ví dụ: Khách hàng A ký Hợp đồng B).
    
- **Satellite:** Lưu toàn bộ thuộc tính mô tả và lịch sử thay đổi theo thời gian của Hub hoặc Link.
    
- **Ưu điểm:** Chịu tải và mở rộng cực tốt khi tích hợp dữ liệu từ hàng chục hệ thống nguồn khác nhau; lưu vết lịch sử tuyệt đối (auditability) phục vụ kiểm toán; thêm nguồn dữ liệu mới không làm hỏng cấu trúc cũ.
    
- **Nhược điểm:** Rất nhiều bảng và cực kỳ khó truy vấn trực tiếp để làm báo cáo. Do đó, các hệ thống dùng Data Vault **bắt buộc** phải xây thêm một lớp Star Schema hoặc OBT phía trên để phục vụ BI.
    

### Bảng so sánh tổng quan các cấu trúc

|**Cấu trúc**|**Mức độ chuẩn hóa**|**Tốc độ truy vấn BI**|**Độ phức tạp bảo trì**|**Khi nào nên dùng?**|
|---|---|---|---|---|
|**OBT**|Phi chuẩn hóa hoàn toàn|Nhanh nhất|Cao (nếu không có lớp đệm)|Bảng phục vụ trực tiếp Dashboard, ML.|
|**Star Schema**|Phi chuẩn hóa một phần|Nhanh|Trung bình|Tiêu chuẩn vàng cho tầng Gold Core của hầu hết doanh nghiệp.|
|**Snowflake Schema**|Chuẩn hóa cao (3NF)|Chậm hơn Star|Thấp khi update Dim|Dimension quá khổng lồ (hàng trăm triệu dòng) cần tối ưu lưu trữ.|
|**Galaxy Schema**|Giống Star (đa Fact)|Nhanh|Cao (cần quản trị chặt)|Phân tích liên phòng ban (Bán hàng + Kho + Tài chính).|
|**Data Vault**|Chuẩn hóa theo thực thể|Rất chậm (không dùng cho BI)|Rất cao|Hệ thống lớn nhiều nguồn dữ liệu, yêu cầu kiểm toán khắt khe (Ngân hàng, Bảo hiểm).|

## Cho tôi ví dụ kèm tên cột, data thật để dễ hình dung Facts & Dimensions

Lấy ví dụ từ một **chuỗi bán lẻ cà phê** để dễ hình dung mô hình **Star Schema** gồm **1 bảng Fact** ở trung tâm và **3 bảng Dimension** xung quanh.

### 1. Các bảng Dimension (Ngữ cảnh mô tả - Trả lời cho câu hỏi: Ai? Cái gì? Ở đâu? Khi nào?)

Đặc điểm của bảng Dimension: Chứa nhiều cột chữ (text), ít dòng hơn bảng Fact, và luôn có một cột khóa chính tự tạo gọi là **Surrogate Key** (thường kết thúc bằng `_sk`).

#### Bảng 1: `dim_customer` (Thông tin khách hàng)

Lưu ý khách hàng **Nguyễn Văn An** từng ở Quận 1 và chuyển sang Quận 7 (áp dụng kỹ thuật lưu lịch sử SCD Type 2).

|customer_sk (PK)|customer_id|full_name|membership_tier|city_district|valid_from|valid_to|is_current|
|---|---|---|---|---|---|---|---|
|**101**|`CUST_001`|Nguyễn Văn An|Silver|Quận 1|2025-01-01|2026-05-31|`False`|
|**102**|`CUST_001`|Nguyễn Văn An|Gold|Quận 7|2026-06-01|9999-12-31|`True`|
|**103**|`CUST_002`|Trần Thị Bình|Platinum|Thủ Đức|2025-03-15|9999-12-31|`True`|

#### Bảng 2: `dim_product` (Thông tin sản phẩm)

|product_sk (PK)|product_id|product_name|category|size|unit_cost (VNĐ)|
|---|---|---|---|---|---|
|**501**|`PRD_CF01`|Cà phê Sữa Đá|Cà phê|Lớn (L)|12,000|
|**502**|`PRD_TR05`|Trà Đào Cam Sả|Trà trái cây|Vừa (M)|15,000|
|**503**|`PRD_BM02`|Bánh Mì Que Pate|Thức ăn|Tiêu chuẩn|8,000|

#### Bảng 3: `dim_date` (Chiều thời gian)

Bảng này thường tạo sẵn cho 10–20 năm, giúp lọc theo quý, cuối tuần, ngày lễ cực nhanh mà không cần dùng hàm xử lý ngày tháng phức tạp.

|date_sk (PK)|full_date|day_of_week|is_weekend|month_name|quarter|year|
|---|---|---|---|---|---|---|
|**20260510**|2026-05-10|Chủ Nhật|`True`|Tháng 5|Q2|2026|
|**20261127**|2026-11-27|Thứ Sáu|`False`|Tháng 11|Q4|2026|

### 2. Bảng Fact (Sự kiện đo lường - Trả lời cho câu hỏi: Bao nhiêu?)

Đặc điểm của bảng Fact: Rất dài (hàng triệu/tỷ dòng), rất hẹp (chủ yếu là **Khóa ngoại `_sk`** trỏ sang Dimension và **Các con số đo lường** để cộng/trừ/tính trung bình). Mỗi dòng đại diện cho 1 món hàng trong 1 hóa đơn.

#### Bảng: `fct_sales` (Chi tiết giao dịch bán hàng)

|order_id (DD)|order_line_num|date_sk (FK)|customer_sk (FK)|product_sk (FK)|quantity|unit_price|discount_amount|net_revenue|
|---|---|---|---|---|---|---|---|---|
|`ORD_9981`|1|**20260510**|**101**|**501**|2|39,000|0|78,000|
|`ORD_9981`|2|**20260510**|**101**|**503**|1|25,000|5,000|20,000|
|`ORD_10452`|1|**20261127**|**102**|**501**|1|39,000|3,900|35,100|
|`ORD_10453`|1|**20261127**|**103**|**502**|3|49,000|0|147,000|

_(Ghi chú: `DD` là Degenerate Dimension - mã hóa đơn giữ lại ở bảng Fact để gom nhóm đơn hàng mà không cần tạo thêm bảng `dim_order` riêng)._

### 3. Sức mạnh thực tế của mô hình này nằm ở đâu?

Nhìn vào dữ liệu thật ở trên, bạn sẽ thấy ngay 2 giá trị cốt lõi của Dimensional Modeling:

1. **Bảo toàn lịch sử chính xác (nhìn `customer_sk` 101 và 102):**
    
    - Đơn hàng `ORD_9981` ngày 10/05/2026 nối với `customer_sk = 101` (lúc đó anh An ở **Quận 1**, hạng Silver).
        
    - Đơn hàng `ORD_10452` ngày 27/11/2026 nối với `customer_sk = 102` (lúc này anh An đã chuyển sang **Quận 7**, lên hạng Gold).
        
    - Khi sếp hỏi: _"Doanh thu của chi nhánh Quận 1 trong tháng 5 là bao nhiêu?"_, hệ thống vẫn tính đúng 98,000đ của anh An cho Quận 1, không bị nhảy nhầm sang Quận 7.
        
2. **Truy vấn cực kỳ trực quan và nhanh:** Nếu muốn tính **Doanh thu thuần của nhóm Cà phê vào ngày Cuối tuần**, câu SQL chỉ cần nối thẳng 1 bước duy nhất từ Fact sang Dim:
    

SQL

```
SELECT 
    p.category,
    SUM(f.net_revenue) AS total_revenue
FROM fct_sales f
JOIN dim_product p ON f.product_sk = p.product_sk
JOIN dim_date d    ON f.date_sk = d.date_sk
WHERE d.is_weekend = TRUE
  AND p.category = 'Cà phê'
GROUP BY p.category;
```

### 4. Nếu biến mô hình trên thành OBT (One Big Table) thì trông ra sao?

Để tạo bảng `obt_sales` ở lớp cuối cùng của tầng Gold, Data Engineer chỉ việc chạy lệnh `JOIN` sẵn `fct_sales` với cả 3 bảng `dim_*` trên. Dữ liệu thật của `obt_sales` sẽ phẳng lì như một file Excel khổng lồ:

|order_id|full_date|is_weekend|customer_id|full_name|city_district|product_name|category|quantity|net_revenue|
|---|---|---|---|---|---|---|---|---|---|
|`ORD_9981`|2026-05-10|`True`|`CUST_001`|Nguyễn Văn An|Quận 1|Cà phê Sữa Đá|Cà phê|2|78,000|
|`ORD_9981`|2026-05-10|`True`|`CUST_001`|Nguyễn Văn An|Quận 1|Bánh Mì Que Pate|Thức ăn|1|20,000|
|`ORD_10452`|2026-11-27|`False`|`CUST_001`|Nguyễn Văn An|Quận 7|Cà phê Sữa Đá|Cà phê|1|35,100|

Lúc này, PowerBI hoặc Business User không cần biết `JOIN` là gì nữa — chỉ việc kéo cột `category` và `net_revenue` từ đúng một bảng `obt_sales` duy nhất là ra ngay biểu đồ.

## Nếu không dùng Dim với Fact thì bảng sẽ như thế nào và gặp vấn đề gì?

Nếu **không dùng Dim và Fact** (tức là giữ nguyên cấu trúc bảng của hệ thống vận hành gốc — gọi là **3NF / OLTP Schema** — và kết nối thẳng công cụ báo cáo vào đó), hệ thống dữ liệu của chuỗi cà phê ở trên sẽ biến thành một mớ bảng chia nhỏ để phục vụ việc ghi giao dịch nhanh nhất có thể.

### 1. Các bảng trông sẽ như thế nào? (Mô hình 3NF gốc từ App bán hàng)

Thay vì 4 bảng gọn gàng (1 Fact, 3 Dim), bạn sẽ phải đối mặt với **7–8 bảng nhỏ** chia cắt theo quy tắc chuẩn hóa dữ liệu:

- **`orders` (Đơn hàng tổng):** `order_id`, `customer_id`, `order_timestamp`, `store_id`, `payment_method_id`
    
- **`order_items` (Chi tiết món):** `item_id`, `order_id`, `product_id`, `quantity`, `unit_price`, `discount_id`
    
- **`customers` (Khách hàng - chỉ lưu trạng thái mới nhất):** `customer_id`, `full_name`, `district_id`, `tier_id`
    
- **`districts` (Danh mục Quận):** `district_id`, `district_name`, `city_id`
    
- **`membership_tiers` (Hạng thành viên):** `tier_id`, `tier_name`, `discount_rate`
    
- **`products` (Sản phẩm):** `product_id`, `product_name`, `category_id`, `size_id`
    
- **`categories` (Danh mục món):** `category_id`, `category_name`
    

**Dữ liệu thực tế trong bảng `customers` và `orders` lúc này:**

- Trong `customers`, dòng của anh Nguyễn Văn An (`CUST_001`) **bị ghi đè trực tiếp** từ `Quận 1` thành `Quận 7`. Không hề có dòng lịch sử nào lưu lại việc anh từng ở Quận 1.
    
- Trong `orders`, cột `order_timestamp` lưu dạng `2026-05-10 14:32:18.450` (không có cột nào cho biết đó là Chủ Nhật hay Cuối tuần).
    

### 2. Năm vấn đề nghiêm trọng xảy ra ngay lập tức

#### Vấn đề 1: Mất sạch lịch sử biến động (Ghi đè dữ liệu)

Khi anh An chuyển nhà sang Quận 7 vào tháng 6/2026, hệ thống gốc cập nhật `district_id = Quận 7` cho `CUST_001`.

- **Hậu quả:** Khi chạy báo cáo doanh thu tháng 5/2026 (thời điểm anh An còn ở Quận 1), câu SQL nối `orders` với `customers` qua `customer_id` sẽ **tính nhầm toàn bộ tiền mua cà phê tháng 5 của anh An vào doanh thu Quận 7**. Báo cáo quá khứ bị biến đổi liên tục mỗi khi khách hàng đổi thông tin.
    

#### Vấn đề 2: Câu lệnh SQL phình to và cực kỳ khó viết

Để trả lời cùng một câu hỏi đơn giản: _"Tính doanh thu thuần nhóm Cà phê vào cuối tuần"_, thay vì chỉ nối 2 bảng như Star Schema, bạn phải viết một câu SQL `JOIN` bắc cầu qua **5 bảng** và tự tính toán lại logic nghiệp vụ:

SQL

```
SELECT 
    c.category_name,
    SUM((oi.quantity * oi.unit_price) - COALESCE(d.discount_value, 0)) AS net_revenue
FROM order_items oi
JOIN orders o      ON oi.order_id = o.order_id
JOIN products p    ON oi.product_id = p.product_id
JOIN categories c  ON p.category_id = c.category_id
LEFT JOIN discounts d ON oi.discount_id = d.discount_id
WHERE EXTRACT(DOW FROM o.order_timestamp) IN (0, 6) -- Phải tự tính ngày cuối tuần
  AND c.category_name = 'Cà phê'
GROUP BY c.category_name;
```

#### Vấn đề 3: Bẫy nhân bản số liệu (Fan-out Trap) làm sai lệch doanh thu

Giả sử một đơn hàng `ORD_9981` có **2 món** trong bảng `order_items`, và khách hàng áp dụng **2 mã giảm giá** khác nhau trong bảng `order_discounts`.

- Nếu người viết báo cáo vô tình `JOIN` trực tiếp `orders` →→ `order_items` →→ `order_discounts`, dữ liệu sẽ bị nhân chéo (2×2=42×2=4 dòng).
    
- **Hậu quả:** Tổng doanh thu của đơn hàng đó bị **nhân đôi một cách âm thầm** mà không hề báo lỗi cú pháp. Với Star Schema, toàn bộ số liệu đã được chốt ở một mức độ chi tiết duy nhất (Grain) nên loại bỏ hoàn toàn bẫy này.
    

#### Vấn đề 4: Sai lệch định nghĩa chỉ số giữa các phòng ban

Trong bảng gốc chỉ có `quantity`, `unit_price`, `discount_value` — không có cột `net_revenue` chuẩn hóa.

- Phòng Kinh doanh viết query tính `Doanh thu = quantity * unit_price` (chưa trừ khuyến mãi).
    
- Phòng Kế toán viết query trừ đi khuyến mãi và thuế VAT.
    
- Khi họp giao ban, hai bên cãi nhau vì số liệu không khớp, tốn hàng giờ chỉ để đối chiếu code SQL của nhau.
    

#### Vấn đề 5: Đánh sập hiệu năng hệ thống

Các bảng 3NF được đánh chỉ mục (index) để tìm kiếm 1 đơn hàng nhanh nhất, **không phải** để quét và gộp nhóm hàng triệu dòng. Khi 20 nhân viên cùng mở Dashboard PowerBI và mỗi biểu đồ lại bắn một câu SQL `JOIN` 6–7 bảng vào database, hệ thống sẽ bị nghẽn cổ chai, load báo cáo mất hàng phút hoặc làm treo luôn cả app bán hàng nếu query trực tiếp vào database vận hành.