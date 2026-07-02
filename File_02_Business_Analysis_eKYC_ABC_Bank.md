# FILE 02 - TÀI LIỆU KẾT QUẢ PHÂN TÍCH NGHIỆP VỤ  
# Dự án: Mở tài khoản ngân hàng trực tuyến bằng eKYC - ABC Bank

## 1. Giới thiệu dự án

ABC Bank là một ngân hàng số mong muốn số hóa hoàn toàn quy trình mở tài khoản/thẻ cho khách hàng. Thay vì phải đến quầy giao dịch, khách hàng có thể tải ứng dụng mobile banking và thực hiện toàn bộ quy trình định danh điện tử eKYC ngay trên điện thoại.

Quy trình cơ bản gồm:

1. Khách hàng tải ứng dụng.
2. Đăng ký thông tin cơ bản.
3. Chụp ảnh 2 mặt CCCD.
4. Quét khuôn mặt và kiểm tra liveness.
5. Hệ thống đối chiếu dữ liệu.
6. Cấp số tài khoản tự động nếu thông tin hợp lệ.

Mục tiêu cốt lõi của dự án là **Zero Manual Operation**, tức là giảm thiểu tối đa sự can thiệp của giao dịch viên trong quá trình mở tài khoản.

---

## 2. Mục tiêu nghiệp vụ

| Mã | Mục tiêu |
|---|---|
| OBJ-01 | Cho phép khách hàng mở tài khoản ngân hàng hoàn toàn trực tuyến. |
| OBJ-02 | Tự động hóa quy trình định danh khách hàng bằng eKYC. |
| OBJ-03 | Giảm thời gian xử lý hồ sơ mở tài khoản. |
| OBJ-04 | Giảm chi phí vận hành và nhân sự tại quầy. |
| OBJ-05 | Tăng trải nghiệm khách hàng khi sử dụng dịch vụ ngân hàng số. |
| OBJ-06 | Đảm bảo quy trình mở tài khoản an toàn, bảo mật và tuân thủ quy định pháp lý. |

---

## 3. Phạm vi hệ thống

### 3.1 Trong phạm vi

- Đăng ký tài khoản trên ứng dụng mobile.
- Xác thực số điện thoại bằng OTP.
- Thu thập thông tin cá nhân cơ bản.
- Chụp ảnh mặt trước và mặt sau CCCD.
- Nhận dạng ký tự trên CCCD bằng OCR.
- Quét khuôn mặt và kiểm tra liveness.
- So khớp khuôn mặt với ảnh trên CCCD.
- Đối chiếu dữ liệu khách hàng với hệ thống nội bộ hoặc hệ thống bên thứ ba.
- Cấp số tài khoản tự động nếu hồ sơ hợp lệ.
- Gửi thông báo kết quả cho khách hàng.
- Lưu log và lịch sử xử lý hồ sơ.

### 3.2 Ngoài phạm vi

- Phát hành thẻ vật lý.
- Xử lý giao dịch tài chính sau khi mở tài khoản.
- Duyệt hồ sơ thủ công phức tạp.
- Quản lý hạn mức tín dụng hoặc khoản vay.
- Tích hợp các dịch vụ ngân hàng nâng cao khác.

---

## 4. Actors

| Actor | Mô tả | Vai trò |
|---|---|---|
| Khách hàng | Người có nhu cầu mở tài khoản ngân hàng trực tuyến | Nhập thông tin, chụp CCCD, xác thực khuôn mặt |
| Mobile App | Ứng dụng ngân hàng số của ABC Bank | Giao diện tương tác với khách hàng |
| eKYC System | Hệ thống định danh điện tử | Xử lý OCR, liveness, face matching |
| Core Banking System | Hệ thống lõi ngân hàng | Cấp số tài khoản và lưu thông tin khách hàng |
| Notification Service | Dịch vụ gửi thông báo | Gửi OTP, SMS, email, push notification |
| Fraud Detection System | Hệ thống phát hiện gian lận | Kiểm tra trùng lặp, giả mạo, rủi ro |
| Admin/Operation User | Nhân sự vận hành ngân hàng | Theo dõi dashboard, xử lý ngoại lệ khi cần |
| Third-party Verification Service | Dịch vụ xác minh bên thứ ba | Đối chiếu thông tin CCCD hoặc dữ liệu dân cư nếu được tích hợp |

