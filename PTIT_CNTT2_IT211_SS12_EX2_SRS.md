# TỔNG QUAN TÀI LIỆU

- **Tên dự án:** Phân hệ Định danh điện tử Khách hàng trực tuyến (eKYC Subsystem)
- **Khách hàng hệ thống:** Ngân hàng số ABC Bank
- **Mẫu cấu trúc:** IEEE Std 830-1998 (Software Requirements Specification)
- **Phiên bản:** v1.0.0 (Production-Ready)

---

# PHẦN 1. INTRODUCTION (GIỚI THIỆU CHUNG)

## 1.1 Purpose (Mục đích tài liệu)

Tài liệu Đặc tả yêu cầu phần mềm (Software Requirements Specification - SRS) này xác định toàn bộ:

- Yêu cầu chức năng
- Yêu cầu phi chức năng
- Quy tắc nghiệp vụ
- Giao diện kỹ thuật

cho phân hệ định danh trực tuyến (**eKYC**) của **ABC Bank**.

Tài liệu đóng vai trò là cam kết kỹ thuật nền tảng để bàn giao (**Handover**) cho:

- Developers
- DevOps Engineers
- QA/QC Engineers

thực hiện xây dựng hệ thống mà không gây mơ hồ trong quá trình triển khai.

---

## 1.2 Scope (Phạm vi hệ thống eKYC)

Phân hệ eKYC là cổng đón tiếp số hóa tích hợp trong ứng dụng **Mobile Banking** của ABC Bank.

### Phạm vi bao gồm

- Tiếp nhận thông tin đăng ký từ thiết bị di động.
- Xác thực thông tin khách hàng.
- OCR ảnh CCCD gắn chip Việt Nam.
- Face Liveness.
- Face Matching.
- Gọi API đến:
    - National ID Database.
    - Core Banking.
- Tự động tạo CIF.
- Cấp phát số tài khoản.

### Giới hạn phạm vi

Hệ thống hướng tới mục tiêu:

> **Zero Manual Operation**

Mọi giao dịch không vượt qua kiểm tra bảo mật tự động sẽ:

- Bị từ chối ngay lập tức.
- Không có Manual Review Workflow.

---

## 1.3 Definitions, Acronyms and Abbreviations

| Thuật ngữ | Định nghĩa |
|-----------|------------|
| **eKYC** | Electronic Know Your Customer - Quy trình định danh khách hàng điện tử. |
| **OCR** | Optical Character Recognition - Nhận dạng ký tự từ hình ảnh. |
| **Liveness Check** | Kiểm tra thực thể sống nhằm chống giả mạo bằng ảnh hoặc video. |
| **Face Matching** | Thuật toán so sánh hai khuôn mặt để xác định cùng một người. |
| **CIF** | Customer Information File - Mã định danh khách hàng duy nhất trong ngân hàng. |
| **Core Banking** | Hệ thống lõi quản lý tài khoản, số dư và giao dịch ngân hàng. |

---

# PHẦN 2. OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)

## 2.1 Product Perspective

Phân hệ eKYC hoạt động như một tầng **Middleware** nằm giữa:

```
Mobile App
      │
      ▼
eKYC Middleware
      │
      ├── Core Banking
      ├── Notification Gateway
      └── National ID Database
```

---

## 2.2 User Classes and Characteristics

### 1. Khách hàng trực tuyến (End User)

Đặc điểm:

- Công dân có smartphone.
- Có nhu cầu mở tài khoản nhanh.
- Trình độ công nghệ không đồng đều.

Yêu cầu:

- UI/UX tối giản.
- Có hướng dẫn thời gian thực.

---

### 2. System Administrators

Nhân viên IT nội bộ sử dụng Dashboard để:

- Theo dõi tải hệ thống.
- Theo dõi tỷ lệ eKYC thành công/thất bại.
- Cấu hình Similarity Score.

---

## 2.3 Constraints

### Regulatory Compliance

Hệ thống phải tuân thủ:

- Luật Các tổ chức tín dụng.
- Quy định của Ngân hàng Nhà nước.
- Quy định bảo vệ dữ liệu cá nhân.
- GDPR/PDPD Việt Nam.

---

### Technology Constraints

- Camera phải đủ chất lượng.
- API National Database luôn sẵn sàng.
- API Core Banking ổn định.
- Dữ liệu tài chính phải có độ chính xác tuyệt đối.

---

# PHẦN 3. SPECIFIC FUNCTIONAL REQUIREMENTS

## Module 1 – Đăng ký & OTP

**Module ID:** `FR-REG-01`

### Input

- Số điện thoại
- Họ tên
- Device ID

