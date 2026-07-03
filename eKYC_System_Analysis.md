# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ HỆ THỐNG MỞ TÀI KHOẢN TRỰC TUYẾN (eKYC - ZERO MANUAL OPERATION)

---

## 1. Actors (Các tác nhân hệ thống)

*   **Khách hàng (Customer):** Đối tượng sử dụng ứng dụng di động của ABC Bank để thực hiện đăng ký và xác thực thông tin mở tài khoản trực tuyến.
*   **Hệ thống OCR (OCR Engine):** Hệ thống AI tự động phân tích ảnh chụp giấy tờ tùy thân (CCCD), trích xuất các trường dữ liệu văn bản và kiểm tra tính toàn vẹn của giấy tờ.
*   **Hệ thống Liveness & Face Match (Biometrics Engine):** Phân tích luồng video/ảnh quét khuôn mặt để đảm bảo là người thật (Liveness Check) và so khớp khuôn mặt với ảnh trên CCCD.
*   **Hệ thống Đối chiếu Dân cư (RAR/NFC Gateway):** Cổng kết nối xác thực thông tin CCCD gắn chip trực tiếp với Cơ sở dữ liệu quốc gia về dân cư của Bộ Công an.
*   **Hệ thống Phòng chống gian lận & Rửa tiền (AML/PEP/Fraud Engine):** Hệ thống tự động sàng lọc danh sách đen (Blacklist), danh sách rửa tiền (AML), danh sách cá nhân có ảnh hưởng chính trị (PEP) và kiểm tra dấu hiệu gian lận (Fraud detection).
*   **Hệ thống Core Banking:** Hệ thống ngân hàng lõi thực hiện đăng ký thông tin khách hàng (CIF) và tự động phát sinh số tài khoản.
*   **Hệ thống Hợp đồng điện tử (e-Contract Engine):** Khởi tạo hợp đồng điều khoản điều kiện và ghi nhận chữ ký số của khách hàng thông qua phương thức xác thực hợp lệ (OTP/SMS/Smart OTP).
*   **Hệ thống Notification (SMS/Email Gateway):** Gửi thông tin tài khoản, mật khẩu mặc định và các hướng dẫn kích hoạt cho khách hàng.

---

## 2. Business Flow (Quy trình nghiệp vụ STP)

Quy trình nghiệp vụ được thiết kế theo mô hình **Straight-Through Processing (STP)** nhằm đạt mục tiêu **Zero Manual Operation** (không có sự can thiệp thủ công từ nhân viên ngân hàng trong suốt luồng đăng ký).

```mermaid
graph TD
    A[Khách hàng tải App & Nhập SĐT] --> B[Xác thực OTP SĐT]
    B --> C[Chụp ảnh CCCD 2 mặt]
    C --> D[OCR trích xuất & Kiểm tra Giấy tờ thật/giả]
    D -- Hợp lệ --> E[Quét khuôn mặt Liveness Check]
    D -- Không hợp lệ/Giả mạo --> X1[Tự động Từ chối / Yêu cầu chụp lại]
    E -- Trùng khớp >85% --> F[Đối chiếu CSDLQG Dân cư & AML/PEP/Fraud]
    E -- Không khớp/Liveness thất bại --> X2[Tự động Từ chối]
    F -- Đạt điều kiện --> G[Đọc & Ký Hợp đồng điện tử qua OTP]
    F -- Khớp Blacklist/AML --> X3[Tự động Khóa / Hậu kiểm ngầm]
    G --> H[Core Banking tạo CIF & Số tài khoản tự động]
    H --> I[Gửi SMS/Email thông tin đăng nhập]
    I --> J[Hoàn tất mở tài khoản - STP thành công]
```

