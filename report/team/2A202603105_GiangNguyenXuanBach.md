# Báo cáo cá nhân — Giang Nguyễn Xuân Bách · 2A202603105

## 1. Thông tin thành viên

- Họ tên: Giang Nguyễn Xuân Bách
- MSSV: 2A202603105
- Email: gnxuanbach@gmail.com
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, nâng cấp CVAT local, đóng gói zip task CVAT, điền `checked`/`correct`, lập `check_report.md`, giữ đúng tên tệp); kiểm `sequence_02` trên CVAT.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: vận hành bộ ngưỡng do P1 chốt trong `ket-qua/thresholds.yaml` (`calib_deg: 0.5`, `calib_min_frames: 3`, `moving_px: 5.0`, `moving_speed_ms: 2.0`, `size_cv: 0.05`, `yaw_jump_deg: 120`, `v_max_car_ms: 30`, `no_support_frames: 2`). Sau khi chạy trên `sequence_02` (0 cờ), đã kiểm tra lại chỗ sát ngưỡng nhất (`frame 1 cam03`, `moving − static ≈ 4,5/5,0 px`) để xác nhận ngưỡng không quá lỏng.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_02` không có cờ nào nên đã xem 2 lượt đối chứng:
  1. `sequence_02`, `frame 0`, `cam05` (góc nhìn 3D + ảnh camera): khung cuboid xanh ôm khớp các khối xe màu (chỉ hở nhẹ vài pixel do nhiễu nhãn tự nhiên, thấp xa tiêu chí `0,5° ≈ 9 px`), hướng đầu xe đúng, không có hộp phình to.
  2. `sequence_02`, `frame 1`, `cam03`, `track 7` (chỗ sát ngưỡng nhất `4,5/5,0 px`): xe đỗ lớn nhất `3,60 px` (`track 2`), xe chạy không chồng `track 8` & `10` là `2,96–3,89 px`; riêng `track 7` (`8,10 px`, `dy=+7,14`) và `track 9` (`7,34 px`, `dy=-4,94`) lệch dọc ngược dấu do hai hộp đang chồng đè lên nhau (trùng phát hiện ngoài 6 luật của P4) → không phải lỗi calibration hay đồng bộ thời gian.
- Một lần đổi ý khi thấy số liệu mới: ban đầu khi nhìn `cam03` và `cam05` phóng to thấy viền hộp hở nhẹ vài pixel so với cạnh xe màu nên lo có lệch calibration nhỏ. Khi đối chiếu số liệu đo pixel (trung vị `1,13 px`, xe chạy không chồng `2,96–3,89 px`, đều dưới xa `9 px` và xa `19 px` của `seq01 cam03`), đã hiểu đó chỉ là nhiễu nhãn/chiếu tự nhiên; đồng thời phát hiện `track 7 & 9` chồng nhau mới là nguyên nhân kéo `moving − static` lên gần `5,0 px`.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so sánh độ lệch trung vị giữa xe đỗ và xe chạy trên cùng camera và cùng đoạn frame — nếu cả xe đỗ lẫn xe chạy lệch như nhau thì nghi calibration (`seq01 cam03 frame 8–19`: xe đỗ `18,7 px`, xe chạy `20,5 px`); nếu xe đỗ khớp mà chỉ xe chạy lệch theo tốc độ thì nghi đồng bộ thời gian (`seq03 cam05 frame 0–9`: xe đỗ `1,9 px`, xe chạy `12,5 px`).

## 3. Bằng chứng

- Các tệp đã chạy / phụ trách và push lên GitHub:
  - `ket-qua/track_health_01..04.csv`: chạy `python -m labkit --health sequence_01..04`.
  - `ket-qua/flags_01..04.csv`: chạy `python scripts/fusion_checks_l2.py` với `ket-qua/thresholds.yaml` và cập nhật `checked=yes, correct=yes` đủ **8/8** cờ dựa trên xác nhận CVAT của P1, P3, P4.
  - `ket-qua/check_report.md`: tổng hợp bảng precision `8/8` (không cờ sai), giải thích `sequence_02` 0 cờ và ngưỡng không quá lỏng, đối chiếu calibration vs đồng bộ, và ghi nhận phát hiện ngoài 6 luật (cặp cuboid chồng nhau).
  - Hạ tầng CVAT local: đóng gói `../d27-cvat/seq01..04.zip` (ngoài repo), sao lưu volume và nâng cấp CVAT từ `v2.83.0` lên `v2.85.0`, sửa dữ liệu calibration bị trống của `seq01` (task 66) từ `0/60` lên `60/60` để hiển thị khung chiếu cuboid 3D trên ảnh camera.
  - Kiểm tra `python check_setup.py --data data --cvat-url http://localhost:8080` (`Sẵn sàng.`) và `python -m labkit --checkpoint flags` (`exit 0`).
- Sử dụng AI: AI hỗ trợ setup môi trường, nâng cấp Docker CVAT, nạp lại calibration cho task 66 (`seq01`), chạy script đo số liệu pixel tại `seq02 cam03 frame 1` và biên tập báo cáo. Quyết định xem ảnh bằng mắt (`seq02` frame 0 `cam05`, frame 1 `cam03`, phát hiện `track 7 & 9` chồng nhau) do cá nhân trực tiếp mở và kiểm tra trên CVAT.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Khả năng cao là **lỗi đồng bộ thời gian** giữa camera và LiDAR (timestamp lệch nhau khiến xe chạy kịp di chuyển giữa 2 mốc chụp, còn xe đỗ đứng yên nên vẫn khớp). Mã nguyên nhân: **`SNS`** (hoặc chấp nhận **`PRC`** nếu do quy trình xử lý/ghép timestamp). Ví dụ trong bài lab: `sequence_03 cam05 frame 0–9` (xe đỗ `1,9 px`, xe chạy `12,5 px`).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ `sequence_05` làm **phép thử độc lập (hold-out)**. Nếu chỉnh ngưỡng sau khi đã xem kết quả của `sequence_05`, bộ ngưỡng sẽ bị tối ưu theo chính dữ liệu kiểm tra (rò rỉ thông tin) và không phản ánh đúng khả năng phát hiện lỗi trên dữ liệu mới. Tag `lock-d27` giúp chứng minh bộ ngưỡng đã được chốt trước khi chạy `sequence_05`.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là (1) **đổi ID (ID swap)** giữa hai xe khiến tâm track nhảy từ xe này sang xe kia, hoặc (2) **box bị đặt sai chỗ / box ma** trong 1 frame rồi quay về. Chỉ cần mở ảnh camera tại frame ngay sau bước nhảy: nếu box mang ID đó đang ôm một xe khác (và hai ID tráo nhau) thì là **đổi ID** (`seq03` track 4 & 6 ở frame 11→12); nếu box nằm ở vị trí trống không có xe thì là **box sai chỗ / box ma**.
