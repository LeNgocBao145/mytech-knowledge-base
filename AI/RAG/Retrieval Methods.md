Trong RAG, các phương pháp tìm kiếm (retrieval) thường được chia thành **5 loại chính** (từ cơ bản đến nâng cao):

### 1. Keyword Search (Lexical / Full-text Search)

- **Cơ chế:** Khớp chính xác từ khóa xuất hiện trong câu hỏi và tài liệu. Thuật toán phổ biến nhất là **BM25** (dựa trên tần suất xuất hiện của từ và độ dài tài liệu).
    
- **Ưu điểm:** Rất nhanh, khớp chính xác 100% mã lỗi (`ERR_401`), tên hàm, tên biến, mã sản phẩm, `REQ-ID`, thuật ngữ chuyên ngành hẹp.
    
- **Nhược điểm:** Không hiểu từ đồng nghĩa hay ngữ nghĩa. Ví dụ hỏi _"lỗi không đăng nhập được"_ có thể bỏ sót tài liệu ghi _"xác thực thất bại"_.
    

### 2. Vector Search (Semantic / Dense Retrieval)

- **Cơ chế:** Chuyển cả câu hỏi lẫn các chunk tài liệu thành **dense vector** (embedding) rồi đo khoảng cách/độ tương đồng (thường là _cosine similarity_ hoặc _dot product_).
    
- **Ưu điểm:** Hiểu ngữ nghĩa và ý định của câu hỏi dù không trùng từ khóa (tìm được _"xác thực thất bại"_ khi hỏi _"không đăng nhập được"_), hỗ trợ tốt đa ngôn ngữ.
    
- **Nhược điểm:** Dễ bị "mờ" hoặc nhầm lẫn với các con số, mã định danh chính xác, hoặc hai đoạn văn khác phiên bản nhưng nội dung gần giống nhau.
    

### 3. Hybrid Search (Kết hợp Keyword + Vector)

- **Cơ chế:** Chạy song song cả **Keyword Search (BM25)** và **Vector Search**, sau đó hợp nhất hai danh sách kết quả lại bằng thuật toán như **RRF (Reciprocal Rank Fusion)** hoặc cộng điểm có trọng số (_weighted sum_). Thường đi kèm bước **Rerank** phía sau.
    
- **Ưu điểm:** Lấy được thế mạnh của cả hai: vừa bắt chính xác từ khóa/mã lỗi, vừa hiểu ngữ nghĩa câu hỏi. Đây là **lựa chọn mặc định tốt nhất** cho hầu hết hệ thống RAG thực tế (production).
    
- **Nhược điểm:** Phức tạp hơn một chút khi triển khai vì phải duy trì cả chỉ mục từ khóa lẫn chỉ mục vector (dù các vector DB hiện đại như Qdrant, Weaviate, Elasticsearch/OpenSearch, PostgreSQL `pgvector` + `tsvector` đều hỗ trợ sẵn).
    

### 4. Metadata Filtering (Structured / Filtered Search)

- **Cơ chế:** Không đứng một mình mà thường kết hợp với các loại search trên để lọc theo các trường có cấu trúc (`version`, `module`, `doc_type`, `updated_at`, quyền truy cập `role`).
    
- **Hai kiểu phổ biến:**
    
    - **Pre-filtering:** Lọc metadata trước, sau đó mới chạy vector/keyword search trong tập nhỏ hơn (nhanh và đảm bảo đúng phạm vi).
        
    - **Post-filtering:** Search trước rồi mới lọc metadata (dễ bị hụt số lượng `top_k` nếu nhiều kết quả top đầu bị loại bỏ).
        
    

### 5. Graph Search (GraphRAG / Knowledge Graph Retrieval)

- **Cơ chế:** Thay vì chỉ tìm các đoạn văn rời rạc, dữ liệu được biểu diễn thành các **thực thể (nodes)** và **mối quan hệ (edges)**. Khi truy vấn, hệ thống duyệt đồ thị (graph traversal) để gom các thông tin liên kết nhiều bước (_multi-hop_).
    
