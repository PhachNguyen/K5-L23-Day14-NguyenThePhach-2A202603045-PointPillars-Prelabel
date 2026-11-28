# Báo cáo Day 14 — Nguyễn Thế Phách — 2A202603045

- Mã học viên dùng với `--student`: `2A202603045`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số được dự đoán giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên khoảng 0.3.
- Cơ sở dự đoán: Ảnh BEV tập A có nhiều hộp đỏ ở xa và quanh các cụm điểm thưa; một số hộp chiếu lên camera chưa ôm sát phương tiện. Tăng ngưỡng điểm có thể loại bớt dự đoán yếu, giảm số hộp cần xóa hoặc sửa. Đổi lại, xe ở xa có thể bị bỏ sót, làm tăng số hộp cần thêm. Đây là dự đoán định tính dựa trên ảnh pre-label, được ghi nhận trước khi chạy sweep.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 41 | 2 | 1 | 14.8 |
| `best_config.json` | 29 | 2 | 1 | 11.2 |

- Tham số thay đổi trong `best_config.json`: `score_thr` từ 0.1 lên 0.3; `min_points` từ 0 lên 10.
- Kết quả leave-one-out: bỏ `s02f11`, cấu hình được chọn là `score_thr=0.4`, `min_points=10`, chi phí 6.3 (tốt nhất có thể 4.2); bỏ `s04f12`, cấu hình được chọn là `score_thr=0.3`, `min_points=10`, chi phí 2.4 (tốt nhất có thể 1.8); bỏ `s05f15`, cấu hình được chọn là `score_thr=0.3`, `min_points=10`, chi phí 4.6 (tốt nhất có thể 3.5).
- `min_points=10` ổn định ở cả ba lượt; `score_thr` là 0.3 ở hai lượt và 0.4 ở một lượt. Cấu hình tối ưu trên toàn tập là 0.3/10. Kết quả leave-one-out thay đổi theo frame, trong khi tập A chỉ gồm ba frame.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và tuned trên frame s02f11](../../d14_2A202603045/compare/s02f11.jpg)

- `scripts/pp_compare.py` ghi nhận chi phí sửa trên tập A giảm 24%: từ 14.8 với cấu hình gốc xuống 11.2 với cấu hình tuned. Theo từng frame: `s02f11` 4.5 → 4.2, `s04f12` 5.4 → 2.4, `s05f15` 4.9 → 4.6.
- Dự đoán tăng `score_thr` lên khoảng 0.3 được kết quả A ủng hộ: cấu hình tối ưu dùng `score_thr=0.3` và `min_points=10`, giảm số hộp cần xóa từ 41 xuống 29 trong khi số hộp thêm và sửa giữ nguyên. Vì sweep thay đổi đồng thời cả hai tham số, không thể quy toàn bộ mức giảm cho riêng `score_thr`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603045/frames_B.txt --config d14_2A202603045/best_config.json --gt d14_2A202603045/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 101 | 30 | 3 | 61.8 |

- Xóa là thao tác có chi phí cao nhất: 101 hộp, tương đương 30.3 điểm; thêm 30 hộp tương đương 30.0 điểm; sửa 3 hộp tương đương 1.5 điểm.

## 5. Giới hạn

- Tập A chỉ có ba frame nên cấu hình tốt nhất có thể không tổng quát cho dữ liệu khác.
- Model được huấn luyện trên KITTI, không có lớp Truck/Bus riêng và có thể bỏ sót hoặc phân loại sai đối tượng VF.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là công thức của bài lab, không phải thời gian sửa thực tế. Kết quả cũng phụ thuộc vào chất lượng gán nhãn và ngưỡng ghép hộp.
