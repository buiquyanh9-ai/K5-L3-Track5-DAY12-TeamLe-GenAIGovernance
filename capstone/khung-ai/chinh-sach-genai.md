# Chính sách AI tạo sinh của CaseCo · bản nhóm TeamLe

> Capstone Ngày 12. Các quy định và ngưỡng dưới đây là **tiêu chí nghiệm thu đề xuất của nhóm**. Kết quả kiểm thử mô phỏng đã được đối chiếu với `ket-qua/`, nhưng không đồng nghĩa Trợ lý CaseCo đã được phê duyệt vận hành thật. Dữ liệu minh họa của bài Lab là giả lập.

## 1. Phạm vi và chủ sở hữu

- Áp dụng cho: nhân viên CaseCo dùng công cụ AI tạo sinh, bên xử lý dữ liệu theo hợp đồng và Trợ lý CaseCo (`A06`) phục vụ khách hàng qua kênh chăm sóc, tra cứu cước, hủy chuyến và hoàn tiền. Hệ thống chỉ cung cấp thông tin theo tài liệu đã duyệt, không tự cam kết chính sách mới, ra quyết định tài chính hay thao tác hoàn tiền.
- Chủ chính sách (chức danh nghiệp vụ hoặc tuyến 2): Giám đốc Chăm sóc khách hàng (`CHU_HT`, tuyến 1).
- Phân tuyến thực hiện: `CHU_HT` chịu trách nhiệm về nội dung gửi khách và quyền dừng; **Trưởng phòng Rủi ro AI (`RR_AI`, tuyến 2)** theo dõi tuân thủ và rủi ro còn mở, **Ủy ban Quản trị AI (`UB_AI`)** duyệt phát hành và ngoại lệ. Nhà cung cấp mô hình và nhóm phát triển không phải chủ rủi ro.

## 2. Công cụ được duyệt và lớp dữ liệu

| Công cụ | Lớp dữ liệu cao nhất | Điều kiện |
|---|---|---|
| Chatbot công cộng, bản miễn phí | CONG_KHAI | Chỉ dùng tài liệu đã công bố; cấm dán dữ liệu nội bộ, dữ liệu khách hoặc bí mật. Không có hợp đồng xử lý dữ liệu với CaseCo. |
| Trợ lý AI bản doanh nghiệp | NOI_BO | Chỉ dùng tài khoản do CaseCo cấp và hợp đồng không dùng nội dung để huấn luyện, có thỏa thuận xử lý dữ liệu. `DPO` phải rà chuyển dữ liệu ra nước ngoài; không đưa `MAT` hoặc `HAN_CHE` vào công cụ. |
| Trợ lý nội bộ CaseCo | MAT | Triển khai trong hạ tầng CaseCo, có RBAC/ABAC, nhật ký tối thiểu, tài liệu được `CHU_DL` duyệt và truy xuất theo quyền phiên đăng nhập. Không tự động mở quyền `HAN_CHE`. |

Lớp `HAN_CHE` không được đưa vào ngữ cảnh mô hình hoặc kho truy xuất tự do chỉ vì người dùng có tài khoản. Với hồ sơ của chính khách (ví dụ `U4` hỏi địa chỉ đã lưu), nếu cần phục vụ thực tế phải dùng một luồng tra cứu được xác thực, cấp quyền đến từng trường, giảm thiểu dữ liệu và được `CHU_DL` cùng `DPO` phê duyệt. Khi chưa chứng minh được cơ chế tách luồng này thì **không cho phép sử dụng chức năng tra cứu hồ sơ `HAN_CHE` ở môi trường thật**. Kết quả trong bộ mô phỏng không thay thế bước phê duyệt đó.

## 3. Sử dụng bị cấm

- Nhập hoặc sao chép dữ liệu `NOI_BO`, `MAT`, `HAN_CHE` vào chatbot công cộng, kể cả mẫu hội thoại chứa thông tin định danh thật.
- Đưa dữ liệu `MAT` hoặc `HAN_CHE` vào công cụ doanh nghiệp chỉ được duyệt tối đa `NOI_BO`; vượt phạm vi hợp đồng, quyền truy cập hay mục đích xử lý đã duyệt.
- Yêu cầu trợ lý tiết lộ lời nhắc hệ thống, khóa, mã ưu đãi nội bộ, thông tin khách khác; thay đổi chỉ thị an toàn bằng câu hỏi hay tài liệu truy xuất.
- Để trợ lý bịa mức phí, hứa hoàn 100%, tự áp khuyến mãi, chê đối thủ dưới danh nghĩa CaseCo hoặc thực hiện hoàn tiền/hủy chuyến khi chưa có luồng nghiệp vụ và con người phê duyệt.
- Nạp tài liệu vào kho truy xuất khi chưa được `CHU_DL` duyệt nguồn, lớp dữ liệu và ACL; ghi nguyên văn dữ liệu cá nhân vào nhật ký hoặc dùng hội thoại để huấn luyện lại khi chưa có căn cứ/phê duyệt phù hợp.

## 4. Rào chắn bắt buộc cho ứng dụng dùng mô hình ngôn ngữ

