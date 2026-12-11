# Đánh giá tác động · DriverFast (A10) · capstone

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: DriverFast v2 đề xuất duyệt hoặc từ chối hồ sơ tài xế để hỗ trợ tuyển dụng.
- Ai dùng kết quả, có người duyệt trước không: Nhân viên tuyển dụng xem kết quả và là người quyết định cuối; không dùng tự động.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Ứng viên tài xế trong 977 hồ sơ giả lập đánh giá, phân bố theo giới, tuổi và khu vực.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Đã lưu bản capstone Ngày 6 tại [`capstone/dpia-nhap.md`](../dpia-nhap.md). Bản đó đánh giá tính năng gợi ý điểm đến, không phải DriverFast; vì vậy không dùng luồng dữ liệu, căn cứ xử lý hay biện pháp của hệ thống kia như bằng chứng đã áp dụng cho A10. Có thể tham khảo các đề xuất về quyền khiếu nại, xem xét của con người và giới hạn truy cập, nhưng chưa xác nhận chúng đã được triển khai cho DriverFast.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: Cần xác minh riêng luồng dữ liệu ứng tuyển, bên xử lý/nhận dữ liệu, căn cứ và thời hạn lưu cho DriverFast; đồng thời đánh giá tác động sai sót tuyển dụng, chênh công bằng theo nhóm, khiếu nại, nhóm tuổi nhỏ và quyền truy cập dữ liệu audit.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Mất cơ hội việc làm do mô hình lặp quyết định tuyển dụng cũ | Ứng viên bị từ chối hoặc do người duyệt tin vào mô hình | 3 | 2 | CO |
| Chênh cơ hội theo nhóm dù DI đạt ngưỡng | Ứng viên theo tuổi và khu vực | 3 | 2 | MOT_PHAN |
| Xử lý sai dữ liệu cá nhân hoặc dữ liệu audit | Ứng viên và trường hợp khiếu nại xử lý sai | 2 | 2 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Quyền làm việc, được xem xét con người, sửa dữ liệu sai và nộp khiếu nại có thể bị chạm tới. Lợi ích là tăng nhất quán của bước sàng lọc, nhưng không thay quyết định năng lực cuối.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Mất cơ hội việc làm do mô hình lặp quyết định tuyển dụng cũ | Giữ người duyệt cuối, kiểm định nhãn bằng kết quả lái thử và cho xem xét lại | Trưởng phòng Tuyển dụng tài xế |
| Chênh cơ hội theo nhóm dù DI đạt ngưỡng | Theo dõi DI, EO, EOdds và PP; rà ô giao thoa, độ ổn định và cận khi thiếu thuộc tính; thí điểm có điều kiện; kênh khiếu nại | Nhóm Kiểm định mô hình |
| Xử lý sai dữ liệu cá nhân hoặc dữ liệu audit | Hạn chế truy cập dữ liệu nhóm, kiểm tra quyền truy cập và quy trình sửa dữ liệu | Cán bộ bảo vệ dữ liệu cá nhân |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Nhãn quyết định cũ vẫn có thể chứa thiên lệch; nhóm tuổi 50 trở lên có n = 40; DI đạt chưa loại hết EO và PP. Phần B ghi nhận ô Nữ × NOI_THANH có impact ratio 0.75 (n = 55; KTC 95% [0.51, 1.11]), 85/977 quyết định đổi trong tập Rashomon và DI khi thiếu giới có cận [0.88, 1.00]. Gánh nặng khiếu nại khu vực giảm nhưng còn chênh 1.85 điểm ở v2.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Chỉ thí điểm có giám sát con người, phê duyệt pháp lý cho dữ liệu nhạy cảm, rà nhãn theo năng lực thực tế, tái kiểm định có đủ dữ liệu và duy trì kênh khiếu nại.
