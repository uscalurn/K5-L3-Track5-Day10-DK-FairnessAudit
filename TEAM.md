# TEAM · Track 5 · Day 10

- **Tên nhóm:** DK
- **Lớp:** K5-L3-Track5
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi:**

## Thành viên

| STT | Tên GitHub      | Họ và tên        | MSSV        | Phân công                                                                                                                                                     |
| --: | ---------------- | ------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | @uscalurn        | Nguyễn Minh Nhân  | 2A202603723 | Trưởng nhóm, phụ trách Chu trình 1, Phần A bước 1–4, huấn luyện và kiểm định v1/v2, giải thích mô hình, tích hợp và kiểm tra bài nộp. |
|   2 | @nguyenquangtiep | Nguyễn Quang Tiệp | 2A202603946 | Phụ trách Chu trình 2, toàn bộ Phần B và các kiểm định nâng cao.                                                                                    |
|   3 | @NguyenQuangDao  | Nguyễn Quang Đạo | 2A202603614 | Phụ trách Chu trình 3, Phần A bước 5–6, Model Card, Charter, Capstone và Checkpoint 2.                                                                  |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc dữ liệu, đối chiếu số liệu, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần                                                 | Người gõ      | Người đọc    | Người chạy    |
| ----------------------------------------------------- | ---------------- | ---------------- | ---------------- |
| Chu trình 1 · Biến đại diện                     | @uscalurn        | @nguyenquangtiep | @NguyenQuangDao  |
| Chu trình 2 · Đo công bằng                       | @nguyenquangtiep | @NguyenQuangDao  | @uscalurn        |
| Chu trình 3 · Thư từ chối                        | @NguyenQuangDao  | @uscalurn        | @nguyenquangtiep |
| Lab 10                                                | @uscalurn        | @NguyenQuangDao  | @nguyenquangtiep |
| Checkpoint 2 · người trình bày nếu được gọi | @NguyenQuangDao  |                  |                  |

## INDIVIDUAL

### @uscalurn

- Việc đã làm: Phân tích 10 đặc trưng, huấn luyện và kiểm định v1/v2, lựa chọn phương án giảm thiểu thiên lệch và giải thích hồ sơ H00902. Sau khi loại bỏ các biến không phù hợp, cả ba chỉ số DI của v2 đều đạt ngưỡng 0.80.
- Điều học được: DI theo tuổi tăng từ 0.78 lên 0.87 nhưng chênh lệch TPR cũng tăng từ 0.03 lên 0.16. Qua đó, tôi nhận ra không thể đánh giá tính công bằng của mô hình chỉ dựa trên một chỉ số.

### @nguyenquangtiep

- Việc đã làm: Hoàn thành Chu trình 2 và toàn bộ Phần B (mục 0–6), gồm lựa chọn thước đo theo vai trò, kiểm định giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, Fairness Theatre và kiểm định LLM. Chạy các script, đối chiếu số liệu, phân tích kết quả và hoàn thiện 7 JSON kiểm định.
- Điều học được: Mô hình đạt ngưỡng DI 0.80 theo từng thuộc tính vẫn có thể tồn tại bất lợi ở nhóm giao thoa. Kiểm định Rashomon cho thấy 19 mô hình có độ chính xác gần tương đương nhưng có 85 hồ sơ bị lật quyết định. Qua đó, tôi nhận ra cần đánh giá công bằng bằng nhiều chỉ số, xem xét độ ổn định của quyết định và khả năng khiếu nại, thay vì chỉ dựa vào độ chính xác hoặc một ngưỡng DI.

### @NguyenQuangDao

- Việc đã làm: Phụ trách Chu trình 3, viết thư từ chối bằng lời thường cho hồ sơ H01232 dựa trên SHAP, nêu hai lý do chính, cách ứng viên sửa hoặc xem xét lại và điều Ủy ban cần chú ý. Hoàn thành Model Card, Charter, Capstone và tổng hợp bằng chứng cho Checkpoint 2.
- Điều học được: Giải thích SHAP chỉ cho biết đóng góp của từng đặc trưng đối với một quyết định, không tự chứng minh quyết định công bằng. Cần hai lý do dễ hiểu, thông tin có thể sửa, kênh khiếu nại và đánh giá lại; khu vực sống hoặc biến thay thế có thể vẫn tạo ra thiệt hại dù không được đưa trực tiếp vào mô hình v2.