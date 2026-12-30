# Báo cáo tiến độ công việc tuần 1: đánh giá model và cải thiện query

Tuần này em đánh giá 3 model có sẵn checkpoint trên nuScenes và chọn **BEVFusion LiDAR + camera** (68.4 mAP, 71.2 NDS). Em cũng thử đổi cách chọn query cho xe 2 bánh mà không train lại: mAP tăng lên 69.0, và tỉ lệ tìm được xe đứng sát nhau tăng từ 55% lên 66%.

## 1. Việc đã làm

| Việc | Lý do | Kết quả |
| --- | --- | --- |
| Cài MMDetection3D trên Kaggle | Có GPU để chạy cả 3 model trên cùng một nền tảng | Chạy được trên 2 × T4 |
| Đánh giá 3 checkpoint trên tập val, giữ 10 lớp gốc | So được với số công bố | Đủ 150 scene, 6019 frame |
| Tải bổ sung LiDAR sweep từ kho chính thức của nuScenes | Bản dữ liệu trên Kaggle chỉ có keyframe, làm điểm thấp hẳn | Đủ 100% sweep |
| Kiểm tra lại điểm bằng `DetectionEval` của nuScenes | Bảo đảm script tính điểm đúng | Trùng khớp |
| Thử 12 cấu hình chọn query cho BEVFusion | Cải thiện xe 2 bánh mà chưa cần train | Có cấu hình tốt hơn bản gốc (mục 4) |

Môi trường: torch 2.1.0 (CUDA 12.1), mmcv 2.1.0, MMDetection3D 1.4.0, spconv 2.x.

## 2. So sánh 3 model

BEVFusion LiDAR + camera cao nhất ở cả 6 lớp gần với mục tiêu của dự án. Các cột từ car đến pedestrian là AP, thang 0–100:

| Model | mAP | NDS | car | truck | bus | motorcycle | bicycle | pedestrian |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CenterPoint-Pillar | 48.1 | 59.2 | 83.6 | 48.2 | 60.4 | 41.4 | 15.4 | 76.2 |
| BEVFusion LiDAR-only | 64.3 | 69.2 | 87.1 | 59.8 | 73.0 | 69.7 | 54.5 | 86.4 |
| **BEVFusion LiDAR + camera** | **68.4** | **71.2** | **89.4** | **64.1** | **76.9** | **75.4** | **62.7** | **87.9** |

Kết quả tự chạy trên đủ 150 scene val, có đủ sweep, thấp hơn số công bố của MMDetection3D không quá 0.6 điểm mAP, có thể do khác phiên bản thư viện.

Camera giúp nhiều nhất ở xe 2 bánh: so với bản LiDAR-only, bicycle tăng 8.2 điểm và motorcycle tăng 5.7 điểm, còn pedestrian tăng 1.5 điểm.

## 3. Kết quả đầy đủ của model chính

BEVFusion LiDAR + camera trên 150 scene val, 10 lớp:

| Lớp | AP | ATE (m) | ASE (1−IoU) | AOE (rad) | AVE (m/s) | AAE (1−acc) |
| --- | --- | --- | --- | --- | --- | --- |
| car | 89.4 | 0.170 | 0.150 | 0.063 | 0.284 | 0.185 |
| truck | 64.1 | 0.318 | 0.181 | 0.084 | 0.255 | 0.225 |
| bus | 76.9 | 0.329 | 0.185 | 0.054 | 0.474 | 0.257 |
| trailer | 48.0 | 0.505 | 0.210 | 0.628 | 0.188 | 0.172 |
| construction\_vehicle | 28.8 | 0.691 | 0.424 | 0.845 | 0.130 | 0.309 |
| pedestrian | 87.9 | 0.129 | 0.292 | 0.392 | 0.227 | 0.104 |
| motorcycle | 75.4 | 0.184 | 0.237 | 0.254 | 0.503 | 0.239 |
| bicycle | 62.7 | 0.154 | 0.257 | 0.315 | 0.206 | 0.011 |
| traffic\_cone | 79.0 | 0.123 | 0.326 | n/a | n/a | n/a |
| barrier | 71.6 | 0.183 | 0.285 | 0.058 | n/a | n/a |
| **Trung bình** | **68.4** | **0.279** | **0.255** | **0.299** | **0.283** | **0.188** |

- **Vị trí tốt ở vật nhỏ:** pedestrian, motorcycle và bicycle lệch tâm trung bình dưới 0.2 m.
- **Góc quay cần cải thiện:** AOE của pedestrian là 0.392 rad và bicycle là 0.315 rad, cao hơn nhiều so với 0.063 rad của car.
- **Bicycle có AP thấp nhất** trong 6 lớp gần với mục tiêu, nên em tập trung cải tiến xe 2 bánh.

## 4. Cải tiến cách chọn query cho xe 2 bánh