### 2.1. Sơ đồ quy trình tổng quan (Happy Path)
1.  **Tải ứng dụng & Khởi động luồng:** Khách hàng tải Mobile App, chọn "Mở tài khoản trực tuyến".
2.  **Đăng ký thông tin cơ bản:** Khách hàng nhập Số điện thoại, Email và nhận OTP để xác thực số điện thoại.
3.  **Thu thập Giấy tờ tùy thân:** Khách hàng chụp ảnh CCCD (Mặt trước & Mặt sau).
4.  **Trích xuất & Kiểm định Giấy tờ (OCR):** Hệ thống OCR trích xuất dữ liệu. Nếu phát hiện giấy tờ giả, chụp lại từ màn hình, hoặc hết hạn, hệ thống tự động thông báo lý do và yêu cầu chụp lại hoặc từ chối dịch vụ.
5.  **Xác thực Khuôn mặt (Biometrics):** Khách hàng thực hiện Liveness Check (quét khuôn mặt chuyển động). So khớp khuôn mặt với ảnh trên CCCD.
6.  **Kiểm tra Lý lịch & Rửa tiền (Background Verification):** Hệ thống kiểm tra trùng lặp thông tin khách hàng cũ, đối chiếu CSDLQG về dân cư và danh sách AML/PEP/Fraud.
7.  **Đồng ý điều khoản & Ký hợp đồng điện tử:** Khách hàng xác nhận thông tin trích xuất từ OCR, đọc điều khoản mở tài khoản và ký điện tử qua mã OTP gửi về số điện thoại đã xác thực.
8.  **Khởi tạo CIF & Cấp tài khoản tự động:** Hệ thống đẩy dữ liệu sang Core Banking để tạo CIF và sinh Số tài khoản thanh toán.
9.  **Gửi thông tin đăng nhập & Thông báo:** Hệ thống gửi thông tin đăng nhập (Username, Password tạm thời) qua Email/SMS.

### 2.2. Xử lý ngoại lệ tự động (Exception Handling - No Manual Intervention)
Để đảm bảo "Zero Manual Operation", các ngoại lệ được phân xử tự động theo các kịch bản sau:
*   *Lỗi không đọc được OCR (ảnh mờ, mất góc):* Hệ thống trả lỗi cụ thể (ví dụ: "Ảnh bị mờ", "Ảnh thiếu góc") và cho phép khách hàng chụp lại (tối đa 3 lần).
*   *Phát hiện giả mạo giấy tờ (Photocopy, Re-screen):* Tự động từ chối và đưa vào danh sách cảnh báo gian lận hệ thống.
*   *Tỷ lệ khớp khuôn mặt (Face Match) dưới ngưỡng (85%):* Tự động từ chối mở tài khoản trực tuyến và hướng dẫn khách hàng ra chi nhánh gần nhất để xác minh nếu thực sự là chính chủ.
*   *Trùng lặp thông tin (Khách hàng đã có CIF):* Hệ thống tự động chuyển hướng khách hàng sang luồng "Kích hoạt lại dịch vụ số" hoặc "Quên mật khẩu" thay vì tạo CIF mới.
*   *Khớp danh sách đen (AML/PEP):* Hệ thống tự động khóa tạm thời yêu cầu mở tài khoản, lưu log nghi vấn gửi phòng Pháp chế/Tuân thủ để hậu kiểm, đồng thời thông báo từ chối khéo léo với khách hàng.

---

## 3. Functional Requirements (Yêu cầu chức năng)

### 3.1. Nhóm chức năng Quản lý Đăng ký và Xác thực số điện thoại
*   **FR-1.1:** Hệ thống phải cho phép khách hàng đăng ký bằng Số điện thoại và Email.
*   **FR-1.2:** Hệ thống phải tự động gửi mã OTP SMS hoặc OTP thông qua kênh bảo mật để xác thực số điện thoại trong vòng 60 giây.
*   **FR-1.3:** Hệ thống phải kiểm tra xem Số điện thoại đã được đăng ký tài khoản nào tại ngân hàng chưa.

