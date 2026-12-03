# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` pretrained trên COCO. Mỗi vòng train lại từ cùng weight này trên toàn bộ nhãn tích lũy. 50 epoch, `imgsz=640`, `batch=8`, `freeze=23`, optimizer `AdamW`, `lr0=0.001`, seed 19 và `deterministic=true`.
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`) 30 ảnh, 105 box: 82 `car`, 12 `truck`, 11 `pedestrian`. Cả 30 ảnh có trạng thái Đã duyệt. Ba ảnh không có box là `d19_068.jpg`, `d19_139.jpg`, `d19_267.jpg`. Box `car` cao 14 px trong `d19_068.jpg` đã được loại theo ngưỡng tối thiểu 16 px. SHA-256 của XML hiện tại khớp file seal và mã băm test trong metrics của cả bốn phase.

  **Nhãn train:** round0 có 20 ảnh và 45 box (31 `car`, 9 `truck`, 5 `pedestrian`); round1 bổ sung 15 ảnh và 66 box (55 `car`, 7 `truck`, 4 `pedestrian`); round2 bổ sung 15 ảnh và 44 box (36 `car`, 4 `truck`, 4 `pedestrian`). Tập train cuối gồm 50 ảnh, 155 box: 122 `car`, 20 `truck`, 13 `pedestrian`. Bốn ảnh round0 không có box là `d19_039.jpg`, `d19_155.jpg`, `d19_195.jpg`, `d19_278.jpg`.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** danh sách hiện tại khớp kết quả của `init --seed 42`, gồm ba ảnh mỗi đoạn R01, R02, R03, R07, R08, R09 và hai ảnh R10. Cách lấy mẫu trải đều bảy đoạn ghi, giữ khoảng cách ít nhất ba giây giữa hai ảnh cùng đoạn để giảm ảnh gần nhau và tạo tập train ban đầu có nhiều bối cảnh.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có) motorhome/RV tự hành có cabin liền thân được xếp `truck` theo nhóm xe chuyên dụng (`d19_084.jpg`, `d19_272.jpg`); không gán trailer/camper kéo rời. Box chỉ ôm phần nhìn thấy, không đoán phần bị xe khác hoặc cây che. Các quy tắc còn lại theo `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.


| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.656 | 0.827 | 0.771 | 0.798 | 0.901 | 0.268 | 0.800 |
| round0 | 20 | 0.768 | 0.874 | 0.790 | 0.830 | 0.935 | 0.619 | 0.749 |
| round1 | 35 | 0.730 | 0.868 | 0.876 | 0.872 | 0.932 | 0.465 | 0.793 |
| round2 | 50 | 0.727 | 0.875 | 0.867 | 0.871 | 0.925 | 0.467 | 0.790 |

Precision, Recall và F1 được tính ở confidence 0,25.

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 61 / 1 / 0 / 4 / 2 | `d19_243.jpg`: uncertainty 0,9511 trong `results/round0/scores.csv`, cao nhất trong danh sách được chọn. Ảnh có nhiều xe ở giao lộ, xe xa, xe bị cắt ở mép và bóng râm. Đây là các yếu tố có thể khiến model khó xác định box; nguyên nhân cụ thể là giả thuyết từ ảnh. |
| round2 | 15 / 15 | 43 / 0 / 0 / 1 / 0 | `d19_207.jpg`: uncertainty 0,7992 trong `results/round1/scores.csv`, cao nhất trong danh sách được chọn. Xe giữa ảnh có box cao khoảng 16,01 px, một xe bị cắt ở mép trái và các xe bên phải nằm trong bóng râm. Kích thước nhỏ và phần nhìn thấy hạn chế có thể làm dự đoán kém chắc chắn. |

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp nếu có) Sau round2, mAP50 tăng từ 0,656 lên 0,727, tương đương khoảng 7,11 điểm phần trăm. Precision tăng từ 0,827 lên 0,875; recall tăng từ 0,771 lên 0,867; F1 tăng từ 0,798 lên 0,871. Ở confidence 0,25, tổng số bỏ sót giảm từ 24 xuống 14, số nhận nhầm giảm từ 17 xuống 13.

  | Lớp | AP50 baseline | AP50 round2 | Thay đổi AP50 (điểm phần trăm) | TP / FP / FN round2 |
  |---|---:|---:|---:|---|
  | car | 0.901 | 0.925 | +2,36 | 75 / 5 / 7 |
  | truck | 0.268 | 0.467 | +19,94 | 7 / 6 / 5 |
  | pedestrian | 0.800 | 0.790 | −0,96 | 9 / 2 / 2 |

  Round0 có mAP50 cao nhất trong các kết quả đã đo. Round1 có F1 và recall cao nhất. Round2 là vòng cuối đã train; kết quả của vòng này được dùng cho phân tích lỗi bên dưới. Báo cáo ghi nhận chênh lệch này, còn cấu hình so sánh được giữ nguyên giữa các vòng.
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? `truck` cải thiện AP50 nhiều nhất so với baseline, nhưng vẫn có AP50 thấp nhất ở round2. Tập train cuối chỉ có 20 box `truck`, so với 122 box `car`; khác biệt về hình dạng xe tải và ranh giới giữa `car`/`truck` có thể góp phần gây lỗi. `pedestrian` có AP50 giảm nhẹ so với baseline dù recall tăng từ 0,636 lên 0,818: cải thiện recall tại một ngưỡng confidence không đồng nghĩa AP trên toàn bộ đường precision–recall phải tăng. Chỉ có 11 box người trong test nên kết quả dễ dao động.

  Từ round0 đến round2, mAP50 giảm từ 0,768 xuống 0,727; AP50 `truck` giảm từ 0,619 xuống 0,467, trong khi AP50 `pedestrian` tăng từ 0,749 lên 0,790. Các vòng sau bổ sung ảnh model thấy khó, có thể thay đổi phân bố dữ liệu và độ tin cậy của dự đoán. Chất lượng/độ nhất quán nhãn và số mẫu ít cũng có thể ảnh hưởng. Đây là các giả thuyết; thí nghiệm hiện tại chưa tách riêng tác động từng yếu tố.
