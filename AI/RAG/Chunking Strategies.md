**7 chiến lược tiêu biểu** (từ đơn giản đến nâng cao):

### 1. Fixed-Size Chunking (Cắt theo kích thước cố định)

- **Cách làm:** Cắt văn bản theo một số lượng ký tự hoặc token cố định (ví dụ: 500 tokens), thường kèm theo một đoạn gối đầu (_overlap_, khoảng 10–20%) để giảm mất ngữ cảnh ở ranh giới cắt.
    
- **Ưu/nhược:** Rất nhanh, dễ cài đặt, không tốn chi phí LLM. Tuy nhiên dễ cắt ngang câu, ngang đoạn code hoặc bảng biểu, làm đứt ý.
    
- **Dùng khi:** Làm baseline/prototype nhanh hoặc xử lý log/dữ liệu thô ít cấu trúc.
    

### 2. Recursive Character Chunking (Cắt đệ quy theo phân cách)

- **Cách làm:** Cắt lần lượt theo một danh sách ký tự phân cách ưu tiên (ví dụ: `\n\n` → `\n` → `.` → ). Nếu đoạn vẫn vượt quá kích thước giới hạn thì mới hạ xuống mức phân cách nhỏ hơn.
    
- **Ưu/nhược:** Giữ được sự trọn vẹn của đoạn văn và câu tốt hơn fixed-size, tốc độ vẫn rất nhanh. Đây là **lựa chọn mặc định phổ biến nhất** hiện nay (như `RecursiveCharacterTextSplitter`).
    

### 3. Document / Structure-Aware Chunking (Cắt theo cấu trúc tài liệu)

- **Cách làm:** Dựa vào cấu trúc tự nhiên của từng định dạng: tiêu đề Markdown (`#`, `##`), thẻ HTML, cú pháp AST cho source code (theo function/class), từng endpoint cho OpenAPI/Swagger, hoặc giữ nguyên bảng biểu.
    
- **Ưu/nhược:** Giữ nguyên vẹn logic nghiệp vụ và gắn kèm được metadata chính xác (tên mục, endpoint, file nguồn).
    
- **Dùng khi:** Tài liệu kỹ thuật, PRD, API spec, source code, Markdown/Notion.
    

### 4. Semantic Chunking (Cắt theo ngữ nghĩa)

- **Cách làm:** Dùng embedding model để đo độ tương đồng cosine giữa các câu liên tiếp. Khi độ tương đồng giảm mạnh (chuyển sang chủ đề khác), hệ thống đặt điểm cắt ở đó.
    
- **Ưu/nhược:** Mỗi chunk có chủ đề đồng nhất và tự nhiên. Nhược điểm là chậm và tốn chi phí embedding hơn khi ingest, kích thước các chunk không đều nhau.
    
- **Dùng khi:** Văn bản dài không có tiêu đề rõ ràng (bài báo, transcript cuộc họp, sách).
    

### 5. Hierarchical / Parent-Child Chunking (Cắt phân tầng cha – con)

- **Cách làm:** Lưu 2 tầng chunk: **child chunk** (nhỏ, ví dụ 150–250 tokens) để embedding và tìm kiếm thật chính xác, gắn liên kết tới **parent chunk** (lớn hơn, ví dụ cả mục hoặc cả trang). Khi truy vấn khớp với child, hệ thống trả parent cho LLM đọc.
    
- **Ưu/nhược:** Giải quyết tốt bài toán kinh điển của RAG: _chunk nhỏ thì dễ search trúng nhưng thiếu ngữ cảnh; chunk lớn thì đủ ngữ cảnh nhưng search loãng_. Đổi lại, quản lý dữ liệu và lưu trữ phức tạp hơn một chút.
    

### 6. Contextual Chunking / Contextual Retrieval (Bổ sung ngữ cảnh cho chunk)

- **Cách làm:** Trước khi embedding (và đưa vào BM25), dùng LLM hoặc rule để gắn thêm một đoạn tóm tắt ngắn (1–2 câu) ở đầu mỗi chunk nhằm làm rõ nó thuộc tài liệu nào, đang nói về module/version nào (ví dụ: _"Đoạn này thuộc API Thanh toán v2, mục xử lý lỗi timeout khi gọi VietQR..."_).
    
- **Ưu/nhược:** Giảm mạnh lỗi search nhầm giữa các tài liệu/phiên bản giống nhau. Tốn thêm chi phí LLM lúc ingest (có thể giảm bằng prompt caching).
    

### 7. Agentic / LLM-based Chunking (Cắt do LLM tự quyết định)

- **Cách làm:** Đưa văn bản cho LLM đọc và tự gom các câu/ý thành từng chunk độc lập có nghĩa trọn vẹn (_propositions_ hoặc _propositional chunking_).
    
- **Ưu/nhược:** Chất lượng chunk cao nhất về mặt ngữ nghĩa, nhưng **chậm và đắt nhất**, hiếm khi dùng đại trà cho kho dữ liệu lớn; thường chỉ áp dụng cho một nhóm tài liệu cốt lõi, ít thay đổi.
    

### Bảng so sánh nhanh

| **Chiến lược**      | **Chi phí / Tốc độ** | **Bảo toàn ngữ cảnh** | **Phù hợp nhất với**                               |
| ------------------- | -------------------- | --------------------- | -------------------------------------------------- |
| **Fixed-size**      | Rất rẻ / Nhanh       | Thấp                  | Prototype, dữ liệu thô                             |
| **Recursive**       | Rất rẻ / Nhanh       | Trung bình            | Văn bản phổ thông (mặc định tốt)                   |
| **Structure-aware** | Rẻ / Nhanh           | Cao                   | Docs kỹ thuật, PRD, API spec, code                 |
| **Semantic**        | Trung bình           | Khá cao               | Transcript, bài viết dài thiếu heading             |
| **Parent-Child**    | Trung bình           | Rất cao               | Docs dài cần cả độ chính xác lẫn ngữ cảnh          |
| **Contextual**      | Hơi cao (lúc ingest) | Rất cao               | Kho docs nhiều module, nhiều phiên bản             |
| **Agentic / LLM**   | Cao / Chậm           | Tối đa                | Tài liệu lõi ít thay đổi, đòi hỏi độ chuẩn cực cao |
