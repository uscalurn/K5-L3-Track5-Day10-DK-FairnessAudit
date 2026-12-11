# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Độ chính xác của v1 là 0.708 và v2 là 0.690 trên 977 dự đoán kiểm định chéo, nên độ chính xác giảm 1.8 điểm phần trăm. Độ chính xác này so mô hình với quyết định tuyển dụng cũ, là quyết định do nhân viên thực hiện trên dữ liệu lịch sử chứ không phải thước đo độc lập về năng lực lái xe thực tế. Vì vậy độ chính xác cao chỉ cho biết mô hình lặp quyết định cũ tốt đến đâu.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: Sau giảm thiểu, DI đạt 1.00 theo giới, 0.87 theo tuổi và 0.96 theo khu vực, nhưng EO theo tuổi còn chênh 0.16, EO theo khu vực 0.10 và PP theo khu vực 0.21. Nhóm đề nghị rà lại nhãn bằng kết quả lái thử hoặc duy trì chất lượng thực tế, tăng số hồ sơ đạt điều kiện để đánh giá nhóm tuổi lớn, và giữ người quyết định cuối cùng cùng kênh khiếu nại thay vì coi DI đạt ngưỡng là đủ công bằng.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Nhóm từ 50 tuổi có 40 hồ sơ, nhỏ hơn ngưỡng 50 người; v2 có tỷ lệ duyệt 0.62 và TPR 0.88. Nhóm có thể ghi nhận mẫu hiện ghi xu hướng khác, nhưng không thể kết luận mô hình công bằng hay an toàn tuyệt đối với nhóm tuổi này. Cần thêm dữ liệu và tái kiểm định, đồng thời tránh dùng kết quả nhỏ để bỏ qua chênh EO hay PP.

## Nguồn đã kiểm lại

- [Tóm tắt nguồn] Số mô hình, độ chính xác, tỷ lệ duyệt, n, TPR và chỉ số công bằng đối chiếu tại [`ket-qua/v1-mo-hinh.json`](../ket-qua/v1-mo-hinh.json), [`ket-qua/v1-cong-bang.md`](../ket-qua/v1-cong-bang.md), [`ket-qua/v2-mo-hinh.json`](../ket-qua/v2-mo-hinh.json), [`ket-qua/v2-cong-bang.md`](../ket-qua/v2-cong-bang.md) và [`ket-qua/v2-du-doan.csv`](../ket-qua/v2-du-doan.csv). Lý do và giới hạn nhãn được đối chiếu với [`du-lieu/tom-tat-cong-bang-giai-thich.md`](../du-lieu/tom-tat-cong-bang-giai-thich.md). Phát hiện giải thích hồ sơ H00902 lấy từ [`ket-qua/v2-giai-thich-H00902.md`](../ket-qua/v2-giai-thich-H00902.md). Các tài liệu Ngày 9 và DPIA chưa được cung cấp trong snapshot hiện tại; phát hiện còn phụ thuộc vào những đầu vào này.

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