---

## 5. Business Flow

### 5.1 Luồng nghiệp vụ chính

1. Khách hàng tải và mở ứng dụng ABC Bank.
2. Khách hàng chọn chức năng “Mở tài khoản trực tuyến”.
3. Hệ thống yêu cầu khách hàng nhập thông tin cơ bản gồm họ tên, số điện thoại, email, ngày sinh.
4. Hệ thống gửi mã OTP về số điện thoại.
5. Khách hàng nhập OTP để xác thực số điện thoại.
6. Hệ thống yêu cầu khách hàng chụp ảnh mặt trước CCCD.
7. Khách hàng chụp ảnh mặt trước CCCD.
8. Hệ thống kiểm tra chất lượng ảnh và thực hiện OCR.
9. Hệ thống yêu cầu khách hàng chụp ảnh mặt sau CCCD.
10. Khách hàng chụp ảnh mặt sau CCCD.
11. Hệ thống OCR dữ liệu và kiểm tra tính đầy đủ của thông tin.
12. Hệ thống yêu cầu khách hàng thực hiện quét khuôn mặt.
13. Khách hàng thực hiện liveness check theo hướng dẫn.
14. Hệ thống kiểm tra người thật và so khớp khuôn mặt với ảnh trên CCCD.
15. Hệ thống đối chiếu dữ liệu với các nguồn dữ liệu nội bộ hoặc bên thứ ba.
16. Hệ thống kiểm tra điều kiện mở tài khoản và phát hiện gian lận.
17. Nếu hồ sơ hợp lệ, hệ thống gửi yêu cầu tạo tài khoản sang Core Banking.
18. Core Banking cấp số tài khoản.
19. Hệ thống hiển thị thông báo mở tài khoản thành công.
20. Hệ thống gửi SMS/email/push notification cho khách hàng.

### 5.2 Luồng ngoại lệ

| Trường hợp | Cách xử lý |
|---|---|
| OTP sai quá số lần cho phép | Khóa tạm thời phiên đăng ký |
| Ảnh CCCD mờ hoặc thiếu góc | Yêu cầu khách hàng chụp lại |
| OCR không đọc được thông tin | Yêu cầu chụp lại hoặc nhập bổ sung |
| CCCD hết hạn | Từ chối mở tài khoản |
| Liveness check thất bại | Yêu cầu thử lại, quá số lần thì từ chối |
| Khuôn mặt không khớp CCCD | Từ chối hoặc chuyển trạng thái cần kiểm tra |
| Khách hàng đã có tài khoản | Thông báo tài khoản đã tồn tại |
| Hệ thống Core Banking lỗi | Lưu hồ sơ ở trạng thái chờ xử lý tự động lại |
| Phát hiện dấu hiệu gian lận | Từ chối hồ sơ và ghi nhận log rủi ro |

---

## 6. Functional Requirements