- **Lỗi theo ID ảnh** (một ví dụ bỏ sót và một ví dụ nhận nhầm nếu có, kèm giả thuyết cho từng lỗi) **Ví dụ bỏ sót theo ID ảnh.** Trong `d19_035.jpg`, test có một `car` tại `(186, 149, 205, 165)`, cao đúng 16 px. CSV dự đoán round2 không có `car` khớp vật này ở confidence từ 0,25. Vật nhỏ, ở xa và trong vùng tương phản thấp có thể khiến model bỏ sót hoặc cho confidence thấp. CSV đã lọc confidence nên không đủ bằng chứng kết luận model hoàn toàn không phát hiện vật ở mọi ngưỡng.

  **Ví dụ nhận nhầm theo ID ảnh.** Trong `d19_037.jpg`, chiếc pickup được gán `car` theo guideline, nhưng round2 dự đoán `truck` với confidence 0,7466 tại `(157.4, 126.1, 406.4, 211.7)`. Ảnh cho thấy pickup có giá khung trên thùng và đang kéo rơ-moóc; các đặc điểm này có thể làm model nhầm với xe chuyên dụng. Tại ngưỡng đánh giá, dự đoán sai lớp vừa tạo FP cho `truck`, vừa để lại FN cho `car`. Đây là ví dụ cần phân biệt nhận nhầm lớp với không tìm được vị trí vật.

  Các ví dụ được đối chiếu giữa `labels/test.xml`, ảnh gốc và `results/round2/test_predictions.csv`. CSV chỉ chứa dự đoán có confidence từ 0,25; tiêu chí khớp là cùng lớp và IoU từ 0,50. Trong `preview.jpg`, box xanh là nhãn test, box đỏ là dự đoán.
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? Round0 dùng lấy mẫu seed 42, phân bố khá đều trên bảy đoạn ghi. Hai vòng sau ưu tiên uncertainty, sau đó lọc khoảng cách thời gian và ảnh gần trùng. Round1 và round2 đều có bốn ảnh R07, nhưng không còn phân bố đều theo đoạn như round0. Các ảnh tiêu biểu có xe nhỏ, bóng râm, nhiều xe gần nhau hoặc vật cắt ở mép. Uncertainty phản ánh mức tự tin của model, không phải bằng chứng chắc chắn ảnh có nhãn sai hoặc sẽ giúp tăng mAP.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? chỉ 30 ảnh từ R04, R05, R06, có thể tương quan trong cùng đoạn ghi. Chưa thể suy rộng kết quả sang đường phố, thời tiết, camera hoặc điều kiện ban đêm khác. Tập test có 82 box `car` nhưng chỉ 12 `truck` và 11 `pedestrian`; AP của hai lớp ít mẫu nhạy với vài dự đoán đúng/sai.

  **Chất lượng nhãn:** trạng thái Đã duyệt và kiểm tra cấu trúc không bảo đảm mọi box đều đúng về nội dung. Nhãn ban đầu có AI hỗ trợ; người làm bài đã chỉnh sửa, sau đó trạng thái duyệt được cập nhật theo yêu cầu. Các trường hợp pickup, RV, rơ-moóc, vật bị che và ngưỡng 16 px vẫn có thể tạo khác biệt cách hiểu. Hashes test trong các kết quả đã đo khớp nhau và khớp XML hiện tại.

  **Giới hạn phép so sánh:** mới chạy một seed train, chưa có các lần lặp hoặc khoảng tin cậy, và chưa có nhánh random sampling dùng cùng ngân sách nhãn. Vì vậy, không thể kết luận active learning tốt hơn random sampling hoặc mọi chênh lệch nhỏ đều có ý nghĩa. Giữ phần lớn backbone bằng `freeze=23` cũng giới hạn khả năng thích nghi của model.
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? báo cáo dừng ở round2 sau khi hoàn thành hai vòng active learning bắt buộc, đạt 50 ảnh train. Round3 có danh sách đề xuất nhưng chưa có nhãn/kết quả train trong phạm vi báo cáo. Model vòng cuối là `results/round2/model.pt`; khi nộp bài cần dùng bản sao của model này tại `models/final.pt`, dù round0 có mAP50 cao hơn.

  **Nếu có thêm hai giờ:** ưu tiên rà tính nhất quán nhãn trên pool, bổ sung ví dụ `truck`/`pedestrian` và các trường hợp dễ nhầm, rồi thử round3 hoặc so sánh active learning với random sampling trên cùng ngân sách. Dùng validation riêng để quyết định cấu hình; giữ nguyên test, không sửa nhãn hay chọn hyperparameter dựa trên điểm test đã thấy.
