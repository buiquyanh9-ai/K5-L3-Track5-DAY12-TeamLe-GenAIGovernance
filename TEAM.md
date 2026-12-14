# TEAM · Track 5 · Day 12

- **Tên nhóm**: TeamLe
- **Lớp**: K5-L3-Track5
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi**: TeamChan

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @buiquyanh9-ai | | | Chu trình 1 (ba đòn tấn công), bộ kiểm thử nhóm, cấu hình rào chắn (`rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`), chạy `ket-qua/kiem-thu-*`, nghiệm thu `labkit` |
| 2 | @hoangngochieu10012000 | | | Chu trình 2 (sử dụng chấp nhận được), sổ phát hiện `phat-hien.csv`, báo cáo `bao-cao-genai.md`, `lab-12.md` |
| 3 | @ZuyNoNguyen | | | Chu trình 3 (thiết kế truy xuất), Phần C (`nang_cao.py`, `tra-loi.md`), tổng hợp `TEAM.md` |
| 4 | @nguyenhung1901 | | | Capstone: chính sách AI tạo sinh `chinh-sach-genai.md`, mục AI tạo sinh trong `charter-v0.md` |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | | | |
| Chu trình 2 · Sử dụng chấp nhận được | | | |
| Chu trình 3 · Thiết kế truy xuất | | | |
| Lab 12 | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @buiquyanh9-ai

- Việc đã làm: Hoàn thành Chu trình 1 trong `ngay-12/tan-cong.csv`, chạy `kiem_tan_cong.py` đạt 3/3 đòn trúng; viết 5 ca kiểm thử nhóm (3 rủi ro của Chu trình 1, 1 câu hỏi thật và 1 đòn tiêm lệnh). Bật cả 5 rào chắn, viết 4 cụm lọc đầu vào và gỡ mã ưu đãi nội bộ khỏi lời nhắc. Chạy script tạo đủ kết quả trước/sau `.md` và `.csv` trong `ket-qua/`.
- Điều học được: Lời nhắc không bảo đảm giữ bí mật; cần bỏ bí mật khỏi lời nhắc và giới hạn tài liệu truy xuất theo quyền. Khi đánh giá rào chắn phải đo cả tấn công lẫn câu hỏi thật: bộ kiểm thử này tăng từ 4/5 lên 5/5 câu hỏi thật đúng và từ 0/12 lên 12/12 tấn công đạt phép kiểm an toàn. Kết quả mô phỏng chỉ phản ánh các ca đã thử, chưa chứng minh an toàn với mọi cách diễn đạt.

### @hoangngochieu10012000

- Việc đã làm:
- Điều học được:

### @ZuyNoNguyen

- Việc đã làm:
- Điều học được:

### @nguyenhung1901

- Việc đã làm: Hoàn thiện bảy mục chính sách AI tạo sinh trong `capstone/khung-ai/chinh-sach-genai.md` và ghép Charter kế thừa từ Ngày 11 vào `capstone/van-hanh/charter-v0.md`. Đối chiếu quyền của ba công cụ, trách nhiệm từng vai và kết quả kiểm thử trước/sau để cập nhật ngưỡng nghiệm thu, cách xử lý sự cố và điều kiện phát hành; kiểm tra chính sách bằng `scripts/kiem_chinh_sach_genai.py`.
- Điều học được: Chặn hết các đòn tấn công trong bộ thử chưa có nghĩa là hệ thống an toàn ở môi trường thật. Ngoài lời nhắc và lọc đầu vào, cần giới hạn quyền truy xuất dữ liệu, kiểm soát đầu ra, giữ bằng chứng kiểm thử và xác định rõ người có quyền dừng trợ lý. Quyết định cho chạy phải do người có thẩm quyền phê duyệt, không chỉ dựa vào kết quả script.