### Processing Logic

1. Kiểm tra định dạng số điện thoại.
2. Sinh OTP ngẫu nhiên gồm 6 chữ số.
3. Lưu Redis:

```
TTL = 120 giây
```

4. Người dùng nhập OTP.

Nếu:

- Đúng → PHONE_VERIFIED.

Nếu:

- Sai quá 3 lần
    - Hủy OTP.
    - Khóa IP.
    - Khóa Device ID 15 phút.

### Output

```
PHONE_VERIFIED
```

---

## Module 2 – OCR CCCD

**Module ID:** `FR-OCR-02`

### Input

Ảnh:

- Mặt trước CCCD
- Mặt sau CCCD

### Processing Logic

Kiểm tra:

- Độ sáng
- Độ nét
- Không mất góc
- Không che khuất

Sau đó:

- OCR
- Trích xuất:
    - Số CCCD
    - Họ tên
    - Ngày sinh
    - Quê quán
    - Ngày hết hạn

Kiểm tra:

- CCCD còn hạn.
- Tuổi ≥ 18.

### Output

```json
{
  "cccd": "...",
  "fullName": "...",
  "dob": "...",
  "confidenceScore": 0.99
}
```

---

## Module 3 – Face Liveness & Biometrics

**Module ID:** `FR-BIO-03`

### Input

Video từ camera trước.

### Processing Logic

Yêu cầu người dùng thực hiện:

- Quay trái
- Nhìn thẳng
- Mỉm cười

Trong:

```
5 giây
```

Sau đó:

- Active Liveness.
- Chống:
    - Ảnh.
    - Video.
    - LCD Replay.
    - Silicon Mask.

Nếu:

```
LIVENESS_PASSED
```

thì:

- Face Matching.

Điều kiện:

```
Similarity Score ≥ 85%
```

### Output

```
BIOMETRIC_PASSED
```

---

## Module 4 – Tạo tài khoản

**Module ID:** `FR-CORE-04`

### Input

Thông tin khách hàng đã xác thực.

### Processing Logic

1. Gọi National ID API.
2. Kiểm tra CCCD.
3. Gọi Core Banking.
4. Kiểm tra CIF.
5. Nếu chưa tồn tại:
    - Tạo CIF.
    - Sinh STK.
    - Lưu Database.
    - ACTIVE_LIMITED.
6. Gửi SMS/Email.

### Output

- CIF
- Số tài khoản
- Tin nhắn chào mừng

---

# PHẦN 4. NON-FUNCTIONAL REQUIREMENTS

## 4.1 Security

Dữ liệu cần mã hóa:

- CCCD
- Video
- Dữ liệu định danh

### Data-at-rest

```
AES-256
```

### Data-in-transit

```
TLS 1.3
```

Có:

- SSL Pinning

Để chống:

- Man-in-the-Middle Attack.

---

## 4.2 Performance

| Thành phần | Yêu cầu |
|------------|----------|
| OCR | ≤ 2 giây |
| Face Matching | ≤ 3 giây |
| Internal API | ≤ 200 ms |

---

## 4.3 Availability

Độ sẵn sàng:

```
99.95%
```

Downtime tối đa:

```
4.38 giờ / năm
```

Triển khai:

- Multi-region
- High Availability
- Auto Failover

---

# PHẦN 5. VISUAL DIAGRAM

## Mermaid Use Case Diagram

````mermaid
useCaseDiagram
    rect "ABC BANK - eKYC SUBSYSTEM USE CASE DIAGRAM"

    actor Customer as "Khách hàng (User)"
    actor eKYCEngine as "eKYC AI Engine"
    actor CoreBanking as "Hệ thống Core Banking"
    actor NationalDB as "Cơ sở dữ liệu Quốc gia"

    usecase UC1 as "UC-eKYC-001: Xác thực SĐT qua SMS OTP"
    usecase UC2 as "UC-eKYC-002: Chụp & Trích xuất OCR CCCD"
    usecase UC3 as "UC-eKYC-003: Xác thực khuôn mặt Liveness"
    usecase UC4 as "UC-eKYC-004: So khớp Biometrics Matching"
    usecase UC5 as "UC-eKYC-005: Khởi tạo CIF & Cấp STK"

    Customer --> UC1
    Customer --> UC2
    Customer --> UC3

    UC2 --> eKYCEngine : OCR
    UC3 --> eKYCEngine : Liveness

    eKYCEngine --> UC4 : Face Matching

    UC4 --> NationalDB : Verify CCCD

    UC4 --> UC5 : Similarity >= 85%

    UC5 --> CoreBanking : Create CIF & Account