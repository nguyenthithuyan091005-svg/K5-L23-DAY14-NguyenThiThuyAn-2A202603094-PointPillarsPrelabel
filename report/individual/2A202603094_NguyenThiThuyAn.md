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
