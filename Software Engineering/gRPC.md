Bản thân **gRPC** không ép buộc một định dạng dữ liệu duy nhất, nhưng **mặc định và phổ biến nhất** nó dùng **Protocol Buffers (Protobuf)** để tuần tự hóa (serialization) dữ liệu thành mảng byte nhị phân (trên nền tảng **HTTP/2**). Ngoài Protobuf, một số triển khai/codec cũng hỗ trợ JSON hoặc định dạng tùy chỉnh.

### 1. Quy trình tuần tự hóa cốt lõi (với Protobuf)

1. **Khai báo schema (**`**.proto**`**) và đánh số trường (Field Number)** Mỗi trường trong message được gán một số định danh (tag) thay vì phụ thuộc vào tên chuỗi lúc truyền đi.
    
2. **Đóng gói theo bộ ba** `**[key / tag + wire type] + [value]**` Thay vì gửi `{"age": 25}`, Protobuf mã hóa gọn thành các byte theo kiểu dữ liệu dây (**wire type**):
    
    - **Varint**: Mã hóa số nguyên theo base-128 (bỏ các bit `0` thừa ở đầu), nên số nhỏ tốn rất ít byte. Với số âm dùng `sint32`/`sint64` (ZigZag) để tránh tốn nhiều byte.
        
    - **Length-delimited**: Gửi độ dài trước, sau đó là dữ liệu (dùng cho `string`, `bytes`, sub-message, danh sách lặp).
        
    - **Fixed32 / Fixed64**: Kích thước cố định (phù hợp cho số thực hoặc số lớn có tần suất cao).
    
3. **Sinh code (Codegen) & Deserialize** Compiler (`protoc`) sinh sẵn lớp đọc/ghi cho từng ngôn ngữ. Ở phía nhận, parser đọc `key` để biết trường nào và kiểu gì, rồi giải mã đúng số byte tương ứng.

### 2. Lớp framing của gRPC nằm trên payload

Khi đi qua luồng HTTP/2, gRPC không chỉ thả raw Protobuf bytes mà bọc từng message theo cấu trúc frame:

- **1 byte** cờ nén (ví dụ có bật gzip/deflate hay không).
    
- **4 byte** độ dài message (big-endian) để phân tách ranh giới giữa các message trong cả Unary lẫn Streaming.

### 3. So sánh nhanh với JSON (REST)

|**Tiêu chí**|**gRPC + Protobuf**|**REST + JSON**|
|---|---|---|
|**Định dạng**|Nhị phân, không có tên trường trên dây|Văn bản, lặp lại tên key ở mỗi bản ghi|
|**Kích thước & CPU**|Nhỏ gọn, encode/decode nhanh hơn|Lớn hơn, tốn chi phí parse text hơn|
|**Kiểu dữ liệu**|Chặt chẽ theo schema, hỗ trợ codegen|Lỏng hơn, dễ lệch kiểu giữa client/server|
|**Debug trực tiếp**|Khó đọc bằng mắt thường (cần reflection/tool)|Dễ đọc, mở bằng trình duyệt/curl ngay|

### 4. Các điểm dễ gây "bẫy" trong thực tế

- **Giá trị mặc định trong Proto3**: Trường có giá trị mặc định (`0`, `false`, `""`) thường không được ghi ra wire. Nếu cần phân biệt _"không gửi"_ với _"bằng 0"_, cần dùng cơ chế kiểm tra sự hiện diện (như `optional` trong proto3 tùy phiên bản/ngôn ngữ).
    
- **Tiến hóa schema (Backward/Forward compatibility)**: Không tái sử dụng lại **field number** của trường đã xóa; giữ đúng wire type khi đổi tên trường.
    
- **Số lớn 64-bit ở JS/TS**: Khi serialize/deserialize sang JSON trung gian hoặc giao diện web, cần chú ý giới hạn số nguyên an toàn của JavaScript (thường dùng string hoặc `BigInt`).