**Lý do:** giao thông Việt Nam thường có nhiều xe máy đi và dừng sát nhau. Khi chọn query, BEVFusion chỉ giữ ô heatmap có điểm cao nhất trong vùng 3 × 3, mỗi ô 0.6 m. Nếu hai xe nằm ở hai ô liền kề, xe có điểm thấp hơn sẽ bị loại.

**Em thử 3 thay đổi, không cần train lại:**

| Thay đổi | Áp dụng cho | Mục đích |
| --- | --- | --- |
| Tăng query từ 200 lên 300 | Cả 10 lớp (dùng chung) | Đủ query cho cảnh có nhiều vật |
| Giữ cả đỉnh ở ô liền kề | motorcycle, bicycle | Không bỏ sót xe đứng cạnh nhau |
| Lọc box trùng: trong bán kính 0.7 m chỉ giữ box điểm cao nhất | motorcycle, bicycle | Loại các box trùng của cùng một xe |

Hai thay đổi đầu nằm ở bước chọn query. Bước lọc nằm ở hậu xử lý, sau khi head đã dự đoán box.

**Kết quả trên 150 scene val:**

| Cấu hình | mAP | AP motorcycle | AP bicycle | Tìm được xe sát nhau | Tỉ lệ box đúng |
| --- | --- | --- | --- | --- | --- |
| Gốc, 200 query | 68.4 | 75.9 | 62.7 | 55.0% | 76.7% |
| Gốc, 300 query | 68.5 | 76.2 | 62.6 | 55.1% | 76.5% |
| Giữ ô liền kề, 300 query, không lọc | 63.7 | 49.2 | 41.1 | 81.4% | 22.9% |
| Giữ ô liền kề, 300 query, lọc 0.5 m | 68.7 | 75.2 | 65.5 | 73.5% | 66.8% |
| **Giữ ô liền kề, 300 query, lọc 0.7 m** | **69.0** | **78.0** | **65.6** | **66.1%** | **73.1%** |

*Hai cột cuối tính riêng cho xe 2 bánh, với box có điểm từ 0.1 và lệch tâm dưới 0.5 m. “Sát nhau” là cách xe 2 bánh khác dưới 1.5 m, chiếm 684 trong 3679 nhãn.*

*Bảng này đến từ một lần chạy khác với mục 2 và 3, nên AP motorcycle của bản gốc là 75.9 thay vì 75.4.*

- **Em chọn cấu hình cuối** vì có mAP cao nhất trong bảng. So với bản gốc, motorcycle tăng 2.1 điểm và bicycle tăng 2.9 điểm.
- **Mức tăng chủ yếu đến từ việc giữ ô liền kề kết hợp lọc box.** Nếu chỉ tăng query lên 300, kết quả gần như không đổi.
- **Đánh đổi:** tỉ lệ box đúng của xe 2 bánh giảm 3.6 điểm. Mức lọc 0.7 m được chọn trên chính tập val, nên cần chọn lại khi sang dữ liệu khác.

## 5. Đề xuất hướng phát triển

Em đề xuất dùng checkpoint nuScenes làm điểm khởi đầu, cải tiến cho xe 2 bánh, rồi fine-tune trên data Việt Nam. Hướng này tận dụng được model và kết quả đã có, và cần ít nhãn hơn so với train từ đầu.

**Đã thực hiện**

1. Chọn BEVFusion LiDAR + camera làm model chính, bản LiDAR-only làm dự phòng khi calibration không đủ tốt.
2. Đổi cách chọn query và lọc box cho xe 2 bánh.

**Dự kiến thực hiện**

1. **Train head với ô heatmap 0.3 m thay cho 0.6 m**, để tách các xe máy sát nhau tốt hơn. Một [nghiên cứu về người đi bộ trong đám đông](https://arxiv.org/pdf/2505.16029), cũng dựa trên BEVFusion, đã dùng ô 0.3 m và tăng MOTA (điểm tracking) từ 0.172 lên 0.325.
2. **Đổi head sang 3 lớp và fine-tune trên data Việt Nam**, vì mật độ xe máy và cảm biến có thể khác nuScenes.
3. **Chọn lại bán kính lọc box và ngưỡng confidence** trên tập val của data Việt Nam, để cân bằng giữa bỏ sót và box sai khi sinh nhãn.
4. **Thử IS-Fusion** nếu xe 2 bánh vẫn còn yếu. Trên nuScenes test, model này đạt 82.4 AP ở motorcycle, so với 74.1 của BEVFusion.

Các kết quả trong báo cáo đều đo trên nuScenes với checkpoint có sẵn. Em chưa train model và chưa đo trên data Việt Nam.

Trên đây là hướng đề xuất fine-tune, em đang thử nghiên cứu song song hướng train lại từ đầu nếu có được dataset đầy đủ.
