# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** …
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30/30 ảnh có trạng thái **Đã duyệt** trong XML. Tổng cộng 105 box: 82 `car`, 12 `truck`, 11 `pedestrian`. Ba ảnh không có box: `d19_068.jpg`, `d19_139.jpg`, `d19_267.jpg`.
- **Trạng thái kiểm tra sau khi cập nhật nhãn**: đã loại một box `car` cao 14 px trong `d19_068.jpg` vì dưới ngưỡng 16 px của guideline. Kiểm tra cấu trúc box không phát hiện lớp sai, tọa độ không hợp lệ, box dưới ngưỡng hoặc box gần trùng (IoU > 0,90) còn lại. Đã đặt toàn bộ 30 ảnh thành `reviewed="1"` theo yêu cầu của người làm bài và cập nhật `labels/test.sha256` khớp với XML. Việc cập nhật trạng thái không bao gồm một lượt kiểm tra trực quan mới. Cần commit nhãn và mã băm trước khi chạy baseline/train.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** …
- **Trạng thái nhãn vòng 0**: 20/20 ảnh theo `selections/round0.txt` có trạng thái **Đã duyệt** (`reviewed="1"`). Tổng cộng 45 box: 31 `car`, 9 `truck`, 5 `pedestrian`. Bốn ảnh không có box: `d19_039.jpg`, `d19_155.jpg`, `d19_195.jpg`, `d19_278.jpg`. Nhãn ở `labels/round0.xml` và đã đồng bộ vào `out/label/round0.html`. Kiểm tra cấu trúc không phát hiện lớp ngoài danh sách, tọa độ không hợp lệ, box dưới 16 px hoặc box gần trùng (IoU > 0,90). 
- **Quy ước tôi tự thêm khi gán nhãn**: motorhome/RV tự hành có cabin liền thân được xếp `truck` theo nhóm xe chuyên dụng (`d19_084.jpg`, `d19_272.jpg`); không gán trailer/camper kéo rời. Chỉ ôm phần nhìn thấy, bỏ phần bị xe khác hoặc cây che. Các quy tắc còn lại theo `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

…

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | … | … | … |
| round2 | … | … | … |

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp nếu có) …
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? …
- **Lỗi theo ID ảnh** (một ví dụ bỏ sót và một ví dụ nhận nhầm nếu có, kèm giả thuyết cho từng lỗi) …
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? …

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? …
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? …
