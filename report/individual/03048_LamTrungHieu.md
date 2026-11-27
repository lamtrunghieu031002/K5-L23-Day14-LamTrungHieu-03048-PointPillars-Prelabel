# Báo cáo Day 14 — Lâm Trung Hiếu — 03048


- Mã học viên dùng với `--student`: `048`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên 0.3.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều. Có những box có điểm LiDAR nhưng thực tế không có xe.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 66 | 5 | 1 | 25.3 |
| `best_config.json` (`score_thr=0.5`, `min_points=0`) | 9 | 7 | 1 | 10.2 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5 (`min_points` giữ 0; với `score_thr=0.5` thì `min_points` 0/5/10 cho cùng chi phí 10.2).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f29: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.3 (tốt nhất có thể 1.3)
  s03f33: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.2 (tốt nhất có thể 3.4)
  s04f03: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.5 (tốt nhất có thể 4.1)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Không hoàn toàn ổn định. Khi bỏ s01f29 hoặc s04f03 ra, cấu hình chọn từ 2 frame còn lại vẫn là `score_thr=0.5`. Nhưng khi bỏ s03f33 thì cấu hình chọn là `score_thr=0.4`, và trên s03f33 nó cho 5.2 so với tốt nhất 3.4 (chênh 1.8). Ngược lại, s04f03 lại thích `score_thr=0.4` (4.1) hơn 0.5 (5.5), vì ở frame này ngưỡng 0.5 cắt mất cả box đúng. Tôi vẫn chọn `score_thr=0.5` vì nó có tổng chi phí thấp nhất (10.2, so với 11.8 của 0.4) và được chọn ở 2/3 lượt leave-one-out. `min_points` không ảnh hưởng ở ngưỡng này nên giữ 0 cho đơn giản. Rủi ro là ngưỡng cao có thể làm sót box ở tập B, nhất là xe xa hoặc bị che khuất có score thấp.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_048/compare/s01f29.jpg)

- `scripts/pp_compare.py` báo giảm 60% công sửa trên tập A (25.3 → 10.2; s01f29 9.4 → 1.3, s03f33 10.3 → 3.4, s04f03 5.6 → 5.5).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng về hướng và tham số, nhưng sai về mức ngưỡng. Tôi đoán `score_thr` là tham số quan trọng nhất và cần tăng lên vì box thừa nhiều, điều này đúng: ở cấu hình gốc, số box phải xóa là 66, chiếm 19.8/25.3 điểm chi phí. Tuy nhiên ngưỡng 0.3 tôi đoán chỉ giảm số xóa xuống 40 (chi phí 17.5). Ngưỡng tốt nhất là 0.5, giảm số xóa xuống 9 (chi phí 2.7). Đổi lại, số box phải thêm tăng từ 5 lên 7 (+2 điểm), vì ngưỡng cao cắt mất 2 box đúng. Số box phải sửa giữ nguyên 1. Vì xóa box thừa chỉ tốn 0.3 còn thêm box sót tốn 1, chỉ nên tăng ngưỡng đến khi lượng box thừa bớt đi không còn bù được số box đúng bị mất. Ở tập A, điểm đó là 0.5. `min_points` gần như không có tác dụng, vì các box thừa thường vẫn có đủ điểm LiDAR.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_048/frames_B.txt --config d14_048/best_config.json --gt d14_048/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 34 | 14 | 1 | 24.7 |

GT 136 box, dự đoán 156 box, khớp 122. Trung bình khoảng 2.1 điểm/frame, thấp hơn tập A sau tune (10.2 / 3 frame ≈ 3.4 điểm/frame). Frame tốn nhất là s05f23 (3.8: thêm 3 box), rẻ nhất là s03f41 (0.6).

- Loại box tốn công sửa nhất ở tập B: **Cyclist**, gần ngang với Car. Theo ước lượng khớp tâm box, Cyclist có khoảng 15 box thừa (xe đạp/xe máy dựng không người, gốc cây, cột biển báo bị nhận nhầm) và 5 box sót (xe máy có người lái): 15 × 0.3 + 5 × 1 ≈ 9.5 điểm. Car có khoảng 18 box thừa, chủ yếu nằm trên bụi cây và dải phân cách, và 4 box sót: ≈ 9.4 điểm. Ngoài ra, 3 box sót thuộc lớp model không có (2 Bus, 1 Truck) và 1 Pedestrian. Mỗi box sót tốn 1 điểm nên dù ít box, phần thêm vẫn chiếm 14/24.7 điểm chi phí.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Tune trên quá ít dữ liệu:** chỉ 3 frame tập A, và leave-one-out cho thấy cấu hình chọn thay đổi khi bỏ s03f33. Ngưỡng 0.5 có thể đang overfit với 3 frame này và chưa chắc tối ưu cho tập B hay dữ liệu khác.
  2. **Model không khớp miền dữ liệu:** PointPillars train trên KITTI, khác cảm biến và môi trường với dữ liệu VF, nên score không được hiệu chỉnh tốt. Model cũng không có lớp Truck/Bus, nên các xe này hoặc bị sót, hoặc bị gán nhầm lớp/kích thước và vẫn phải thêm hoặc sửa tay.
  3. **Chi phí là công thức quy ước:** các trọng số xóa 0.3, thêm 1, sửa 0.5 chưa phải thời gian sửa thật trên CVAT. Chẳng hạn, sửa góc quay của một box có thể tốn thời gian hơn thêm một box mới.
  4. **Nhãn tham chiếu do chính tôi sửa:** `ref_A.json` mang sai số và cách hiểu chủ quan của một người gán nhãn. Ngoài ra, chỉ box trong phạm vi 50 m mới được chấm.
  5. **Chỉ quét 2 tham số:** `score_thr` và `min_points`. Chưa thử ngưỡng NMS, lọc theo kích thước box hay ngưỡng riêng cho từng lớp.
