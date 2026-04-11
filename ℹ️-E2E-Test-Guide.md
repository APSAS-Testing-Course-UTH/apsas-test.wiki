# ℹ️ E2E Test Guide

## **1. Identity Service (Xác thực & Quản lý người dùng)**

*Tập trung: Thao tác đăng ký, đăng nhập và bảo mật trên giao diện.*

| ID | Feature | Kịch bản thực thi qua UI (Thao tác & Kết quả mong đợi) |
|---|---|---|
| I-01 | Đăng ký | **Thao tác:** Truy cập trang Đăng ký, nhập email chưa từng sử dụng và mật khẩu hợp lệ, bấm "Đăng ký".<br>**Kết quả:** UI thông báo thành công và tự động chuyển hướng sang trang Đăng nhập (hoặc Dashboard). |
| I-02 | Đăng ký | **Thao tác:** Tại trang Đăng ký, nhập một email đã tồn tại trong hệ thống, bấm "Đăng ký".<br>**Kết quả:** UI hiển thị dòng chữ báo lỗi "Email đã được sử dụng" ngay dưới trường nhập liệu. |
| I-03 | Đăng nhập | **Thao tác:** Tại trang Đăng nhập, điền email và mật khẩu đúng của tài khoản Student/Instructor, bấm "Đăng nhập".<br>**Kết quả:** Chuyển hướng thành công vào màn hình Dashboard với menu chức năng đúng với Role tương ứng. |
| I-04 | Đăng nhập | **Thao tác:** Tại trang Đăng nhập, nhập sai mật khẩu, bấm "Đăng nhập".<br>**Kết quả:** UI hiển thị cảnh báo "Sai tài khoản hoặc mật khẩu", vẫn ở lại trang đăng nhập. |
| I-05 | Quản lý Profile | **Thao tác:** Đăng nhập, vào mục "Hồ sơ cá nhân", thay đổi họ tên/số điện thoại, bấm "Lưu".<br>**Kết quả:** Thông báo lưu thành công, tải lại trang (F5) vẫn thấy thông tin mới được hiển thị. |
| I-06 | Phân quyền UI | **Thao tác:** Không đăng nhập, trực tiếp dán URL của màn hình dành riêng cho Instructor (VD: `/instructor/dashboard`) lên trình duyệt.<br>**Kết quả:** Trình duyệt tự động chuyển hướng (redirect) ép quay về trang Đăng nhập. |

## **2. Content Service (Quản lý nội dung học tập)**

*Tập trung: Giảng viên thao tác tạo bài tập và sinh viên xem bài tập.*

| ID | Feature | Kịch bản thực thi qua UI (Thao tác & Kết quả mong đợi) |
|---|---|---|
| C-01 | Tạo Assignment | **Thao tác:** Instructor vào "Quản lý Bài tập", bấm "Tạo mới", điền tiêu đề và mô tả, bấm "Lưu nháp".<br>**Kết quả:** Bài tập mới xuất hiện trong danh sách hiển thị với nhãn trạng thái là "DRAFT". |
| C-02 | Cập nhật | **Thao tác:** Instructor bấm vào bài tập DRAFT, sửa lại tiêu đề, lưu lại.<br>**Kết quả:** UI hiển thị tiêu đề mới vừa được cập nhật ở cả trang chi tiết và danh sách. |
| C-03 | Publish | **Thao tác:** Instructor vào chi tiết bài tập DRAFT, bấm nút "Xuất bản" (Publish) và xác nhận.<br>**Kết quả:** Nhãn trạng thái của bài tập trên màn hình đổi thành "PUBLISHED" (màu xanh). |
| C-04 | Xem danh sách | **Thao tác:** Bằng tài khoản Student, truy cập vào menu "Bài tập của tôi".<br>**Kết quả:** Chỉ nhìn thấy các bài tập có trạng thái PUBLISHED, tuyệt đối không thấy bài tập DRAFT. |
| C-05 | Gắn Kỹ năng | **Thao tác:** Instructor mở chi tiết bài tập, kéo xuống mục "Skills", chọn Kỹ năng từ dropdown list, bấm "Thêm".<br>**Kết quả:** Tên kỹ năng xuất hiện dạng badge (nhãn) trong màn hình chi tiết bài tập. |
| C-06 | Gắn Hướng dẫn | **Thao tác:** Instructor mở chi tiết bài tập, chọn thêm Tutorial từ danh sách, bấm "Lưu".<br>**Kết quả:** Link/Tài liệu hướng dẫn hiển thị thành công trong trang chi tiết bài tập. |

## **3. Submission Service (Quản lý nộp bài)**

*Tập trung: Thao tác trên Web Editor và xem lịch sử.*

