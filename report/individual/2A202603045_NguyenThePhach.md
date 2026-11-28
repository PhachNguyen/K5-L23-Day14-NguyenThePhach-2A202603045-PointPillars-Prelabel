# Báo cáo Day 14 — Nguyen The Phach — 2A202603045

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603045`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, thử tăng từ 0.1 lên khoảng 0.3.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ảnh pre-label cho thấy có khá nhiều hộp đỏ ở xa và quanh các cụm điểm thưa; một số hình chiếu camera có hộp chưa ôm sát phương tiện. Tôi dự đoán tăng ngưỡng điểm sẽ loại bớt dự đoán yếu, giảm số hộp phải xóa hoặc sửa. Đổi lại, có thể bỏ sót xe xa và làm tăng số hộp cần thêm. Đây là dự đoán định tính từ ảnh pre-label trước khi sweep; kết quả cần được đối chiếu với nhãn A.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |  41 |    2 |   1 |    14.8 |
| `best_config.json` |  29 |    2 |   1 |    11.2 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0.1 lên 0.3 và `min_points` từ 0 lên 10.
- Kết quả leave-one-out: bỏ `s02f11`, cấu hình chọn là `score_thr=0.4`, `min_points=10`, chi phí 6.3 (tốt nhất có thể 4.2); bỏ `s04f12`, cấu hình chọn là `score_thr=0.3`, `min_points=10`, chi phí 2.4 (tốt nhất có thể 1.8); bỏ `s05f15`, cấu hình chọn là `score_thr=0.3`, `min_points=10`, chi phí 4.6 (tốt nhất có thể 3.5).
- `min_points=10` ổn định ở cả ba lượt; `score_thr` là 0.3 ở hai lượt và 0.4 ở một lượt. Cấu hình toàn tập chọn 0.3/10; leave-one-out cho thấy kết quả thay đổi theo frame và tập A chỉ có ba frame.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603045/compare/s02f11.jpg)

- `scripts/pp_compare.py` báo giảm 24% công sửa trên tập A: tổng chi phí gốc 14.8, tuned 11.2. Theo từng frame: `s02f11` 4.5 → 4.2, `s04f12` 5.4 → 2.4, `s05f15` 4.9 → 4.6.
- Dự đoán tăng `score_thr` lên khoảng 0.3 được kết quả A ủng hộ: cấu hình tốt nhất dùng `score_thr=0.3` và `min_points=10`, giảm số hộp phải xóa từ 41 xuống 29 trong khi số hộp thêm và sửa giữ nguyên. Vì sweep đổi cả hai tham số, không thể quy toàn bộ mức giảm cho riêng `score_thr`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
| 101 |   30 |   3 |    61.8 |

- Loại thao tác tốn chi phí nhất ở tập B: xóa 101 hộp (30.3 điểm chi phí), sát với thêm 30 hộp (30.0 điểm); sửa 3 hộp (1.5 điểm).

## 5. Giới hạn

- Tập A chỉ có 3 frame nên cấu hình tốt nhất có thể không tổng quát cho dữ liệu khác.
- Model được huấn luyện trên KITTI, không có lớp Truck/Bus riêng và có thể bỏ sót hoặc phân loại sai đối tượng VF.
- Chi phí 0.3 × xóa + 1.0 × thêm + 0.5 × sửa là công thức của bài lab, không phải thời gian sửa thực tế; kết quả còn phụ thuộc việc gán nhãn thủ công và ngưỡng ghép hộp.
