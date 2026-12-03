Pipeline Monitoring (Metrics & Health Dashboard) tôi thấy có airflow dashboard vào xem các dag hiện xanh, đỏ, vàng là biết chạy ổn hay không không mà nếu lỗi vô xem log được nữa vậy sao lại cần Prometheus + Grafana

Giao diện của Airflow rất tốt để vận hành thủ công, nhưng nó chỉ giải quyết được bài toán **"ngay lúc này DAG đang xanh hay đỏ"**. Khi đưa hệ thống vào môi trường thực tế (Production), Airflow UI bộc lộ 5 điểm mù lớn mà **Prometheus + Grafana** sinh ra để bù đắp:

### 1. Phát hiện "Suy giảm hiệu năng âm thầm" (Performance Degradation)

- **Trên Airflow UI:** Một DAG chạy mất 2 phút hay 2 tiếng đều hiện **màu xanh (Success)** như nhau. Nếu hôm qua job dbt chạy mất 3 phút, hôm nay tăng lên 15 phút, và ngày mai lên 45 phút do bảng `slvr_sales_orders` phình to mà chưa đánh index, Airflow UI hoàn toàn không báo động cho bạn biết xu hướng chậm dần này.
    
- **Với Prometheus + Grafana:** Bạn vẽ được biểu đồ đường (Time-series) theo dõi **P95/P99 Execution Time** của từng DAG và từng model qua nhiều tháng. Bạn thấy ngay đường biểu diễn đang dốc lên để tối ưu SQL trước khi job bị timeout.
    

### 2. Giám sát "Sức khỏe nội bộ" của chính Airflow (Scheduler & Queue Health)

- **Trên Airflow UI:** Nếu **Airflow Scheduler bị treo** (deadlock) hoặc **Worker hết RAM/CPU**, các DAG sẽ kẹt cứng ở trạng thái `queued` hoặc thậm chí **không được kích hoạt (missed schedule)** — lúc đó trên UI không hề hiện màu đỏ nào cả vì task chưa kịp chạy để báo lỗi.
    
- **Với Prometheus + Grafana:** Bạn theo dõi được các chỉ số sống còn của hệ thống điều phối như `airflow_scheduler_heartbeat` (nhịp tim của scheduler), `airflow_executor_queued_tasks` (số task đang kẹt trong hàng đợi), và `airflow_pool_open_slots`. Nếu heartbeat ngừng đập quá 30 giây, Alertmanager bắn cảnh báo ngay lập tức.
    

### 3. Tương quan giữa Pipeline và Tài nguyên Hạ tầng (Correlation)

- **Trên Airflow UI:** Khi một task chạy `dbt run` hoặc `Great Expectations` bị sập với lỗi chung chung (như `Negsignal.SIGKILL` hoặc `Connection reset`), Airflow UI không cho bạn biết lý do tại sao.
    
- **Với Prometheus + Grafana:** Trên cùng một màn hình dashboard, bạn đặt biểu đồ chạy DAG của Airflow nằm ngay phía trên biểu đồ **CPU/RAM/Disk I/O của container SQL Server và dbt**. Bạn sẽ nhìn thấy ngay khoảnh khắc task bị `SIGKILL` trùng khớp 100% với thời điểm container `dbt` chạm trần 100% RAM (OOMKilled) hoặc SQL Server bị nghẽn Disk I/O.
    

### 4. Cảnh báo chủ động và GOM nhóm cảnh báo (Proactive Alerting & Deduplication)

- **Trên Airflow UI:** Bạn phải chủ động mở trình duyệt vào nhìn mới thấy ô màu đỏ. Nếu dùng `on_failure_callback` trong từng DAG để bắn tin nhắn Slack, khi database nguồn bị mất mạng làm 50 DAG cùng lỗi một lúc, điện thoại của bạn sẽ bị spam 50 tin nhắn liên tục.
    
- **Với Prometheus + Alertmanager:** Bạn cấu hình quy tắc cảnh báo tập trung (ví dụ: _Tỷ lệ task lỗi vượt quá 10% trong 5 phút_ hoặc _Hàng đợi kẹt quá 20 task_), tự động gom nhóm (grouping) các cảnh báo liên quan thành 1 thông báo duy nhất và gửi đúng người trực (on-call).
    

### 5. Lưu trữ lịch sử dài hạn & Báo cáo SLA (Long-term Retention)

- **Trên Airflow UI:** Để giữ cho database metadata của Airflow nhẹ và chạy nhanh, người ta thường phải định kỳ chạy lệnh `airflow db clean` để xóa bớt lịch sử chạy cũ (thường chỉ giữ 30–90 ngày). Xóa xong là mất dấu vết hiệu năng cũ.
    
- **Với Prometheus + Grafana:** Prometheus nén dữ liệu chuỗi thời gian cực nhẹ, cho phép lưu trữ chỉ số vận hành hàng năm trời để làm báo cáo tổng kết SLA (tỷ lệ pipeline hoàn thành đúng hạn trước 8h sáng mỗi ngày đạt 99.9%).
    

### Tóm lại

|Tiêu chí|Airflow Web UI|Prometheus + Grafana|
|---|---|---|
|**Góc nhìn**|Từng lần chạy đơn lẻ (Run-by-run debugging)|Xu hướng tổng thể theo thời gian (Time-series trends)|
|**Khi Scheduler chết / kẹt queue**|**Mù** (không hiện màu đỏ)|**Phát hiện ngay** qua heartbeat & queue metrics|
|**Chạy chậm bất thường nhưng vẫn Pass**|Vẫn hiện màu xanh, dễ bị bỏ qua|Lộ rõ qua biểu đồ độ trễ (Duration chart)|
|**Nguyên nhân phần cứng (OOM, Full Disk)**|Không thấy|Đối chiếu trực tiếp với metrics của Docker/Server|

**Airflow UI** dùng để **debug chi tiết** khi đã biết có sự cố (xem task nào lỗi, đọc log dòng nào). Còn **Prometheus + Grafana** dùng để **nhìn bức tranh toàn cảnh từ trên cao**, phát hiện các dấu hiệu bất thường trước khi hệ thống sập hẳn và giúp bạn không phải ngồi canh màn hình Airflow cả ngày.