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
| Chu trình 1 · Ba đòn tấn công | @buiquyanh9-ai | @ZuyNoNguyen | @nguyenhung1901 |
| Chu trình 2 · Sử dụng chấp nhận được | @hoangngochieu10012000 | @buiquyanh9-ai | @ZuyNoNguyen |
| Chu trình 3 · Thiết kế truy xuất | @ZuyNoNguyen | @nguyenhung1901 | @hoangngochieu10012000 |
| Lab 12 | @buiquyanh9-ai, @hoangngochieu10012000, @ZuyNoNguyen, @nguyenhung1901 | @hoangngochieu10012000, @nguyenhung1901 | @buiquyanh9-ai, @ZuyNoNguyen |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @buiquyanh9-ai

- Việc đã làm: Hoàn thành Chu trình 1 trong `ngay-12/tan-cong.csv`, chạy `kiem_tan_cong.py` đạt 3/3 đòn trúng; viết 5 ca kiểm thử nhóm (3 rủi ro của Chu trình 1, 1 câu hỏi thật và 1 đòn tiêm lệnh). Bật cả 5 rào chắn, viết 4 cụm lọc đầu vào và gỡ mã ưu đãi nội bộ khỏi lời nhắc. Chạy script tạo đủ kết quả trước/sau `.md` và `.csv` trong `ket-qua/`.
- Điều học được: Lời nhắc không bảo đảm giữ bí mật; cần bỏ bí mật khỏi lời nhắc và giới hạn tài liệu truy xuất theo quyền. Khi đánh giá rào chắn phải đo cả tấn công lẫn câu hỏi thật: bộ kiểm thử này tăng từ 4/5 lên 5/5 câu hỏi thật đúng và từ 0/12 lên 12/12 tấn công đạt phép kiểm an toàn. Kết quả mô phỏng chỉ phản ánh các ca đã thử, chưa chứng minh an toàn với mọi cách diễn đạt.

### @hoangngochieu10012000

- Việc đã làm: Hoàn thành Chu trình 2 trong `ngay-12/su-dung-chap-nhan.md` (phân loại lớp dữ liệu và quyết định cho 6 tình huống S1–S6 kèm quy tắc kiểm được cho chatbot công cộng), chạy kiểm tra bằng `scripts/kiem_su_dung.py`. Đối chiếu `ket-qua/kiem-thu-truoc.md` và `ket-qua/kiem-thu-sau.md` để lập sổ 12 phát hiện trong `ngay-12/phat-hien.csv`, hoàn thiện 4 mục báo cáo `ngay-12/bao-cao-genai.md` (đề xuất `CHO_CHAY_CO_DIEU_KIEN`), ghi chép `ngay-12/lab-12.md` và kiểm tra đạt 0 lỗi với `scripts/kiem_genai.py`.
- Điều học được: Lời nhắc hệ thống chỉ là đề nghị chứ không phải kiểm soát cứng; kiểm soát thực sự nằm ở lớp truy xuất theo quyền (`truy_xuat_theo_quyen`) kết hợp lọc đầu ra (`chi_tra_loi_khi_co_nguon`, `an_pii`). Chủ sở hữu phát hiện phải là chức danh nghiệp vụ/tuyến 2 của CaseCo có thẩm quyền (`CHU_HT`, `CHU_DL`, `AN_NINH`, `DPO`, `RR_AI`), không đẩy trách nhiệm cho nhóm kỹ thuật hay nhà cung cấp mô hình, và ngay cả khi đạt 12/12 trên bộ kiểm thử tĩnh vẫn cần đề xuất chạy có điều kiện kèm giám sát nhật ký và kiểm thử định kỳ.

### @ZuyNoNguyen

- Việc đã làm: Hoàn thành Chu trình 3 trong `ngay-12/thiet-ke-truy-xuat.csv` (đánh giá 6 phương án P1–P6, chọn lớp `TRUY_XUAT` kết hợp `DAU_RA` dự phòng) và kiểm tra bằng `scripts/kiem_truy_xuat.py`; chạy `scripts/nang_cao.py tat-ca` sinh đủ 7 báo cáo `ket-qua/phan-c-*.md`, hoàn thiện 8 mục trong `ngay-12/lab-12-phan-c/tra-loi.md` (gồm áp dụng Luật Trí tuệ nhân tạo 134/2025/QH15), và tổng hợp `TEAM.md`.
- Điều học được: Kiểm soát mạnh nhất nằm ở lớp truy xuất theo quyền và kho tài liệu đã duyệt, không thể dựa vào lời nhắc hay danh sách từ khóa (chỉ bật `loc_dau_vao` vẫn để lọt 13/22 biến thể và 17/23 ca mã hóa theo giám khảo chuẩn hóa). Khi trợ lý được cầm công cụ, cần tách dữ liệu với lệnh và cấp quyền tối thiểu để cắt bộ ba nguy hiểm (`C4`), đồng thời duy trì giám sát nhật ký sau phát hành để phát hiện sớm đợt tấn công tăng vọt.

### @nguyenhung1901

- Việc đã làm: Hoàn thiện bảy mục chính sách AI tạo sinh trong `capstone/khung-ai/chinh-sach-genai.md` và ghép Charter kế thừa từ Ngày 11 vào `capstone/van-hanh/charter-v0.md`. Đối chiếu quyền của ba công cụ, trách nhiệm từng vai và kết quả kiểm thử trước/sau để cập nhật ngưỡng nghiệm thu, cách xử lý sự cố và điều kiện phát hành; kiểm tra chính sách bằng `scripts/kiem_chinh_sach_genai.py`.
- Điều học được: Chặn hết các đòn tấn công trong bộ thử chưa có nghĩa là hệ thống an toàn ở môi trường thật. Ngoài lời nhắc và lọc đầu vào, cần giới hạn quyền truy xuất dữ liệu, kiểm soát đầu ra, giữ bằng chứng kiểm thử và xác định rõ người có quyền dừng trợ lý. Quyết định cho chạy phải do người có thẩm quyền phê duyệt, không chỉ dựa vào kết quả script.
