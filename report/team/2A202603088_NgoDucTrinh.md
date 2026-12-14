# Báo cáo cá nhân — Ngọ Đức Trinh · 2A202603088

## 1. Thông tin thành viên

- Họ tên: Ngọ Đức Trinh
- MSSV: 2A202603088
- Email: ductrinh318@gmail.com
- Bí danh & vai trò trong nhóm: P1, trưởng nhóm, Trưởng guideline: chốt 7 ngưỡng trong `ket-qua/thresholds.yaml` kèm lý do từ phân bố, duyệt cuối trước tag `lock-d27`, kiểm `sequence_01` trên CVAT.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: `v_max_car_ms: 30`. Tốc độ giữa hai frame liền nhau của mọi track thật tối đa 14,1 m/s (seq01 track 10), còn seq03 track 4 và 6 nhảy 84,4–84,5 m/s ở frame 11→12. Ngưỡng 30 m/s gấp đôi cực đại thật và vẫn thấp xa bước nhảy đổi ID. Sáu ngưỡng còn lại và lý do nằm trong `ket-qua/thresholds.yaml`.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_01`, track 3, cam01, frame 12 (cờ `size_drift` từ frame 10). **Đúng.** Trên ảnh, hộp dài hơn thân xe và dư ra phía sau; ở frame 9 cùng camera hộp vừa thân xe. Khớp với số liệu: chiều dài cuboid tăng từ 4,35 m lên 5,44 m (+25%) từ frame 10 trong khi điểm LiDAR và ảnh không đổi, nên đây là lỗi người gán nhãn (`LBL`). Tôi cũng xem cờ `calib_step` seq01 cam03: frame 7 hộp ôm khít, frame 10 cả xe đỗ (track 2) lẫn xe chạy (track 7) đều lệch sang phải so với thân xe, cùng hướng và cùng cỡ, khớp dấu hiệu calibration (script: 17,7 px và 20,5 px).
- Một lần đổi ý khi thấy số liệu mới: ban đầu định giữ `moving_px` mặc định 6,0. Khi xem chênh lệch xe chạy − xe đỗ trên 11 camera×sequence sạch (cực đại 4,5 px) và thấy seq03 cam05 frame 11 vẫn còn 5,8 px, tôi hạ xuống 5,0 để không bỏ sót lệch đồng bộ nhẹ hơn ở sequence 05. Tương tự, `no_support_frames` hạ từ 3 xuống 2 vì không track thật nào có frame dưới 10 điểm (thấp nhất 336 điểm).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so xe đỗ với xe chạy trên cùng camera và cùng khoảng frame. Tôi tự xem seq01 cam03 frame 10: hộp của xe đỗ và xe chạy cùng lệch sang phải như nhau, còn ở frame 7 hộp ôm khít. seq01 cam03 frame 8–19: xe đỗ 18,7 px, xe chạy 20,5 px, lệch như nhau nên là calibration (≈1,1°). seq03 cam05 frame 1–9: xe đỗ 1,9 px, xe chạy 12,5 px, chỉ xe chạy lệch nên là đồng bộ.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: toàn bộ `ket-qua/thresholds.yaml` (7 ngưỡng có `# lý do:`, `calib_deg` giữ 0,5). Số liệu lấy từ `track_health_01..04.csv` do `labkit --health` tạo và từ độ lệch theo frame trong `fusion_checks_l2.py`. Với ngưỡng này, bộ kiểm tra trên seq01–04 báo 8 cờ và `sequence_02` không có cờ nào.
- Sử dụng AI: Claude chạy script trên số liệu nhãn, LiDAR và mã nguồn, tính phân bố và soạn nháp `thresholds.yaml` cùng báo cáo này. Claude không xem ảnh camera hay ảnh chụp CVAT. Tôi kiểm lại bằng cách chạy lại `fusion_checks_l2.py` với ngưỡng mới và đối chiếu từng con số trong lý do với bảng `track_health`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa camera và LiDAR, không phải calibration, vì calibration làm xe đỗ lệch như xe chạy. Mã `SNS` (hoặc `PRC` nếu do bước xử lý timestamp). Ví dụ trong dữ liệu: seq03 cam05 frame 1–9, xe đỗ 1,9 px còn xe chạy 12,5 px.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để sequence 05 là phép thử độc lập. Nếu chỉnh ngưỡng sau khi thấy cờ của sequence 05 thì ngưỡng bị khớp theo chính dữ liệu kiểm tra, số cờ đúng/sai không còn cho biết bộ kiểm tra hoạt động thế nào trên dữ liệu mới. Tag `lock-d27` là bằng chứng ngưỡng có trước khi xem dữ liệu đó.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) Đổi ID: hai xe tráo track ID cho nhau, nên tâm track nhảy từ xe này sang xe kia. (2) Box một frame đặt sai chỗ (gán nhầm hoặc box ma) rồi quay lại. Mở ảnh camera thấy xe ở frame ngay sau bước nhảy: nếu box mang ID đó đang ôm một xe khác và xe cũ mang ID khác thì là đổi ID; nếu box nằm ở chỗ không có xe thì là box sai chỗ. Trong dữ liệu, seq03 track 4 và 6 cùng nhảy 84 m/s ở frame 11→12 và kích thước cùng đổi khoảng 4%, nghiêng về đổi ID.
