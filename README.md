# OpenCart – Manual Testing Project

## 1. Tổng quan dự án

- **Sản phẩm:** OpenCart (Frontend) – nền tảng thương mại điện tử mã nguồn mở.
- **Người thực hiện tài liệu:** Nguyễn Thị Tuyết Nhi.
- **Định hướng:** Manual Testing / Functional Testing.
- **Website tham chiếu:** [OpenCart Demo](https://demo.opencart.com/).
- **Mục tiêu:** Đánh giá chức năng giao diện cửa hàng, xác minh hành vi theo yêu cầu, ghi nhận lỗi và tổng hợp kết quả kiểm thử.

## 2. Phạm vi kiểm thử

Theo Test Plan, phạm vi gồm đăng ký, đăng nhập, đăng xuất, quên mật khẩu, tìm kiếm, so sánh sản phẩm, trang sản phẩm, thêm vào giỏ hàng, danh sách yêu thích, giỏ hàng, tiền tệ, trang chủ, checkout, tài khoản, lịch sử đơn hàng, tải xuống, liên hệ, menu, footer và danh mục.

Bộ Test Cases còn chi tiết hóa các chức năng thông tin tài khoản, đổi mật khẩu, sổ địa chỉ, thông tin đơn hàng, trả hàng, điểm thưởng, giao dịch, thanh toán định kỳ, tiếp thị liên kết, bản tin, phiếu quà tặng và ưu đãi đặc biệt.

**Ngoài phạm vi theo Test Plan:** chức năng không được liệt kê trong phạm vi, tính năng bên thứ ba/cổng thanh toán và automation testing. Kiểm thử checkout không đồng nghĩa với kiểm thử tích hợp cổng thanh toán.

## 3. Tài liệu dự án

| Tài liệu | Nội dung |
|---|---|
| [Functional Requirements Specification](OpenCart_FRS.docx) | Đặc tả giao diện và chức năng cửa hàng. |
| [Test Plan](OpenCart_Test%20Plan.docx) | Phạm vi, chiến lược, môi trường, nguồn lực, tiêu chí đầu vào/đầu ra và rủi ro. |
| [Test Scenarios](OpenCart_Test%20Scenarios.xlsx) | 31 kịch bản TS_001–TS_031, tham chiếu FRS và ưu tiên P0–P4. |
| [Test Cases](OpenCart_TestCases.xlsx) | 514 ca kiểm thử có mã, điều kiện tiên quyết, bước thực hiện, dữ liệu và kết quả mong đợi. |
| [RTM](OpenCart_RTM.xlsx) | Ma trận truy vết yêu cầu – kịch bản – test case; hiện có hai yêu cầu. |
| [Test Execution Results](OpenCart_TestExecutionResults.xlsx) | Kết quả thực tế, trạng thái và ghi chú kiểm thử. |
| [Bug Report](OpenCart_BugReport.xlsx) | 23 lỗi, bước tái hiện, kết quả mong đợi/thực tế, severity, priority và cột ảnh minh họa. |

## 4. Chiến lược và môi trường kiểm thử

Các phương pháp được đề ra trong Test Plan: Functional Testing, UI Testing, Usability Testing, Smoke Testing, Sanity Testing, Regression Testing, Retesting, Exploratory Testing và End-to-End Testing.

Kỹ thuật thiết kế: phân vùng tương đương, phân tích giá trị biên, bảng quyết định, chuyển đổi trạng thái, kiểm thử theo use case và đoán lỗi.

| Hệ điều hành dự kiến | Trình duyệt |
|---|---|
| Windows 10 | Chrome, Firefox, Edge |
| macOS | Safari |
| Android | Chrome |
| iPhone | Safari |

Công cụ theo kế hoạch: Word, Excel, công cụ chụp màn hình, mind map và công cụ theo dõi lỗi (tên XYZ trong tài liệu chưa được xác định cụ thể). Danh sách môi trường là kế hoạch, không phải xác nhận đã chạy trên mọi thiết bị.

## 5. Quy trình kiểm thử (STLC)

1. Phân tích yêu cầu từ FRS.
2. Lập kế hoạch kiểm thử và xác định phạm vi.
3. Thiết kế Test Scenarios, Test Cases và RTM.
4. Thực hiện smoke test trước khi kiểm thử chi tiết theo kế hoạch.
5. Ghi nhận kết quả thực tế, đối chiếu với kết quả mong đợi.
6. Báo cáo lỗi, xác minh khả năng tái hiện; thực hiện retest và regression khi có bản sửa lỗi.
7. Tổng hợp kết quả và đánh giá các vấn đề còn tồn tại.

## 6. Kết quả kiểm thử

Số liệu thống kê trực tiếp từ các dòng có mã TC_ trong Test Execution Results:

| Chỉ số | Số lượng | Tỷ lệ trên tổng số |
|---|---:|---:|
| Tổng số test case | 514 | 100% |
| PASS | 458 | 89.11% |
| FAIL | 25 | 4.86% |
| Blocked | 31 | 6.03% |

Tỷ lệ đạt trên các ca có kết quả PASS hoặc FAIL (không tính Blocked): 94.82%.

### Chi tiết theo chức năng

| Chức năng | Tổng | PASS | FAIL | Blocked |
|---|---:|---:|---:|---:|
| Đăng ký | 27 | 21 | 6 | 0 |
| Đăng nhập | 23 | 18 | 4 | 1 |
| Đăng xuất | 11 | 9 | 2 | 0 |
| Quên mật khẩu | 25 | 9 | 1 | 15 |
| Tìm kiếm | 22 | 21 | 1 | 0 |
| So sánh sản phẩm | 24 | 24 | 0 | 0 |
| Trang chi tiết sản phẩm | 37 | 36 | 1 | 0 |
| Thêm vào giỏ hàng | 9 | 9 | 0 | 0 |
| Danh sách yêu thích | 19 | 19 | 0 | 0 |
| Giỏ hàng | 33 | 26 | 2 | 5 |
| Trang chủ | 10 | 10 | 0 | 0 |
| Thanh toán | 20 | 20 | 0 | 0 |
| Tài khoản của tôi | 9 | 9 | 0 | 0 |
| Thông tin tài khoản | 13 | 13 | 0 | 0 |
| Đổi mật khẩu | 13 | 13 | 0 | 0 |
| Sổ địa chỉ | 21 | 21 | 0 | 0 |
| Lịch sử đơn hàng | 12 | 12 | 0 | 0 |
| Thông tin đơn hàng | 8 | 8 | 0 | 0 |
| Trả hàng sản phẩm | 11 | 10 | 1 | 0 |
| Tải xuống | 13 | 11 | 0 | 2 |
| Điểm thưởng | 10 | 9 | 0 | 1 |
| Trả hàng | 17 | 17 | 0 | 0 |
| Giao dịch | 11 | 11 | 0 | 0 |
| Thanh toán định kỳ | 9 | 8 | 0 | 1 |
| Tiếp thị liên kết | 29 | 27 | 2 | 0 |
| Bản tin | 13 | 13 | 0 | 0 |
| Liên hệ | 13 | 12 | 1 | 0 |
| Phiếu quà tặng | 11 | 5 | 0 | 6 |
| Ưu đãi đặc biệt | 16 | 16 | 0 | 0 |
| Tùy chọn Header Menu Footer | 22 | 18 | 4 | 0 |
| Tiền tệ | 3 | 3 | 0 | 0 |
| **Tổng** | **514** | **458** | **25** | **31** |

## 7. Tổng hợp lỗi

| Mức độ nghiêm trọng | Số lỗi |
|---|---:|
| Critical | 4 |
| Major | 7 |
| Minor | 12 |
| **Tổng** | **23** |

| Độ ưu tiên | Số lỗi |
|---|---:|
| P0 – Cao | 5 |
| P1 – Trung bình | 13 |
| P2 – Thấp | 5 |

### Lỗi Critical được ghi nhận

- **OPENCART-BUG-7:** Người dùng bị đăng xuất khi nhấp vào nút Back của trình duyệt
- **OPENCART-BUG-17:** Người dùng có thể nhập ngày trong tương lai vào trường ‘Order Date’ khi trả hàng
- **OPENCART-BUG-19:** Người dùng thông thường chưa đăng ký tài khoản Affiliate vẫn có thể đăng nhập từ mục ‘Affiliate Login’
- **OPENCART-BUG-20:** Không hiển thị các tùy chọn trong danh sách thả xuống ‘Select’ của trang hiển thị sản phẩm ‘Canon EOS 5D’

## 8. Đánh giá và hạn chế

- Test Scenarios dự kiến 31 kịch bản với tổng 516 test case; riêng Wish List ghi 21 nhưng hai workbook chi tiết chỉ có 19 dòng mã TC_. Cần đối chiếu và đồng bộ số lượng.
- RTM mới truy vết TS_001 và TS_002 (50 test case), chưa bao phủ toàn bộ bộ kiểm thử.
- Test Plan còn các trường lịch trình và phê duyệt dạng mẫu; chưa có căn cứ xác nhận đã phê duyệt.
- Bug Report không có cột trạng thái xử lý lỗi; chưa thể xác nhận các lỗi đã được sửa hay đóng.
- Cần kiểm thử lại các ca FAIL và xử lý điều kiện gây Blocked trước khi kết luận chất lượng phát hành.
- Kết quả trên phản ánh tài liệu được cung cấp, không phải kết quả kiểm thử mới trên website hiện tại. Chưa có báo cáo tổng kết độc lập hoặc bằng chứng xác nhận mọi môi trường đã được kiểm thử.

## 9. Kỹ năng thể hiện qua bộ tài liệu

- Phân tích yêu cầu chức năng và lập kế hoạch kiểm thử.
- Thiết kế kịch bản, ca kiểm thử và dữ liệu kiểm thử.
- Ghi nhận kết quả, phân loại lỗi theo Severity và Priority.
- Truy vết yêu cầu và tổng hợp số liệu kiểm thử.

## 10. Hướng dẫn xem dự án

Đọc FRS và Test Plan trước, sau đó xem Test Scenarios, Test Cases, RTM, Test Execution Results và Bug Report. Đặt README.md cùng thư mục với bảy tài liệu để các liên kết tương đối hoạt động. Trước khi công khai repository, cần rà soát và thay thế email, mật khẩu mẫu và dữ liệu cá nhân trong các file kiểm thử.