### 3.2. Nhóm chức năng Nhận diện Giấy tờ tùy thân (OCR)
*   **FR-2.1:** Hệ thống phải chụp và kiểm tra tính hợp lệ của CCCD (không bị mất góc, không bị lóa sáng, không bị che khuất).
*   **FR-2.2:** Hệ thống OCR phải tự động trích xuất các thông tin: Họ và tên, Số CCCD, Ngày sinh, Giới tính, Quê quán, Nơi thường trú, Ngày hết hạn.
*   **FR-2.3:** Hệ thống phải tự động phát hiện các dấu hiệu giả mạo giấy tờ (chụp lại từ màn hình khác, giấy tờ photo trắng đen, bị chỉnh sửa kỹ thuật số).

### 3.4. Nhóm chức năng Xác thực Sinh trắc học (Biometrics)
*   **FR-3.1:** Hệ thống phải thực hiện kiểm tra thực thể sống (Liveness Check) dạng chủ động (yêu cầu khách hàng quay trái, quay phải, nháy mắt) hoặc thụ động (chụp 3D không cần chuyển động) để ngăn ngừa giả mạo bằng ảnh chụp hoặc video.
*   **FR-3.2:** Hệ thống phải so sánh đặc trưng khuôn mặt thu được từ luồng Liveness với ảnh chân dung trên CCCD để đưa ra tỷ lệ trùng khớp (Face Match Score).

### 3.5. Nhóm chức năng Kiểm tra lý lịch và Phòng chống Gian lận
*   **FR-4.1:** Hệ thống phải tự động đối chiếu Số CCCD và Họ tên khách hàng với Cơ sở dữ liệu quốc gia về dân cư (thông qua kết nối API trực tiếp hoặc NFC quét chip).
*   **FR-4.2:** Hệ thống phải tự động truy vấn danh sách đen rửa tiền (AML), danh sách PEP và cơ sở dữ liệu gian lận nội bộ của ngân hàng để sàng lọc rủi ro.
*   **FR-4.3:** Hệ thống phải kiểm tra xem khách hàng đã tồn tại trên Core Banking của ABC Bank hay chưa (Deduplication Check) dựa trên Số CCCD.

### 3.6. Nhóm chức năng Ký Hợp đồng điện tử (e-Contract)
*   **FR-5.1:** Hệ thống phải hiển thị đầy đủ thông tin cá nhân đã được xác nhận kèm theo Hợp đồng mở và sử dụng tài khoản dưới dạng PDF.
*   **FR-5.2:** Hệ thống phải tích hợp phương thức ký số thông qua việc khách hàng xác nhận OTP ký số (E-signature) để xác lập tính pháp lý của hợp đồng.

### 3.7. Nhóm chức năng Tạo CIF & Cấp tài khoản tự động (Core Banking Integration)
*   **FR-6.1:** Hệ thống phải tự động gọi API Core Banking để tạo hồ sơ khách hàng mới (CIF) với toàn bộ thông tin đã eKYC thành công.
*   **FR-6.2:** Hệ thống phải tự động tạo tài khoản thanh toán và cấp số tài khoản theo thuật toán định sẵn hoặc cho phép lựa chọn số tài khoản đẹp tự động (nếu có).

### 3.8. Nhóm chức năng Thông báo & Kích hoạt tài khoản
*   **FR-7.1:** Hệ thống phải tự động gửi SMS thông báo số tài khoản đã mở thành công.
*   **FR-7.2:** Hệ thống phải gửi Email chứa thông tin chào mừng, số tài khoản và thông tin đăng nhập dịch vụ Digital Banking (mật khẩu dùng một lần OTP/mật khẩu tạm thời yêu cầu đổi trong lần đầu đăng nhập).

---

## 4. Non-Functional Requirements (Yêu cầu phi chức năng)

