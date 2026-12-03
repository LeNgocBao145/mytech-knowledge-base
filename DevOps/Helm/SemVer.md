**SemVer** (viết tắt của **Semantic Versioning** - Phiên bản ngữ nghĩa) là một quy ước chuẩn hóa cách đặt tên phiên bản cho phần mềm (như phiên bản của thư viện, ứng dụng, hoặc [[Helm]] Chart như bạn đang đọc trên [Anatomy of a Helm Chart](https://devopsvn.tech/helm-02-anatomy-of-a-chart/)).

Quy ước này giúp các nhà phát triển và người dùng dễ dàng hiểu được mức độ thay đổi của phần mềm chỉ qua con số phiên bản.

### Cấu trúc của một phiên bản SemVer

Một phiên bản SemVer luôn tuân theo định dạng chuẩn: **`MAJOR.MINOR.PATCH`** (Ví dụ: `1.4.2`)

- **`MAJOR` (Phiên bản chính):** Tăng lên khi bạn thay đổi các tính năng lớn **không tương thích ngược** (breaking changes). Ví dụ: loại bỏ API cũ, đổi cấu trúc dữ liệu khiến code cũ bị lỗi.
    
- **`MINOR` (Phiên bản phụ):** Tăng lên khi bạn thêm các tính năng mới nhưng vẫn **giữ nguyên tính tương thích ngược** (người dùng nâng cấp lên không bị hỏng code cũ).
    
- **`PATCH` (Bản vá):** Tăng lên khi bạn **sửa lỗi** (bug fixes) mà không thay đổi hay thêm tính năng mới.
    

### Các quy tắc bổ sung (Pre-release và Build Metadata)

- **Pre-release (Bản phát hành thử nghiệm):** Có thể đính kèm hậu tố bằng dấu gạch ngang `-`, ví dụ: `1.0.0-alpha.1`, `2.0.0-beta`.
    
- **Build Metadata (Thông tin bản dựng):** Có thể đính kèm thông tin phụ bằng dấu cộng `+`, ví dụ: `1.0.0+20261117`.
    

### Ý nghĩa thực tế trong Helm & Phát triển phần mềm

Như bài viết [Anatomy of a Helm Chart](https://devopsvn.tech/helm-02-anatomy-of-a-chart/) đã đề cập, khi làm việc với Helm Chart, bạn cần phân biệt rõ:

1. **`version` (của Chart):** Tuân thủ chặt chẽ **SemVer** để quản lý vòng đời đóng gói, nâng cấp (upgrade) cấu trúc Chart.
    
2. **`appVersion` (của ứng dụng bên trong):** Chỉ là chuỗi định danh (metadata) cho biết phiên bản của phần mềm thực tế đang chạy (ví dụ: `8.8.0` của Redis), không bắt buộc phải tuân theo SemVer khắt khe.