- **Ưu điểm:** Mạnh khi câu hỏi cần nối chuỗi thông tin rải rác ở nhiều tài liệu khác nhau (ví dụ: _"Nếu đổi schema bảng A thì những API và test case nào bị ảnh hưởng?"_).
    
- **Nhược điểm:** Chi phí xây dựng và bảo trì đồ thị tri thức khá cao.
    

_(Ngoài ra còn một nhánh nâng cao là_ **_Sparse Neural Search_** _như_ **_SPLADE_** _— dùng mạng nơ-ron sinh trọng số từ khóa mở rộng, đóng vai trò cầu nối giữa BM25 và Vector Search.)_

### Bảng tóm tắt chọn nhanh

|**Loại Search**|**Điểm mạnh nhất**|**Điểm yếu**|**Phù hợp với**|
|---|---|---|---|
|**Keyword (BM25)**|Khớp chính xác mã, tên hàm, thuật ngữ|Kém với từ đồng nghĩa/diễn đạt khác|Codebase, log, tra cứu mã lỗi, `REQ-ID`|
|**Vector (Semantic)**|Hiểu ngữ nghĩa, câu hỏi tự nhiên|Dễ trượt số hiệu, mã định danh cụ thể|FAQ, biên bản họp, tài liệu phi cấu trúc|
|**Hybrid Search**|Cân bằng cả độ chính xác từ khóa lẫn ngữ nghĩa|Cấu hình/index nặng hơn một chút|Đa số chatbot & RAG hệ thống production|
|**Metadata Filtering**|Khoanh vùng đúng version, module, quyền|Cần gắn metadata sạch ngay từ đầu|Tài liệu nhiều phiên bản, hệ thống đa người dùng|
|**Graph Search**|Suy luận liên kết đa bước (multi-hop)|Tốn công xây dựng & cập nhật graph|Phân tích ảnh hưởng, tri thức có nhiều quan hệ chéo|

Trong thực tế, một pipeline RAG hiện đại thường không chọn duy nhất 1 loại mà kết hợp theo công thức: **Metadata Pre-filtering + Hybrid Search (BM25 + Vector) + Rerank**.

## Chatbot OpenAI làm theo công thức: Metadata Pre-filtering + Hybrid Search (BM25 + Vector) + Rerank. ? có cần gửi file json chứa metadata lên OpenAI vector store không?

### 1. OpenAI có làm theo công thức `Metadata Pre-filtering + Hybrid Search + Rerank` không?

**Có.** Về mặt luồng xử lý, công cụ **File Search** (trên OpenAI Vector Store / Responses API) vận hành gần như đúng theo công thức này:

- **Metadata Pre-filtering:** Hỗ trợ sẵn thông qua `attributes` gắn vào từng file và tham số `filters` khi truy vấn.
    
- **Hybrid Search:** Tự động kết hợp tìm kiếm ngữ nghĩa (vector) và tìm kiếm từ khóa (keyword). OpenAI không công bố công thức nội bộ có dùng BM25 thuần hay biến thể riêng, nhưng bản chất vẫn là hybrid search.
    
- **Rerank:** Tự động hợp nhất, xếp hạng lại kết quả (kèm viết lại truy vấn) và cho phép tùy chỉnh qua `ranking_options` (`ranker`, `score_threshold`).
    

### 2. Có cần gửi file `.json` chứa metadata lên OpenAI Vector Store không?

**Không cần — và thực tế là không nên.**

Nếu bạn upload một file `metadata.json` riêng lên Vector Store, OpenAI sẽ xem nó như một tài liệu bình thường: cắt chunk, tạo embedding và tìm kiếm trên đó. Hệ quả là:

- **Không dùng để pre-filter được** (OpenAI không đọc file JSON đó để lọc các file khác).
    
- **Gây nhiễu kết quả tìm kiếm**, vì các chunk JSON chứa toàn key-value rời rạc dễ bị kéo lên chiếm chỗ trong `top_k`.
    

### Cách gắn metadata đúng trên OpenAI Vector Store

