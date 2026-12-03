# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo**: `yolo26n.pt` (COCO). Mỗi vòng train khởi tạo lại từ weight này.
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30 ảnh; 81 `car`, 10 `truck`, 4 `pedestrian` (95 box tổng cộng).
- **Cách chọn 20 ảnh vòng 0 và lý do**: danh sách trải trên 7 đoạn ghi trong pool (R01, R02, R03, R07, R08, R09, R10), mỗi đoạn có 2–3 ảnh và các ảnh cùng đoạn cách nhau ít nhất 3 giây. Như vậy, tập ảnh không tập trung vào một đoạn ghi. Chọn --seed 42.
- **Quy ước tự thêm khi gán nhãn** (kèm ID ảnh nếu có): gán nhãn theo `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.807 | 0.765 | 0.789 | 0.777 | 0.817 | 0.809 | 0.795 |
| round0 | 20 | 0.696 | 0.737 | 0.884 | 0.804 | 0.884 | 0.721 | 0.482 |
| round1 | 35 | 0.769 | 0.680 | 0.874 | 0.765 | 0.878 | 0.716 | 0.713 |
| round2 | 50 | 0.789 | 0.677 | 0.884 | 0.767 | 0.862 | 0.813 | 0.692 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 74 / 2 / 0 / 8 / 5 | `d19_271.jpg` (uncertainty 0.9246): điểm cao nhất trong các ảnh được chọn cho vòng này, tức các dự đoán trên ảnh còn nhiều bất định. |
| round2 | 15 / 15 | 45 / 1 / 3 / 3 / 2 | `d19_237.jpg` (uncertainty 0.8224): một trong các ảnh được chọn vì dự đoán còn bất định. |

## 4. Phân tích

- **So sánh với baseline COCO**: round2 có mAP50 0.789, thấp hơn baseline 0.807 (−0.018). AP50 `car` tăng 0.817 → 0.862 (+0.045), `truck` tăng 0.809 → 0.813 (+0.004), còn `pedestrian` giảm 0.795 → 0.692 (−0.104). mAP50 qua các vòng lần lượt là 0.696, 0.769 và 0.789.
- So với baseline, `car` cải thiện nhiều nhất; `pedestrian` giảm nhiều nhất. Test chỉ có 4 box `pedestrian`, nên kết quả lớp này dễ dao động. `truck` gần mức baseline nhất, với 10 box test.
- **Lỗi theo ID ảnh**:
  - Bỏ sót: `d19_139.jpg` có một box `car` 20 × 18 px nhưng không có dự đoán khớp ở ngưỡng đánh giá. Kích thước nhỏ có thể khiến model khó nhận ra.
  - Nhận nhầm: ở `d19_212.jpg`, model dự đoán box `truck` thật thành `car` (confidence 0.7803). Có thể hai lớp xe có hình dáng gần nhau trong ảnh này.
- Vòng 0 trải ảnh trên 7 đoạn ghi. Các vòng sau, model chọn ảnh theo độ bất định rồi lọc ảnh quá gần về thời gian hoặc gần như trùng nhau. Ví dụ: `d19_271.jpg` được chọn cho round1, `d19_237.jpg` cho round2.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test có 30 ảnh từ ba đoạn ghi: 81 box `car`, 10 `truck`, 4 `pedestrian`. Vì ảnh chỉ đến từ ba đoạn và số box `pedestrian` ít, kết quả chưa đại diện cho các đoạn ghi hoặc tình huống giao thông khác.
- Kết quả train cuối trong repo là round2. `selections/round3.txt` có 15 ảnh nhưng chưa có nhãn hoặc kết quả train.
