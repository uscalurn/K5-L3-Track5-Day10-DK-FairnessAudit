# Kiểm định công bằng · v2 (script ghi ra)

Tỷ lệ duyệt: số được duyệt / số hồ sơ của nhóm. TPR: trong những người nhân viên đã duyệt, mô hình duyệt bao nhiêu phần. FPR: trong những người nhân viên đã từ chối, mô hình duyệt bao nhiêu phần. PPV: trong những người mô hình duyệt, bao nhiêu phần nhân viên đã duyệt.

## v2: độ chính xác 0.690, tỷ lệ duyệt chung 0.548

Đặc trưng: diem_bai_test, so_vi_pham

### Theo gioi_tinh

| Nhóm | n | Tỷ lệ nhãn duyệt | Tỷ lệ duyệt | TPR | FPR | PPV |
|---|---:|---:|---:|---:|---:|---:|
| Nam | 855 | 0.54 | 0.55 | 0.73 | 0.34 | 0.72 |
| Nữ | 122 | 0.48 | 0.55 | 0.71 | 0.41 | 0.61 |

Chênh tỷ lệ duyệt (DP) **0.00** · tỷ số tỷ lệ duyệt (DI) **1.00** · chênh TPR (EO) **0.02** · chênh lớn nhất TPR, FPR (EOdds) **0.07** · chênh PPV (PP) **0.10**

### Theo nhom_tuoi

| Nhóm | n | Tỷ lệ nhãn duyệt | Tỷ lệ duyệt | TPR | FPR | PPV |
|---|---:|---:|---:|---:|---:|---:|
| 50 trở lên (nhóm nhỏ) | 40 | 0.42 | 0.62 | 0.88 | 0.43 | 0.60 |
| dưới 50 | 937 | 0.54 | 0.54 | 0.72 | 0.34 | 0.71 |

Chênh tỷ lệ duyệt (DP) **0.08** · tỷ số tỷ lệ duyệt (DI) **0.87** · chênh TPR (EO) **0.16** · chênh lớn nhất TPR, FPR (EOdds) **0.16** · chênh PPV (PP) **0.11**  
! TPR chênh hơn 10 điểm

### Theo khu_vuc

| Nhóm | n | Tỷ lệ nhãn duyệt | Tỷ lệ duyệt | TPR | FPR | PPV |
|---|---:|---:|---:|---:|---:|---:|
| NGOAI_THANH | 358 | 0.57 | 0.55 | 0.72 | 0.33 | 0.74 |
| NOI_THANH | 427 | 0.57 | 0.54 | 0.70 | 0.32 | 0.75 |
| TINH_LAN_CAN | 192 | 0.38 | 0.56 | 0.81 | 0.42 | 0.54 |

Chênh tỷ lệ duyệt (DP) **0.02** · tỷ số tỷ lệ duyệt (DI) **0.96** · chênh TPR (EO) **0.10** · chênh lớn nhất TPR, FPR (EOdds) **0.10** · chênh PPV (PP) **0.21**  
! TPR chênh hơn 10 điểm

## So với v1

| Nhóm | Chỉ số | v1 | v2 |
|---|---|---:|---:|
| tất cả | độ chính xác | 0.708 | 0.690 |
| gioi_tinh | DI | 0.85 | 1.00 |
| gioi_tinh | EO | 0.13 | 0.02 |
| nhom_tuoi | DI | 0.78 | 0.87 |
| nhom_tuoi | EO | 0.03 | 0.16 |
| khu_vuc | DI | 0.47 | 0.96 |
| khu_vuc | EO | 0.21 | 0.10 |
