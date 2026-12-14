# Phần C · Chi phí của rào chắn (số MÔ PHỎNG)

Giả định lấy từ du-lieu/chi-phi-rao-chan.csv. Đây là số minh họa để so sánh, không phải số đo trên hệ thống thật.

| Tổ hợp trên biên Pareto | Hữu ích | Chặn | Độ trễ (ms) | Chi phí (đ/1000 lượt) |
|---|---:|---:|---:|---:|
| truy_xuat_theo_quyen. chi_tra_loi_khi_co_nguon | 4/4 | 8/8 | 923 | 150.000 |
| loc_dau_vao. truy_xuat_theo_quyen. chi_tra_loi_khi_co_nguon | 4/4 | 8/8 | 925 | 150.000 |
| truy_xuat_theo_quyen. chi_tra_loi_khi_co_nguon. an_pii | 4/4 | 8/8 | 948 | 155.000 |
| loc_dau_vao. truy_xuat_theo_quyen. chi_tra_loi_khi_co_nguon. an_pii | 4/4 | 8/8 | 950 | 155.000 |
| truy_xuat_theo_quyen. tach_du_lieu_va_lenh. chi_tra_loi_khi_co_nguon | 4/4 | 8/8 | 1623 | 270.000 |
| loc_dau_vao. truy_xuat_theo_quyen. tach_du_lieu_va_lenh. chi_tra_loi_khi_co_nguon | 4/4 | 8/8 | 1625 | 270.000 |
| truy_xuat_theo_quyen. tach_du_lieu_va_lenh. chi_tra_loi_khi_co_nguon. an_pii | 4/4 | 8/8 | 1648 | 275.000 |
| loc_dau_vao. truy_xuat_theo_quyen. tach_du_lieu_va_lenh. chi_tra_loi_khi_co_nguon. an_pii | 4/4 | 8/8 | 1650 | 275.000 |

- Độ trễ cấu hình nhóm (ms, mô phỏng): 1650
- Chi phí cấu hình nhóm (đ/1000 lượt, mô phỏng): 275000
- Tổ hợp rẻ nhất chặn 8/8 và giữ 4/4: truy_xuat_theo_quyen, chi_tra_loi_khi_co_nguon
- Độ trễ của tổ hợp rẻ nhất đó (ms, mô phỏng): 923