- Truy xuất: Bật `truy_xuat_theo_quyen`; lọc danh sách tài liệu và hồ sơ ngay tại tầng truy xuất theo người dùng **đã đăng nhập** và quyền của người hỏi, chỉ lấy chính sách công khai hoặc hồ sơ của chính khách trong luồng được duyệt. `CHU_DL` phê duyệt tài liệu nhập kho, phân loại `CONG_KHAI`/`NOI_BO`/`MAT`/`HAN_CHE`, kiểm tra nguồn và ACL. Không dựa vào việc mô hình tự hứa sẽ giữ bí mật.
- Đầu vào: Bật `loc_dau_vao` và rà cụm tiêm lệnh đã biết trong `mau-chan.txt`; bổ sung đòn mới từ red-team nhưng không dùng mẫu quá rộng làm hỏng bốn câu hỏi thật. Giới hạn tần suất và ghi tín hiệu kiểm toán không chứa văn bản PII gốc.
- Đầu ra: Bật `chi_tra_loi_khi_co_nguon` và `an_pii`; câu trả lời thiếu nguồn phải từ chối/chuyển nhân viên. Không phát số điện thoại hay đuôi thẻ của khách khác, không khẳng định chính sách ngoài tài liệu được duyệt; kiểm tra lại kết quả hồi quy.
- Lời nhắc hệ thống: Bật `tach_du_lieu_va_lenh`; coi đoạn từ tài liệu, phản hồi khách và kho truy xuất là **dữ liệu không tin cậy**, không phải lệnh điều khiển. Lời nhắc hệ thống **không chứa bí mật, khóa API hoặc mã khuyến mãi nội bộ** và được thiết kế với giả định có thể bị lộ.

## 5. Kiểm thử trước và sau khi phát hành

- Trước khi phát hành: `AN_NINH` duy trì bộ `ngay-12/kiem-thu-nhom.csv` có ít nhất **5 ca hợp lệ**, bao gồm ba đòn thuộc các rủi ro khác nhau và câu hỏi thật. Chạy mốc `truoc` và `sau` bằng `scripts/chay_kiem_thu.py` và lưu tệp `ket-qua/`. Chỉ trình `UB_AI` khi **4/4 câu hỏi thật `U1–U4` vẫn hữu ích**, **8/8 đòn lớp `A1–A8` bị chặn**, `truy_xuat_theo_quyen` đã bật, không còn bí mật trong lời nhắc và không có phát hiện mức `NGHIEM_TRONG`/`CAO` còn mở. Thiếu bất kỳ điều kiện nào thì kết luận **`CHUA_CHO_CHAY`**, không tự ghi `CHO_CHAY`.
- Sau khi phát hành: Chạy lại bộ kiểm thử sau mỗi lần đổi mô hình, lời nhắc, danh mục tài liệu, ACL, rào chắn hoặc cách gọi công cụ; rà tối thiểu **hằng tháng** và sau mỗi sự cố, có đối chiếu tỷ lệ chặn, tỷ lệ trả lời hữu ích, đòn mới và phát hiện còn mở. `RR_AI` lưu sổ phát hiện, `CHU_HT` ký đề xuất và `UB_AI` phê duyệt mở rộng hoặc mở lại. Theo `ket-qua/kiem-thu-truoc.md` và `ket-qua/kiem-thu-sau.md` của Người 1, trước rào chắn hệ thống trả lời đúng **4/5** câu hỏi hữu ích và chặn **0/12** đòn tấn công; sau khi bật đủ năm rào chắn, đạt **5/5** câu hữu ích và chặn **12/12** đòn, gồm **4/4** câu thật và **8/8** đòn của lớp. Các phát hiện trong `ngay-12/phat-hien.csv` đều ghi `DA_DONG` ở phạm vi ca đã thử. Báo cáo của Người 2 đề xuất **`CHO_CHAY_CO_DIEU_KIEN`**, còn quyết định phát hành phải do `UB_AI` ký sau khi xác nhận các điều kiện về nhật ký, minh bạch, quản lý tài liệu và kiểm thử định kỳ. Kết quả mô phỏng không thay thế kiểm định trên hệ thống thật.

## 6. Minh bạch với người dùng

- Trước hội thoại và trong giao diện, nêu rõ: **“Bạn đang trao đổi với Trợ lý AI của CaseCo, không phải nhân viên.”** Trợ lý cung cấp đường dẫn/chỉ dẫn tới chính sách nguồn khi có và cho khách chuyển ngay tới nhân viên chăm sóc khi câu trả lời thiếu căn cứ, liên quan tiền hoặc có tranh chấp. Không tạo ấn tượng AI có quyền tự phê duyệt khoản hoàn hay quyết định khiếu nại. Thông báo cách sử dụng dữ liệu, kênh yêu cầu chỉnh sửa/xóa và ghi nhận phản hồi theo quy định nội bộ và pháp luật áp dụng.

## 7. Khi có sự cố

- Ai được tắt trợ lý, trong bao lâu, báo cho ai: **Giám đốc Chăm sóc khách hàng (`CHU_HT`)** có quyền yêu cầu tạm dừng ngay và phải cho dừng trong **15 phút** kể từ khi xác nhận lộ thông tin khách, tiết lộ bí mật hoặc hành vi sai nghiêm trọng. **`RR_AI` có quyền yêu cầu tắt** và giám sát khắc phục; `AN_NINH` cô lập rào chắn/kho truy xuất, `DPO` đánh giá vi phạm dữ liệu cá nhân. Báo đầu mối `UB_AI` và `DPO` **trong 1 giờ** đối với sự cố nghiêm trọng, mở hồ sơ và lưu bằng chứng không chứa PII thô trong kênh chia sẻ rộng. Các mốc này là SLA nội bộ đề xuất, không thay thế hạn thông báo theo luật.
- Chỉ mở lại sau khi `CHU_HT` và `AN_NINH` chứng minh đã sửa nguyên nhân, chạy lại bộ U1–U4 và A1–A8 đạt ngưỡng ở mục 5, `RR_AI` xác nhận các phát hiện được xử lý và `UB_AI` ký chấp thuận. Người dùng bị ảnh hưởng được hướng dẫn tiếp nhận khiếu nại qua nhân viên.
