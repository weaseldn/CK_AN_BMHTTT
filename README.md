# Xây dựng Mô hình Xác thực Liên tục dựa trên Danh tính, Trạng thái Thiết bị và Điểm Rủi ro

Đồ án cuối kỳ học phần **An toàn và Bảo mật Hệ thống Thông tin**.

- **Sinh viên thực hiện:** Nguyễn Trần Hữu Đức
- **MSSV:** `[Điền MSSV]`
- **Lớp:** `[Điền lớp]`
- **Giảng viên hướng dẫn:** `[Điền tên giảng viên]`
- **Năm học:** 2026 – 2027

---

## 1. Giới thiệu & Tóm tắt Đề tài

Đề tài nghiên cứu và xây dựng mô hình **Xác thực liên tục (Continuous Authentication)** nhằm nâng cao khả năng bảo vệ hệ thống thông tin thông qua việc đánh giá mức độ tin cậy của người dùng trong suốt quá trình truy cập.

Khác với phương pháp xác thực truyền thống chỉ kiểm tra danh tính tại thời điểm đăng nhập, mô hình đề xuất xem xét đồng thời ba yếu tố:

- **Identity (Danh tính):** Xác minh người dùng thông qua tài khoản, vai trò và mã thông báo JWT.
- **Device Posture (Trạng thái thiết bị):** Đánh giá mức độ an toàn của thiết bị truy cập.
- **Risk Score (Điểm rủi ro):** Đánh giá mức độ bất thường dựa trên các thông tin như địa chỉ IP, vị trí, loại thiết bị và lịch sử đăng nhập.

Đề tài sử dụng các công nghệ chính:

- **Keycloak:** Quản lý danh tính, xác thực người dùng và cấp phát JWT.
- **Open Policy Agent (OPA):** Đánh giá và thực thi các chính sách phân quyền bằng ngôn ngữ Rego.
- **Nginx:** Hỗ trợ triển khai gateway và cung cấp OPA Bundle.
- **Docker Compose:** Quản lý và khởi chạy môi trường thực nghiệm.
- **Python:** Hỗ trợ xử lý và phân tích dữ liệu đăng nhập.

### Mục tiêu nghiên cứu

1. Tìm hiểu mô hình xác thực liên tục và kiến trúc Zero Trust.
2. Xây dựng môi trường xác thực và phân quyền sử dụng Keycloak và OPA.
3. Khảo sát dữ liệu đăng nhập phục vụ đánh giá rủi ro.
4. Đề xuất phương pháp kết hợp danh tính, trạng thái thiết bị và điểm rủi ro.
5. Đánh giá khả năng áp dụng mô hình vào việc kiểm soát truy cập hệ thống.

### Dữ liệu sử dụng

Đề tài sử dụng bộ dữ liệu **Login Data Set for Risk-Based Authentication** được cung cấp trên Kaggle.

Bộ dữ liệu chứa thông tin về hoạt động đăng nhập, bao gồm:

- Thời gian đăng nhập (Login Timestamp).
- Địa chỉ IP (IP Address).
- Quốc gia, khu vực và thành phố.
- ASN (Autonomous System Number).
- Loại thiết bị (Device Type).
- Trình duyệt và hệ điều hành.
- Trạng thái đăng nhập thành công.
- Nhãn IP tấn công (Is Attack IP).
- Nhãn chiếm đoạt tài khoản (Is Account Takeover).

Trong quá trình khảo sát, đề tài sử dụng tập dữ liệu mẫu gồm **100.000 bản ghi** để phục vụ việc đọc, xử lý và phân tích.

**Lưu ý:** Bộ dữ liệu không cung cấp trực tiếp các thông tin về trạng thái cập nhật hệ điều hành, antivirus, firewall hoặc mã hóa ổ đĩa. Vì vậy, Device Posture được xem là một thành phần mở rộng thông qua các kịch bản mô phỏng, không phải trường dữ liệu gốc của bộ dữ liệu.

### Phạm vi triển khai

Đề tài kế thừa hệ thống giữa kỳ sử dụng Keycloak, OPA và Nginx. Phần đã có minh chứng thực nghiệm tập trung vào xác thực JWT và phân quyền RBAC.

Các thành phần Risk Score, Device Posture và quyết định xác thực liên tục được nghiên cứu, đề xuất và xây dựng kịch bản đánh giá mở rộng. Không xem các thành phần này là chức năng đã tích hợp hoàn chỉnh nếu chưa có kết quả chạy thực tế.

---

## 2. Cấu trúc Thư mục Dự án

Cấu trúc thư mục mã nguồn chính:

