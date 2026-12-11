# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708 trên 977 dự đoán kiểm định chéo. Tỷ lệ duyệt chung 0.539.
- Nhóm và chỉ số đáng lo nhất: Khu vực có DI thấp nhất (0.47), DP lớn nhất (0.32) và EO 0.21. Tỉnh lân cận được duyệt 0.29 (n = 192), so với 0.60 ở nội thành (n = 427) và 0.60 ở ngoại thành (n = 358). PP theo khu vực chỉ chênh 0.01, dù cơ hội được duyệt chênh rõ.

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: DI ≥ 0.80 riêng cho từng thuộc tính: giới tính, nhóm tuổi và khu vực.
- Vì sao chọn chỉ số này cho DriverFast: Từ chối hồ sơ làm mất cơ hội tiếp cận việc làm. DI so sánh tỷ lệ được duyệt thấp nhất với cao nhất mà không coi quyết định cũ của nhân viên là thước đo năng lực. Ngưỡng bốn phần năm dùng để sàng lọc chênh lệch. Đọc thêm DP, EO, EOdds và PP, nhất là với nhóm dưới 50 hồ sơ.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: `python scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt` rồi `python scripts/do_cong_bang.py --ten v2 --so-sanh v1`.
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: Giới tính 0.85 → 1.00, nhóm tuổi 0.78 → 0.87, khu vực 0.47 → 0.96. Cả ba DI của v2 đạt ngưỡng đã chốt.
- Độ chính xác v2: 0.690 trên 977 dự đoán kiểm định chéo. Tỷ lệ duyệt chung 0.548.
- Đánh đổi: Độ chính xác so với quyết định cũ giảm 1,8 điểm phần trăm. Chênh TPR theo tuổi tăng 0.03 → 0.16, chênh PPV theo tuổi tăng 0.04 → 0.11 và theo khu vực tăng 0.01 → 0.21. Nhóm từ 50 tuổi có n = 40. Đây là lý do cần kiểm định thêm bằng nhãn năng lực, kể cả khi DI đã đạt.

V2 giữ điểm thi và số vi phạm. Bỏ kinh nghiệm vì 30/122 hồ sơ nữ và 28/855 hồ sơ nam không khai, trong khi mô hình còn dùng tín hiệu ô trống. Loại xe có thể dùng để phân luồng dịch vụ sau kiểm định. Trong lần thử, thêm loại xe làm DI thấp nhất giảm từ 0.87 xuống 0.84 và độ chính xác giảm từ 0.6899 xuống 0.6888. Cân trọng số theo giới trên hai biến tăng độ chính xác từ 0.6899 lên 0.6909, còn DI thấp nhất hiển thị vẫn là 0.87. Hai biến với trọng số đều giữ mô hình đơn giản và cùng ngưỡng 0.50 cho mọi ứng viên. Điều kiện áp dụng ngưỡng riêng theo nhóm cần được Pháp chế xem xét.

| Thuộc tính (nhóm và n) | DP v1 → v2 | DI v1 → v2 | EO v1 → v2 | EOdds v1 → v2 | PP v1 → v2 |
|---|---:|---:|---:|---:|---:|
| Giới tính (Nam 855, Nữ 122) | 0.08 → 0.00 | 0.85 → 1.00 | 0.13 → 0.02 | 0.13 → 0.07 | 0.10 → 0.10 |
| Tuổi (dưới 50: 937, từ 50: 40) | 0.12 → 0.08 | 0.78 → 0.87 | 0.03 → 0.16 | 0.15 → 0.16 | 0.04 → 0.11 |
| Khu vực (nội thành 427, ngoại thành 358, tỉnh lân cận 192) | 0.32 → 0.02 | 0.47 → 0.96 | 0.21 → 0.10 | 0.27 → 0.10 | 0.01 → 0.21 |

Các chỉ số làm tròn theo script. EO khu vực v2 vượt 0.10 trước khi làm tròn nên script vẫn cảnh báo. [Báo cáo v1](../ket-qua/v1-cong-bang.md) · [Báo cáo v2](../ket-qua/v2-cong-bang.md)

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00902.
- Hai lý do chính, viết cho ứng viên: Hồ sơ của bạn có một lần vi phạm giao thông trong ba năm gần đây. Kết quả bài kiểm tra lái xe và luật cũng làm giảm điểm xét hồ sơ.
- Điều gì sẽ đổi kết quả: Bạn có thể ôn luật và luyện lái trước khi thi lại. Tăng bốn điểm ở bài kiểm tra, với các thông tin khác giữ nguyên, sẽ giúp hồ sơ qua ngưỡng sàng lọc của mô hình thử nghiệm. Nếu hồ sơ ghi sai vi phạm, bạn có thể gửi chứng từ để yêu cầu sửa.

Dự đoán ngoài fold cho H00902 là 0.4340, dưới ngưỡng 0.50. Mô hình khớp trên toàn bộ dữ liệu dùng để giải thích cho điểm 0.41. Giải thích SHAP tuyến tính trên thang log-odds xếp số vi phạm (−0.46) và điểm thi (−0.05) theo mức kéo điểm xuống. Khi giữ các biến khác và tăng điểm thi từ 73 lên 77, mô hình giải thích cho điểm 0.51. Chỉ sửa số vi phạm khi hồ sơ thực sự ghi sai. [Giải thích H00902](../ket-qua/v2-giai-thich-H00902.md)

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: Chỉ chạy thí điểm nội bộ và không dùng kết quả làm quyết định tự động. Nhân viên tuyển dụng là người quyết định cuối sau khi xem toàn hồ sơ. Cần rà lại nhãn quyết định cũ bằng kết quả lái thử thực tế hoặc duy trì chất lượng dịch vụ, kiểm định lại DI và TPR sau khi có đủ dữ liệu, và báo cáo riêng cho nhóm nhỏ từ 50 tuổi trở lên. Cần kênh khiếu nại cho ứng viên, có người trả lời, cho phép yêu cầu rà sai hồ sơ và xin xem lại quyết định. Trước triển khai rộng, cần DPO và Pháp chế xác nhận việc đo nhóm và xử lý dữ liệu nhạy cảm; ý kiến pháp lý không được suy ra từ kết quả công bằng của mô hình.
