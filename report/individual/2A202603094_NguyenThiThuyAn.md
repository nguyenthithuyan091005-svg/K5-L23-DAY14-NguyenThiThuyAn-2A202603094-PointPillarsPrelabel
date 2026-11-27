# Báo cáo Day 14 — Nguyễn Thị Thúy An — 2A202603094

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `094`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên khoảng 0.4 (có thể 0.3 đến 0.5). `min_points` ít tác dụng.
- Vì sao: Trên ảnh BEV và 7 camera của tập A, cấu hình gốc có quá nhiều hộp thừa. Nhiều hộp Cyclist và Car nằm trên bụi cây, hàng rào hoặc dải phân cách, trong khi vật thật chỉ là một phần nhỏ. Sau khi sửa tay, tôi phải xóa 63 hộp và chỉ thêm 12 hộp (sửa 9), nên hộp thừa là nguồn công sửa chính, không phải hộp sót. Các hộp thừa này phần lớn có score thấp: trong phạm vi 50 m, 40 trên 63 hộp thừa có score dưới 0.4 và 51 hộp dưới 0.5, trong khi chỉ 4 trên 45 hộp khớp nhãn có score dưới 0.4 và 11 hộp dưới 0.5. Vì vậy nâng `score_thr` lên 0.4 sẽ bỏ phần lớn hộp thừa nhưng ít mất hộp đúng. Tôi không đặt cao hơn 0.5 vì thêm một hộp bị sót tốn 1.0, đắt gấp hơn 3 lần xóa một hộp thừa (0.3). `min_points` ít giúp vì hộp thừa vẫn có nhiều điểm (trung vị 78 điểm, chỉ 3 hộp dưới 10 điểm), vì đó là các cụm điểm của cây và hàng rào chứ không phải nhiễu thưa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 63 | 12 | 9 | 35.4 |
| `best_config.json` | 23 | 16 | 7 | 26.4 |

- Tham số đã đổi trong `best_config.json`: chỉ `score_thr` từ 0.1 lên 0.4. `min_points` giữ 0 vì ba mức 0, 5, 10 đều cho cùng chi phí 26.4 ở `score_thr=0.4`. Mức 0.5 tệ hơn (29.1: xóa 12 nhưng thêm 23).
- Kết quả leave-one-out (các dòng `scripts/pp_sweep.py` in ra):

```
s01f54: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 13.9 (tốt nhất có thể 12.9)
s02f24: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.9 (tốt nhất có thể 5.9)
s04f05: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 6.6 (tốt nhất có thể 6.1)
```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Có. Cả ba lần bỏ một frame đều chọn lại đúng `score_thr=0.4`, `min_points=0`, và chi phí trên frame bỏ ra chỉ cao hơn mức tốt nhất có thể tối đa 1.0 (13.9 so với 12.9 ở s01f54). Tôi chọn nó vì lựa chọn không đổi khi bỏ từng frame và chi phí thấp nhất trong 15 cấu hình. Tuy vậy vẫn chỉ dựa trên 3 frame và nhãn tham chiếu do chính tôi sửa, nên kết luận chưa chắc đúng với frame khác (xem mục 5).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_094/compare/s02f24.jpg)

- `scripts/pp_compare.py` báo giảm 25% công sửa trên tập A (tổng chi phí 35.4 xuống 26.4). Theo từng frame: s01f54 từ 17.4 xuống 13.9, s02f24 từ 11.0 xuống 5.9, s04f05 từ 7.0 xuống 6.6. Ảnh trên là s02f24, frame giảm nhiều nhất.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng phần chính. Tôi dự đoán `score_thr` quanh 0.4 là tham số giảm công sửa nhiều nhất và `min_points` ít tác dụng; sweep chọn đúng `score_thr=0.4` và `min_points` không đổi kết quả. Số hộp xóa giảm mạnh từ 63 xuống 23, tiết kiệm khoảng 12 điểm chi phí (40 hộp × 0.3). Lệch nhỏ: số hộp thêm tăng từ 12 lên 16, vì ngưỡng 0.4 làm mất thêm 4 hộp đúng có score thấp, mỗi hộp tốn 1.0, nên chi phí chỉ giảm từ 35.4 xuống 26.4 chứ không giảm hết phần hộp xóa. Số hộp sửa giảm từ 9 xuống 7. Ngưỡng 0.5 cho thấy rõ sự đánh đổi này: xóa giảm còn 12 nhưng thêm tăng lên 23, chi phí tăng lại lên 29.1.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_094/frames_B.txt --config d14_094/best_config.json --gt d14_094/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 93 | 39 | 47 | 90.4 |

- Loại box tốn công sửa nhất ở tập B: **Car**, khoảng 43.9 trên tổng 90.4 điểm chi phí (xóa 63 hộp = 18.9, thêm 5 hộp = 5.0, sửa 40 hộp = 20.0). Trong 47 hộp phải sửa, 45 hộp sai kích thước (một kích thước lệch quá 0.2 m), chỉ 3 hộp sai tâm, 4 hộp sai hướng và 2 hộp sai lớp. Tính theo từng hộp, loại tốn nhất là hộp bị sót phải thêm: 39 hộp thêm (39.0 điểm) gồm Pedestrian 12, Truck 10, Cyclist 9, Car 5 và Bus 3. Truck và Bus (13 hộp thêm) là hai lớp mà model KITTI không có sẵn. Cyclist cũng là loại hay bị xóa (29 hộp). Theo từng frame, `s02f15` tốn nhất (12.7) và `s04f42` ít nhất (2.1).

## 5. Giới hạn

- Model KITTI không có lớp Truck và Bus nên bỏ qua hai loại này. Các hộp Truck và Bus đều là hộp bị sót, tôi phải thêm tay (tập B: 10 Truck và 3 Bus trong 39 hộp thêm).
- Các hộp model tạo ra thường bị treo lơ lửng, đáy không sát mặt đường và không ôm sát đám điểm, nên tôi phải hạ đáy hoặc chỉnh lại kích thước (ở tập B, 45 trong 47 hộp cần sửa là do sai kích thước).
- Hộp Cyclist và Car bị thừa xuất hiện nhiều ở hàng cây và bụi cây, vì cụm điểm của cây giống vật thể. Tập B có 29 hộp Cyclist và 63 hộp Car phải xóa.
