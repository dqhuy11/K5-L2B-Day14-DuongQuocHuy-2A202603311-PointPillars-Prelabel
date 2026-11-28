# Báo cáo Day 14 — Dương Quốc Huy — 2A202603311

- Mã học viên dùng với `--student`: `2A202603311`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` lên khoảng 0.3–0.4, kết hợp `min_points=5`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa nhiều hơn hẳn box sót. Cấu hình gốc ra 103 box cho 3 frame, phần lớn là Cyclist/Pedestrian nằm trong bụi cây, dải phân cách ven đường, ít điểm LiDAR; khi sửa tôi phải xóa khoảng 79 box và chỉ thêm 1–2 box bị sót. Vì vậy lọc mạnh hơn theo score và số điểm sẽ cắt được nhiều box thừa (mỗi box 0.3) mà ít làm mất vật thật. Rủi ro: nếu `score_thr` quá cao (0.5) hoặc `min_points=10` thì có thể mất các xe ở xa 35–50 m vốn có score thấp và ít điểm, mỗi vật bị sót tốn 1.0 nên chi phí có thể tăng lại.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
