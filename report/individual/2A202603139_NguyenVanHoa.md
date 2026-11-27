# Báo cáo Day 14 — Nguyễn Văn Hoa — 2A202603139

- Mã học viên dùng với `--student`: `139`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` và `min_points`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi rà tập A, tôi thấy model vẽ nhầm khá nhiều box vào bụi cỏ.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 27 | 5 | 0 | 13.1 |
| `best_config.json` | 24 | 5 | 0 | 12.2 |

- Tham số đã đổi trong `best_config.json`: `min_points` tăng từ `0` lên `5`; `score_thr` giữ ở `0.1`.
- Kết quả leave-one-out (`score_thr=0.1`, `min_points=5` được chọn ở cả ba lượt):
  - `s03f10`: chi phí 3.8, tốt nhất có thể 3.8.
  - `s04f10`: chi phí 2.2, tốt nhất có thể 1.0.
  - `s05f24`: chi phí 6.2, tốt nhất có thể 6.2.
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_139/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo chi phí sửa trên 3 frame tập A giảm khoảng 7%, từ 13.1 xuống 12.2.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_139/frames_B.txt --config d14_139/best_config.json --gt d14_139/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 215 | 14 | 4 | 80.5 |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Tập A chỉ có 3 frame để chọn ngưỡng, nên kết quả có thể không đại diện cho tập B.
- Chi phí được tính theo số box cần xóa, thêm và sửa, không phải thời gian thao tác thực tế trong CVAT.