### 4.1. Bảo mật (Security)
*   **NFR-1.1 (Mã hóa):** Toàn bộ dữ liệu truyền tải giữa thiết bị di động của khách hàng và máy chủ ngân hàng phải được mã hóa bằng giao thức HTTPS với chứng chỉ SSL/TLS tối thiểu bản 1.3.
*   **NFR-1.2 (Bảo vệ thông tin cá nhân):** Dữ liệu nhạy cảm của khách hàng (ảnh chụp CCCD, ảnh sinh trắc học, thông tin cá nhân) khi lưu trữ phải được mã hóa theo chuẩn AES-256 và tuân thủ Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân.
*   **NFR-1.3 (Tokenization):** Không lưu thông tin xác thực phiên làm việc dạng tường minh trên thiết bị người dùng. Sử dụng cơ chế JWT (JSON Web Token) có thời hạn sống ngắn (tối đa 5 phút cho luồng đăng ký).

### 4.2. Hiệu năng & Khả năng đáp ứng (Performance & Scalability)
*   **NFR-2.1 (Thời gian xử lý):**
    *   Thời gian xử lý OCR trích xuất thông tin giấy tờ phải dưới **2.0 giây**.
    *   Thời gian xử lý Face Matching và Liveness Check phải dưới **3.0 giây**.
    *   Tổng thời gian từ khi khách hàng nhấn nút gửi hồ sơ đến khi nhận kết quả cấp tài khoản thành công (STP) phải dưới **30 giây** (không tính thời gian khách hàng nhập liệu).
*   **NFR-2.2 (Khả năng chịu tải):** Hệ thống phải đáp ứng tối thiểu **200 giao dịch đăng ký đồng thời (TPS)** tại giờ cao điểm và dễ dàng mở rộng theo chiều ngang (Horizontal Scaling).

### 4.3. Độ sẵn sàng & Độ tin cậy (Availability & Reliability)
*   **NFR-3.1:** Độ sẵn sàng của luồng đăng ký trực tuyến phải đạt tối thiểu **99.9%** (24/7/365).
*   **NFR-3.2:** Tỷ lệ lỗi hệ thống (System Error Rate) của các API nội bộ không vượt quá **0.1%**.

### 4.4. Tính Tuân thủ (Compliance & Regulatory)
*   **NFR-4.1 (Thông tư 16/2020/TT-NHNN & các văn bản sửa đổi):** Tuân thủ đầy đủ quy định của Ngân hàng Nhà nước Việt Nam về việc mở tài khoản thanh toán bằng phương thức điện tử, đặc biệt là giới hạn hạn mức giao dịch 100 triệu VNĐ/tháng đối với tài khoản mở bằng eKYC thông thường.
*   **NFR-4.2 (Audit Trail):** Hệ thống phải ghi vết (Log) đầy đủ và không thể sửa xóa mọi bước xử lý (thời gian chụp, kết quả OCR, điểm số Face Match, kết quả AML, thời gian cấp CIF) phục vụ công tác thanh tra, kiểm toán.

---

## 5. Assumptions (Giả định) & Constraints (Ràng buộc)

*   **A-1 (Thiết bị khách hàng):** Khách hàng sử dụng các thiết bị điện thoại thông minh chạy hệ điều hành iOS (từ iOS 14 trở lên) hoặc Android (từ bản 9.0 trở lên) có camera trước và sau hoạt động bình thường với độ phân giải tối thiểu 8 Megapixels.
*   **A-2 (Đường truyền mạng):** Khách hàng có kết nối Internet ổn định (3G/4G/5G/Wifi) để thực hiện luồng truyền tải video và ảnh chất lượng cao lên máy chủ.
*   **C-1 (Tính sẵn sàng của bên thứ ba):** Các dịch vụ ngoài tầm kiểm soát của ngân hàng như Cổng kết nối CSDLQG về dân cư (Bộ Công an) và Cổng gửi SMS OTP của các nhà mạng viễn thông phải hoạt động ổn định với thời gian phản hồi dưới 3 giây.
*   **C-2 (Giới hạn pháp lý):** Không mở tài khoản bằng eKYC đối với các đối tượng là người nước ngoài, hoặc khách hàng dưới 15 tuổi (các trường hợp này bắt buộc phải ra quầy xác minh hồ sơ giấy).

