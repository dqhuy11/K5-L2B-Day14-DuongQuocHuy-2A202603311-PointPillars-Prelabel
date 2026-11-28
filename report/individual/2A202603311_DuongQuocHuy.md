# Báo cáo Day 14 — Dương Quốc Huy — 2A202603311

- Mã học viên dùng với `--student`: `2A202603311`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` lên khoảng 0.3–0.4, kết hợp `min_points=5`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa nhiều hơn hẳn box sót. Cấu hình gốc ra 103 box cho 3 frame, phần lớn là Cyclist/Pedestrian nằm trong bụi cây, dải phân cách ven đường, ít điểm LiDAR; khi sửa tôi phải xóa khoảng 79 box và chỉ thêm 1–2 box bị sót. Vì vậy lọc mạnh hơn theo score và số điểm sẽ cắt được nhiều box thừa (mỗi box 0.3) mà ít làm mất vật thật. Rủi ro: nếu `score_thr` quá cao (0.5) hoặc `min_points=10` thì có thể mất các xe ở xa 35–50 m vốn có score thấp và ít điểm, mỗi vật bị sót tốn 1.0 nên chi phí có thể tăng lại.

## 2. Tập A: sửa tay và tune

Nhãn tham chiếu `ref_A.json` có 25 box (s02f46: 6, s03f40: 6, s04f14: 13). Khi sửa tập A tôi chủ yếu xóa box thừa (79/103 box của cấu hình gốc là Cyclist/Pedestrian/Car giả trong bụi cây, dải phân cách). Tôi chỉ thêm 1 box ở s04f14, nhưng box này có tâm cách LiDAR khoảng 57 m nên nằm ngoài vùng chấm 50 m và không được tính. Các box Car còn lại tôi giữ gần như nguyên kích thước của model.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 79 | 0 | 0 | 23.7 |
| `best_config.json` (`score_thr=0.5`) | 7 | 4 | 0 | 6.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5. `min_points` giữ 0.
- Sweep 15 cấu hình (`score_thr` 0.1–0.5 × `min_points` 0/5/10): chi phí giảm dần theo `score_thr` (23.7 → 23.4 → 18.3 → 11.2 → 6.1). `min_points` gần như không ảnh hưởng: chỉ giảm 0.3–0.6 ở `score_thr` 0.1–0.3 và không đổi ở 0.4–0.5.
- Kết quả leave-one-out:
  ```
  s02f46: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.5 (tốt nhất có thể 2.5)
  s03f40: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.0 (tốt nhất có thể 2.0)
  s04f14: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.6 (tốt nhất có thể 1.6)
  ```
- Cấu hình ổn định trên từng frame: bỏ frame nào ra thì 2 frame còn lại vẫn chọn `score_thr=0.5`, và trên frame bỏ ra nó đạt đúng chi phí tốt nhất có thể. Vì vậy tôi chọn nó cho tập B. Tuy nhiên 0.5 là giá trị lớn nhất của lưới, nên chưa biết giá trị cao hơn có tốt hơn không. Ngoài ra nhãn A của tôi gần như chỉ gồm việc xóa, nên sweep có xu hướng ưu tiên lọc mạnh; kết quả này phụ thuộc vào chất lượng nhãn tham chiếu.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603311/compare/s02f46.jpg)

- `scripts/pp_compare.py` báo giảm 74% công sửa trên tập A (23.7 → 6.1; s02f46: 10.5 → 2.5, s03f40: 9.6 → 2.0, s04f14: 3.6 → 1.6).
- Dự đoán ở mục 1 đúng một phần:
  - Đúng về tham số: `score_thr` là tham số quyết định. Số box cần xóa giảm từ 79 xuống 7, đúng như nhận định box thừa có score thấp.
  - Sai về `min_points`: tôi đoán `min_points=5` giúp thêm, nhưng thực tế gần như không đổi. Có thể box thừa trong bụi cây vẫn chứa nhiều điểm LiDAR (lá cây, hàng rào) nên lọc theo số điểm không loại được chúng.
  - Sai về mức: tôi đoán 0.3–0.4, nhưng tốt nhất là 0.5.
  - Đúng về rủi ro: ở 0.5 có 4 vật thật bị lọc mất (thêm 4, mỗi vật 1.0 điểm). Trong ảnh s02f46 bên phải, box xanh dương phía sau xe là xe bị sót, cạnh nó là một box đỏ không khớp. Dù vậy, phần xóa giảm (72 × 0.3 = 21.6) lớn hơn nhiều phần thêm tăng (4 × 1.0) nên tổng chi phí vẫn giảm.

## 4. Tập B

> Trạng thái: đã tạo `pred_B.json` (12 frame, cấu hình `best_config.json`). Tập B chưa được sửa trên CVAT nên chưa có `ref_B.json` và số đo; sẽ cập nhật ở commit sau.

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603311/frames_B.txt --config d14_2A202603311/best_config.json --gt d14_2A202603311/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Chỉ có 3 frame để tune; leave-one-out ổn định nhưng 3 frame vẫn quá ít để khẳng định cấu hình tốt cho cả bộ dữ liệu.
- Nhãn tham chiếu tập A chủ yếu là xóa box, chỉ thêm 1 box (nằm ngoài 50 m), nên chi phí đo được thiên về việc xóa; nếu nhãn A thêm đủ vật bị sót thì cấu hình tốt nhất có thể khác.
- `score_thr=0.5` nằm ở biên lưới sweep, chưa thử giá trị cao hơn.
- Model học trên KITTI (LiDAR 64 tia, chỉ phía trước, 3 lớp): không biết Truck/Bus, hay sinh Cyclist/Pedestrian giả trong bụi cây ven đường của dữ liệu VF.
- Chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` là công thức do đề đặt, không phải thời gian sửa thật; mức giảm 74% không có nghĩa là tiết kiệm 74% thời gian gán nhãn.
