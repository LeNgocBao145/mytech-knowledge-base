### Dex (`dex-server`) là gì?

**Dex** là một dịch vụ mã nguồn mở (thuộc CNCF) đóng vai trò là **Federated OpenID Connect Provider — tức là một "bộ chuyển đổi / cầu nối định danh"**.

Bản thân Argo CD chỉ hiểu duy nhất một giao thức xác thực bên ngoài là **OIDC**. Tuy nhiên, trên thực tế không phải hệ thống quản lý tài khoản nào cũng hỗ trợ OIDC. Vì vậy, Argo CD đóng gói sẵn `argocd-dex-server` để làm lớp phiên dịch trung gian:

- **Đầu vào (nói chuyện với nguồn ngoài):** Dex có hàng chục _connector_ chuyên biệt để giao tiếp bằng đủ loại giao thức khác nhau (OAuth 2.0 thuần, LDAP/Active Directory, SAML 2.0, GitHub API...).
    
- **Đầu ra (trả về cho Argo CD):** Dex gom thông tin người dùng và nhóm quyền lấy được, đóng gói lại thành một **ID Token (JWT) chuẩn OIDC** rồi đưa cho Argo CD.
    

### Tại sao "first-class OIDC provider" (như [[Keycloak]]) không cần Dex?

Thuật ngữ **first-class OIDC provider** chỉ các hệ thống định danh hỗ trợ trọn vẹn và đúng chuẩn đặc tả OpenID Connect ngay từ lõi — bao gồm chuẩn Discovery (`/.well-known/openid-configuration`), phát hành ID Token dạng JWT chuẩn, và cho phép nhúng trực tiếp danh sách nhóm quyền (`groups` claim) vào bên trong token (ví dụ: **Keycloak, Okta, Auth0, Google, Entra ID**).

Vì bản thân `argocd-server` đã được tích hợp sẵn bộ thư viện giao tiếp OIDC trực tiếp, nên khi kết nối với Keycloak:

- Cả hai bên đều "nói" chung một ngôn ngữ OIDC chuẩn và đầy đủ.
    
- Argo CD có thể bắt tay trực tiếp với Keycloak (khai báo qua mục `oidc.config` trong ConfigMap `argocd-cm`) mà **không cần Dex đứng giữa phiên dịch**.
    
- Việc bỏ qua Dex giúp giảm bớt một bước nhảy mạng, loại bỏ một điểm lỗi trung gian (_point of failure_) và cấu hình gọn nhẹ hơn. Nếu chỉ dùng Keycloak, bạn thậm chí có thể scale `argocd-dex-server` về `0` replica để tiết kiệm RAM.
    

### Khi nào mới phải chuyển qua Dex mà không dùng OIDC trực tiếp?

Bạn chỉ bật và cấu hình Dex (qua mục `dex.config` trong `argocd-cm`) khi rơi vào một trong **4 trường hợp** sau:

1. **Nguồn xác thực không hỗ trợ OIDC (ví dụ: GitHub):** GitHub chỉ cung cấp giao thức **OAuth 2.0** chứ không có chuẩn OIDC (không có ID Token hay endpoint Discovery). Lúc này bạn bắt buộc phải dùng connector GitHub của Dex để gọi REST API của GitHub lấy danh sách Organization/Team rồi chuyển đổi thành OIDC cho Argo CD.
    
2. **Dùng hạ tầng xác thực doanh nghiệp cũ (LDAP / Active Directory hoặc SAML 2.0):** Argo CD không biết cách tự truy vấn vào máy chủ LDAP/AD hay xử lý luồng XML của SAML. Dex sẽ đứng ra kết nối với LDAP/SAML và cấp token OIDC cho Argo CD.
    
3. **Provider có OIDC nhưng bị thiếu dữ liệu phân quyền (`groups`):** Một số nền tảng có hỗ trợ OIDC cơ bản nhưng không nhúng sẵn danh sách nhóm/team của người dùng vào ID Token (hoặc cắt bớt nếu user thuộc quá nhiều nhóm). Connector của Dex sẽ tự động gọi thêm các API phụ trợ của nền tảng đó để gom đủ danh sách nhóm trước khi trả về cho Argo CD làm phân quyền RBAC.
    
4. **Muốn cho phép đăng nhập từ nhiều nguồn cùng lúc:** Cấu hình OIDC trực tiếp của Argo CD (`oidc.config`) chỉ cho phép khai báo **duy nhất một** provider. Nếu hệ thống của bạn cần màn hình đăng nhập hiển thị nhiều lựa chọn song song (ví dụ: Dev đăng nhập bằng _GitHub_, còn đội vận hành đăng nhập bằng _LDAP_ hoặc _Google_), bạn phải dùng Dex để gom tất cả các nguồn này thành một cổng OIDC duy nhất.
    

### Tóm tắt khác biệt kiến trúc

| **Tiêu chí**                 | **OIDC Trực Tiếp (oidc.config)**                         | **Qua Dex (dex.config)**                                                         |
| ---------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **Luồng kết nối**            | Argo CD $\leftrightarrow$ Keycloak (hoặc Okta, Auth0...) | Argo CD $\leftrightarrow$ `dex-server` $\leftrightarrow$ GitHub / LDAP / SAML... |
| **Số lượng nguồn đăng nhập** | Chỉ 1 OIDC provider duy nhất                             | Hỗ trợ nhiều nguồn đăng nhập cùng lúc                                            |
| **Giao thức nguồn hỗ trợ**   | Chỉ OIDC chuẩn đầy đủ                                    | OIDC, OAuth 2.0 thuần, LDAP, SAML, API đặc thù                                   |
| **Độ phức tạp vận hành**     | Nhẹ, không cần pod `dex-server`                          | Tốn thêm tài nguyên và cấu hình cho `dex-server`                                 |