| Mã | Tên yêu cầu | Mô tả | Actor chính | Kết quả đầu ra |
|---|---|---|---|---|
| FR-01 | Đăng ký thông tin cơ bản | Cho phép khách hàng nhập họ tên, SĐT, email, ngày sinh | Khách hàng | Thông tin được lưu tạm |
| FR-02 | Xác thực OTP | Gửi và xác thực mã OTP qua số điện thoại | Khách hàng, Notification Service | Số điện thoại được xác thực |
| FR-03 | Chụp ảnh CCCD mặt trước | Cho phép khách hàng chụp/tải ảnh mặt trước CCCD | Khách hàng | Ảnh CCCD mặt trước được lưu |
| FR-04 | Chụp ảnh CCCD mặt sau | Cho phép khách hàng chụp/tải ảnh mặt sau CCCD | Khách hàng | Ảnh CCCD mặt sau được lưu |
| FR-05 | Kiểm tra chất lượng ảnh | Kiểm tra ảnh có rõ, đủ sáng, đủ góc không | eKYC System | Ảnh hợp lệ hoặc yêu cầu chụp lại |
| FR-06 | OCR CCCD | Trích xuất dữ liệu từ ảnh CCCD | eKYC System | Dữ liệu CCCD dạng text |
| FR-07 | Kiểm tra giấy tờ hợp lệ | Kiểm tra CCCD còn hạn, đúng định dạng, không thiếu thông tin | eKYC System | Trạng thái hợp lệ/không hợp lệ |
| FR-08 | Liveness Check | Kiểm tra khách hàng là người thật | Khách hàng, eKYC System | Kết quả liveness pass/fail |
| FR-09 | Face Matching | So khớp khuôn mặt khách hàng với ảnh CCCD | eKYC System | Tỷ lệ khớp khuôn mặt |
| FR-10 | Đối chiếu dữ liệu | So sánh dữ liệu với hệ thống nội bộ hoặc bên thứ ba | eKYC System | Kết quả đối chiếu |
| FR-11 | Kiểm tra trùng lặp | Kiểm tra khách hàng đã có tài khoản hay chưa | Fraud Detection/Core Banking | Kết quả trùng/không trùng |
| FR-12 | Chấm điểm rủi ro | Phát hiện dấu hiệu gian lận hoặc rủi ro | Fraud Detection System | Điểm rủi ro |
| FR-13 | Phê duyệt tự động | Tự động phê duyệt hồ sơ đạt điều kiện | eKYC System | Hồ sơ được duyệt |
| FR-14 | Cấp số tài khoản | Gửi yêu cầu sang Core Banking để cấp số tài khoản | Core Banking | Số tài khoản mới |
| FR-15 | Thông báo kết quả | Gửi kết quả mở tài khoản đến khách hàng | Notification Service | SMS/email/push notification |
| FR-16 | Lưu log xử lý | Lưu lại lịch sử các bước xử lý eKYC | System | Log nghiệp vụ |
| FR-17 | Dashboard vận hành | Cho phép admin xem số lượng hồ sơ, trạng thái, lỗi | Admin | Báo cáo/dashboard |
| FR-18 | Xử lý retry | Cho phép hệ thống tự động thử lại khi tích hợp bên ngoài lỗi | System | Hồ sơ được xử lý lại |

---

## 7. Non-Functional Requirements

| Mã | Nhóm | Mô tả | Tiêu chí đo lường |
|---|---|---|---|
| NFR-01 | Bảo mật | Dữ liệu cá nhân và ảnh CCCD phải được mã hóa | Mã hóa khi truyền và khi lưu trữ |
| NFR-02 | Bảo mật | Chỉ người dùng/hệ thống được phân quyền mới được truy cập dữ liệu eKYC | Áp dụng RBAC |
| NFR-03 | Hiệu năng | Thời gian OCR CCCD phải nhanh | Dưới 5 giây trong điều kiện bình thường |
| NFR-04 | Hiệu năng | Thời gian xử lý toàn bộ eKYC cần tối ưu | Dưới 3 phút cho hồ sơ hợp lệ |
| NFR-05 | Tính sẵn sàng | Hệ thống phải hoạt động ổn định | Uptime tối thiểu 99.5% |
| NFR-06 | Khả năng mở rộng | Hệ thống hỗ trợ tăng lượng người dùng vào giờ cao điểm | Có thể scale ngang |
| NFR-07 | Dễ sử dụng | Giao diện hướng dẫn khách hàng rõ ràng | Người dùng phổ thông có thể thao tác |
| NFR-08 | Tích hợp | Hệ thống tích hợp được với Core Banking, SMS, OCR, Face Matching | API ổn định, có cơ chế retry |
| NFR-09 | Tuân thủ | Hệ thống phải tuân thủ quy định bảo vệ dữ liệu cá nhân và quy định ngân hàng | Có consent và lưu vết xử lý |
| NFR-10 | Logging | Mọi bước xử lý phải được ghi nhận | Có log đầy đủ theo transaction ID |
| NFR-11 | Khả năng phục hồi | Khi lỗi tích hợp, hồ sơ không bị mất | Có queue/retry |
| NFR-12 | Bảo vệ dữ liệu | Dữ liệu nhạy cảm không được hiển thị đầy đủ trên giao diện | Masking số CCCD, số điện thoại |

