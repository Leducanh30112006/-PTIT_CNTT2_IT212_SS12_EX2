Prompt số 1: Khởi tạo cấu trúc giới thiệu và mô tả tổng quan (Phần 1 & Phần 2)
"Act as a Senior Technical Lead Systems Analyst. Dựa trên kết quả phân tích nghiệp vụ lõi của hệ thống mở tài khoản trực tuyến eKYC tại ABC Bank ở Bài 1, hãy biên soạn Phần 1 (Introduction) và Phần 2 (Overall Description) cho tài liệu Đặc tả yêu cầu phần mềm (SRS) chính thức theo cấu trúc chuẩn IEEE.

Yêu cầu cụ thể:

Định nghĩa rõ Purpose và Scope của phân hệ eKYC hướng tới mục tiêu tự động hóa 'Zero manual operation'.

Lập bảng thuật ngữ chuyên ngành (eKYC, OCR, Liveness Check, CIF, Face Matching).

Đặc tả chi tiết các giới hạn pháp lý (Nghị định bảo vệ dữ liệu cá nhân, quy định ngân hàng nhà nước) và giới hạn công nghệ tại mục Constraints."

Prompt số 2: Đặc tả chi tiết yêu cầu chức năng và phi chức năng (Phần 3 & Phần 4)
"Tiếp tục cấu trúc của tài liệu SRS ở câu lệnh trước. Hãy biên soạn chi tiết Phần 3 (Specific Functional Requirements) và Phần 4 (Non-Functional Requirements) theo chuẩn IEEE.

Đối với Phần 3, hãy phân tách thành 4 module chức năng chi tiết bao gồm:

Đăng ký thông tin & Xác thực OTP.

Upload & Trích xuất dữ liệu CCCD qua công nghệ OCR.

Xác thực thực thể sống khuôn mặt (Face Liveness Check & Matching).

Kích hoạt tài khoản tự động trên Core Banking.
Mỗi module phải đặc tả rõ: Input, Processing Logic và Output phản hồi.

Đối với Phần 4, hãy lượng hóa chi tiết các chỉ số kỹ thuật về Security (mã hóa dữ liệu AES-256), Performance (thời gian phản hồi API) và Availability (độ sẵn sàng của hệ thống)."

Prompt số 3: Sinh mã sơ đồ UML trực quan qua Mermaid (Phần 5)
"Bước cuối cùng để hoàn thiện tài liệu SRS, hãy đóng vai một kỹ sư thiết kế phần mềm. Hãy viết mã nguồn ngôn ngữ Mermaid để vẽ một Sơ đồ Use Case (Use Case Diagram) tổng thể mô tả chính xác tương tác của tác nhân Khách hàng (User) và các hệ thống ngầm định (eKYC Engine, Core Banking, National Database) đi qua 4 phân hệ chức năng cốt lõi đã đặc tả ở Phần 3. Đảm bảo mã Mermaid sạch, không lỗi cú pháp để có thể render trực tiếp ra ảnh."