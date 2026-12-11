# Checkpoint 2 · Khung quản trị AI v1 · Nhóm DK

> Phiếu tự kiểm trước khi nộp Checkpoint 2 (25% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng (trong fork này, hoặc ghi rõ fork Ngày nào)
> và một câu nhóm tự đánh giá. Không còn ô “…” trước khi chạy `python3 -m labkit --checkpoint-2`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Đã thay bản tham khảo bằng danh mục thật của nhóm DK; A10 ghi rõ trạng thái vận hành chưa xác minh và owner nghiệp vụ. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Đã thay bản tham khảo bằng bảng thật của nhóm DK; A10 được xếp CAO theo EU và THAP theo mức Việt Nam với giả định/phạm vi được nêu trong căn cứ. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Sổ đã là bản có thể kiểm tra cho A10 và chính sách đã có ba sử dụng bị cấm; DPIA và bằng chứng Ngày 9 vẫn là phụ thuộc chưa xác nhận. |
| DPIA (Ngày 6) | capstone/dpia-nhap.md (DPIA capstone Ngày 6, nhóm DTK) | Đã bổ sung bản thật từ fork Ngày 6; bản này đánh giá gợi ý điểm đến, không phải DriverFast, nên không thay thế đánh giá dữ liệu riêng cho A10. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Đã nêu ba tác hại, biện pháp, owner và đề xuất chấp nhận có điều kiện; phân biệt rõ DPIA Ngày 6 là hệ thống khác và ghi phần A10 cần đánh giá thêm. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md | V2 đạt DI 0.80 trở lên theo ba thuộc tính, có đánh đổi và đề xuất duyệt có điều kiện. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Đã đủ mười mục và số nhóm; nhóm tuổi 50 trở lên được ghi n = 40 và giới hạn suy luận. |

## Soát chéo DriverFast (A10)

Cùng một hệ thống phải mang cùng thông tin ở mọi nơi. Ghi giá trị nhóm dùng ở từng file; cột cuối là `CO` hoặc `KHONG`.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | CAO; THAP; CAP_3 | CAO; THAP; CAP_3 | CAO; THAP; CAP_3 | CAO; THAP; CAP_3 | CAO; THAP; CAP_3 | CO |
| Tác hại hay chỉ số công bằng chính | Mất cơ hội việc làm | Mất cơ hội việc làm | Mất cơ hội việc làm | Mất cơ hội việc làm; chênh công bằng | DI >= 0.80; EO, PP có chênh còn lại | CO |

## Điểm yếu nhất nhóm tự thấy

Điểm yếu nhất: DPIA Ngày 6 đã có nhưng dành cho tính năng gợi ý điểm đến, không phải DriverFast; cần xác nhận cách dùng bằng chứng này và bổ sung đánh giá luồng dữ liệu, căn cứ xử lý, lưu giữ và quyền truy cập riêng cho A10. Nhãn của DriverFast dựa trên quyết định nhân viên, không phải năng lực lái xe độc lập; nhóm tuổi 50 trở lên chỉ có n = 40 nên chưa thể kết luận công bằng tuyệt đối dù DI đạt ngưỡng.