Bạn gắn metadata trực tiếp vào **từng file** bằng trường `attributes` khi thêm file vào Vector Store (hoặc cập nhật lại sau khi upload):

- Hỗ trợ các cặp **key–value phẳng** với kiểu dữ liệu `string`, `number`, hoặc `boolean` (tối đa 16 cặp mỗi file, không hỗ trợ object lồng nhau hay mảng).
    

```
{
  "file_id": "file-abc123",
  "attributes": {
    "category": "billing",
    "version": 2,
    "active": true
  }
}
```

Khi gọi truy vấn (`file_search` trong Responses API hoặc endpoint `vector_stores/{id}/search`), bạn truyền `filters` để lọc trước:

```
{
  "type": "file_search",
  "vector_store_ids": ["vs_123"],
  "filters": {
    "type": "and",
    "filters": [
      { "type": "eq", "key": "category", "value": "billing" },
      { "type": "eq", "key": "active", "value": true }
    ]
  }
}
```

**Lưu ý nhỏ:** `attributes` của OpenAI Vector Store chỉ áp dụng ở **mức file** (file-level), không gắn được cho từng chunk riêng lẻ. Nếu bạn muốn lọc chính xác theo từng bài viết hoặc mục tài liệu (ví dụ theo `category`, `module`, `version`), hãy **tách mỗi bài/mục thành một file riêng** kèm `attributes` tương ứng — đây cũng là cách sạch và hiệu quả nhất khi làm việc với OpenAI Vector Store.

## Ủa vậy các file chỉ được chia thành các chunk rồi embedding sau khi prompt à chứ không lưu embedding trước vào vector store vì ở bước pre-filter thì sao mà lọc được nếu như file đã bị chunk vì các attributes cũng có thể bị chia chunk

Không phải vậy đâu — **mọi file đều được chunk và embedding ngay từ lúc bạn upload (ingest) vào Vector Store**, chứ không chờ đến khi có prompt mới làm.

Sở dĩ ở bước pre-filter vẫn lọc được chính xác là vì `**attributes**` **KHÔNG nằm trong nội dung văn bản của file, nên nó không bao giờ bị cắt chunk hay đem đi embedding.**

### 1. Bên trong Vector Store lưu mỗi chunk như thế nào?

Khi bạn gắn `attributes` cho một file, Vector Store sẽ lưu tách biệt phần **nội dung** và phần **siêu dữ liệu (metadata)**. Mỗi chunk sau khi cắt ra sẽ được lưu như một bản ghi (record) có cấu trúc giống một dòng trong database:

JSON

TreeMã

```
{
  "chunk_id": "chk_001",
  "file_id": "file-abc123",
  "text": "Khi gọi API thanh toán VietQR bị timeout sau 30s...",
  "vector": [0.012, -0.048, 0.091, "..."],
  "attributes": {
    "category": "billing",
    "version": 2,
    "active": true
  }
}
```

Tất cả các chunk sinh ra từ cùng một file đều **kế thừa nguyên vẹn** bộ `attributes` của file đó. Vì `attributes` nằm ở trường có cấu trúc riêng biệt (được đánh chỉ mục như cột trong SQL), nó hoàn toàn không bị ảnh hưởng bởi quá trình chunking.

### 2. Luồng xử lý thực tế diễn ra theo 2 giai đoạn

- **Lúc upload / ingest (offline, chạy 1 lần):**
    
    1. 1.
        
        Đọc nội dung file → cắt thành nhiều chunk.
        
    2. 2.
        
        Tạo vector embedding (và keyword index) cho từng chunk.
        
    3. 3.
        
        Gắn kèm `attributes` của file gốc vào từng record chunk rồi lưu vào Vector Store.
        
    
- **Lúc người dùng gửi prompt (query time):**
    
    1. 1.
        
        **Metadata Pre-filtering:** Hệ thống lọc các chunk có `attributes` thỏa điều kiện `filters` (giống mệnh đề `WHERE category = 'billing' AND active = true` trong SQL).
        
    2. 2.
        
        **Hybrid Search:** Chỉ tính điểm vector similarity + keyword search trên **tập chunk đã lọc**.
        
    3. 3.
        
        **Rerank:** Xếp hạng lại và trả `top_k` chunk tốt nhất cho LLM đọc.
        
    

