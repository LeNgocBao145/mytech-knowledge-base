**Data Mart** (Kho dữ liệu bộ phận / chuyên biệt) là một phân vùng dữ liệu được trích xuất từ Data Warehouse (hoặc trực tiếp từ tầng Silver/Gold Core), được thiết kế và tối ưu hóa riêng để phục vụ nhu cầu phân tích của **một phòng ban, một nhóm người dùng hoặc một chủ đề nghiệp vụ cụ thể** (ví dụ: Sales, Marketing, Tài chính, Nhân sự).

Nếu ví **Enterprise Data Warehouse (EDW)** là một **đại siêu thị** chứa mọi loại hàng hóa của toàn công ty, thì **Data Mart** chính là **các gian hàng chuyên biệt** bên trong siêu thị đó (gian hàng Thực phẩm tươi sống, gian hàng Điện máy) — nơi mọi thứ đã được bày biện sẵn sàng cho đúng đối tượng khách hàng cần mua.

### 1. Vị trí của Data Mart trong kiến trúc Medallion & DataOps

Trong kiến trúc hiện đại mà bạn đã hỏi ở đầu cuộc trò chuyện, **Data Mart chính là lớp ngoài cùng của tầng Gold (Gold Marts / Serving Layer)**:

> `Bronze (Raw)` $\rightarrow$ `Silver (Cleaned)` $\rightarrow$ `Gold Core (Star Schema toàn công ty)` $\rightarrow$ **`Gold Marts (Data Marts / OBT theo từng phòng ban)`** $\rightarrow$ `BI Dashboard`

Ở tầng này, các bảng thường được phi chuẩn hóa thành dạng **OBT (One Big Table)** hoặc một cụm Star Schema thu nhỏ chỉ chứa đúng những cột mà phòng ban đó quan tâm.

### 2. Ví dụ thực tế (Tiếp nối chuỗi bán lẻ cà phê)

Thay vì bắt nhân viên Marketing phải bơi trong hàng trăm bảng của toàn công ty, Data Engineer tạo ra các Data Mart riêng biệt:

- **Sales Data Mart (`mart_sales`):** Chỉ chứa dữ liệu giao dịch bán hàng, doanh thu theo cửa hàng, hiệu suất nhân viên phục vụ, tỷ lệ bán kèm món.
    
- **Marketing Data Mart (`mart_marketing`):** Chỉ chứa thông tin khách hàng, lịch sử dùng mã khuyến mãi (`GIAM10K`), tỷ lệ giữ chân khách hàng (Retention), điểm tích lũy.
    
- **Supply Chain Data Mart (`mart_inventory`):** Chỉ chứa dữ liệu nhập kho hạt cà phê, tồn kho sữa tươi, tỷ lệ hao hụt nguyên liệu.
    

### 3. Tại sao doanh nghiệp cần Data Mart?

1. **Tăng tốc độ truy vấn và giảm chi phí:** Dữ liệu đã được lọc bớt các cột/dòng không liên quan và tính toán sẵn các chỉ số đặc thù, giúp dashboard của từng bộ phận load gần như tức thì.
    
2. **Bảo mật và phân quyền chặt chẽ (Data Governance):** Phòng Marketing chỉ được cấp quyền truy cập vào `mart_marketing`, tuyệt đối không thấy được bảng lương ở `mart_hr` hay giá vốn nhập hàng nhạy cảm ở `mart_finance`.
    
3. **Đơn giản hóa cho người dùng không chuyên (Self-service BI):** Business User chỉ nhìn thấy đúng 15–20 cột quen thuộc với nghiệp vụ của họ thay vì hàng trăm cột kỹ thuật rối rắm, giúp họ tự kéo thả báo cáo mà không cần nhờ tới IT.
    

### 4. Phân loại 3 kiểu xây dựng Data Mart

| **Loại Data Mart**                      | **Cách xây dựng**                                                                                                                        | **Đặc điểm**                                                                                                                   |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Dependent Data Mart** _(Khuyên dùng)_ | Lấy dữ liệu từ một **Data Warehouse trung tâm** (Gold Core / Star Schema).                                                               | Đảm bảo "một nguồn chân lý duy nhất" (Single Source of Truth). Số liệu giữa các phòng ban luôn khớp nhau.                      |
| **Independent Data Mart**               | Lấy thẳng dữ liệu từ các hệ thống vận hành (ERP, CRM) mà không qua DWH trung tâm.                                                        | Triển khai nhanh cho 1 phòng ban nhỏ, nhưng về lâu dài dễ gây phân mảnh dữ liệu (Data Silos) và lệch số liệu giữa các bộ phận. |
| **Hybrid Data Mart**                    | Kết hợp dữ liệu từ DWH trung tâm với một số nguồn dữ liệu bên ngoài (ví dụ: file Excel tự nhập của phòng ban, dữ liệu từ API bên thứ 3). | Linh hoạt cho các bài toán phân tích ad-hoc hoặc chiến dịch ngắn hạn.                                                          |