```text
AT-BM-HTTT/
│
├── README.md
│
├── gk/
│   └── keycloak-oidc-jwt-opa-demo-master/
│       └── keycloak-oidc-jwt-opa-demo-master/
│           │
│           ├── docker-compose.yaml
│           ├── demo-realm.json
│           ├── build.sh
│           ├── .gitignore
│           │
│           ├── bundles/
│           │
│           ├── policies/
│           │   ├── authz.rego
│           │   ├── request.rego
│           │   └── token.rego
│           │
│           └── dataset/
│               ├── README.md
│               ├── RESULTS.md
│               ├── dataset_manifest.txt.txt
│               ├── archive.zip
│               ├── rba-dataset.csv
│               │
│               └── sample/
│                   └── rba-sample-100k.csv
│
├── report/
│   └── Bao_cao_xac_thuc_lien_tuc_45_trang.docx
│
└── presentation/
    └── ATBM_CK.pptx
```

### Chức năng các thành phần chính

| Thành phần | Chức năng |
|---|---|
| `docker-compose.yaml` | Khởi chạy các dịch vụ Docker |
| `demo-realm.json` | Cấu hình Realm, Client và người dùng Keycloak |
| `authz.rego` | Xây dựng chính sách phân quyền |
| `request.rego` | Xử lý thông tin yêu cầu truy cập |
| `token.rego` | Kiểm tra và xử lý JWT |
| `bundles/` | Lưu trữ OPA Bundle |
| `rba-sample-100k.csv` | Bộ dữ liệu mẫu 100.000 bản ghi |
| `report/` | Chứa báo cáo đồ án |
| `presentation/` | Chứa slide thuyết trình |

---

## 3. Hướng dẫn Cài đặt & Chạy Chương trình

### Yêu cầu môi trường

- Windows 10/11 hoặc Linux.
- Docker Desktop.
- Docker Compose.
- PowerShell hoặc Terminal.
- Python 3.11 trở lên (nếu thực hiện xử lý dữ liệu bằng Python).
- Git (nếu tải mã nguồn từ GitHub).

### Bước 1: Tải mã nguồn

Clone repository về máy:

```bash
git clone <GITHUB_REPOSITORY_URL>
```

Hoặc giải nén mã nguồn đã tải về.

### Bước 2: Di chuyển đến thư mục dự án

Mở PowerShell và di chuyển đến thư mục chứa file `docker-compose.yaml`:

```powershell
cd "C:\Users\Duc\Documents\Nam 5\AT-BM-HTTT\gk\keycloak-oidc-jwt-opa-demo-master\keycloak-oidc-jwt-opa-demo-master"
```

Kiểm tra các tệp:

```powershell
dir
```

Đảm bảo thư mục hiện tại có file `docker-compose.yaml`.

### Bước 3: Khởi chạy hệ thống

Thực hiện lệnh:

```powershell
docker compose up -d
```

Kiểm tra trạng thái các container:

```powershell
docker compose ps
```

Các dịch vụ chính:

| Dịch vụ | Địa chỉ |
|---|---|
| Keycloak | http://localhost:8080 |
| OPA | http://localhost:8181 |
| Nginx | http://localhost:8888 |

### Bước 4: Kiểm tra OPA

Sử dụng PowerShell:

```powershell
curl.exe -i http://localhost:8181/health
```

Nếu OPA hoạt động bình thường, hệ thống trả về:

```text
HTTP/1.1 200 OK
```

### Bước 5: Kiểm tra Keycloak

Mở trình duyệt và truy cập:

```text
http://localhost:8080
```

Kiểm tra Realm và các tài khoản được cấu hình trong `demo-realm.json`.

Keycloak có nhiệm vụ xác thực người dùng và cấp JWT sau khi đăng nhập thành công.

### Bước 6: Kiểm tra chính sách OPA

Gửi yêu cầu kiểm tra quyền truy cập đến OPA.

Ví dụ cấu trúc dữ liệu đầu vào:

```json
{
  "input": {
    "action": "view_post",
    "token": "<JWT_TOKEN>"
  }
}
```

Địa chỉ API:

```text
http://localhost:8181/v1/data/authz
```

Phương thức HTTP:

```text
POST
```

Kết quả trả về phụ thuộc vào JWT và chính sách được khai báo trong các file Rego.

### Bước 7: Dừng hệ thống

Sau khi hoàn thành thực nghiệm:

```powershell
docker compose down
```

Lệnh trên dừng các container thuộc Docker Compose.

---

## 4. Kiểm thử và Đánh giá Hệ thống

### 4.1. Kiểm thử xác thực và phân quyền RBAC

Các trường hợp kiểm thử chính:

| STT | Trường hợp kiểm thử | Kết quả mong đợi |
|---|---|---|
| 1 | Người dùng không cung cấp JWT | DENY |
| 2 | User thực hiện `view_post` | ALLOW |
| 3 | User thực hiện `create_post` | DENY |
| 4 | Admin thực hiện `view_post` | ALLOW |
| 5 | Admin thực hiện `create_post` | ALLOW |
| 6 | JWT không hợp lệ | DENY |

