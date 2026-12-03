
### Tại sao dùng Revision + Tag thay vì `istio-injection=enabled` (và chỉ dùng 1 `istiod`)?

Nếu chỉ dùng 1 `istiod` duy nhất với nhãn `istio-injection=enabled`, mọi thứ chạy ổn cho tới **ngày Bảo phải nâng cấp phiên bản Istio** (ví dụ từ `1.31` lên `1.32` — việc xảy ra ít nhất 2 lần/năm vì mỗi bản Istio chỉ được hỗ trợ ~6 tháng).

Khi đó, dùng 1 `istiod` duy nhất sẽ gặp 3 rủi ro lớn trong môi trường production:

- **Nâng cấp "được ăn cả, ngã về không" (In-place upgrade):** Nếu nâng cấp đè trực tiếp lên `istiod` duy nhất đó, toàn bộ Control Plane và mọi proxy trong cluster bị ép chuyển sang bản mới cùng một lúc. Nếu bản mới có bug hoặc xung đột cấu hình, cả hệ thống bị ảnh hưởng diện rộng và không có bản cũ đang chạy sẵn để quay đầu ngay lập tức.
    
- **Không thể thử nghiệm (Canary) từng phần:** Với 2 revision chạy song song (`istiod-1-31` và `istiod-1-32`), Bảo có thể cho một namespace thử nghiệm hoặc một nhóm service nhỏ chạy trên `1.32` trước trong khi 99% traffic production vẫn do `1.31` phục vụ.
    
- **Rollback chậm và rủi ro:** Khi có 2 revision cùng tồn tại, nếu bản `1.32` gặp sự cố sau khi chuyển đổi, Bảo chỉ việc trỏ ngược về `istiod-1-31` (vốn vẫn đang chạy nguyên vẹn) và restart Pod. Nếu chỉ có 1 `istiod` nâng cấp đè, việc hạ cấp (downgrade) Control Plane phức tạp và mất thời gian hơn nhiều.
    

_(Lưu ý: Việc chạy 2 revision song song chỉ là trạng thái **tạm thời trong quá trình nâng cấp**. Sau khi toàn bộ workload đã chuyển sang `1.32` ổn định, Bảo sẽ gỡ bỏ `istiod-1-31` đi)._


# Lý do vì sao khi nâng cấp [[Istio]] trong môi trường production, người ta dùng **revision tag** (như `prod`) thay vì gán trực tiếp tên phiên bản vào từng namespace.

Cụ thể cơ chế hoạt động như sau:

- **Cách cũ (gắn thẳng tên version vào namespace):** Thay vì dùng `istio-injection=enabled`, namespace được gán nhãn trỏ thẳng tới một revision cụ thể (ví dụ `istio.io/rev=1-31`). Nhược điểm là mỗi lần nâng cấp phiên bản Istio, Bảo phải đi sửa lại label trên toàn bộ các namespace đang dùng mesh.
    
- **Cách dùng revision tag (`istio.io/rev=prod`):** Bảo tạo một cái tên ổn định (ví dụ `prod`) đóng vai trò như một "con trỏ" trỏ tới một revision thực tế (chẳng hạn `1-31`). Các namespace chỉ cần giữ nguyên nhãn `istio.io/rev=prod`.
    
- **Khi nâng cấp hoặc rollback:** Bảo chỉ cần dời tag `prod` sang trỏ tới revision mới (ví dụ `1-32`) mà không cần sửa nhãn của từng namespace. Sau đó, các Pod mới tạo hoặc được restart sẽ tự động được inject proxy theo revision mà tag `prod` đang trỏ tới (còn rollback chỉ là dời tag `prod` ngược lại và restart workload).
    

_(Lưu ý thêm từ bài viết: bản thân tag chỉ là một mutating webhook điều hướng injection; dời tag không tự động đổi proxy của các Pod đang chạy sẵn, mà áp dụng cho các Pod tạo mới hoặc được rollout restart sau đó)._

# Lệnh nào khiến prod trỏ tới version cụ thể

Câu lệnh trong bài viết để gắn (hoặc dời) tag `prod` trỏ tới một revision cụ thể là **`istioctl tag set`**:

- **Khi tạo mới lần đầu** (trỏ `prod` tới bản `1-31`):
    
    Bash
    
    ```
    istioctl tag set prod --revision 1-31
    ```
    
- **Khi nâng cấp hoặc rollback** (dời `prod` sang bản `1-32` hoặc ngược lại):
    
    Bash
    
    ```
    istioctl tag set prod --revision 1-32 --overwrite
    ```
    
    _(Cờ `--overwrite` là bắt buộc khi tag `prod` đã tồn tại từ trước)._
    