---

## 8. Assumptions

| Mã | Giả định |
|---|---|
| AS-01 | Khách hàng sử dụng CCCD hợp lệ do cơ quan có thẩm quyền cấp. |
| AS-02 | Khách hàng có điện thoại thông minh có camera hoạt động tốt. |
| AS-03 | Khách hàng có kết nối Internet ổn định trong quá trình đăng ký. |
| AS-04 | ABC Bank đã có sẵn hệ thống Core Banking để cấp số tài khoản. |
| AS-05 | ABC Bank có quyền tích hợp với dịch vụ OCR, Face Matching và xác minh giấy tờ. |
| AS-06 | Khách hàng đồng ý cho ngân hàng thu thập và xử lý dữ liệu cá nhân phục vụ eKYC. |
| AS-07 | Hệ thống ưu tiên tự động hóa, chỉ chuyển thủ công trong trường hợp ngoại lệ nghiêm trọng. |

---

## 9. Business Rules

| Mã | Quy tắc nghiệp vụ |
|---|---|
| BR-01 | Khách hàng phải đủ 18 tuổi trở lên mới được mở tài khoản trực tuyến. |
| BR-02 | CCCD phải còn hiệu lực tại thời điểm đăng ký. |
| BR-03 | Số CCCD không được trùng với khách hàng đã có tài khoản đang hoạt động. |
| BR-04 | Số điện thoại phải được xác thực bằng OTP trước khi tiếp tục eKYC. |
| BR-05 | OTP chỉ có hiệu lực trong 3 phút. |
| BR-06 | Nếu nhập sai OTP quá 5 lần, phiên đăng ký bị khóa tạm thời. |
| BR-07 | Ảnh CCCD phải rõ nét, đủ sáng, không bị che khuất, không mất góc. |
| BR-08 | Nếu OCR không trích xuất đủ thông tin bắt buộc, khách hàng phải chụp lại CCCD. |
| BR-09 | Liveness check phải đạt yêu cầu mới được tiếp tục mở tài khoản. |
| BR-10 | Nếu liveness check thất bại quá 3 lần, hồ sơ bị từ chối hoặc tạm dừng. |
| BR-11 | Tỷ lệ face matching phải đạt ngưỡng tối thiểu do ngân hàng quy định. |
| BR-12 | Nếu khuôn mặt không khớp với ảnh CCCD, hồ sơ bị từ chối. |
| BR-13 | Nếu phát hiện giấy tờ giả mạo hoặc rủi ro cao, hệ thống từ chối tự động. |
| BR-14 | Hồ sơ chỉ được cấp tài khoản khi vượt qua toàn bộ bước kiểm tra eKYC. |
| BR-15 | Mỗi khách hàng chỉ được mở một tài khoản định danh chính bằng một CCCD. |
| BR-16 | Mọi thao tác xử lý hồ sơ phải được lưu log để phục vụ audit. |

---

## 10. User Stories

