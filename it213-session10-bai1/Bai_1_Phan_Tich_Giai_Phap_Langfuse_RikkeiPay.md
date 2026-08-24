# BÁO CÁO PHÂN TÍCH & LỰA CHỌN GIẢI PHÁP TRIỂN KHAI LANGFUSE
## DỰ ÁN: RIKKEI INTELLIGENT BANKING & ASSISTANT SUITE (RikkeiPay)
**Phân hệ:** Trợ lý ảo ngân hàng thông minh (RikkeiPay Assistant)  
**Vị trí:** AI Integration Engineer  
**Học phần:** AI Integration in Action - Session 10 (Langfuse & LLMOps)

---

## 1. TỔNG QUAN BỐI CẢNH & YÊU CẦU NGHIỆP VỤ

Hệ thống **RikkeiPay Assistant** xử lý hàng ngàn lượt giao dịch tài chính và truy vấn ngân hàng mỗi ngày qua mô hình ngôn ngữ lớn (LLM). Khi đưa vào vận hành thực tế, việc thiết lập hạ tầng **LLMOps (giám sát truy vết Tracing, quản lý chi phí Token/Cost, quản lý Prompt Registry tập trung)** đóng vai trò sống còn.

Do đặc thù nghiệp vụ tài chính - ngân hàng, hạ tầng giám sát Langfuse phải đáp ứng các tiêu chuẩn khắt khe:
1. **Bảo mật & Tuân thủ dữ liệu (Data Privacy & Compliance):** Dữ liệu giao dịch, số tài khoản, số dư, thông tin định danh (PII) không được phép rò rỉ ra bên thứ ba; dữ liệu phải được mã hóa và cô lập trong hạ tầng ngân hàng (Self-hosted).
2. **Tính sẵn sàng cao & Giảm thiểu Downtime (High Availability - HA):** Đảm bảo hệ thống giám sát hoạt động 24/7, không làm nghẽn hoặc gián đoạn luồng giao dịch của người dùng cuối.
3. **Hiệu năng xử lý & Lưu trữ phân tích (High Throughput & Trace Analytics):** Hàng ngàn spans/traces mỗi ngày đòi hỏi khả năng ghi nhanh và truy vấn analytics không bị nghẽn I/O.
4. **Sao lưu & Khôi phục thảm họa (Backup & Disaster Recovery):** Cam kết RPO (Recovery Point Objective) và RTO (Recovery Time Objective) chuẩn ngành tài chính.

---

## 2. BẢNG SO SÁNH CHI TIẾT 3 PHƯƠNG ÁN TRIỂN KHAI

