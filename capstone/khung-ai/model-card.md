# Model card · DriverFast v2

> Lab 10 bước 5, nộp ở Checkpoint 2. Theo Mitchell và cộng sự (2019), thêm bản tóm tắt cho ứng viên. Thay mọi “…”.
> Số liệu lấy từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chạy `python3 scripts/kiem_model_card.py`.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast v2, kiểm định ngày 11/12/2026.
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: Hồi quy logistic tuyến tính trên điểm bài kiểm tra và số lần vi phạm giao thông; ngưỡng mặc định 0.50.

## 2. Mục đích sử dụng

- Dùng cho: Sàng lọc hỗ trợ trong quy trình tuyển dụng tài xế, kèm người duyệt cuối và xem lại hồ sơ.
- Không được dùng cho: Tự động từ chối ứng viên, sa thải hoặc hạ hạng tài xế, quyết định thưởng hay phạt, hoặc mở rộng sang đối tượng và quốc gia ngoài 977 hồ sơ giả lập đã kiểm định.

## 3. Nhóm người được đánh giá

- Ứng viên tài xế trong tập đánh giá; thuộc tính audit là giới tính, nhóm tuổi và khu vực sống. Những thuộc tính này không nằm trong hai đặc trưng dùng để dự đoán v2. Nhóm 50 tuổi trở lên chỉ có 40 hồ sơ nên kết quả theo nhóm tuổi có độ chắc chắn thấp.

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: Độ chính xác kiểm định chéo; chỉ số chính là tỷ số tỷ lệ duyệt (DI), chấp nhận DI >= 0.80 cho giới tính, tuổi và khu vực. Phải đọc thêm EO, EOdds và PP vì DI đạt ngưỡng chưa loại bỏ mọi chênh lệch.

## 5. Dữ liệu đánh giá

- 977 hồ sơ giả lập, kiểm định chéo 5 phần; mỗi hồ sơ được mô hình chưa thấy trong lần dự đoán kiểm định chéo chấm. Nhãn đánh giá là quyết định cũ của nhân viên và không đồng nghĩa năng lực lái xe độc lập.

## 6. Dữ liệu huấn luyện

- 977 hồ sơ huấn luyện đánh giá; hai đặc trưng v2 là điểm bài kiểm tra và số lần vi phạm giao thông. Nhãn `ket_qua` là quyết định tuyển dụng lịch sử. Các dữ liệu nhóm được giữ riêng để đo công bằng; dữ liệu này không được đưa vào đặc trưng của v2.

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---|---|---|---|
| Nam | 855 | 0.55 | 0.73 | Tỷ lệ và TPR so sánh với nhóm nữ; n đủ lớn. |
| Nữ | 122 | 0.55 | 0.71 | n đủ lớn; PP 0.61 so với Nam 0.72. |
| dưới 50 | 937 | 0.54 | 0.72 | Nhóm lớn. |
| 50 trở lên | 40 | 0.62 | 0.88 | Nhóm nhỏ; kết luận về công bằng tuổi cần dè dặt. |
| NGOAI_THANH | 358 | 0.55 | 0.72 | Cần đọc cùng vùng nội thành và tỉnh lân cận. |
| NOI_THANH | 427 | 0.54 | 0.70 | Cần đọc cùng vùng ngoại thành và tỉnh lân cận. |
| TINH_LAN_CAN | 192 | 0.56 | 0.81 | Nhóm n = 192; PP 0.54 thấp hơn vùng nội thành 0.75 và ngoại thành 0.74. |

## 8. Cân nhắc đạo đức

- V2 lặp lại nhãn quyết định cũ và có thể duy trì thiên lệch lịch sử dù loại bỏ các thuộc tính nhạy cảm. Đã loại khu vực, điện thoại, tuổi, giới tính, hôn nhân khỏi đặc trưng ra quyết định, nhưng vùng sống vẫn có thể là hệ quả gián tiếp của các dữ liệu ngoài mô hình. Cần giám sát con người, không lấy kết quả làm quyết định duy nhất, bảo vệ dữ liệu nhóm và cho ứng viên kênh xem xét.

## 9. Khuyến cáo và giới hạn

- Duy trì thí điểm có điều kiện; không mặc nhiên công nhận hợp pháp của ngưỡng hoặc kiểm định theo nhóm. Ngoài DI nhóm, kiểm định giao thoa ghi nhận Nữ × NOI_THANH có n = 55, tỷ lệ duyệt 0.45, impact ratio 0.75 và KTC 95% [0.51, 1.11]; ô Nữ × TINH_LAN_CAN n = 19 bị loại khỏi impact ratio do dưới 2%. Không kết luận ô giao thoa đã đạt chỉ vì khoảng tin cậy chứa 0.80.
- Độ nhạy của mô hình còn là giới hạn: trong tập Rashomon có 19/20 mô hình gần tương đương về độ chính xác, và 85/977 hồ sơ đổi quyết định giữa các mô hình. Khi thiếu dữ liệu giới, 147/977 hồ sơ bị ẩn và cận DI là [0.88, 1.00]; không suy đoán giới từ tên hay ảnh. Chênh gánh nặng khiếu nại theo khu vực giảm từ 5.21 điểm ở v1 xuống 1.85 ở v2 nhưng chưa biến mất. Các kết quả này không thay DI chính đã chốt; chúng là lý do phải tiếp tục kiểm định giao thoa, độ ổn định, thiếu dữ liệu và khiếu nại.
- Cần rà lại nhãn bằng dữ liệu năng lực độc lập, tái kiểm định sau khi có đủ dữ liệu, kiểm tra trôi dạt và chênh EO/PP, đặc biệt với 40 người từ 50 tuổi. Ứng viên cần kênh khiếu nại, quyền yêu cầu sửa hồ sơ và quyết định cuối của nhân viên. Chủ sở hữu model card phải cập nhật khi đổi đặc trưng, nhãn, ngưỡng, mục đích hoặc nguồn dữ liệu.

## 10. Tóm tắt cho ứng viên

- V2 đề xuất duyệt hay từ chối để hỗ trợ nhân viên tuyển dụng. Điểm bài kiểm tra và lịch sử vi phạm là hai yếu tố mô hình dùng. Kết quả không chứng minh mọi ứng viên được đối xử công bằng; mô hình đã loại biến nhạy cảm khỏi dự đoán nhưng vẫn có thể chênh lệch theo dữ liệu lịch sử. Hãy yêu cầu nhân viên giải thích, sửa thông tin sai và xin xem xét lại quyết định qua kênh khiếu nại của trường phòng Tuyển dụng tài xế.
