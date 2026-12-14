# Bảng đúng/sai của bộ kiểm tra · Day 27

> Đã cập nhật kết quả xác nhận bằng mắt cho cả 4 sequence: **`sequence_01`** (P1), **`sequence_02`** (P2), **`sequence_03`** (P3) và **`sequence_04`** (P4). Chi tiết lượt mở ảnh nằm trong `ket-qua/audit_log.csv` (12 dòng đã ghi trên remote, quỹ nhóm còn dư trong hạn mức 30 lượt).

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03`, frame 8–19, `1.10 deg` (~19 px); P1 đã xác nhận `yes/yes` |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05`, frame 0–9, `moving-static 9.7 px`; P3 xem frame 3 `cam05`: xe chạy `track 8` lệch ~16,3 px, xe đỗ `track 4` khớp (~1,7 px) (`yes/yes`) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 5, frame 0–19, `l=9.50 w=1.77 h=1.50`; P4 xem frame 0 `cam01` / frame 5 `cam05`: box dài ~gấp đôi khối xe, điểm LiDAR chỉ phủ 4,77 m (`yes/yes`) |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | track 3, frame 10–19, `25% vs first frames`; P1 đã xác nhận `yes/yes` |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | track 2, frame 6–9, `heading jump > threshold` (180°); P3 xem frame 7 `cam03`: hướng mũi cuboid lật 180° (`yes/yes`) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | track 4 & track 6, frame 11–12, `84 m/s`; P3 xem frame 11–12 `cam01`: tráo ID giữa 2 xe cách nhau 8,45 m (`yes/yes`) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 90, frame 4–11, `< 10 pts` (0 điểm LiDAR cả 8 frame); P4 xem frame 4 `cam01` / frame 6 `cam05`: không có xe dưới box → box ma (`yes/yes`) |

**Tổng hợp precision toàn bộ 4 sequence:** **8/8** cờ báo đều đúng (`0` cờ sai).

## Sequence sạch và đánh giá ngưỡng

- **`sequence_02` (0 cờ — đã xác nhận sạch bởi P2, `Release` trong `qc6.csv`):** `size_cv = 0.0`, `max_yaw_jump_deg = 0.0`, `speed_ms` xe đỗ 0,41–0,53 m/s, xe chạy 8,64–13,06 m/s, `median_residual_px` 1,4–4,6 px; calib 0,11–0,13° (< 0,5°), chênh xe chạy − xe đỗ ≤ 4,5 px (< `moving_px: 5.0`).
  - **Ngưỡng có quá lỏng không?** Không quá lỏng: ở `seq02`, `moving − static` cao nhất đạt `4,5 px` (ngay dưới ngưỡng `5,0 px` tại frame 1 `cam03` track 7), trong khi lỗi đồng bộ thật ở `seq03 cam05` đạt `9,7 px` (`6,3–13,8 px`). Nếu hạ `moving_px` xuống dưới `4,5 px` sẽ gây cờ sai trên dữ liệu sạch `seq02`.
  - **Kiểm tra bằng mắt (P2):** đã mở frame 0 (`cam05` và góc nhìn 3D), frame 1 (`cam03`, lượt đối chứng sát ngưỡng) và frame 5 (`cam01`, ghi trong `audit_log.csv`): khung cuboid xanh khớp các khối xe (chỉ lệch nhẹ vài px do nhiễu nhãn tự nhiên, thấp xa ngưỡng `0.5° ≈ 9 px`), hướng hộp đúng, không có hộp phình to → **không có cờ lọt ngưỡng** trong 6 luật. Tại `seq02 cam03 frame 1`, xe đỗ lớn nhất là **3,60 px (`track 2`)**; riêng `track 7` (`8,10 px`, `dy=+7,14`) và `track 9` (`7,34 px`, `dy=-4,94`) lệch dọc ngược dấu do hai hộp đang chồng nhau (`moving − static ≈ 4,5 px`). *(Lưu ý ngoài 6 luật: P2 xác nhận bằng mắt `track 7` và `track 9` chồng lên nhau, trùng phát hiện của P4.)*
- Các ngưỡng đã chỉnh so với mặc định trong `templates/thresholds.yaml` (chi tiết lý do ở `ket-qua/thresholds.yaml`):
  - `moving_px`: `6.0` → `5.0`
  - `moving_speed_ms`: `1.0` → `2.0`
  - `v_max_car_ms`: `50` → `30`
  - `no_support_frames`: `3` → `2`
  - `calib_deg` giữ nguyên `0.5` (tiêu chí lô).

## Phân biệt đồng bộ và calibration (số liệu từ `thresholds.yaml` / `track_health` / xác nhận nhóm)

- **Calibration (`sequence_01`, `cam03`, frame 8–19):** xe đỗ (track 1–6) và xe chạy (track 7–10) đều lệch như nhau (~1,03–1,16° ≈ 19 px, theo số liệu P1 ghi: xe đỗ 18,7 px, xe chạy 20,5 px từ frame 8, trước đó 1,4 và 2,9 px). **P1 đã xác nhận cờ đúng trên CVAT.**
- **Đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–9):** chênh lệch `moving-static 9.7 px` (xe đỗ `track 4` ~1,7–1,9 px, xe chạy `track 8` ~16,3 px ở frame 3; trung vị cả đoạn xe đỗ 1,9 px, xe chạy 12,5 px, frame 11 còn 5,8 px). **P3 đã xác nhận cờ đúng trên CVAT.**
- **Sequence 04 (không có dấu hiệu calib/đồng bộ):** trung vị xe đỗ / xe chạy: `cam01` **2,6 / 2,1 px**, `cam03` **1,8 / 2,9 px**, `cam05` **3,1 / 2,3 px** (đều < 0,5° ≈ 9 px).

## Phát hiện ngoài 6 luật

- **`sequence_04` track 8 & 10** chồng nhau nhìn từ trên **44–97%** suốt 20 frame (`seq01` track 8/10 tối đa 54% và `seq02` track 7/9 tối đa 71% cũng vậy). Không phải ID swap: tốc độ đều **10,3** và **8,4 m/s**. **Chưa kết luận, để `Hold` chờ coach xác nhận phạm vi kiểm định.**