| Tiêu chí đánh giá | Phương án A: Langfuse Tối giản (Postgres Container duy nhất) | Phương án B: Langfuse Đầy đủ (Postgres + ClickHouse Container) | Phương án C: Langfuse Enterprise (Postgres External RDS/Physical Server) |
| :--- | :--- | :--- | :--- |
| **Mô tả kiến trúc** | Tất cả thành phần (Langfuse App, Web, PostgreSQL) chạy trong 1 Docker Compose. Postgres vừa lưu metadata vừa gánh analytics traces. | Chạy toàn bộ trên Docker Compose gồm: Langfuse Web, Worker, PostgreSQL (metadata) và ClickHouse (analytics/traces dạng columnar). | Langfuse Web & Worker chạy trên Docker; kết nối tới cụm Database vật lý/Managed (AWS RDS Postgres / On-Prem Enterprise DB) có HA & Backup chuyên dụng. |
| **Bảo mật & Cô lập dữ liệu** | ⚠️ **Trung bình thấp**: Dữ liệu nằm trong Docker Volume trên host; rủi ro mất quyền kiểm soát nếu host bị xâm nhập; khó áp dụng chính sách bảo mật ngân hàng tập trung. | ⚠️ **Trung bình**: Dữ liệu phân tán trong Docker Volumes (Postgres & ClickHouse); khó kiểm soát mã hóa dữ liệu at-rest theo chuẩn bảo mật ngân hàng. | 🛡️ **Rất cao (Tối ưu)**: Tuân thủ chính sách DB ngân hàng, hỗ trợ mã hóa KMS, phân quyền IAM/VPC Peering, audit log, cô lập mạng hoàn toàn. |
| **Tài nguyên & Chi phí (CPU / RAM / Storage)** | 🟢 **Rất thấp**: Tối ưu nhất về RAM (~1GB - 2GB RAM), phù hợp máy cá nhân/môi trường phát triển cục bộ. | 🟡 **Khá cao**: Cần ít nhất 4GB - 8GB RAM để ClickHouse và Postgres hoạt động mượt mà khi phát sinh khối lượng trace lớn. | 🔵 **Linh hoạt**: Docker host chỉ tốn RAM cho App/Worker (~1GB - 2GB); chi phí DB được tối ưu và quản lý theo hạ tầng dùng chung của ngân hàng. |
| **Độ phức tạp triển khai & Vận hành** | 🟢 **Rất đơn giản**: Chạy 1 lệnh `docker compose up -d`, không cấu hình mạng phức tạp. | 🟡 **Trung bình**: Cần cấu hình kết nối đa container, quản lý migration cho cả Postgres và ClickHouse. | 🟡 **Trung bình - Cao**: Cần thiết lập bảo mật mạng (VPC, Firewall, Connection Pool, SSL/TLS, Secret Manager). |
| **Khả năng Backup & Khôi phục (DR)** | 🔴 **Kém / Thủ công**: Phải tạo script dump thủ công từ Docker volume; rủi ro mất dữ liệu nếu container/disk gặp sự cố; RTO/RPO cao. | ⚠️ **Phức tạp**: Phải đồng bộ sao lưu độc lập giữa 2 hệ CSDL (Postgres + ClickHouse) cùng thời điểm để tránh lệch trạng thái. | 🟢 **Xuất sắc**: Hỗ trợ Automated Snapshots, Point-in-Time Recovery (PITR), Multi-AZ Failover tức thì, cam kết RPO ~ 0 và RTO vài phút. |
| **Hiệu năng & Khả năng mở rộng (Scale)** | 🔴 **Kém khi lên Production**: Postgres dễ bị nghẽn I/O khi khối lượng traces/logs tăng vọt (hàng ngàn calls/ngày). | 🟢 **Rất tốt cho Analytics**: ClickHouse tối ưu lưu trữ dạng cột, truy vấn analytics/cost cực nhanh. | 🟢 **Rất tốt cho Metadata & Data Safety**: Gánh tải transaction an toàn; có thể mở rộng Read Replicas độc lập. |

---

## 3. LỰA CHỌN TỐI ƯU CHO HỆ THỐNG RIKKEIPAY

### 🎯 Lựa chọn tối ưu: **Phương án C (Langfuse kết nối External Dedicated Database)**
*(Kết hợp mở rộng thêm Managed ClickHouse/External ClickHouse Cluster cho Analytics ở giai đoạn High-Throughput)*

### Lập luận chi tiết:
1. **Tuân thủ chuẩn an ninh ngành Ngân hàng & Tài chính (Banking Compliance):**
   - Dữ liệu truy vết của RikkeiPay chứa nội dung prompt, thông tin giao dịch, số tài khoản và lịch sử phản hồi. Việc đặt CSDL tại **Postgres External (AWS RDS / On-Premise Enterprise DB)** cho phép áp dụng mã hóa đầu cuối (KMS/TDE), kiểm soát truy cập qua mạng nội bộ cô lập (Private VPC Subnet), không expose cổng DB ra Internet.
2. **Sao lưu liên tục & Đảm bảo SLA Không Downtime:**
   - External DB cung cấp tính năng **Point-in-Time Recovery (PITR)** và **Multi-AZ Automatic Failover**. Trong trường hợp Docker host ứng dụng gặp sự cố sập nguồn hoặc cập nhật mã nguồn, cơ sở dữ liệu tài chính không bị ảnh hưởng, đảm bảo RTO chỉ mất vài giây đến vài phút và RPO = 0.