---

## 6. Business Rules (Quy tắc nghiệp vụ)

| Mã Quy tắc | Tên Quy tắc | Mô tả chi tiết | Hành động khi Vi phạm |
| :--- | :--- | :--- | :--- |
| **BR-01** | Độ tuổi hợp lệ | Khách hàng đăng ký mở tài khoản trực tuyến phải có ngày sinh đảm bảo từ đủ **18 tuổi trở lên** tại thời điểm đăng ký. | Tự động từ chối mở tài khoản trực tuyến, thông báo "Dịch vụ chỉ áp dụng cho KH từ 18 tuổi". |
| **BR-02** | Giấy tờ còn hạn | Giấy tờ tùy thân (CCCD) phải còn thời hạn sử dụng tại thời điểm đăng ký mở tài khoản. | OCR phát hiện ngày hết hạn trước ngày hiện tại -> Yêu cầu chụp giấy tờ khác hoặc từ chối. |
| **BR-03** | Điểm khớp khuôn mặt | Điểm số tương đồng giữa ảnh chân dung Liveness và ảnh trên CCCD phải **đạt tối thiểu 85%**. | Từ chối tự động. Thông báo không khớp chân dung và hướng dẫn ra quầy. |
| **BR-04** | Điểm tin cậy OCR | Điểm tin cậy trích xuất dữ liệu của OCR (Confidence Score) trên các trường cốt lõi (Số CCCD, Họ tên, Ngày sinh) phải **đạt từ 90% trở lên**. | Yêu cầu khách hàng xác nhận lại thông tin hoặc chụp lại ảnh giấy tờ nếu điểm số quá thấp. |
| **BR-05** | Kiểm tra Trùng lặp | Số CCCD nhập vào không được tồn tại trong cơ sở dữ liệu khách hàng hiện hữu của ABC Bank. | Chuyển hướng sang luồng "Đăng nhập dịch vụ" hoặc "Liên hệ tổng đài để khôi phục tài khoản". |
| **BR-06** | Hạn mức giao dịch | Tài khoản mở bằng phương thức eKYC trực tuyến (không gặp mặt trực tiếp) có hạn mức giao dịch tối đa là **100.000.000 VNĐ/tháng/khách hàng**. | Hệ thống thiết lập sẵn hạn mức giao dịch này trên Core/Digital Banking ngay khi tạo tài khoản. |
| **BR-07** | Giới hạn Thử lại | Trong vòng 24 giờ, một số điện thoại hoặc thiết bị chỉ được phép thực hiện luồng eKYC lỗi tối đa **3 lần**. | Khóa luồng đăng ký của số điện thoại/thiết bị đó trong 24 giờ tiếp theo. |
| **BR-08** | Kết quả AML/PEP | Khách hàng không được nằm trong danh sách đen (Blacklist) của AML/PEP. | Nếu phát hiện khớp 100% -> Từ chối mở tài khoản tự động và ghi log cảnh báo gửi hệ thống quản trị rủi ro. |

---

## 7. User Stories (Danh sách câu chuyện người dùng)

### US-01: Xác thực Số điện thoại & Bắt đầu đăng ký
*   **As a** Khách hàng mới của ABC Bank,
*   **I want to** nhập số điện thoại và nhận mã OTP xác thực tức thì,
*   **So that** tôi có thể xác nhận số điện thoại chính chủ và bắt đầu luồng mở tài khoản một cách an toàn.
*   **Acceptance Criteria (AC):**
    *   Hệ thống kiểm tra định dạng số điện thoại hợp lệ (đầu số Việt Nam, đủ 10 chữ số).
    *   Hệ thống gửi OTP SMS gồm 6 chữ số trong vòng tối đa 10 giây từ khi nhấn gửi.
    *   Khách hàng nhập đúng OTP sẽ được chuyển sang bước chụp ảnh CCCD. Nhập sai 3 lần liên tiếp sẽ khóa yêu cầu xác thực trong 15 phút.