Kết quả kiểm thử cho thấy hệ thống Keycloak và OPA có thể phối hợp xác thực danh tính thông qua JWT và kiểm tra quyền truy cập theo vai trò người dùng.

### 4.2. Các kịch bản xác thực liên tục đề xuất

| STT | Tình huống | Đánh giá |
|---|---|---|
| 1 | Người dùng hợp lệ, thiết bị an toàn, IP quen thuộc | Rủi ro thấp |
| 2 | Người dùng đăng nhập từ thiết bị mới | Rủi ro trung bình |
| 3 | Người dùng truy cập từ vị trí bất thường | Rủi ro cao hơn |
| 4 | IP có dấu hiệu đáng ngờ | Rủi ro cao |
| 5 | Thiết bị không đáp ứng yêu cầu bảo mật | Rủi ro cao |
| 6 | JWT hết hạn hoặc không hợp lệ | Từ chối truy cập |
| 7 | Người dùng thực hiện hành động không có quyền | Từ chối truy cập |

### 4.3. Các chỉ số đánh giá

Đề tài sử dụng hoặc đề xuất các chỉ số sau để đánh giá mô hình:

- **Accuracy:** Tỷ lệ dự đoán chính xác.
- **Precision:** Độ chính xác của các trường hợp được dự đoán là rủi ro.
- **Recall:** Khả năng phát hiện các trường hợp rủi ro.
- **F1-score:** Trung bình điều hòa giữa Precision và Recall.
- **False Positive:** Tỷ lệ cảnh báo nhầm.
- **False Negative:** Tỷ lệ bỏ sót trường hợp rủi ro.
- **Latency:** Thời gian xử lý yêu cầu truy cập.

Các kết quả mô phỏng trong báo cáo và slide chỉ mang tính minh họa cho phương pháp đánh giá, không được xem là kết quả benchmark đo trực tiếp trên hệ thống hoàn chỉnh.

---

## 5. Giới hạn và Hướng Phát triển

### 5.1. Giới hạn

1. Hệ thống hiện tại chủ yếu chứng minh cơ chế xác thực JWT và phân quyền RBAC.
2. Chưa triển khai hoàn chỉnh quy trình xác thực liên tục trong suốt phiên làm việc.
3. Bộ dữ liệu sử dụng có thời điểm thu thập từ năm 2020, có thể chưa phản ánh đầy đủ các hình thức tấn công hiện nay.
4. Bộ dữ liệu không cung cấp trực tiếp các thuộc tính về trạng thái bảo mật của thiết bị.
5. Số lượng mẫu Account Takeover trong tập dữ liệu mẫu rất ít, gây khó khăn cho việc đánh giá riêng khả năng phát hiện chiếm đoạt tài khoản.
6. Các trọng số và ngưỡng Risk Score cần được kiểm nghiệm và hiệu chỉnh bằng dữ liệu thực nghiệm.
7. Chưa đánh giá đầy đủ hiệu năng hệ thống khi có nhiều người dùng truy cập đồng thời.

### 5.2. Hướng phát triển

- Hoàn thiện Risk Engine để tự động tính toán điểm rủi ro.
- Tích hợp thông tin Device Posture từ các nguồn giám sát thiết bị.
- Mở rộng chính sách OPA để kết hợp danh tính, thiết bị và điểm rủi ro.
- Bổ sung xác thực đa yếu tố (MFA) khi phát hiện mức độ rủi ro trung bình hoặc cao.
- Xây dựng cơ chế đánh giá lại quyền truy cập trong suốt phiên làm việc.
- Bổ sung hệ thống ghi nhận nhật ký truy cập (Audit Log).
- Thực hiện thêm các thử nghiệm về hiệu năng, độ chính xác và khả năng mở rộng.

---

## 6. Tài liệu Tham khảo

1. *From cybersecurity to cyber resilience: a systemic and scalable approach for improving resilience and adaptive capacity.*
2. Kaggle, *Login Data Set for Risk-Based Authentication.*
3. Open Policy Agent (OPA), Official Documentation: https://www.openpolicyagent.org/docs/
4. Keycloak, Official Documentation: https://www.keycloak.org/documentation
5. NIST, *SP 800-207: Zero Trust Architecture*, 2020.
6. Docker, Official Documentation: https://docs.docker.com/

---

## 7. Thông tin

Đề tài tập trung nghiên cứu mô hình xác thực liên tục dựa trên ba yếu tố: danh tính, trạng thái thiết bị và điểm rủi ro. Hệ thống sử dụng Keycloak và OPA làm nền tảng xác thực, phân quyền; dữ liệu đăng nhập được sử dụng để khảo sát và xây dựng hướng đánh giá rủi ro.

README này cung cấp thông tin tổng quan, kiến trúc, cấu trúc thư mục, hướng dẫn khởi chạy và các kịch bản kiểm thử của đề tài.
