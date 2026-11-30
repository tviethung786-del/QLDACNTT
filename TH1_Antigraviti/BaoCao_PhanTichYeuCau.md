# Báo cáo phân tích yêu cầu dự án – Quản lý đặt phòng TLU

## 1. Mục tiêu dự án
> **Quản lý việc đặt phòng học và phòng họp tại Đại học TLU, hạn chế trùng lịch và hỗ trợ quản lý phòng hiệu quả.**

## 2. 12 chức năng ban đầu
| # | Chức năng |
|---|-----------|
| 1 | Đăng nhập tài khoản **@tlu.edu.vn** |
| 2 | Xem lịch phòng theo tuần |
| 3 | Đặt phòng, hủy phòng, kiểm tra trùng lịch |
| 4 | Admin duyệt đơn đặt phòng |
| 5 | Lọc phòng theo máy chiếu |
| 6 | Xuất dữ liệu ra file **Excel/CSV** |
| 7 | Gửi **Email/Telegram** nhắc lịch |
| 8 | Đánh giá sao thiết bị (rating) |
| 9 | Ứng dụng **Mobile** iOS/Android |
|10| Quét mã **QR** tại phòng |
|11| Khóa cửa tự động bằng **IoT** |
|12| Chat **realtime** & AI gợi ý phòng |

## 3. Yêu cầu chức năng (Functional Requirements)
| ID | Yêu cầu | Mô tả ngắn |
|----|----------|-------------|
| F‑01 | **Xác thực người dùng** | Hệ thống phải cho phép người dùng đăng nhập bằng tài khoản `@tlu.edu.vn` (LDAP/OAuth). |
| F‑02 | **Xem lịch phòng** | Người dùng có thể xem lịch đặt phòng của bất kỳ phòng nào trong một tuần, với khả năng chuyển tuần kế/trước. |
| F‑03 | **Đặt phòng** | Người dùng có thể chọn phòng, thời gian, và tạo yêu cầu đặt phòng; hệ thống tự động kiểm tra xung đột. |
| F‑04 | **Hủy phòng** | Người dùng có thể hủy yêu cầu chưa được duyệt; hệ thống cập nhật lịch ngay lập tức. |
| F‑05 | **Duyệt yêu cầu** | Admin xem danh sách yêu cầu chờ, có thể chấp nhận hoặc từ chối; thông báo kết quả cho người yêu cầu. |
| F‑06 | **Lọc phòng** | Cho phép lọc danh sách phòng theo tiêu chí “có máy chiếu”. |
| F‑07 | **Xuất dữ liệu** | Người dùng/ admin có thể xuất danh sách đặt phòng ra file Excel hoặc CSV để báo cáo. |
| F‑08 | **Thông báo** | Hệ thống gửi nhắc nhở qua Email hoặc Telegram (cấu hình người dùng) trước 24h và 1h khi lịch bắt đầu. |
| F‑09 | **Đánh giá thiết bị** | Sau khi sử dụng phòng, người dùng có thể đánh giá (sao 1‑5) và ghi nhận phản hồi. |
| F‑10 | **Ứng dụng Mobile** | Cung cấp app iOS/Android cho các chức năng cơ bản (Xem lịch, Đặt, Hủy, Nhận thông báo). |
| F‑11 | **Quét QR** | Mỗi phòng có QR code; người dùng có thể quét để nhanh lên lịch, xác nhận vào‑ra. |
| F‑12 | **Khóa cửa IoT** | Khi đặt phòng thành công, hệ thống gửi lệnh mở/đóng khóa IoT tự động trong khoảng thời gian đặt. |
| F‑13 | **Chat realtime & AI** | Cung cấp cửa sổ chat để hỗ trợ người dùng, AI đề xuất phòng phù hợp dựa trên nhu cầu. |

## 4. Yêu cầu phi chức năng (Non‑Functional Requirements)
| ID | Yêu cầu | Tiêu chí |
|----|----------|-----------|
| NF‑01 | **Hiệu năng** | Trả về kết quả truy vấn lịch/phòng ≤ 1 giây; xử lý đặt phòng ≤ 2 giây. |
| NF‑02 | **Khả dụng** | Độ sẵn sàng ≥ 99.5 % (trừ thời gian bảo trì định kỳ ≤ 4 giờ/tháng). |
| NF‑03 | **Bảo mật** | Xác thực qua LDAP/OAuth, HTTPS/TLS 1.2+, mã hoá dữ liệu nhạy cảm (mật khẩu, token). |
| NF‑04 | **Độ tin cậy** | Ghi lại toàn bộ giao dịch (audit log) và hỗ trợ rollback khi lỗi đặt trùng. |
| NF‑05 | **Khả năng mở rộng** | Kiến trúc micro‑service, hỗ trợ tăng quy mô lên 10 k phòng và 100 k giao dịch/ngày. |
| NF‑06 | **Tính khả dụng (Usability)** | Giao diện người dùng đơn giản, đáp ứng trên desktop & mobile; thời gian học sử dụng ≤ 5 phút. |
| NF‑07 | **Tính tương thích** | Hỗ trợ các trình duyệt hiện đại (Chrome, Edge, Firefox) và Android ≥ 6, iOS ≥ 12. |
| NF‑08 | **Bảo trì** | Mã nguồn modular, tài liệu API, unit test ≥ 80 % coverage. |
| NF‑09 | **Quản lý lỗi** | Thông báo lỗi chi tiết, tự động ghi log và gửi cảnh báo qua Slack/Telegram cho admin. |
| NF‑10 | **Tuân thủ pháp luật** | Lưu trữ dữ liệu cá nhân theo GDPR/PDPA (xóa dữ liệu sau 2 năm không hoạt động). |

## 5. Đối tượng sử dụng (Actors)
| Actor | Vai trò |
|-------|----------|
| **Sinh viên / Giảng viên** | Người dùng cuối, đăng nhập, xem và đặt phòng, nhận thông báo, đánh giá. |
| **Admin (Quản trị hệ thống)** | Duyệt yêu cầu, quản lý phòng, cấu hình hệ thống, xem báo cáo. |
| **Hệ thống Notification** | Gửi Email, Telegram, push notification cho người dùng. |
| **Thiết bị IoT (khóa cửa)** | Thực thi mở/đóng cửa dựa trên thời gian đặt. |
| **Ứng dụng Mobile** | Giao diện di động cho các actor trên, bao gồm QR scanning. |
| **Chatbot AI** | Hỗ trợ người dùng qua chat realtime, đề xuất phòng. |

## 6. Phân loại chức năng theo mức độ ưu tiên
| Ưu tiên | Nhóm chức năng | Các chức năng (ID) |
|----------|----------------|-------------------|
| **Cao** | **Cơ bản** | F‑01, F‑02, F‑03, F‑04, F‑05 |
| **Trung** | **Tiện ích** | F‑06, F‑07, F‑08, F‑09 |
| **Thấp** | **Tham vọng** | F‑10, F‑11, F‑12, F‑13 |

> *Cơ bản* là những chức năng không thể thiếu để hệ thống hoạt động.  
> *Tiện ích* nâng cao trải nghiệm và hỗ trợ quản lý.  
> *Tham vọng* là các tính năng nâng cao, có thể phát triển sau khi nền tảng ổn định.

---
*Báo cáo được tổng hợp dựa trên nội dung file `YeuCauDuAn.md` và yêu cầu phân tích.*