### US-02: Chụp ảnh CCCD và Tự động trích xuất thông tin (OCR)
*   **As a** Khách hàng mới,
*   **I want to** chụp ảnh mặt trước và mặt sau của CCCD để hệ thống tự động nhận diện thông tin,
*   **So that** tôi không cần phải gõ tay lại toàn bộ thông tin cá nhân của mình.
*   **Acceptance Criteria (AC):**
    *   Ứng dụng hiển thị khung căn chỉnh và hướng dẫn khách hàng chụp rõ nét.
    *   Hệ thống OCR trích xuất chính xác 98% đối với ảnh chụp đạt chất lượng yêu cầu (đủ ánh sáng, không mất góc).
    *   Khách hàng có thể kiểm tra và chỉnh sửa lại các trường thông tin nếu OCR trích xuất sai sót do chất lượng ảnh, ngoại trừ trường Số CCCD và Ngày sinh (được khóa để bảo vệ tính toàn vẹn hoặc yêu cầu chụp lại nếu không chính xác).

### US-03: Xác thực khuôn mặt (Liveness Check & Face Match)
*   **As a** Khách hàng mới,
*   **I want to** thực hiện quét khuôn mặt chuyển động theo hướng dẫn trực tiếp trên màn hình di động,
*   **So that** hệ thống xác nhận tôi là người thật đang thực hiện đăng ký và tôi chính là chủ sở hữu của chiếc CCCD đó.
*   **Acceptance Criteria (AC):**
    *   Hệ thống hướng dẫn rõ ràng (ví dụ: quay đầu sang trái, quay sang phải, nhìn thẳng).
    *   Quá trình xử lý Liveness phát hiện và loại bỏ các gian lận sử dụng ảnh in sẵn, mặt nạ, hoặc video phát lại.
    *   Hệ thống thực hiện so khớp ảnh khuôn mặt thật với ảnh chân dung trên CCCD, nếu độ tương đồng từ 85% trở lên thì phê duyệt bước này.

### US-04: Ký hợp đồng mở tài khoản điện tử (e-Contract)
*   **As a** Khách hàng mới,
*   **I want to** xem lại điều khoản hợp đồng mở tài khoản dưới dạng điện tử và thực hiện ký số bằng mã OTP,
*   **So that** tôi có thể hoàn tất thủ tục pháp lý mở tài khoản mà không cần phải ký trên giấy và đến quầy giao dịch.
*   **Acceptance Criteria (AC):**
    *   Hợp đồng hiển thị rõ ràng, cho phép phóng to, thu nhỏ và đọc toàn bộ điều khoản.
    *   Tự động điền đầy đủ các thông tin cá nhân trích xuất từ CCCD vào các trường thông tin trong hợp đồng.
    *   Khi khách hàng nhấn "Ký hợp đồng", hệ thống gửi OTP SMS xác nhận ký kết. Ghi nhận thời gian ký và tạo file PDF hợp đồng có chữ ký số của ngân hàng và khách hàng.

### US-05: Tự động cấp số tài khoản và thông tin đăng nhập (STP)
*   **As a** Hệ thống ABC Bank,
*   **I want to** tự động đẩy dữ liệu sang Core Banking để tạo hồ sơ CIF, tạo số tài khoản và gửi thông tin đăng nhập cho khách hàng khi luồng eKYC hoàn tất hợp lệ,
*   **So that** khách hàng có tài khoản sử dụng ngay lập tức mà không cần bất kỳ sự phê duyệt thủ công nào từ phía nhân viên.
*   **Acceptance Criteria (AC):**
    *   Hồ sơ CIF được tạo tự động trên Core Banking chứa đầy đủ thông tin cá nhân thu thập được.
    *   Tài khoản thanh toán được kích hoạt ngay lập tức với trạng thái hoạt động (Active).
    *   Hệ thống gửi SMS thông báo số tài khoản và gửi Email chứa mật khẩu tạm thời cho khách hàng đăng nhập vào Mobile App trong vòng dưới 5 giây sau khi hoàn tất ký hợp đồng.