### Cơ chế bên dưới lệnh này

Khi chạy lệnh trên, `istioctl` sẽ tạo (hoặc cập nhật) một **MutatingWebhookConfiguration** tên là `istio-revision-tag-prod` trong cluster. Webhook này làm nhiệm vụ trung gian: hễ có Pod mới tạo trong các namespace mang nhãn `istio.io/rev=prod`, nó sẽ tự động chuyển hướng yêu cầu sidecar injection tới đúng `istiod` của revision được chỉ định (ví dụ `istiod-1-31` hoặc `istiod-1-32`).

Ngoài ra, bài viết cũng lưu ý có thể tạo tag thông qua giá trị `revisionTags` của [[Helm]] chart `istiod`, nhưng cách đó khiến tag bị gắn chặt với vòng đời của Helm release `istiod` đó — khi `helm uninstall` bản cũ thì tag cũng bị xóa theo, nên dùng `istioctl tag set` sẽ an toàn hơn.

# Tại sao lại dùng tag revision cho istio thay vì label istio-injection=enabled cho namespace để tiêm sidecar khi tạo pod

Điểm khác biệt mấu chốt nằm ở chỗ: **`istio-injection=enabled` không chỉ định phiên bản control plane nào sẽ tiêm sidecar**, nên nó chỉ hoạt động trơn tru khi trong cluster chỉ có **một** bản `istiod` mặc định duy nhất.

Khi chuyển sang kiến trúc chạy nhiều revision song song trong production (để nâng cấp canary không gián đoạn), nhãn `istio-injection=enabled` bộc lộ 3 vấn đề khiến người ta phải đổi sang `istio.io/rev=<tag>`:

1. **Tránh xung đột khi có nhiều `istiod` cùng chạy (ví dụ `istiod-1-31` và `istiod-1-32`):**
    
    - Nhãn `istio-injection=enabled` chỉ kích hoạt webhook của bản `istiod` mặc định (không gắn revision). Nếu bạn cài 2 revision `1-31` và `1-32` cạnh nhau mà không có bản mặc định nào, nhãn `istio-injection=enabled` sẽ **không tiêm được sidecar nào cả** (hoặc nếu có bản mặc định thì tất cả namespace đều bị trói cứng vào bản mặc định đó, không chia nhóm workload theo từng phiên bản để test canary được).
        
    - Ngược lại, `istio.io/rev=prod` cho phép định tuyến chính xác Pod mới tạo sẽ nhận sidecar từ bản `istiod` nào mà tag `prod` đang trỏ tới.
        
2. **Kiểm soát được thời điểm từng nhóm workload chuyển sang phiên bản mới:**
    
    - Với `istio-injection=enabled`, nếu bạn nâng cấp đè lên `istiod` duy nhất, toàn bộ Pod restart sau đó đều bị ép sang bản mới cùng lúc.
        
    - Với revision + tag: bạn có thể giữ 99% namespace ở nhãn `istio.io/rev=prod` (đang trỏ vào `1-31`), trong khi gắn `istio.io/rev=1-32` cho một namespace thử nghiệm (`upgrade-check`) để kiểm tra trước. Khi mọi thứ ổn mới dời tag `prod` sang `1-32`.
        
3. **Giữ nguyên cấu hình namespace qua các lần nâng cấp/rollback:**
    
    - Thay vì phải sửa nhãn của hàng chục namespace từ `istio.io/rev=1-31` sang `istio.io/rev=1-32`, mọi namespace chỉ cần giữ cố định nhãn `istio.io/rev=prod`. Bạn chỉ cần đổi đích đến của tag `prod` ở tầng cluster bằng `istioctl tag set`, sau đó rollout restart các workload theo từng đợt.
        

### Bảng tóm tắt sự khác biệt

|Tiêu chí|`istio-injection=enabled`|`istio.io/rev=prod` (Revision Tag)|
|---|---|---|
|**Số lượng control plane**|Thường chỉ dùng với 1 `istiod` mặc định|Hỗ trợ chạy nhiều `istiod` (`1-31`, `1-32`) song song|
|**Cách nâng cấp**|Nâng cấp đè trực tiếp (in-place), rủi ro cao|Nâng cấp canary từng phần, có sẵn bản cũ để rollback|
|**Thay đổi ở namespace**|Không đổi, nhưng không chọn được version|Không đổi nhãn namespace, chỉ cần dời con trỏ tag `prod`|