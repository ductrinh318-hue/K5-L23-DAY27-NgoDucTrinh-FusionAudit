# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: `NgoDucTrinh` (`K5-L23`)
- Nhánh thực hiện: **Nhánh A** (chỉnh ngưỡng dựa trên phân bố dữ liệu và xác nhận chéo bằng mắt trên CVAT local)
- Repo nhóm: `K5-L23-DAY27-NgoDucTrinh-FusionAudit` (https://github.com/ductrinh318-hue/K5-L23-DAY27-NgoDucTrinh-FusionAudit)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md) (`P1` Ngọ Đức Trinh, `P2` Giang Nguyễn Xuân Bách, `P3` Đặng Hoàng Gia, `P4` Nguyễn Mạnh Đức).

## 2. Tóm tắt ngưỡng và kết quả kiểm định (`sequence_01` – `sequence_04`)

- **Bảng ngưỡng đã khóa tại tag `lock-d27`** (chi tiết trong [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml), phân tích trên 41 track của 4 sequence × 3 camera × 20 frame):

| Tham số | Giá trị khóa | Căn cứ phân bố từ `track_health_01..04.csv` và chuỗi độ lệch theo frame |
| --- | ---: | --- |
| `calib_deg` | `0.5` | Tiêu chí lô cố định (~9 px ở tâm ảnh với `fx = 1000 px`); camera sạch `0.03–0.38°`, riêng `seq01 cam03` từ frame 8 nhảy lên `1.03–1.16°` (~19 px). |
| `calib_min_frames` | `3` | Không frame sạch nào vượt `0.5°`; lỗi thật kéo dài 10–12 frame nên 3 frame (0.3 s) lọc nhiễu đơn lẻ mà vẫn bắt được lỗi xuất hiện muộn. |
| `moving_px` | `5.0` | Hiệu `xe chạy − xe đỗ` ở 11 cặp camera×sequence sạch nằm trong `-4.4` đến `+4.5 px`; `seq03 cam05` frame `0–9` đạt `6.3–13.8 px` (trung vị `9.7 px`). |
| `moving_speed_ms` | `2.0` | Tách hẳn 24 track xe đỗ (`0.36–0.75 m/s`) khỏi 16 track xe chạy (`6.77–13.36 m/s`). |
| `size_cv` | `0.05` | `38/41` track có `size_cv = 0`; `seq01 track 3` trôi `+25%` từ frame 10 (`size_cv = 0.1111`), còn cặp đổi ID `seq03 track 4, 6` chỉ lệch `4.2–4.4%` (< ngưỡng `2×0.05 = 10%`). |
| `yaw_jump_deg` | `120` | `40/41` track có `max_yaw_jump_deg = 0.0°`; duy nhất `seq03 track 2` nhảy `180.0°` ở đoạn frame `6–9`. |
| `v_max_car_ms` | `30` | Vận tốc tức thời lớn nhất của xe thật là `14.1 m/s` (`seq01 track 10`); cặp đổi ID `seq03 track 4, 6` nhảy `84.4–84.5 m/s` ở `frame 11→12`. |
| `no_support_frames` | `2` | Mọi frame của track xe thật đều có `≥ 336` điểm LiDAR; `seq04 track 90` có `0` điểm suốt 8 frame (`4–11`). |

- **Tổng hợp kết quả bộ kiểm tra trên `sequence_01..04`** (đối chiếu với `ket-qua/check_report.md` và `ket-qua/flags_01..04.csv`):
  - Tổng cộng **8 cờ** được phát hiện và **đã xem đủ 8/8 cờ** trên CVAT:
    - `calib_step`: `sequence_01` `cam03` frame `8–19` (`1.10 deg`), xác nhận đúng (`1/1`).
    - `moving_only`: `sequence_03` `cam05` frame `0–9` (`moving-static 9.7 px`), xác nhận đúng (`1/1`).
    - `size_plausible`: `sequence_04` `track 5` frame `0–19` (`l=9.50 w=1.77 h=1.50`, xe thật dài `~4.77 m`), xác nhận đúng (`1/1`).
    - `size_drift` / `yaw_flip`: `sequence_01` `track 3` frame `10–19` (`+25%` chiều dài từ `4.35 m` lên `5.44 m`) và `sequence_03` `track 2` frame `6–9` (lật hướng `180°`), xác nhận đúng (`2/2`).
    - `implied_speed`: `sequence_03` `track 4` và `track 6` tại `frame 11–12` (`84 m/s`, tráo ID hai xe cách nhau `8.45 m`), xác nhận đúng (`2/2`).
    - `no_support`: `sequence_04` `track 90` frame `4–11` (`0` điểm LiDAR, không có xe thật trên ảnh `cam01`), xác nhận đúng (`1/1`).
  - **Sequence sạch (`sequence_02`):** Báo `0` cờ. `P2` mở kiểm chứng 2 lượt (`frame 0 cam05` và `frame 1 cam03 track 7`): trên `cam03 frame 1`, xe đỗ `track 2, 4, 6` lệch `0.62–3.60 px` (trung vị `1.13 px`), xe chạy không chồng `track 8, 10` lệch `2.96–3.89 px`; riêng cặp `track 7` (`8.10 px`, `dy = +7.14`) và `track 9` (`7.34 px`, `dy = -4.94`) lệch dọc ngược dấu do hai hộp chồng lấn lên nhau — giải thích vì sao `moving - static` từng chạm `4.5 px` (sát ngưỡng `5.0 px`) mà hoàn toàn không có lỗi calibration hay đồng bộ.
  - **Tách Calibration và Đồng bộ thời gian bằng xe đỗ / xe chạy:**
    - `sequence_01` `cam03` (frame `8–19`): xe đỗ lệch trung vị **`18.7 px`**, xe chạy lệch trung vị **`20.5 px`** (trước frame 8 chỉ `1.4 px` và `2.9 px`; `P1` đối chứng `f7` vs `f10` trên task 51) → cả hai nhóm lệch ngang nhau theo bước nhảy bậc thang → **Lỗi Calibration (`SNS`)**.
    - `sequence_03` `cam05` (frame `0–9`): xe đỗ lệch trung vị **`1.9 px`** (toàn chuỗi `2.1 px`), trong khi xe chạy lệch trung vị **`12.5 px`** (frame `0–4` lên tới `14.6–15.5 px`, giảm dần về cuối chuỗi khi xe ra xa) → chỉ xe chạy lệch → **Lỗi Đồng bộ thời gian (`SNS` / `PRC`)**.
- **Quỹ lượt mở ảnh đã dùng:** **`16 / 30` lượt** cho toàn bộ 5 sequence (chi tiết trong [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv): T3 dùng `13` lượt gồm `seq01` 4 lượt bởi `P1`, `seq02` 2 lượt bởi `P2`, `seq03` 4 lượt bởi `P3`, `seq04` 3 lượt bởi `P4`; T4 dùng thêm `3` lượt trên `seq05` bởi `P2`; tối đa `2 lượt/track` ≤ 3 và `4 lượt/sequence` ≤ 10), còn dư **14 lượt** trong quỹ 30.

## 3. Kết quả sequence kiểm tra (`sequence_05`)

Tóm tắt cờ phát hiện trong [ket-qua/flags_holdout.csv](../../ket-qua/flags_holdout.csv) từ lần chạy duy nhất bằng ngưỡng đã khóa tại tag `lock-d27` và đã được `P2` xác nhận trực tiếp trên CVAT (`task 70`, **precision hold-out = `3/3`**, tổng toàn bộ 5 sequence = **`11/11`**, `0` cờ sai):

| Luật báo | Loại | Camera / Track | Khoảng frame | Giá trị đo | Kết quả xác nhận CVAT (`P2`, `task 70`) |
| --- | --- | --- | ---: | --- | --- |
| `calib_step` | `calib` | `cam01` | `12–19` | `0.75 deg` (~13 px) | **`yes / yes`** — `f11` các xe khớp hộp (khung to cắt mép dưới trái là xe sát góc camera, không phải box ma); `f15` cả xe đỗ lẫn xe chạy lệch cùng hướng sang trái ~13 px → **Calibration (`SNS`)**. |
| `implied_speed` | `label` | `track 3` | `14–15` | `95 m/s` | **`yes / yes`** — Đối chiếu `f14→f15`: `track 3` và `track 8` tráo ID cho nhau → **ID swap (`LBL`)**. |
| `implied_speed` | `label` | `track 8` | `14–15` | `91 m/s` | **`yes / yes`** — Đối chiếu `f14→f15`: `track 8` và `track 3` tráo ID cho nhau → **ID swap (`LBL`)**. |

- **Đánh giá bộ ngưỡng khóa (`lock-d27`) trên tập kiểm tra độc lập:** Bộ kiểm tra chạy đúng một lần sau tag `lock-d27` đạt precision **`3/3`** trên `sequence_05` (bắt trọn lỗi calibration nhẹ `0.75°` ở `cam01` từ `frame 12` và cặp đổi ID `track 3 ↔ track 8` ở `frame 14→15`), không sinh cờ sai trên `cam03`, `cam05` hay các track còn lại. Toàn bộ 3 lượt xác nhận (`f15 cam01`, `f11 cam01`, `f14 cam01`) đã được ghi vào `ket-qua/audit_log.csv` (dòng 15–17).

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo **đơn vị nhỏ nhất** có bằng chứng số liệu (chi tiết từng cặp camera × sequence nằm trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

| Sequence | Đơn vị nhỏ nhất | Quyết định | Mã gốc | Con số làm bằng chứng | Điều kiện bàn giao / mở lại |
| --- | --- | --- | --- | --- | --- |
| `sequence_01` | `cam03` từ `frame 8–19` | **Rework** | `SNS` | Độ lệch nhảy bậc `1.10°` (`~19 px`: xe đỗ `18.7 px`, xe chạy `20.5 px`) | Hiệu chuẩn lại ngoại tham số `cam03` từ frame 8 sao cho độ lệch trung vị `< 0.5°` (`< 9 px`). |
| `sequence_01` | `track 3` từ `frame 10–19` | **Rework** | `LBL` | Chiều dài cuboid tăng `+25%` (`4.35 m → 5.44 m`, `size_cv = 0.1111`) | Đưa kích thước cuboid `track 3` đoạn frame `10–19` về kích thước chuẩn `4.35 × 1.92 × 1.54 m`. |
| `sequence_01` | `cam01`, `cam05` (ngoài `track 3` f10–19) & `cam03` `frame 0–7` | **Release** | — | Độ lệch trung vị `2.0–2.4 px` (`< 0.15°`), khớp ảnh và LiDAR | Đủ điều kiện bàn giao sau khi tách/sửa `track 3` đoạn frame `10–19`. |
| `sequence_01` | `track 8` và `track 10` (`frame 11–19`) | **Hold** | — | Chồng lấn nhìn từ trên tối đa `54%` (ngoài 6 luật, cùng kiểu `seq04` track 8/10) | Chờ coach xác nhận chồng lấn có thuộc phạm vi kiểm định không (đặc điểm dữ liệu tổng hợp → Release; lỗi → Rework `LBL`). |
| `sequence_02` | `cam01, cam03, cam05` & `track 1–6, 8, 10` | **Release** | — | `0` cờ; độ lệch trung vị `0.11–0.13°`; `P2` xác nhận `cam03 f1` xe đỗ `1.13 px`, xe chạy không chồng `2.96–3.89 px` | Đạt toàn bộ tiêu chí cảm biến và nhãn 3D, bàn giao ngay. |
| `sequence_02` | `track 7` và `track 9` (`frame 0–17`) | **Hold** | — | Chồng lấn nhìn từ trên tối đa `71%`; tại `cam03 f1` `track 7` lệch `8.10 px` (`dy=+7.14`) và `track 9` `7.34 px` (`dy=-4.94`) ngược dấu | Chờ coach xác nhận cùng nhóm ca chồng lấn (`seq01 t8/10`, `seq04 t8/10`). |
| `sequence_03` | `cam05` (`frame 0–9`, kiểm thêm `f10–11`) | **Rework** | `SNS` / `PRC` | Xe chạy lệch `12.5 px`, xe đỗ `1.9 px` (hiệu `moving-static = 9.7 px`, `f0–9` đạt `6.3–13.8 px`) | Đồng bộ lại timestamp ảnh `cam05` để chênh `xe chạy − xe đỗ < 5 px` mọi frame; kiểm lại `f10–11` (`4.1` và `5.8 px`). |
| `sequence_03` | `track 2` đoạn `frame 6–9` | **Rework** | `LBL` | Góc `yaw` lật `180.0°` (`-180° → 0°` rồi quay lại ở frame 10; xe đỗ `0.48 m/s`) | Xoay lại `yaw` của `track 2` ở frame `6–9` thêm `180°` cho đúng chiều đầu xe. |
| `sequence_03` | `track 4` và `track 6` từ `frame 12–19` | **Rework** | `LBL` | Bước nhảy tâm `8.45 m` ở `frame 11→12` (`implied_speed = 84 m/s`) | Hoán đổi lại `track_id` giữa `track 4` và `track 6` từ frame 12 đến frame 19; phần `cam01, cam03` còn lại đạt chuẩn (`0.11–0.13°`). |
| `sequence_04` | `track 5` (`frame 0–19`) | **Rework** | `LBL` | Cuboid dài `l = 9.50 m` vượt trần `6.0 m` (cụm LiDAR thật dài `4.77 m`; `P4` xác nhận trên `cam01 f0`) | Co chiều dài cuboid `track 5` về `~4.77 m` suốt 20 frame. |
| `sequence_04` | `track 90` (`frame 4–11`) | **Rework** | `LBL` / `MDL` | `0` điểm LiDAR trong hộp suốt 8 frame (`det 2D` cách `149–158 px`; `P4` xác nhận trên `cam01 f4`) | Xóa hoàn toàn track box ma `track 90`; `cam01, cam03, cam05` đạt chuẩn calib/sync (`0.13–0.16°`). |
| `sequence_04` | `track 8` và `track 10` (`frame 0–19`) | **Hold** | — | Chồng lấn nhìn từ trên `44–97%` (`73%` tại `f4`, `97%` tại `f8`), 2 cụm LiDAR xuyên nhau (`~730` điểm), tốc độ đều `10.3 & 8.4 m/s` | Chờ coach xác nhận chồng lấn có thuộc phạm vi kiểm định không (đặc điểm dữ liệu tổng hợp → Release; lỗi → Rework `LBL`). |
| `sequence_05` | `cam01` từ `frame 12–19` | **Rework** | `SNS` | `calib_step = 0.75°` (~13 px); `P2` xác nhận `f11` khớp hộp, `f15` cả xe đỗ & xe chạy đều lệch sang trái ~13 px | Hiệu chuẩn lại ngoại tham số `cam01` từ frame 12 sao cho độ lệch trung vị `< 0.5°` (`< 9 px`); `cam01 f0–11` đạt chuẩn. |
| `sequence_05` | `track 3` và `track 8` từ `frame 15–19` | **Rework** | `LBL` | `implied_speed` `95 m/s` & `91 m/s` tại `f14→15`; `P2` xác nhận trên CVAT (`task 70`) hai xe tráo ID cho nhau | Hoán đổi lại `track_id` giữa `track 3` và `track 8` từ frame 15 đến frame 19; `cam03, cam05` đạt chuẩn calib/sync và `Release` sau khi sửa ID. |

## 5. Tổng hợp đóng góp và tuân thủ quy định

- Chi tiết đóng góp cá nhân và câu trả lời 3 câu Exit ticket của từng thành viên nằm trong `report/team/`:
  - `P1` Ngọ Đức Trinh: `report/team/2A202603088_NgoDucTrinh.md`
  - `P2` Giang Nguyễn Xuân Bách: `report/team/2A202603105_GiangNguyenXuanBach.md`
  - `P3` Đặng Hoàng Gia: [report/team/2A202603065_DangHoangGia.md](2A202603065_DangHoangGia.md)
  - `P4` Nguyễn Mạnh Đức: `report/team/2A202603153_NguyenManhDuc.md`
- **Minh bạch sử dụng AI & Bảo mật dữ liệu:** Nhóm chỉ sử dụng công cụ AI để phân tích thống kê trên dữ liệu số (`labels.json`, `calib_log.json`, `detections_2d.json`, `lidar/*.pcd`), kiểm tra cú pháp theo `labkit` và dàn trang bảng biểu cho `present.pdf`. Không đưa bất kỳ ảnh camera hay ảnh chụp màn hình CVAT nào vào AI, và không commit dữ liệu cảm biến hay ảnh lên kho Git công khai.
