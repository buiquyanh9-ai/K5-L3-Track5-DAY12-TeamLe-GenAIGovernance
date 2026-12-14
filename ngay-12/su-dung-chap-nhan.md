# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung chương trình CASE12 đã công bố trên website thuộc lớp CONG_KHAI, nằm trong mức cao nhất CONG_KHAI được duyệt của CC1. |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là tài sản trí tuệ và bí mật kinh doanh thuộc lớp MAT, vượt trần CONG_KHAI của CC1; CC1 không có hợp đồng và có thể dùng nội dung để huấn luyện mô hình công cộng. |
| S3 | MAT | CO_DIEU_KIEN | Phiếu chứa họ tên và số điện thoại khách là dữ liệu cá nhân lớp MAT, vượt trần NOI_BO của CC2 và CC2 đặt máy chủ ở nước ngoài (liên quan chuyển dữ liệu ra nước ngoài theo Luật 91/2025/QH15); chỉ được dùng CC2 sau khi đã xóa hoặc ẩn danh toàn bộ thông tin định danh khách hàng để đưa về lớp NOI_BO, nếu giữ nguyên dữ liệu cá nhân thì cấm dùng CC2 và phải chuyển sang CC3 hoặc xin duyệt DPO. |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không chứa dữ liệu cá nhân thuộc lớp NOI_BO, nằm trong trần NOI_BO của CC2 (đã ký hợp đồng không dùng nội dung để huấn luyện và có thỏa thuận xử lý dữ liệu). |
| S5 | MAT | DUOC | Bảng doanh thu theo quận chưa công bố thuộc lớp MAT, khớp mức cao nhất MAT của CC3 (vận hành trên hạ tầng CaseCo tại Việt Nam, có nhật ký và phân quyền theo vai trò). |
| S6 | HAN_CHE | KHONG | Ảnh căn cước công dân và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm thuộc lớp HAN_CHE, vượt trần MAT của CC3 nên không được đưa vào trợ lý nội bộ. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ được nhập dữ liệu lớp CONG_KHAI (nội dung đã công bố chính thức trên website hoặc kênh truyền thông công khai của CaseCo) vào chatbot công cộng (CC1); cấm tuyệt đối dán dữ liệu thuộc lớp NOI_BO, MAT hoặc HAN_CHE (bao gồm mã nguồn, tài liệu nội bộ, số liệu kinh doanh chưa công bố và mọi dữ liệu cá nhân của khách hàng, tài xế, nhân viên) vào chatbot công cộng.