Nói ngắn gọn: **embedding** lo phần "nội dung bên trong nói gì", còn `**attributes**` lo phần "nhãn quản lý bên ngoài của cả file". Hai thứ này nằm ở hai ngăn riêng trên cùng một record, nên pre-filter luôn lọc nhanh và chuẩn mà không cần cắt hay embed lại file khi hỏi.

## À là phải upload file lên trước rồi mới thêm metadata attributes cho từng files à?

Đúng về mặt thứ tự là **upload file lên OpenAI Files API trước**, nhưng bạn **không cần** phải gọi thêm một bước riêng để gắn `attributes` sau khi thêm vào Vector Store:

1. 1.
    
    **Bước 1 — Upload file lên Files API:** Gọi `files.create(...)` để lấy `file_id`. (Ở bước này chưa có `attributes`.)
    
2. 2.
    
    **Bước 2 — Gắn file vào Vector Store** _**kèm luôn**_ `**attributes**`**:** Gọi `vector_stores.files.create(vector_store_id=..., file_id=..., attributes={...})`. Ngay tại bước này, OpenAI sẽ lưu `attributes` cùng lúc khi đưa file vào store, chunking và embedding.
    

Python

```
# 1. Upload file lấy file_id
uploaded = client.files.create(
    file=open("payment_v2.md", "rb"),
    purpose="assistants"
)

# 2. Add vào Vector Store kèm luôn attributes
client.vector_stores.files.create(
    vector_store_id="vs_123",
    file_id=uploaded.id,
    attributes={
        "category": "billing",
        "version": 2,
        "active": True
    }
)
```

Còn nếu file **đã nằm sẵn trong Vector Store** trước đó (hoặc sau này cần đổi nhãn như `active: False` khi tài liệu cũ hết hạn), bạn có thể cập nhật lại trực tiếp bằng `vector_stores.files.update(...)` mà không cần upload hay embed lại file.

## Pre-filter là llm sẽ tự làm hay mình yêu cầu?

## Sau khi enter prompt thì llm sẽ embedding câu prompt đó rồi tìm trong vector search rồi lấy các vector gần với vector prompt nhất tùy theo top k mấy thì lấy đúng số lượng xong trả về gắn các vector đã tìm được vào chung vector prompt gửi llm ?

### 1. Pre-filter là LLM tự làm hay mình yêu cầu?

Mặc định là **bạn (code của ứng dụng / harness) phải truyền yêu cầu lọc**, chứ không phải LLM tự làm:

- **Cách phổ biến nhất (Deterministic):** Code của bạn biết trước ngữ cảnh (ví dụ người dùng đang ở module `billing`, chỉ được xem tài liệu `version = 2`, `active = true`) nên gắn cứng tham số `filters` khi gọi API truy vấn Vector Store.
    
- **Cách linh hoạt hơn (Self-query / Agentic):** Bạn có thể cho phép LLM **tự sinh ra điều kiện lọc** dưới dạng tham số JSON của tool call (nếu bạn mô tả rõ các trường `attributes` có sẵn trong system prompt hoặc tool schema). Dù vậy, LLM chỉ _đề xuất_ điều kiện lọc, còn việc thực thi lọc vẫn do **Vector Store** làm.
    

### 2. Luồng sau khi bấm Enter — chỉnh lại 2 điểm dễ nhầm

Mô tả của bạn đúng về **ý tưởng tìm** `**top_k**`, nhưng có **2 chỗ cần sửa** cho đúng bản chất kỹ thuật:

1. 1.
    
    **Không phải LLM tự embedding câu prompt:** LLM không làm bước này. Hệ thống (backend/harness của bạn hoặc nền tảng như OpenAI File Search) sẽ gọi một **embedding model riêng** (ví dụ `text-embedding-3-small`) để biến câu hỏi thành vector.
    