---

## 8. Use Cases (Danh sách và Đặc tả Use Case)

### 8.1. Danh sách Use Cases
1.  **UC-01:** Xác thực OTP số điện thoại.
2.  **UC-02:** Nhận diện và kiểm định giấy tờ tùy thân (OCR & Fraud check).
3.  **UC-03:** Xác thực thực thể sống và so khớp khuôn mặt (Liveness & Face Match).
4.  **UC-04:** Sàng lọc lý lịch phòng chống gian lận & Đối chiếu dữ liệu (AML/PEP/CSDLQG).
5.  **UC-05:** Ký hợp đồng điện tử và tạo tài khoản tự động (STP).

### 8.2. Đặc tả các Use Case chính

#### Use Case 02: Nhận diện và kiểm định giấy tờ tùy thân (OCR & Fraud check)
*   **Tác nhân chính (Primary Actor):** Khách hàng.
*   **Tác nhân hỗ trợ (Supporting Actors):** Hệ thống OCR Engine, Hệ thống Fraud Engine.
*   **Mô tả:** Khách hàng chụp ảnh 2 mặt của CCCD. Hệ thống tự động phân tích tính hợp lệ và trích xuất dữ liệu.
*   **Tiền điều kiện:** Khách hàng đã xác thực OTP Số điện thoại thành công.
*   **Luồng xử lý chính (Main Flow):**
    1.  Khách hàng chọn bắt đầu xác thực giấy tờ tùy thân.
    2.  Hệ thống yêu cầu quyền truy cập camera và hiển thị khung chụp ảnh CCCD mặt trước.
    3.  Khách hàng đưa mặt trước CCCD vào khung hình và bấm chụp.
    4.  Hệ thống yêu cầu chụp mặt sau CCCD.
    5.  Khách hàng đưa mặt sau CCCD vào khung hình và bấm chụp.
    6.  Hệ thống gửi ảnh chụp về máy chủ để xử lý OCR và phân tích chống gian lận.
    7.  Hệ thống OCR trích xuất thông tin thành công và hiển thị kết quả trên màn hình cho khách hàng kiểm tra.
    8.  Khách hàng xác nhận thông tin chính xác và nhấn tiếp tục.
*   **Luồng ngoại lệ (Exception Flows):**
    *   *3a/5a. Ảnh chụp bị mờ/lóa/mất góc:* Hệ thống thông báo lỗi cụ thể (ví dụ: "Ảnh bị lóa sáng, vui lòng thử lại") và quay lại bước chụp ảnh tương ứng (tối đa 3 lần).
    *   *6a. Phát hiện giấy tờ giả mạo/chụp lại từ màn hình/hết hạn:* Hệ thống tự động dừng luồng đăng ký, hiển thị thông báo từ chối lịch sự ("Không thể xác minh giấy tờ tùy thân trực tuyến") và ghi nhận thông tin vào Log cảnh báo gian lận.