| Mã | User Story |
|---|---|
| US-01 | As a customer, I want to register basic personal information, so that I can start the online account opening process. |
| US-02 | As a customer, I want to verify my phone number with OTP, so that the bank can confirm my contact information. |
| US-03 | As a customer, I want to capture both sides of my CCCD, so that the system can verify my identity document. |
| US-04 | As a customer, I want to receive guidance when my CCCD image is invalid, so that I can retake a valid photo. |
| US-05 | As a customer, I want to complete liveness verification, so that the bank can confirm I am a real person. |
| US-06 | As a customer, I want to receive my account number automatically, so that I can start using banking services quickly. |
| US-07 | As an eKYC system, I want to extract data from CCCD images, so that customer information can be processed automatically. |
| US-08 | As an eKYC system, I want to compare the customer face with the CCCD photo, so that identity fraud can be reduced. |
| US-09 | As a fraud detection system, I want to check duplicate or suspicious applications, so that fraudulent registrations can be blocked. |
| US-10 | As a core banking system, I want to receive approved customer data, so that I can create a bank account automatically. |
| US-11 | As an admin user, I want to view eKYC application statuses, so that I can monitor system performance and exceptions. |
| US-12 | As a bank compliance officer, I want all eKYC steps to be logged, so that the bank can support audit and investigation. |

### Ví dụ Acceptance Criteria

#### US-02 - Verify phone number with OTP

- Given khách hàng đã nhập số điện thoại hợp lệ  
- When hệ thống gửi OTP và khách hàng nhập đúng OTP trong thời gian hiệu lực  
- Then số điện thoại được xác thực thành công  

- Given khách hàng nhập sai OTP quá số lần cho phép  
- When số lần nhập sai vượt quá giới hạn  
- Then hệ thống khóa tạm thời phiên xác thực  

#### US-06 - Receive account number automatically

- Given hồ sơ eKYC đã vượt qua OCR, liveness, face matching và kiểm tra rủi ro  
- When hệ thống gửi yêu cầu tạo tài khoản sang Core Banking  
- Then khách hàng nhận được số tài khoản mới và thông báo thành công  

---

## 11. Use Cases

### UC-01: Đăng ký thông tin cơ bản

| Thành phần | Nội dung |
|---|---|
| Actor chính | Khách hàng |
| Mục tiêu | Bắt đầu quy trình mở tài khoản trực tuyến |
| Tiền điều kiện | Khách hàng đã cài đặt ứng dụng ABC Bank |
| Luồng chính | 1. Khách hàng chọn mở tài khoản. 2. Nhập họ tên, SĐT, email, ngày sinh. 3. Hệ thống kiểm tra định dạng. 4. Hệ thống lưu thông tin tạm. |
| Luồng ngoại lệ | Nếu thông tin sai định dạng, hệ thống hiển thị lỗi và yêu cầu nhập lại. |
| Hậu điều kiện | Thông tin cơ bản được ghi nhận. |

### UC-02: Xác thực OTP

| Thành phần | Nội dung |
|---|---|
| Actor chính | Khách hàng |
| Mục tiêu | Xác thực số điện thoại |
| Tiền điều kiện | Khách hàng đã nhập số điện thoại hợp lệ |
| Luồng chính | 1. Hệ thống gửi OTP. 2. Khách hàng nhập OTP. 3. Hệ thống xác thực OTP. |
| Luồng ngoại lệ | OTP sai, hết hạn hoặc nhập sai quá số lần cho phép. |
| Hậu điều kiện | Số điện thoại được xác thực. |

### UC-03: Chụp và OCR CCCD

| Thành phần | Nội dung |
|---|---|
| Actor chính | Khách hàng, eKYC System |
| Mục tiêu | Thu thập và trích xuất dữ liệu CCCD |
| Tiền điều kiện | Khách hàng đã xác thực OTP |
| Luồng chính | 1. Khách hàng chụp mặt trước CCCD. 2. Khách hàng chụp mặt sau CCCD. 3. Hệ thống kiểm tra chất lượng ảnh. 4. Hệ thống OCR dữ liệu. |
| Luồng ngoại lệ | Ảnh mờ, thiếu góc, OCR thất bại, CCCD hết hạn. |
| Hậu điều kiện | Dữ liệu CCCD được trích xuất và kiểm tra. |