2. 2.
    
    **Không gắn** _**vector**_ **gửi lại cho LLM:** Vector chỉ dùng để **tính toán độ gần** (như cosine similarity) trong Vector Store. Thứ được lấy ra và ghép vào prompt gửi cho LLM là **văn bản gốc (raw text)** của các chunk đó, không phải dãy số vector.
    

### Luồng chuẩn thực tế diễn ra như sau

1. 1.
    
    **Người dùng gửi prompt (text):** _"API thanh toán VietQR timeout thì trả mã lỗi gì?"_
    
2. 2.
    
    **Embed câu hỏi:** Hệ thống dùng **embedding model** chuyển câu hỏi thành vector truy vấn (nếu có dùng Hybrid Search thì đồng thời trích từ khóa để chạy BM25).
    
3. 3.
    
    **Pre-filter + Search:** Vector Store lọc theo `filters` (nếu có), sau đó so sánh vector/từ khóa để lấy ra tập ứng viên gần nhất.
    
4. 4.
    
    **Rerank & Cắt** `**top_k**` **(hoặc ngưỡng điểm):**
    
    - Nếu không có `score_threshold`, hệ thống lấy đúng `top_k` chunk đứng đầu.
        
    - Nếu có đặt `score_threshold` (ví dụ `>= 0.7`), số lượng trả về có thể **ít hơn** `**top_k**` nếu các chunk sau điểm thấp.
        
    
5. 5.
    
    **Lắp prompt (Text + Text):** Hệ thống lấy **nội dung văn bản (**`**text**`**)** của các chunk vừa tìm được, ghép chung với **câu hỏi gốc (text)** và system prompt rồi mới gửi cho **LLM**.
    
6. 6.
    
    **LLM sinh câu trả lời:** LLM đọc text ngữ cảnh + text câu hỏi để tổng hợp câu trả lời cuối cùng.
    

Tóm gọn: **Vector chỉ sống ở tầng tìm kiếm** để so khớp nhanh; còn đầu vào và đầu ra giao tiếp với LLM đều là **văn bản (tokens)**.

## Vậy khi dùng response trên OpenAI nó có tự prefilter cho mình không?

**Không.** Khi dùng **Responses API** với tool `file_search`, OpenAI **không tự động suy đoán hay tự tạo** `**filters**` để pre-filter cho bạn.

Nếu bạn không truyền tham số `filters` trong request, `file_search` sẽ tìm kiếm trên **toàn bộ** các file đang có trong Vector Store bạn chỉ định.

Tùy vào bài toán, bạn có **2 cách** để thực hiện pre-filter:

1.
    **Tự truyền cứng** `**filters**` **(Phổ biến nhất):** Code backend của bạn xác định trước ngữ cảnh (ví dụ `version = 2`, `active = true`, hoặc `category` dựa trên trang/module user đang mở) rồi gắn thẳng vào tool `file_search`:
    
	 ```
		{
		  "type": "file_search",
		  "vector_store_ids": ["vs_123"],
		  "filters": {
		    "type": "eq",
		    "key": "active",
		    "value": true
		  }
		}
	```
1. 2.
    
    **Để LLM tự chọn filter (qua custom function tool):** Built-in `file_search` không cho LLM tự điền `filters` động theo từng câu hỏi. Nếu bạn muốn agent tự quyết định lọc theo `category` hay `version` nào dựa trên prompt, bạn cần:
    
    - Tạo một **function tool riêng** (ví dụ `search_docs(query, category, version)`).
        
    - Trong backend, khi LLM gọi hàm đó, bạn tự lấy tham số rồi gọi endpoint `**vector_stores.search**` (truyền kèm `filters`), sau đó trả các đoạn text tìm được về cho Responses API.
        
    

Nói ngắn gọn: `file_search` có sẵn **cơ chế thực thi** pre-filter (Hybrid Search + Rerank cũng tự chạy ngầm), nhưng **quyết định lọc cái gì** vẫn phải do code của bạn truyền vào.