#### Use Case 03: Xác thực thực thể sống và so khớp khuôn mặt (Liveness & Face Match)
*   **Tác nhân chính (Primary Actor):** Khách hàng.
*   **Tác nhân hỗ trợ (Supporting Actors):** Hệ thống Liveness & Face Match Engine.
*   **Mô tả:** Khách hàng quét khuôn mặt trực tiếp để hệ thống đối chiếu với ảnh trên CCCD đã thu thập.
*   **Tiền điều kiện:** Đã trích xuất thành công thông tin CCCD qua OCR (UC-02).
*   **Luồng xử lý chính (Main Flow):**
    1.  Hệ thống hiển thị màn hình hướng dẫn quét khuôn mặt (giữ điện thoại ngang tầm mắt, đủ ánh sáng).
    2.  Khách hàng đưa khuôn mặt vào khung hình camera trước.
    3.  Hệ thống yêu cầu khách hàng thực hiện một số cử động ngẫu nhiên (chớp mắt, nhìn sang trái/phải, mỉm cười).
    4.  Hệ thống Liveness xác nhận khách hàng là thực thể sống (Liveness Passed).
    5.  Hệ thống Face Match so khớp ảnh khuôn mặt thật với ảnh chân dung trên CCCD.
    6.  Tỷ lệ so khớp đạt 92% (trên ngưỡng quy định 85%), hệ thống ghi nhận xác thực khuôn mặt thành công và chuyển sang bước tiếp theo.
*   **Luồng ngoại lệ (Exception Flows):**
    *   *4a. Phát hiện giả mạo khuôn mặt (hình in, mặt nạ, video chiếu lại):* Hệ thống tự động từ chối mở tài khoản trực tuyến, lưu vết thông tin và kết thúc luồng.
    *   *6a. Điểm số tương đồng dưới 85%: * Hệ thống thông báo xác thực khuôn mặt không thành công và hướng dẫn khách hàng thử lại trong môi trường đủ sáng hơn hoặc đến quầy giao dịch để được hỗ trợ.

#### Use Case 05: Ký hợp đồng điện tử và tạo tài khoản tự động (STP)
*   **Tác nhân chính (Primary Actor):** Khách hàng.
*   **Tác nhân hỗ trợ (Supporting Actors):** Hệ thống e-Contract Engine, Core Banking, Notification Gateway.
*   **Mô tả:** Khách hàng ký hợp đồng dịch vụ bằng OTP và hệ thống tự động khởi tạo dịch vụ, cấp tài khoản thanh toán ngay lập tức.
*   **Tiền điều kiện:** Hoàn thành eKYC thành công (UC-02, UC-03) và vượt qua các bước kiểm tra tự động AML/PEP/CSDLQG.
*   **Luồng xử lý chính (Main Flow):**
    1.  Hệ thống hiển thị hợp đồng mở tài khoản chứa đầy đủ thông tin cá nhân của khách hàng.
    2.  Khách hàng đọc hợp đồng, tích chọn đồng ý các điều khoản điều kiện và bấm "Ký hợp đồng".
    3.  Hệ thống gửi mã OTP xác nhận ký hợp đồng đến số điện thoại của khách hàng.
    4.  Khách hàng nhập mã OTP chính xác.
    5.  Hệ thống e-Contract thực hiện đóng dấu chữ ký số điện tử và lưu trữ file hợp đồng PDF.
    6.  Hệ thống gọi API sang Core Banking để khởi tạo CIF mới và tự động sinh số tài khoản thanh toán cho khách hàng.
    7.  Hệ thống Notification gửi tin nhắn SMS thông báo số tài khoản và gửi email thông tin đăng nhập dịch vụ cho khách hàng.
    8.  Màn hình ứng dụng hiển thị trạng thái "Mở tài khoản thành công" kèm theo số tài khoản mới.
*   **Luồng ngoại lệ (Exception Flows):**
    *   *4a. Nhập sai OTP ký hợp đồng quá 3 lần:* Hệ thống tự động hủy luồng đăng ký hiện tại, yêu cầu khách hàng thực hiện lại bước ký hợp đồng từ đầu.
    *   *6a. Lỗi kết nối API sang Core Banking:* Hệ thống thực hiện cơ chế tự động thử lại (Retry) chạy ngầm. Nếu lỗi kéo dài, chuyển giao dịch sang trạng thái "Chờ xử lý hệ thống", đồng thời thông báo cho khách hàng: "Tài khoản đang được kích hoạt, chúng tôi sẽ gửi thông báo qua SMS/Email trong vòng 5 phút" để tránh làm gián đoạn trải nghiệm người dùng.
