# Capstone · Bản nháp DPIA · Nhóm DTK

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: **Gợi ý điểm đến tự động cho hành khách trên ứng dụng đặt xe CaseCo** (sử dụng lịch sử chuyến đi và dữ liệu vị trí từ `app_dat_xe` đồng bộ qua `kho_phan_tich` để trích ảnh chụp hằng quý sang `tap_huan_luyen_goi_y`, huấn luyện mô hình đề xuất điểm đến khi hành khách mở app đặt xe) · Bên kiểm soát: **Công ty CaseCo** (Owner nghiệp vụ: **Trưởng khối Vận hành**, phối hợp **Steward dữ liệu chuyến đi**) · Bên xử lý, bên thứ ba: **Nhà cung cấp dịch vụ đám mây sao lưu vùng Singapore** (bên xử lý vận hành `sao_luu` của cơ sở dữ liệu nguồn `app_dat_xe`); bản thân `tap_huan_luyen_goi_y` chạy nội bộ tại Việt Nam và không chia sẻ sang bên thứ ba (cần kiểm soát chặn xuất ngang từ `kho_phan_tich` như sự cố `file_excel_doi_tac`).

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `app_dat_xe` | `kho_phan_tich` | `khach_id; lich_su_chuyen; vi_tri; phan_khuc` | Việt Nam (ETL mỗi đêm) | CaseCo (nội bộ) |
| `kho_phan_tich` | `tap_huan_luyen_goi_y` | `khach_id; lich_su_chuyen; vi_tri` | Việt Nam (ảnh chụp mỗi quý) | CaseCo (nội bộ) |
| `tap_huan_luyen_goi_y` | `app_dat_xe` | `khach_id; lich_su_chuyen` (đầu ra điểm đến gợi ý trên app) | Việt Nam | CaseCo (nội bộ) |
| `app_dat_xe` | `sao_luu` | `ho_ten; so_dien_thoai; email; lich_su_chuyen; vi_tri` | Nước ngoài (đám mây vùng Singapore, hằng tuần) | Bên xử lý (nhà cung cấp đám mây) |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Cá nhân hóa gợi ý điểm đến cho hành khách khi mở ứng dụng đặt xe | `DONG_Y` · Luật 91/2025/QH15 Điều 9 (đồng ý riêng, tự nguyện, chưa bật sẵn; từ chối vẫn đặt xe bình thường) | `khach_id; lich_su_chuyen` (chỉ trong phạm vi khách đã bật cho phép) |
| Huấn luyện và cải thiện mô hình học máy gợi ý điểm đến hằng quý | `DONG_Y` · Luật 91/2025/QH15 Điều 9 và Điều 10 (tách riêng với đặt xe; bảo đảm quyền phản đối/rút đồng ý theo NĐ 356 Điều 5 như yêu cầu Y05) | `lich_su_chuyen; vi_tri` (khử định danh trực tiếp và tổng hợp ở mức khu vực thay vì tọa độ chính xác) |
| Sao lưu dự phòng dữ liệu nguồn vận hành bảo đảm an toàn hệ thống | `THOA_THUAN` · Luật 91/2025/QH15 Điều 19 khoản 1 điểm d và Điều 3 (an toàn dữ liệu); chặng Singapore cần hồ sơ Mẫu số 09 gửi A05 theo Luật 91 Điều 20 và NĐ 356 Điều 18 | `ho_ten; so_dien_thoai; lich_su_chuyen; vi_tri` (áp dụng lịch lưu giữ và lệnh xóa đồng bộ) |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: Trong luồng `app_dat_xe → kho_phan_tich → tap_huan_luyen_goi_y`, trường `phan_khuc` không cần cho việc huấn luyện hoặc gợi ý điểm đến; các định danh trực tiếp (`ho_ten`, `so_dien_thoai`, `email`) không cần và không được đưa sang `tap_huan_luyen_goi_y`; `khach_id` thô cùng tọa độ `vi_tri` chính xác từng mét vượt mức tối thiểu cần cho huấn luyện mô hình chung. Riêng bản sao ngoài kiểm soát `file_excel_doi_tac` xuất từ `kho_phan_tich` không phục vụ bất kỳ mục đích hợp lệ nào.
- Cách ít xâm phạm hơn đã cân nhắc: (1) Gợi ý dựa trên danh sách điểm đến gần đây lưu cục bộ trên thiết bị (on-device) cho từng hành khách thay vì tập trung lịch sử chuyến về kho để huấn luyện mô hình trung tâm; (2) Nếu vẫn huấn luyện mô hình tại `tap_huan_luyen_goi_y`, tách riêng đồng ý tự nguyện chưa bật sẵn, khái quát hóa tọa độ thành khu vực/lưới địa lý thay vì điểm chính xác, lọc bỏ điểm đến nhạy cảm (bệnh viện, cơ sở tôn giáo), đặt TTL tối đa 1 quý cho mỗi ảnh chụp huấn luyện và kiểm tra ẩn danh (`k ≥ 5, l ≥ 2`) trước khi dùng ngoài phạm vi vận hành.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---:|
| Lộ lịch sử chuyến và vị trí nhạy cảm (nhà riêng, bệnh viện) từ `tap_huan_luyen_goi_y` hoặc `sao_luu` Singapore (`LO_LOT`, `CHUYEN_NUOC_NGOAI`) | 2 | 3 | Mã hóa tách khóa dữ liệu lớp `HAN_CHE`, kiểm soát truy cập RBAC+ABAC, khái quát hóa tọa độ và lọc điểm đến nhạy cảm trước khi chụp huấn luyện; lập hồ sơ Mẫu số 09 gửi A05 cho chặng `sao_luu` Singapore (mức sau dự kiến khi hoàn tất và kiểm chứng) | Trưởng khối Vận hành | 2 (1×2) |
| Dùng lịch sử chuyến để huấn luyện khi khách chưa đồng ý hoặc đã phản đối/rút đồng ý như Y05 (`SAI_MUC_DICH`) | 3 | 2 | Tách ô đồng ý riêng chưa bật sẵn cho gợi ý và huấn luyện; đồng bộ danh sách phản đối và lệnh xóa vào mọi ảnh chụp hằng quý trong hạn 15 ngày (NĐ 356 Điều 5); kiểm toán nhật ký trích xuất trước mỗi đợt huấn luyện (mức sau dự kiến khi kiểm chứng) | Trưởng khối Vận hành | 2 (1×2) |
| Xuất ngang dữ liệu từ `kho_phan_tich` sang bản sao ngoài kiểm soát như `file_excel_doi_tac` gửi đối tác bảo hiểm (`LO_LOT`, `SAI_MUC_DICH`) | 2 | 3 | Cấm xuất thô dữ liệu lớp `HAN_CHE` theo Charter, bật DLP và bắt buộc Owner + DPO duyệt trước mọi trích xuất từ `kho_phan_tich`; rà lineage hằng quý phát hiện bản sao lạ (mức sau dự kiến khi triển khai) | Chủ tịch Hội đồng dữ liệu | 2 (1×2) |
| Lưu ảnh chụp huấn luyện và bản sao lưu Singapore quá hạn, làm dữ liệu đã xóa tái xuất hiện khi phục hồi (`LUU_QUA_HAN`) | 2 | 2 | Đặt TTL 1 quý cho từng ảnh chụp `tap_huan_luyen_goi_y`, xóa theo lịch do Owner ký và lưu bằng chứng xóa 5 năm; áp dụng danh sách chặn tái phục hồi dữ liệu đã xóa trên `sao_luu` (mức sau dự kiến khi kiểm thử) | Trưởng khối Vận hành | 2 (1×2) |
| Hành khách không biết lịch sử chuyến bị dùng huấn luyện mô hình và khó rút đồng ý (`KHONG_MINH_BACH`) | 2 | 2 | Thông báo rõ dữ liệu, mục đích, thời hạn lưu và bố trí nút bật/tắt ngay trong Cài đặt trên app; phản hồi yêu cầu trong 2 ngày làm việc theo NĐ 356 Điều 5 (mức sau dự kiến khi kiểm thử) | Trưởng bộ phận Chăm sóc khách hàng | 1 (1×1) |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **Chấp nhận có điều kiện (`CHAP_NHAN_CO_DIEU_KIEN`)**. Rủi ro còn lại sau biện pháp dự kiến giảm về mức **1–2/9** (chấp nhận được), nhưng chỉ cho phép đưa tính năng vào vận hành chính thức khi đáp ứng và kiểm chứng đủ 5 điều kiện tiên quyết: (1) tách đồng ý riêng, không bật sẵn cho gợi ý điểm đến và cho huấn luyện mô hình, không làm giảm quyền đặt xe khi khách từ chối; (2) đồng bộ lệnh phản đối/rút đồng ý và lệnh xóa (như Y05, Y02) vào mọi ảnh chụp hằng quý của `tap_huan_luyen_goi_y` trong hạn 15–20 ngày theo NĐ 356 Điều 5; (3) bỏ định danh trực tiếp, khái quát hóa tọa độ và lọc bỏ điểm đến nhạy cảm (bệnh viện, cơ sở tôn giáo) trước khi đưa vào huấn luyện; (4) chặn xuất dữ liệu không kiểm soát từ `kho_phan_tich` (như `file_excel_doi_tac`) và hoàn tất hồ sơ Mẫu số 09 gửi A05 cho chặng `sao_luu` vùng Singapore; (5) thiết lập TTL 1 quý, lịch xóa tự động cho từng ảnh chụp huấn luyện và cơ chế chặn tái phục hồi trên backup.
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? **Trùng khớp 100% với Charter v0 (`capstone/van-hanh/charter-v0.md`):** Owner nghiệp vụ dữ liệu chuyến đi và tính năng đặt xe là **Trưởng khối Vận hành**; quyết định chia sẻ/trích xuất ngoài công ty do **Chủ tịch Hội đồng dữ liệu** chịu trách nhiệm (A trong RACI); đầu mối yêu cầu quyền khách hàng là **Trưởng bộ phận Chăm sóc khách hàng**; phối hợp **Steward dữ liệu chuyến đi** và **DPO**; **Trưởng Data Engineering** giữ đúng vai trò **Custodian** kỹ thuật, không gán làm Owner; trường `vi_tri` và `lich_su_chuyen` thuộc lớp `HAN_CHE` (dữ liệu cá nhân nhạy cảm theo NĐ 356 Điều 4) khớp mục Phân loại trong Charter.
- Người ký: **Trưởng khối Vận hành** (Owner nghiệp vụ) · **Nhân sự bảo vệ dữ liệu cá nhân (DPO)** · **Chủ tịch Hội đồng dữ liệu** (khi mở rộng dùng chung nhiều khối) · Ngày: 07/12/2026 (bản nháp trình Hội đồng dữ liệu).