### UC-04: Liveness Check và Face Matching

| Thành phần | Nội dung |
|---|---|
| Actor chính | Khách hàng, eKYC System |
| Mục tiêu | Xác minh khách hàng là người thật và là chủ CCCD |
| Tiền điều kiện | CCCD đã được OCR thành công |
| Luồng chính | 1. Hệ thống yêu cầu quét khuôn mặt. 2. Khách hàng làm theo hướng dẫn. 3. Hệ thống kiểm tra liveness. 4. Hệ thống so khớp khuôn mặt với ảnh CCCD. |
| Luồng ngoại lệ | Liveness fail, khuôn mặt không khớp, quá số lần thử. |
| Hậu điều kiện | Kết quả xác minh khuôn mặt được ghi nhận. |

### UC-05: Đối chiếu dữ liệu và phát hiện gian lận

| Thành phần | Nội dung |
|---|---|
| Actor chính | eKYC System, Fraud Detection System |
| Mục tiêu | Kiểm tra tính hợp lệ và rủi ro của hồ sơ |
| Tiền điều kiện | CCCD và khuôn mặt đã được xác minh |
| Luồng chính | 1. Hệ thống kiểm tra trùng CCCD. 2. Đối chiếu dữ liệu với hệ thống nội bộ/bên thứ ba. 3. Tính điểm rủi ro. |
| Luồng ngoại lệ | Trùng thông tin, dữ liệu không khớp, rủi ro cao. |
| Hậu điều kiện | Hồ sơ được đánh dấu hợp lệ hoặc bị từ chối. |

### UC-06: Cấp số tài khoản tự động

| Thành phần | Nội dung |
|---|---|
| Actor chính | Core Banking System |
| Mục tiêu | Tạo tài khoản ngân hàng cho khách hàng hợp lệ |
| Tiền điều kiện | Hồ sơ eKYC đã được phê duyệt tự động |
| Luồng chính | 1. eKYC System gửi dữ liệu sang Core Banking. 2. Core Banking tạo CIF/tài khoản. 3. Core Banking trả số tài khoản. 4. Hệ thống thông báo cho khách hàng. |
| Luồng ngoại lệ | Core Banking lỗi, timeout, dữ liệu không hợp lệ. |
| Hậu điều kiện | Khách hàng có số tài khoản ngân hàng mới. |

### UC-07: Thông báo kết quả

| Thành phần | Nội dung |
|---|---|
| Actor chính | Notification Service |
| Mục tiêu | Gửi kết quả mở tài khoản cho khách hàng |
| Tiền điều kiện | Hồ sơ đã có kết quả xử lý |
| Luồng chính | 1. Hệ thống tạo nội dung thông báo. 2. Gửi push notification/SMS/email. 3. Ghi nhận trạng thái gửi. |
| Luồng ngoại lệ | Gửi thông báo thất bại, số điện thoại/email không hợp lệ. |
| Hậu điều kiện | Khách hàng biết kết quả mở tài khoản. |

---

## 12. Kết luận

Hệ thống mở tài khoản trực tuyến bằng eKYC của ABC Bank giúp ngân hàng tự động hóa gần như toàn bộ quy trình định danh và cấp tài khoản cho khách hàng. Với mục tiêu **Zero Manual Operation**, hệ thống cần tập trung vào khả năng xử lý tự động, bảo mật dữ liệu, kiểm tra gian lận và tích hợp ổn định với Core Banking.

Tài liệu này đã phân tích các thành phần quan trọng gồm actors, business flow, functional requirements, non-functional requirements, assumptions, business rules, user stories và use cases. Đây là cơ sở để tiếp tục xây dựng tài liệu SRS, thiết kế hệ thống và triển khai API trong các bài tập tiếp theo.
