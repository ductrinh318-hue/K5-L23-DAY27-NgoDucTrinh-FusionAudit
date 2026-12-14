# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): NgoDucTrinh
- Lớp / Level: K5-L23
- Nhánh thực hiện: A (chỉ chỉnh ngưỡng)
- Repo nhóm: `K5-L23-DAY27-NgoDucTrinh-FusionAudit` (https://github.com/ductrinh318-hue/K5-L23-DAY27-NgoDucTrinh-FusionAudit)

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Ngọ Đức Trinh (Lead) | 2A202603088 | ductrinh318@gmail.com | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố, duyệt cuối trước `lock-d27`); kiểm `sequence_01` trên CVAT |
|   2 | Giang Nguyễn Xuân Bách | 2A202603105 | gnxuanbach@gmail.com | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, tạo task CVAT, điền `checked`/`correct`, giữ tên tệp); kiểm `sequence_02` |
|   3 | Đặng Hoàng Gia | 2A202603065 | danggia2412@gmail.com | P3 | Trưởng nhật ký (người duy nhất ghi `audit_log.csv`, giữ quỹ 30 lượt) kiêm Điều phối (giữ giờ, 5 slide `present.pdf`, `group_report.md`); kiểm `sequence_03` |
|   4 | Nguyễn Mạnh Đức | 2A202603153 | nguyenmanhduc17111@gmail.com | P4 | Trưởng QC (`qc6.csv`, `decision.md` theo đơn vị nhỏ nhất, kiểm mỗi nhận định có một con số); kiểm `sequence_04` |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 1–6 (tốc độ trung vị 0,36–0,58 m/s, `track_health_01.csv`)
- Xe chạy track: 7–10 (6,77–13,36 m/s)
- Nhân chứng đang bất đồng (nếu có): ở frame 0 không có; theo số liệu, độ lệch hình chiếu trung vị ở frame 0 là 0,07° (cam01), 0,07° (cam03), 0,09° (cam05), tức dưới 2 px, nên điểm LiDAR, cuboid và ảnh đồng ý. Bất đồng bắt đầu từ frame 8 ở cam03 (≈ 19 px cả xe đỗ lẫn xe chạy). P1 xác nhận lại bằng mắt trên CVAT.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
