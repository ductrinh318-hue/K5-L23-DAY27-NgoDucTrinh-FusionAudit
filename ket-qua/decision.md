# Quyết định bàn giao · Day 27

Trưởng QC: P4 (Nguyễn Mạnh Đức). Mỗi dòng khớp một hoặc nhiều dòng trong `ket-qua/qc6.csv`; bằng chứng mở ảnh nằm trong `ket-qua/audit_log.csv`.
Trạng thái: seq01 (P1), seq02 (P2), seq03 (P3) và seq04 (P4) đã kiểm xong; seq05 đang chờ `flags_holdout.csv` (Hold, `chua_kiem`).
Quy tắc nhóm (P1, P3, P4 thống nhất): trong `qc6.csv`, lỗi nhãn của một track làm mọi camera mà track đó hiện lên thành Rework `LBL`; camera không thấy track đó giữ Release nếu calib/đồng bộ đạt. Đơn vị nhỏ nhất (track + đoạn frame) ghi ở cột `condition` và ở bảng dưới.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_04 | track 5, frame 0–19 (hiện trên cam01, cam05) | Rework · `LBL` | `size_plausible`: l = 9,50 m (khoảng hợp lệ 3–6 m) cả 20 frame; điểm LiDAR trong box chỉ trải 4,77 m (track 1 đối chứng: box 4,58 m, điểm 4,58 m); ~370 điểm như xe thường. P4 mở frame 0 cam01: box dài ~gấp đôi khối xe. | Sửa l về ~4,77 m cho cả 20 frame; mở lại khi chạy lại `fusion_checks_l2.py` trên seq04 ra 0 cờ `size_plausible` |
| sequence_04 | track 90, frame 4–11 (hiện trên cam01, cam05) | Rework · `LBL` (hoặc `MDL`) | `no_support`: 0 điểm LiDAR ở 8/8 frame; 2D detection gần nhất cách 149–158 px (> cổng 120 px). P4 mở frame 4 cam01: không có xe dưới box → box ma. | Xóa track 90; mở lại khi seq04 ra 0 cờ `no_support` |
| sequence_04 | track 8 và 10, frame 0–19 | Hold | Ngoài 6 luật: chồng lấn nhìn từ trên 44–97 % (73 % ở frame 4, 97 % ở frame 8); tốc độ đều 10,3 và 8,4 m/s, không bước nhảy → không phải đổi ID; khoảng cách tâm đổi từ +1,74 m → −2,36 m → không phải box nhân đôi; LiDAR có hai cụm điểm xuyên qua nhau (~730 điểm ≈ 2 × 370). Cùng kiểu ở seq01 (track 8/10) và seq02 (track 7/9). | Coach xác nhận chồng lấn có thuộc phạm vi kiểm định không. Nếu là đặc điểm của dữ liệu tổng hợp → Release; nếu là lỗi → Rework `LBL`, tách lại hai track |
| sequence_04 | cam01, cam03, cam05 · calibration và đồng bộ | Release | Độ lệch trung vị cả sequence 2,4 / 2,2 / 2,8 px = 0,14° / 0,13° / 0,16° (< 0,5° ≈ 9 px); xe đỗ / xe chạy: cam01 2,6 / 2,1 px, cam03 1,8 / 2,9 px, cam05 3,1 / 2,3 px, chênh ≤ 1,1 px (< `moving_px` 5,0); không frame nào có bước nhảy | — |
| sequence_04 | track 1–4, 6, 7, 9 | Release | `size_cv` = 0, `max_yaw_jump_deg` = 0°, không cờ nào với ngưỡng nhóm | — |
| sequence_01 | cam03 từ frame 8 (frame 8–19) | Rework · `SNS` | `calib_step` 1,10°; trung vị frame 8–19 là 19,0 px = 1,09° (frame 0–7: 0,12°); xe đỗ 18,7 px ≈ xe chạy 20,5 px → lệch như nhau, là calibration, không phải đồng bộ. P1 mở ảnh: cờ đúng (1/1) | Hiệu chỉnh lại cam03 rồi chiếu lại; mở lại khi độ lệch trung vị frame 8–19 dưới 0,5° |
| sequence_01 | cam03 frame 0–7 | Release | Trung vị 2,2 px = 0,12°; xe đỗ 1,4 px, xe chạy 2,9 px | — |
| sequence_01 | track 3, frame 10–19 (hiện trên cam01, cam05) | Rework · `LBL` | `size_drift`: l = 4,35 m ở frame 0–9 rồi 5,44 m ở frame 10–19 (+25 %); xe đỗ (0,58 m/s) nên kích thước không được đổi. P1 mở ảnh: cờ đúng (1/1) | Sửa kích thước về 4,35×1,92×1,54 m (như frame 0–9) cho frame 10–19; mở lại khi seq01 ra 0 cờ `size_drift` |
| sequence_01 | cam01, cam05 · calibration và đồng bộ | Release | cam01 2,3 px = 0,13°, cam05 2,4 px = 0,14°; xe đỗ / xe chạy: cam01 2,4 / 2,0 px, cam05 2,4 / 2,2 px; không cờ `calib_step` hay `moving_only` | — |
| sequence_01 | track 8 và 10, frame 11–19 | Hold | Cùng kiểu chồng lấn như seq04 track 8/10: chồng nhìn từ trên tối đa 54 %; ngoài 6 luật, chưa mở ảnh | Như dòng seq04 track 8 và 10 (chờ coach) |
| sequence_02 | cam01, cam03, cam05 · calibration và đồng bộ | Release | 0 cờ với ngưỡng nhóm; độ lệch trung vị 0,11 / 0,13 / 0,13° (lớn nhất theo frame 0,24° < 0,5°); chênh xe chạy − xe đỗ theo frame −1,9…4,5 px (< `moving_px` 5,0; gần ngưỡng nhất là cam03 frame 1) | — |
| sequence_02 | track 1–6, 8, 10 | Release | `size_cv` = 0, yaw nhảy 0°, tốc độ giữa hai frame tối đa 13,6 m/s (< 30), mỗi box ít nhất 336 điểm LiDAR, l = 4,21–4,63 m | — |
| sequence_02 | track 7 và 9, frame 0–17 | Hold | Cùng kiểu chồng lấn như seq04 track 8/10: chồng nhìn từ trên tối đa 71 %; ngoài 6 luật. Ở cam03 frame 1, track 7 và 9 có độ lệch cao nhất sequence (8,1 và 7,3 px) | Như dòng seq04 track 8 và 10 (chờ coach) |
| sequence_03 | cam05 frame 0–9 | Rework · `SNS` (chấp nhận `PRC`) | `moving_only` 9,7 px; xe đỗ 1,9 px nhưng xe chạy 12,5 px → chỉ xe chạy lệch, là đồng bộ, không phải calibration; chênh theo frame 6,3–13,8 px (> 5,0) | Hiệu chỉnh timestamp cam05; mở lại khi chênh xe chạy − xe đỗ < 5 px mọi frame (frame 10–11 còn 4,1 và 5,8 px, kiểm lại cùng lúc) |
| sequence_03 | cam05 frame 10–19 · đồng bộ | Release | Chênh xe chạy − xe đỗ ≤ 4,5 px từ frame 12; frame 11 có 5,8 px nhưng chỉ 1 frame (< `calib_min_frames` 3) | Kiểm lại frame 10–11 sau khi sửa frame 0–9 |
| sequence_03 | track 2, frame 6–9 (hiện trên cam01, cam03) | Rework · `LBL` | `yaw_flip`: yaw 0° ở frame 6–9, các frame khác −180° (nhảy 180°); xe đỗ 0,48 m/s nên không thể quay đầu | Lật yaw lại 180° cho frame 6–9; mở lại khi seq03 ra 0 cờ `yaw_flip` |
| sequence_03 | track 4 và 6, frame 12–19 (hiện trên cả 3 camera) | Rework · `LBL` | `implied_speed` 84 m/s ở frame 11→12 cho cả hai; track 4 nhảy 23,0 → 31,5 m, track 6 nhảy 31,5 → 23,1 m, rồi giữ vị trí tráo đến frame 19 → đổi ID (hai xe đỗ 0,55 và 0,45 m/s) | Đổi lại ID track 4 ↔ 6 cho frame 12–19; mở lại khi seq03 ra 0 cờ `implied_speed` |
| sequence_03 | cam01, cam03 · calibration và đồng bộ; cam05 · calibration | Release | cam01 0,11–0,12°, cam03 0,12–0,13°, cam05 0,18–0,23° (< 0,5°); cam01, cam03 xe đỗ / xe chạy chênh ≤ 0,9 px | — |
| sequence_03 | track 1, 3, 5, 7–10 | Release | Không cờ nào với ngưỡng nhóm; không cặp cuboid nào chồng lấn | — |
| sequence_05 | cả sequence | Hold (chưa kiểm) | Chờ `flags_holdout.csv` | Chạy đúng 1 lần sau tag `lock-d27`, xác nhận cờ bằng phần quỹ lượt còn lại |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
