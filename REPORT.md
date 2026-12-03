# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** yolo26x.pt
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30 ảnh, car 81, truck 11, pedestrian 12
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: default
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có): không có quy ước thêm

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model    | Ảnh train | mAP50 | Precision | Recall |    F1 | AP50 car | AP50 truck | AP50 pedestrian |
| -------- | --------: | ----: | --------: | -----: | ----: | -------: | ---------: | --------------: |
| baseline |         0 | 0.907 |     0.916 |  0.942 | 0.929 |    0.938 |      0.902 |           0.882 |
| round0   |        20 | 0.776 |     0.833 |  0.865 | 0.849 |    0.952 |      0.496 |           0.881 |
| round1   |        35 | 0.804 |     0.887 |  0.904 | 0.895 |    0.965 |      0.573 |           0.876 |
| round2   |        50 | 0.801 |     0.912 |  0.894 | 0.903 |    0.945 |      0.591 |           0.866 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng   | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân                                                                                                                                                        |
| ------ | ---------------------------------: | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| round1 |                            15 / 15 | 64 / 0 / 1 / 4 / 7                        | `d19_045.jpg`: điểm bất định 0,8473, có 5 box ở ngưỡng confidence 0,05. Ảnh có nhiều xe ở xa, kích thước nhỏ và vùng bóng râm. Đây có thể là nguyên nhân model khó xác định vật và ranh giới box.         |
| round2 |                            15 / 15 | 45 / 0 / 0 / 2 / 2                        | `d19_191.jpg`: điểm bất định 0,7354, có 5 box ở ngưỡng confidence 0,05. Xe phía trước có khung kéo phía sau, ảnh có vùng sáng gắt và bóng cây. Model có thể phân vân giữa xe car và truck theo guideline. |

Hai vòng đều đã hoàn thành, không còn ảnh chưa duyệt.
Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **Baseline:** mAP50 round2 thấp hơn COCO (0,801 so với 0,907); AP50 car tăng nhẹ, truck và pedestrian giảm.
- **Theo lớp:** truck tăng AP50 nhiều nhất từ round0 đến round2 (0,496 → 0,591) nhưng vẫn yếu nhất, có thể do ít dữ liệu và nhầm với car. Car đạt AP50 cao nhất (0,945).
- **Lỗi round2:** `d19_035.jpg` bỏ sót car nhỏ (20 × 16 px), có thể do xe xa và tối; `d19_272.jpg` nhận nhầm truck theo nhãn test, có thể do vật bị che khuất.
- **Chọn ảnh:** round0 chọn theo seed, trải đều các đoạn ghi; model ưu tiên ảnh bất định và lọc ảnh gần trùng. mAP50 tăng ở round1 rồi giảm nhẹ ở round2, nên thêm ảnh không bảo đảm luôn cải thiện.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, ít truck và pedestrian nên vài lỗi có thể làm chỉ số thay đổi rõ. Kết quả chưa đại diện cho nhiều bối cảnh giao thông khác.
- Dừng ở round2 với 50 ảnh train, đã hoàn thành hai vòng active learning bắt buộc, không thấy chỉ số cải thiện nên dừng. Nếu có thêm hai giờ, tôi sẽ rà nhãn train, làm round3 với ảnh model chọn và giữ nguyên test, weight, cấu hình để so sánh.

