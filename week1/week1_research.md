# Báo cáo nghiên cứu Week1

Tuần này em tìm hiểu bài toán 3D object detection, dataset nuScenes và cách chấm điểm, so sánh với Waymo, rồi đi sâu vào BEVFusion và CenterPoint-Pillar.

## 1. Tổng quan 3D object detection

Từ dữ liệu cảm biến, model phải tìm từng vật thể quanh xe và trả về lớp, điểm tin cậy và một 3D box: tâm (x, y, z), kích thước (dài, rộng, cao) và góc quay yaw. Trên nuScenes, model còn dự đoán vận tốc.

Các phương pháp được chia theo cảm biến đầu vào:

| Nhóm | Ví dụ | Điểm mạnh | Điểm yếu |
| --- | --- | --- | --- |
| LiDAR | PointPillars, SECOND, CenterPoint | Vị trí và kích thước chính xác | Vật nhỏ hoặc ở xa có rất ít điểm |
| Camera | BEVDet, BEVFormer | Giàu thông tin hình ảnh, chi phí thấp | Ước lượng độ sâu kém chính xác |
| Radar (thường ghép với camera) | [CenterFusion](https://arxiv.org/abs/2011.04841), [CRN](https://arxiv.org/abs/2304.00670) | Đo trực tiếp vận tốc theo hướng nhìn, hoạt động tốt khi mưa, sương mù, chi phí thấp | Điểm rất thưa và nhiễu, độ phân giải góc thấp, đo độ cao kém |
| LiDAR + camera | TransFusion, BEVFusion | Kết hợp ưu điểm của hai cảm biến | Cần calibration tốt, model nặng hơn |

Phần lớn model LiDAR và fusion em tìm hiểu có chung một luồng: trích đặc trưng từ cảm biến, đưa về bản đồ nhìn từ trên xuống (BEV), rồi dùng head để dự đoán box. Có 3 kiểu head chính:

- **Anchor** (PointPillars): đặt sẵn các box mẫu rồi tinh chỉnh.
- **Tâm vật thể** (CenterPoint): tìm tâm bằng heatmap, không cần box mẫu.
- **Query** (TransFusion): chọn các đỉnh heatmap làm query, rồi dùng transformer để dự đoán box.

Với auto-annotation, model chạy offline nên em ưu tiên độ chính xác hơn tốc độ.

## 2. Dataset nuScenes

- **Quy mô:** 1000 scene, mỗi scene 20 giây, gán nhãn 2 lần mỗi giây. Chia thành 700 scene train, 150 val và 150 test.
- **Cảm biến:** 1 LiDAR 32 tia, 6 camera quanh xe và 5 radar.
- **10 lớp detection:** car, truck, bus, trailer, construction\_vehicle, pedestrian, motorcycle, bicycle, traffic\_cone, barrier. Em chú ý nhất 6 lớp gần với mục tiêu của dự án: car, truck, bus, motorcycle, bicycle và pedestrian.
- **Sweep:** các lần quét LiDAR nằm giữa hai frame có nhãn. Model gộp thêm 9 sweep để có nhiều điểm hơn và ước lượng được vận tốc.
- **Val và test:** val có nhãn nên em tự chấm được. Test không công khai nhãn, và leaderboard tính trên test nên không so trực tiếp với điểm val.

### Các metric

| Metric | Ý nghĩa | Tốt khi |
| --- | --- | --- |
| AP, mAP | Khả năng phát hiện đúng vật; mAP là trung bình AP của 10 lớp | Cao |
| ATE | Sai lệch vị trí tâm (m) | Thấp |
| ASE | Sai lệch kích thước (1 − IoU sau khi căn trùng tâm và hướng) | Thấp |
| AOE | Sai lệch góc quay (rad) | Thấp |
| AVE | Sai lệch vận tốc (m/s) | Thấp |
| AAE | Sai thuộc tính, ví dụ đang chạy hay đang đỗ (1 − độ chính xác) | Thấp |
| NDS | Điểm tổng hợp của mAP và 5 lỗi trên | Cao |

- **Cách tính AP:** nuScenes không dùng IoU. Một dự đoán được tính là đúng nếu tâm của nó cách tâm nhãn dưới 0.5, 1, 2 hoặc 4 m trên mặt đất, sau đó lấy trung bình 4 ngưỡng.
- **5 lỗi** được tính trên các box đã khớp ở ngưỡng 2 m.
- **NDS** = 1/10 × \[5 × mAP + Σ (1 − min(1, lỗi))\], với mỗi lỗi là trung bình trên các lớp.

Vì AP chỉ xét khoảng cách tâm, một box sai góc vẫn có thể được tính là đúng. Khi dùng model để sinh nhãn, em xem thêm ATE, ASE và AOE.

## 3. So sánh với Waymo

Em có đọc qua Waymo Open Dataset để hiểu cách chấm khác nhau thế nào:

|  | nuScenes | Waymo |
| --- | --- | --- |
| Quy mô | 1000 scene × 20 giây | 1150 scene × 20 giây |
| Tần suất nhãn | 2 Hz | 10 Hz |
| Cảm biến | 1 LiDAR, 6 camera, 5 radar | 5 LiDAR, 5 camera |
| Cách khớp box | Khoảng cách tâm | IoU 3D (vehicle 0.7; pedestrian, cyclist 0.5) |
| Metric chính | mAP, NDS | mAP, mAPH (có xét góc quay) |

Waymo chấm chặt hơn về kích thước và vị trí box. Điểm trên hai dataset không so trực tiếp với nhau được.

## 4. BEVFusion

Ý tưởng chính là đưa đặc trưng của LiDAR và camera về cùng một bản đồ BEV rồi mới ghép. Cách này giữ được cả hình học của LiDAR lẫn thông tin hình ảnh của camera.

![Kiến trúc BEVFusion](images/bevfusion_fig2_pipeline.png)

*Hình 7. Kiến trúc BEVFusion: hai nhánh camera và LiDAR được đưa về BEV, ghép lại rồi đi qua BEV encoder. Dự án chỉ dùng head 3D object detection, không dùng head phân đoạn bản đồ. Nguồn: Liu et al., [BEVFusion](https://arxiv.org/abs/2205.13542), Fig. 2.*

1. **Nhánh LiDAR:** chia đám mây điểm thành voxel 0.075 m, trích đặc trưng và nén về BEV.
2. **Nhánh camera:** trích đặc trưng từ 6 ảnh, dự đoán độ sâu rồi chiếu lên BEV.
3. **Ghép:** nối hai bản đồ BEV, dùng convolution để bù phần lệch giữa hai cảm biến.
4. **Head:** dùng head của TransFusion. Head này tạo heatmap 180 × 180 cho mỗi lớp (mỗi ô 0.6 m), chọn 200 đỉnh cao nhất làm query, rồi dùng transformer decoder để dự đoán box từ mỗi query.


- **Điểm mạnh:** camera bổ sung thông tin cho vật có ít điểm LiDAR, rõ nhất ở xe 2 bánh.
- **Điểm hạn chế:** cần calibration tốt giữa LiDAR và camera. Ô heatmap 0.6 m khá thô với các xe máy đứng sát nhau.

## 5. CenterPoint-Pillar

CenterPoint-Pillar là model chỉ dùng LiDAR, em dùng làm mốc so sánh. Model ghép cách chia điểm theo cột của [PointPillars](https://arxiv.org/abs/1812.05784) với head tìm tâm vật thể của [CenterPoint](https://arxiv.org/abs/2006.11275).

1. **Chia cột (pillar):** chia mặt đất thành ô 0.2 × 0.2 m, mỗi ô là một cột cao hết vùng quét 8 m. Một mạng nhỏ gộp các điểm trong cột thành một vector đặc trưng.
2. **Tạo BEV:** đặt vector của mỗi cột về đúng vị trí trên mặt đất, được ngay bản đồ BEV 512 × 512 mà không cần convolution 3D.
3. **Backbone:** dùng convolution 2D (SECOND + FPN) để trích đặc trưng trên BEV.
4. **Head:** tạo heatmap 128 × 128 cho mỗi lớp (mỗi ô 0.8 m), mỗi đỉnh là một tâm vật thể. Tại đỉnh, model dự đoán phần lệch tâm, độ cao, kích thước, góc quay và vận tốc.
5. **Lọc box trùng:** nếu hai tâm quá gần nhau thì chỉ giữ box có điểm cao hơn (circle NMS).

Luồng xử lý giống nhánh LiDAR của BEVFusion: chia điểm thành ô, đưa về BEV, qua SECOND + FPN rồi tạo heatmap. Hai model khác nhau ở cách mã hóa điểm và ở head:

|  | CenterPoint-Pillar | BEVFusion LiDAR-only |
| --- | --- | --- |
| Chia điểm | Cột 0.2 × 0.2 m, cao 8 m | Voxel 0.075 × 0.075 × 0.2 m |
| Mã hóa điểm | Mạng nhỏ cho từng cột | Convolution 3D thưa, rồi nén chiều cao |
| Backbone trên BEV | SECOND + FPN | SECOND + FPN |
| Ô heatmap | 0.8 m | 0.6 m |
| Head | CenterPoint (convolution) | TransFusion (query và transformer) |
| Lọc box trùng | Circle NMS | Không dùng NMS |

- **Điểm mạnh:** nhẹ và đơn giản vì không có convolution 3D. Head tìm tâm không cần box mẫu cho từng góc quay.
- **Điểm hạn chế:** mỗi cột gộp hết thông tin theo chiều cao và ô khá thô, nên bất lợi với vật nhỏ. Với cùng head CenterPoint, đổi từ cột 0.2 m sang voxel 0.1 m giúp mAP tăng từ 48.7 lên 56.1 ([số công bố của MMDetection3D](https://github.com/open-mmlab/mmdetection3d/tree/main/configs/centerpoint)).
- **Với xe 2 bánh sát nhau:** bước lọc chỉ giữ một box khi hai tâm cách nhau dưới khoảng 0.9 m, nên dễ bỏ sót xe máy đứng cạnh nhau.

## 6. Lý do chọn BEVFusion

Số công bố trên nuScenes val:

| Model | Cảm biến | mAP | NDS |
| --- | --- | --- | --- |
| [CenterPoint-Pillar](https://github.com/open-mmlab/mmdetection3d/tree/main/configs/centerpoint) | LiDAR | 48.7 | 59.6 |
| [BEVFusion LiDAR-only](https://github.com/open-mmlab/mmdetection3d/tree/main/projects/BEVFusion) | LiDAR | 64.9 | 69.6 |
| [**BEVFusion LiDAR + camera**](https://github.com/open-mmlab/mmdetection3d/tree/main/projects/BEVFusion) | LiDAR + camera | **68.6** | **71.4** |
| [IS-Fusion](https://github.com/yinjunbo/IS-Fusion) | LiDAR + camera | 72.8 | 74.0 |

- **Hợp với dữ liệu của dự án:** nếu dataset chính có cả LiDAR và camera. Nếu calibration không đủ tốt, vẫn dùng được bản LiDAR-only của cùng model.
- **Mạnh ở xe 2 bánh:** giao thông Việt Nam thường có nhiều xe máy, nên đây là nhóm lớp em ưu tiên.
- **Dễ triển khai:** có sẵn code và checkpoint trong MMDetection3D. IS-Fusion có điểm cao hơn nhưng cần môi trường cũ (torch 1.10), nên em để tìm hiểu và làm phương án thử sau.
