# Báo cáo cá nhân — Nguyễn Mạnh Đức · 2A202603153

## 1. Thông tin thành viên

- Họ tên: Nguyễn Mạnh Đức
- MSSV: 2A202603153
- Email: nguyenmanhduc17111@gmail.com
- Bí danh & vai trò trong nhóm: P4, Trưởng QC: lập `ket-qua/qc6.csv`, viết `ket-qua/decision.md` theo đơn vị nhỏ nhất, kiểm mỗi nhận định có một con số; giữ máy CVAT của `sequence_04` (task #52).

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: không chốt ngưỡng (việc của P1). Đối chiếu ngưỡng nhóm trên seq04: `no_support_frames: 2` vẫn bắt track 90 (0 điểm LiDAR ở 8 frame), và seq04 ra đúng 2 cờ như với ngưỡng mặc định, không thêm cờ sai.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): seq04 · frame 0 · track 5 · cam01, cờ `size_plausible` **đúng**. Box dài khoảng gấp đôi khối xe trên ảnh; số liệu: l = 9,50 m nhưng điểm LiDAR trong box chỉ trải 4,77 m (track 1 đối chứng: box 4,58 m, điểm 4,58 m). Thêm: seq04 · frame 4 · track 90 · cam01, cờ `no_support` **đúng**: không có xe dưới box, 0 điểm LiDAR ở cả 8 frame → box ma.
- Một lần đổi ý khi thấy số liệu mới: khi mở frame 4 cam01, tôi thấy track 8 và 10 trùng trên một khối xe và nghĩ là đổi ID hoặc box nhân đôi. Số liệu cho thấy không phải: hai track chạy đều 10,3 và 8,4 m/s, không có bước nhảy; khoảng cách tâm đổi dần từ +1,74 m sang −2,36 m; LiDAR có hai cụm điểm xuyên qua nhau (~730 điểm ≈ 2 × 370 của một xe). Tôi chuyển sang Hold, chờ coach, thay vì ghi Rework.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so độ lệch trung vị xe đỗ với xe chạy trên cùng camera. seq04: cam01 2,6 / 2,1 px, cam03 1,8 / 2,9 px, cam05 3,1 / 2,3 px, cả hai nhóm đều thấp và chênh ≤ 1,1 px nên không có lỗi calibration hay đồng bộ. Track 5 lệch 9,3 px trên cam01 nhưng các xe đỗ khác cùng camera chỉ 1,7–5,1 px, nên đó là do box dài sai, không phải calibration.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: toàn bộ `ket-qua/qc6.csv` (15 dòng camera × sequence, cả 5 sequence đã kiểm: 11 Rework, 4 Release, theo quy tắc nhóm "lỗi nhãn của một track → Rework `LBL` ở mọi camera track đó hiện lên") và `ket-qua/decision.md`. Ba dòng seq04 trong `ket-qua/audit_log.csv` (track 5, track 90, track 8/10; P3 ghi theo kết quả P4 gửi) và giá trị `checked`/`correct` của 2 cờ seq04 trong `ket-qua/flags_04.csv` (P2 điền).
- Sử dụng AI: Claude chạy script trên số liệu nhãn, LiDAR, calibration và mã nguồn (độ lệch theo camera, số điểm trong box, chồng lấn nhìn từ trên), đóng gói task CVAT seq04 và soạn nháp `qc6.csv`, `decision.md` và báo cáo này. Claude không xem ảnh camera; mọi kết luận về ảnh do tôi tự mở trên CVAT. Tôi kiểm lại bằng cách xem trực tiếp 2 cờ seq04 trên CVAT và đối chiếu số trong `decision.md` với `track_health_04.csv` và `flags_04.csv`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa camera và LiDAR. Nếu là calibration thì xe đỗ cũng lệch như xe chạy; ở đây chỉ xe chạy lệch vì trong khoảng lệch thời gian xe chạy đã đi thêm một đoạn, còn xe đỗ thì không. Mã `SNS` (hoặc `PRC` nếu lỗi nằm ở bước xử lý timestamp). Ví dụ trong lab: seq03 cam05 frame 0–9, xe đỗ 1,9 px nhưng xe chạy 12,5 px → đồng bộ; ngược lại seq01 cam03 từ frame 8, xe đỗ 18,7 px ≈ xe chạy 20,5 px → calibration.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để sequence 05 là phép thử độc lập cho bộ kiểm tra. Nếu xem kết quả seq05 rồi mới chỉnh ngưỡng thì ngưỡng đã khớp theo chính dữ liệu kiểm tra, số cờ đúng/sai trên seq05 không còn cho biết bộ kiểm tra làm việc thế nào trên dữ liệu mới (giống chấm điểm mô hình trên tập đã dùng để huấn luyện). Tag `lock-d27` là bằng chứng ngưỡng có trước khi thấy seq05, và coach chấm ngưỡng tại đúng commit đó.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: 80 m/s nghĩa là tâm box nhảy 8 m trong 0,1 s, xe con không làm được. Hai nguyên nhân: (1) đổi ID — hai xe tráo track ID nên tâm track nhảy từ xe này sang xe kia; (2) box của một frame đặt sai chỗ (gán nhầm vị trí hoặc box ma) rồi quay lại. Một lượt mở ảnh: mở frame ngay sau bước nhảy trên camera thấy track đó. Nếu box mang ID này đang ôm một xe khác (và xe cũ mang ID khác) thì là đổi ID; nếu box nằm ở chỗ không có xe thì là box đặt sai. Trong lab: seq03 track 4 và track 6 cùng nhảy 84 m/s ở frame 11→12, hai track nhảy cùng lúc nên nghiêng về đổi ID.
