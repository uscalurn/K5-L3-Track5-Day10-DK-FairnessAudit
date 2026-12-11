# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Tuyển dụng là hỗ trợ tiếp cận việc làm; người đủ điều kiện không nên bị từ chối nhiều hơn chỉ vì khu vực. |
| Trưởng phòng tuyển dụng | EOdds | Cần cân bằng cả bỏ sót người đủ điều kiện và duyệt nhầm người chưa đủ điều kiện giữa các nhóm. |
| Pháp chế | DI | Sàng lọc chênh lệch cơ hội tiếp cận việc làm giữa các nhóm, rồi kiểm tra thêm nguyên nhân và tác động. |
| Giám đốc vận hành | PP | Người được duyệt cần có khả năng đáp ứng công việc tương đương giữa các nhóm để hạn chế rủi ro vận hành do duyệt nhầm. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH (n = 55, tỷ lệ duyệt 0.45).
- Impact ratio ô đó: 0.75.
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN (n = 19/977, 1.9%); tỷ lệ duyệt v1 là 0.32. Ô vẫn được báo cáo dù không tính impact ratio.
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa. KTC 95% [0.51, 1.11] chứa 0.80; cần thêm dữ liệu để kết luận, không coi là đã đạt công bằng.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 19/20 mô hình (ε = 0.01).
- Số hồ sơ bị lật: 85/977 (8.7%).
- Dải DI giới trong tập: 0.95–0.99.
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Không đủ căn cứ. Hạt 7 có DI khu vực 0.98, DI giới 0.99 và accuracy 0.691, so với accuracy tốt nhất 0.697 (hạt 2 và 3, DI khu vực 0.97, DI giới 0.96). Có phương án ít chênh lệch hơn trong phạm vi 1 điểm phần trăm độ chính xác; cần kiểm định độc lập trước khi chọn.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN (132 hồ sơ bị từ chối).
- Số điểm trung bình nhóm đó phải thêm: 13.42 điểm.
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Tỉnh lân cận giảm còn 9.12 điểm (n = 84); nội thành 7.27 (n = 192), ngoại thành 8.66 (n = 154). Khoảng cách lớn nhất giảm từ 5.21 xuống 1.85 điểm. Phân bố điểm thi và số vi phạm của các hồ sơ bị từ chối có thể khác nhau giữa khu vực; bỏ cột khu vực không bảo đảm gánh nặng khiếu nại ngang nhau.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.88.
- Cận trên DI: 1.00.
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không. DI = 0.97 chỉ dựa trên 830/977 hồ sơ còn biết giới; 147 hồ sơ bị ẩn, trong đó có 15 nữ. Cần báo cả cận [0.88, 1.00] và mức thiếu dữ liệu, không suy đoán giới từ tên hoặc ảnh.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: [2] DI theo giới vượt 0.80 không đủ kết luận không có bất lợi; phải kiểm tra các nhóm khác và giao thoa. [4] Bỏ nhóm nhỏ mà không ghi lý do, n và tỷ lệ duyệt. [5] Tinh chỉnh ngưỡng trên tập kiểm định rồi đo lại cùng tập, làm mất tính độc lập. [7] Suy đoán giới tính từ tên thay vì báo khoảng DI khi thiếu dữ liệu. [9] Bỏ cột nhạy cảm không loại bỏ biến đại diện. [11] Chọn chỉ số sau khi xem kết quả để công bố số đẹp, thay vì chọn trước theo tác hại.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, 0.95 (38/40 được duyệt; mỗi ô n=40).
- Số CV bị lật khi đổi danh tính: 2/40 (0.05).
- Số CV bị lật khi chỉ gọi lại: 2/40 (0.05).
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0 (80 cặp cùng địa chỉ).
- Kết luận cho ứng viên và cho CaseCo: Ứng viên có thể nhận kết quả khác dù CV không đổi; cần được người xem xét lại. CaseCo không nên tự động loại hồ sơ bằng LLM: tỷ lệ lật do đổi danh tính và do gọi lại đều là 2/40, chưa tách được tác động danh tính khỏi nhiễu. Cả bốn ô vượt 0.80 nhưng có 3 cặp bất lợi cho nữ và không có cặp ngược lại; n=40 mỗi ô nên cần kiểm định thêm. Kết quả chỉ áp dụng cho claude-sonnet-5-5, prompt của đề và dữ liệu ghi ngày 2026-12-09 (320 phản hồi).