| ID | Feature | Kịch bản thực thi qua UI (Thao tác & Kết quả mong đợi) |
|---|---|---|
| S-01 | Nộp bài | **Thao tác:** Student mở một bài tập, gõ mã nguồn vào giao diện Web Editor, bấm nút "Nộp bài" (Submit).<br>**Kết quả:** UI thay đổi trạng thái sang "Đang nộp..." hoặc "Đang chờ xử lý". |
| S-02 | Chặn nộp bài | **Thao tác:** Cố gắng để trống màn hình Web Editor và bấm "Nộp bài".<br>**Kết quả:** Nút bấm không có tác dụng hoặc UI hiện cảnh báo "Vui lòng nhập mã nguồn". |
| S-03 | Quá hạn nộp | **Thao tác:** Student mở một bài tập có thời gian "Hạn nộp" (Deadline) trong quá khứ.<br>**Kết quả:** Nút "Nộp bài" (Submit) bị làm mờ (disabled) hoặc ẩn đi hoàn toàn trên giao diện. |
| S-04 | Xem Lịch sử | **Thao tác:** Student bấm vào tab "Lịch sử nộp bài" trong chi tiết bài tập.<br>**Kết quả:** Thấy danh sách các lần nộp trước đó, hiển thị đúng ngày giờ và kết quả. |
| S-05 | Quản lý nộp bài | **Thao tác:** Instructor vào chi tiết bài tập, chuyển sang tab "Danh sách bài làm".<br>**Kết quả:** Nhìn thấy danh sách các sinh viên đã nộp bài, bấm vào một dòng sẽ xem được mã nguồn sinh viên đã viết. |

## **4. Evaluation Service (Chấm điểm tự động)**

*Tập trung: Quan sát các thay đổi kết quả chấm trên UI sau khi nộp bài.*

| ID | Feature | Kịch bản thực thi qua UI (Thao tác & Kết quả mong đợi) |
|---|---|---|
| E-01 | Phản hồi UI | **Thao tác:** Ngay sau khi Student nộp bài thành công (S-01).<br>**Kết quả:** Màn hình tự động tải lại trạng thái và hiển thị chữ "Đang chấm điểm" (Evaluating) kèm icon quay vòng (spinner). |
| E-02 | Chấm Passed | **Thao tác:** Nộp một đoạn code đúng 100% logic, chờ hệ thống chấm xong.<br>**Kết quả:** Giao diện cập nhật kết quả màu xanh chữ "PASSED", số điểm hiển thị là 100/100, các test case đều đánh dấu tick xanh. |
| E-03 | Chấm Failed | **Thao tác:** Nộp một đoạn code sai logic thuật toán, chờ hệ thống chấm xong.<br>**Kết quả:** Giao diện báo chữ "FAILED" màu đỏ, UI liệt kê rõ những test case nào bị đánh dấu chéo đỏ (mã nguồn không vượt qua). |
| E-04 | Lỗi biên dịch | **Thao tác:** Nộp mã nguồn cố tình viết sai cú pháp (thiếu dấu `;` v.v..).<br>**Kết quả:** Giao diện hiển thị lỗi "Compilation Error", có một khung text màu đen hiển thị chi tiết log lỗi biên dịch. |
| E-05 | Feedback thủ công| **Thao tác:** Instructor mở bài nộp của sinh viên, gõ nội dung vào ô "Nhận xét" (Feedback), bấm "Gửi". Sinh viên mở lại bài làm đó.<br>**Kết quả:** Sinh viên nhìn thấy dòng nhận xét của giảng viên hiển thị trong bài nộp của mình. |

## **5. Support Service (Hỗ trợ học tập)**

*Tập trung: Thao tác tạo ticket, nhắn tin và đóng ticket trên giao diện.*

| ID | Feature | Kịch bản thực thi qua UI (Thao tác & Kết quả mong đợi) |
|---|---|---|
| SP-01 | Mở phiên hỗ trợ | **Thao tác:** Student trong trang bài tập, bấm nút "Cần trợ giúp?", nhập tiêu đề khó khăn đang gặp và bấm "Bắt đầu".<br>**Kết quả:** Chuyển sang giao diện khung chat mới, trạng thái hiển thị "OPEN". |
| SP-02 | Xem danh sách chờ| **Thao tác:** Instructor truy cập menu "Hỗ trợ sinh viên".<br>**Kết quả:** Nhìn thấy phiên hỗ trợ sinh viên vừa tạo nằm trong danh sách "Cần trả lời". |
| SP-03 | Instructor phản hồi | **Thao tác:** Instructor bấm vào phiên hỗ trợ đó, gõ tin nhắn vào ô chat, bấm nút "Gửi".<br>**Kết quả:** Dòng tin nhắn của Instructor xuất hiện ngay lập tức trên khung chat của màn hình. |
| SP-04 | Student phản hồi | **Thao tác:** Student làm mới (F5) hoặc mở lại phiên hỗ trợ, gõ tin nhắn cảm ơn vào ô chat, bấm "Gửi".<br>**Kết quả:** Nhìn thấy tin nhắn của Instructor gửi trước đó, và tin nhắn của mình vừa gửi hiện lên UI. |
| SP-05 | Phân trang tin nhắn | **Thao tác:** Mở một phiên hỗ trợ có rất nhiều tin nhắn (hơn 20 dòng), cuộn chuột lên trên cùng (scroll up) hoặc bấm "Xem thêm".<br>**Kết quả:** Giao diện tải thêm các tin nhắn cũ hiển thị tiếp lên màn hình mà không bị mất tin nhắn mới. |
| SP-06 | Đóng phiên hỗ trợ | **Thao tác:** Student bấm nút "Kết thúc hỗ trợ" (Close Session) trên UI và xác nhận.<br>**Kết quả:** Trạng thái đổi thành "CLOSED", khung nhập liệu gõ tin nhắn bị làm mờ (disabled) hoặc biến mất, không thể thao tác gõ chữ nữa. |