3. **Tách biệt tải tính toán (Compute) và lưu trữ (Storage):**
   - Việc tách biệt App Server (chạy stateless trên Docker / Kubernetes) và Database Server giúp đội ngũ kỹ sư dễ dàng nâng cấp (scale-up/scale-out) Langfuse Worker/Web độc lập mà không cần khởi động lại Database.

---

## 4. PHÂN TÍCH RỦI RO & NHƯỢC ĐIỂM CỦA CÁC PHƯƠNG ÁN BỊ LOẠI BỎ

### ❌ Phương án A: Langfuse tối giản chỉ dùng Postgres Container nội bộ
- **Rủi ro mất mát dữ liệu (Data Loss):** Dữ liệu gắn liền với Docker host/volume. Nếu container bị xóa nhầm, disk host bị lỗi vật lý hoặc crash mà chưa kịp backup thủ công, toàn bộ lịch sử trace và Prompt Versioning sẽ biến mất vĩnh viễn.
- **Nghẽn cổ chai hiệu năng (I/O Bottleneck):** PostgreSQL là CSDL hướng dòng (Row-oriented). Khi hệ thống RikkeiPay nhận hàng triệu logs/spans giao dịch mỗi tháng, việc chạy các truy vấn thống kê chi phí (Cost aggregation) hay phân tích Latency trên Postgres sẽ gây nghẽn CPU và tràn bảng I/O.
- **Không đạt tiêu chuẩn vận hành Production:** Phương án này chỉ phù hợp cho môi trường **Local Development** hoặc chạy PoC cá nhân.

### ❌ Phương án B: Langfuse đầy đủ (Postgres + ClickHouse) chạy toàn bộ trên Docker Compose cục bộ
- **Gánh nặng vận hành & Đồng bộ Backup:** Việc tự quản lý cả PostgreSQL và ClickHouse trong cùng một Docker host tạo ra điểm nghẽn đơn lẻ (Single Point of Failure - SPOF). Việc sao lưu nhất quán dữ liệu giữa 2 CSDL khác nhau trong Docker là cực kỳ khó khăn.
- **Cạn kiệt tài nguyên máy chủ cục bộ (Resource Starvation):** ClickHouse tối ưu tốc độ bằng cách chiếm dụng RAM và bộ nhớ đệm. Nếu tài nguyên host không đủ lớn, ClickHouse có thể bị OOM (Out Of Memory) Crash, kéo theo toàn bộ hệ thống giám sát của RikkeiPay bị ngắt quãng.
- **Khó khăn trong phân quyền & Giám sát bảo mật tập trung:** Dữ liệu nằm trong container khó tích hợp với hệ thống giám sát tập trung (SOC/SIEM) của ngân hàng.

---

## 5. ĐỀ XUẤT KIẾN TRÚC MỞ RỘNG CHO RIKKEIPAY (PRODUCTION ROADMAP)

Để đảm bảo vừa an toàn dữ liệu, vừa xử lý mượt mà hàng triệu trace mỗi ngày:
1. **Giai đoạn hiện tại (Pilot - Production Ready):** Triển khai **Phương án C** kết nối AWS RDS PostgreSQL (Multi-AZ, Storage Auto-scaling) cho toàn bộ Metadata và Trace ban đầu.
2. **Giai đoạn quy mô lớn (High-scale Expansion):** Bổ sung **ClickHouse Cloud / Managed ClickHouse Cluster** vào Phương án C để phân tải riêng biệt:
   - **Postgres External:** Quản trị Users, Projects, API Keys, Prompt Registry, Evaluation Datasets.
   - **ClickHouse External:** Lưu trữ phân tích Time-series Traces, Spans, Generation Metrics, Token Cost.
3. **Triển khai Data Masking (Sanitization Pipeline):** Tích hợp bộ lọc làm sạch dữ liệu PII/Sensitive Data ngay tại tầng Spring AI Application trước khi gửi payload trace sang Langfuse SDK.