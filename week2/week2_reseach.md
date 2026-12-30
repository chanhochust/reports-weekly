# Báo cáo kiến thức đã tìm hiểu

## 1. LiDAR

### 1.1 Định nghĩa và tính chất

Mục này trả lời ba câu hỏi: LiDAR là gì, nó tính khoảng cách ra sao, và vì sao có bề mặt nó đo được, có bề mặt thì không.

**LiDAR** là viết tắt của Light Detection and Ranging, nghĩa là phát hiện và đo khoảng cách bằng ánh sáng. Cảm biến tự phát tia laser ra xung quanh, nhận lại phần ánh sáng dội về, rồi tính ra vật ở cách bao xa.

Từ góc phát và khoảng cách đo được của mỗi tia laser, LiDAR tính ra tọa độ 3D của từng điểm mà tia chạm tới. Tập hợp các điểm này (point cloud) giúp tái tạo không gian 3D xung quanh xe.

Xe tự lái thường dùng LiDAR cùng camera và radar, vì mỗi sensor có điểm mạnh/yếu khác nhau:

|  | LiDAR | Camera | Radar |
| --- | --- | --- | --- |
| Đo cái gì | Vị trí 3D của bề mặt vật | Màu sắc, hình dạng trên ảnh 2D | Khoảng cách và vận tốc hướng tâm |
| Điểm mạnh | Vị trí rất chính xác, tự phát sáng nên dùng được ban đêm | Nhận biết vật là gì, đọc biển báo, đèn | Xa 200 đến 300 m, đo thẳng vận tốc, ít bị thời tiết ảnh hưởng |
| Điểm yếu | Thưa, không có màu và chữ, bị mưa to, sương mù, tuyết ảnh hưởng | Khó suy ra khoảng cách, kém khi tối hoặc chói sáng | Rất thưa, định vị kém chính xác hơn |

Với gán nhãn 3D, LiDAR thường là nguồn dữ liệu chính để đặt box, vì box cần vị trí và kích thước thật tính bằng mét. Camera giúp xác nhận vật đó là gì.

#### 1.1.1 Nguyên lý hoạt động

Nguyên lý đo khoảng cách dựa trên ToF (Time-of-Flight). LiDAR bắn một xung laser rồi đo thời gian xung đó đi tới vật và quay về.

$$
d = \frac{c \cdot \Delta t}{2}
$$

- d là khoảng cách từ LiDAR tới vật.
- c là tốc độ ánh sáng, khoảng 300,000 km/s (chính xác trong chân không là 299,792,458 m/s).
- Δt là thời gian từ lúc phát xung tới lúc nhận xung dội về.

![Tia laser đi từ LiDAR tới vật rồi dội về](image/13_lidar_tof.png)

*Laser phát tia (đỏ) tới vật, bộ thu (receiver) nhận lại tia dội về (xanh). Từ thời gian đi và về, ký hiệu t trong hình, tính ra khoảng cách d.*

LiDAR chỉ đo được bề mặt đầu tiên mà tia chạm tới. Nó không thấy mặt sau của vật và không thấy vật bị che. Vì vậy box 3D luôn có phần phỏng đoán: khi chỉ thấy đuôi xe thì vị trí mặt trước phải suy ra.

**Vì sao vật xa khó thấy.** Năng lượng quay về giảm theo bình phương khoảng cách và tỉ lệ với độ phản xạ của bề mặt ([Li và Ibanez-Guzman, 2020](https://arxiv.org/abs/2004.08467)). Vật xa gấp đôi thì tín hiệu yếu đi 4 lần.

#### 1.1.2 Phản xạ vật liệu

LiDAR chỉ tạo được điểm khi có đủ ánh sáng quay về **đúng chỗ cảm biến**. Tia có chạm vật mà ánh sáng bị giữ lại, đi xuyên qua hoặc bật sang hướng khác thì vẫn không có điểm.

Có 5 kiểu phản xạ:

| Kiểu | Vật liệu thường gặp | LiDAR nhận được gì |
| --- | --- | --- |
| **Khuếch tán** | Tường, bê tông, vải, sơn mờ, cây | Ánh sáng tỏa ra mọi hướng, luôn có một phần quay về. Dễ đo nhất |
| **Hấp thụ** | Sơn đen, vải đen, cao su lốp xe | Rất ít ánh sáng quay về. LiDAR chỉ nhận ít điểm, thường chỉ thấy khi ở gần |
| **Phản xạ gương** | Kim loại bóng, gương, mặt nước phẳng | Ánh sáng bật đi như soi gương. Chiếu xiên thì mất điểm, chiếu thẳng góc thì tín hiệu mạnh |
| **Xuyên qua** | Kính xe, kính cửa | Phần lớn ánh sáng đi qua. Điểm rơi vào vật phía sau kính |
| **Phản quang** | Biển báo, biển số, áo phản quang | Ánh sáng quay thẳng về nguồn. Tín hiệu rất mạnh |

Một bề mặt thật thường có nhiều kiểu phản xạ cùng lúc. Một số kết quả đo:

- **Vỏ ô tô sơn bóng vừa khuếch tán vừa phản xạ gương.** Lớp sơn màu bên trong khuếch tán ánh sáng, lớp phủ bóng bên ngoài phản xạ như gương. LiDAR chủ yếu nhận phần khuếch tán. Sơn trắng cho tín hiệu cao, sơn đen thấp nhất, sơn ánh kim yếu đi rất nhanh khi tia chiếu xiên ([thử nghiệm trên sơn ô tô](https://arxiv.org/abs/2309.01346)).
- **Màu đen.** Muội than, chất tạo màu đen thông dụng, chỉ phản xạ 5.4% ánh sáng ở bước sóng 905 nm mà nhiều LiDAR dùng ([nghiên cứu về sơn đen](https://pmc.ncbi.nlm.nih.gov/articles/PMC9610704/)).
- **Kính.** Chỉ khoảng 8% ánh sáng bị phản xạ. Trong một thí nghiệm với robot, kính chỉ hiện ra khi tia chiếu gần vuông góc ([Foster và cộng sự, 2013](https://web.eecs.umich.edu/~kuipers/papers/Foster-icra-13.pdf)).

Không có điểm không có nghĩa là không có vật, vì vậy cần xem xét các lượt quét, góc quét của các LiDAR và đối chiếu với dữ liệu từ camera.

### 1.2 Dữ liệu LiDAR: point cloud

**Point cloud** là tập hợp các điểm LiDAR đo được, thường là trong một vòng quét. Về mặt dữ liệu, nó là một bảng: mỗi dòng là một điểm, mỗi cột là một thông tin của điểm đó. Nó khác ảnh ở ba chỗ:

- Ảnh có lưới pixel đều. Point cloud chỉ có điểm ở nơi tia laser chạm vật.
- Pixel cho biết màu. Điểm LiDAR cho biết vị trí thật tính bằng mét.
- Chỗ không có điểm chưa chắc là trống. Có thể nó bị che, quá xa, quá tối hoặc nằm giữa hai tia.

#### 1.2.1 Hệ tọa độ của LiDAR

Với dữ liệu LiDAR thô, gốc nằm **ngay trong cảm biến**, không phải trên mặt đường hay ở tâm xe.

Từ khoảng cách đo được là d và góc chiếu của laser suy ra tọa độ x, y, z của điểm:

$$
x = d\cos\varphi\cos\theta \qquad y = d\cos\varphi\sin\theta \qquad z = d\sin\varphi
$$

Với φ là góc đứng (elevation) và θ là góc ngang (azimuth).

![Góc ngang θ và góc đứng φ của một điểm LiDAR](image/01_lidar_goc_ngang_goc_dung.png)

Tùy từng dataset và các hãng LiDAR có cách chọn trục khác nhau:

| Hệ tọa độ | Gốc | x | y | z |
| --- | --- | --- | --- | --- |
| LiDAR của nuScenes | Trong LiDAR | sang phải | phía trước | lên trên |
| Xe (ego) của nuScenes | Giữa trục bánh sau | phía trước | sang trái | lên trên |
| LiDAR theo quy ước MMDetection3D | Trong LiDAR | phía trước | sang trái | lên trên |

Cần đưa về cùng 1 gốc tọa độ trước khi ghép dữ liệu.

#### 1.2.2 Một điểm dữ liệu từ LiDAR

Trong file của nuScenes, mỗi điểm point cloud có 5 giá trị: `x, y, z, intensity, ring`.

- **Ring (còn gọi là beam, channel, kênh)** là số thứ tự của tia theo chiều dọc. LiDAR của nuScenes có 32 ring, góc từ −30.67° (ring 0, chúc xuống) đến +10.67° (ring 31, ngước lên), mỗi ring cách nhau 1.33°.
- **Sweep** là một vòng quét 360°. LiDAR của nuScenes quay 20 vòng mỗi giây, nên một sweep mất 50 ms. Các điểm trong 1 sweep không được đo cùng lúc: điểm đầu và điểm cuối cách nhau gần 50ms và file dữ liệu của nuScenes chỉ lưu 1 timestamp cho cả 1 sweep (tính từ lúc đã quay xong 1 vòng).
- **Intensity** cho biết tín hiệu quay về mạnh hay yếu. Nó phụ thuộc vật liệu, góc chiếu và cách từng hãng hiệu chỉnh. Hai LiDAR khác hãng có thể cho hai số khác nhau trên cùng một vật.

### 1.3 Phân loại LiDAR

Có hai cách chia chính. Mỗi cảm biến có tên trong cả hai cách, ví dụ LiDAR của nuScenes là loại **3D, 32 kênh, quay cơ khí**.

#### 1.3.1 Theo số chiều đo được

| Loại | Tia laser làm gì | Kết quả đo | Ví dụ |
| --- | --- | --- | --- |
| **1D** | Đứng yên, chỉ một hướng | Một khoảng cách | Đo khoảng cách để định vị cần cẩu |
| **2D** | Một tia quét trong một mặt phẳng | Khoảng cách và góc ngang, tức là một lát cắt | Robot trong kho, trạm thu phí |
| **3D** | Quét ở nhiều góc đứng khác nhau | Khoảng cách, góc ngang và góc đứng, tức là x, y, z | Xe tự lái |

![Cùng một cảnh có ô tô và người, đo bằng LiDAR 1D, 2D, 3D 4 kênh và 3D 32 kênh](image/02_lidar_1d_2d_3d.png)

#### 1.3.2 Theo kết cấu cơ khí

| Loại | Cách hoạt động | Thường gặp ở | Dữ liệu trông thế nào |
| --- | --- | --- | --- |
| **Quay cơ khí** | Cả cụm laser quay 360° | Robotaxi, xe thu dữ liệu như nuScenes, nuPlan | Các vòng tròn quanh xe, có ring rõ ràng |
| **Bán rắn, gương quay** | Laser đứng yên, gương quay để quét ngang | Xe thương mại có hỗ trợ lái | Hình quạt phía trước, các hàng điểm đều |
| **Bán rắn, MEMS** | Gương rất nhỏ trên chip rung để lái tia | Xe thương mại có hỗ trợ lái | Hình quạt phía trước, mẫu điểm tùy hãng |
| **Rắn, flash hoặc quét điện tử** | Không có gì chuyển động, hoạt động gần giống camera | Che điểm mù quanh xe | Lưới điểm như ảnh, tầm gần, góc rộng |

Ngoài ra còn có LiDAR tầm xa, tầm gần; quét 1 góc 120°, 60°. Loại bán rắn thì quét 1 góc 120°, còn ring ứng với loại quay 360°.

### 1.4 Đưa điểm LiDAR về xe (LiDAR → ego)

LiDAR đo mọi điểm theo gốc nằm trong chính nó. Muốn biết vật nằm ở đâu so với xe, hoặc ghép dữ liệu với cảm biến khác, phải đổi điểm sang một hệ tọa độ chung gắn với xe.

#### 1.4.1 Hệ tọa độ ego

**Hệ tọa độ** gồm một gốc và ba trục x, y, z. Nó cho biết một bộ số được đo từ đâu và theo hướng nào. Cùng một vật nhưng đo trong hai hệ khác nhau thì ra hai bộ số khác nhau, dù vật không hề di chuyển.

**Ego** là chính chiếc xe gắn cảm biến. **Hệ tọa độ ego** là hệ tọa độ gắn với thân xe. Trong nuScenes, gốc của nó là điểm giữa trục bánh sau, x về phía trước, y sang trái, z lên trên.

Hệ ego làm gốc chung cho mọi cảm biến trên xe. Mỗi cảm biến chỉ cần một phép đổi về ego, không cần phép đổi riêng cho từng cặp cảm biến. Khi thay một cảm biến cũng chỉ phải đo lại một phép đổi.

#### 1.4.2 Translation và rotation

Hai hệ tọa độ khác nhau ở hai điểm: gốc nằm ở hai chỗ, và các trục quay về hai hướng. Vì vậy mọi phép đổi hệ đều gồm hai phần.

**Translation (tịnh tiến, dịch)** xử lý phần lệch gốc. Translation t là vị trí gốc của cảm biến đo từ gốc ego, gồm 3 số theo x, y, z. Dịch một điểm là cộng t vào tọa độ của điểm đó.

**Rotation (xoay)** xử lý phần lệch hướng. Cùng một phép xoay có ba cách viết, mỗi cách tiện cho một việc:

| Cách viết | Gồm những gì | Dùng khi nào |
| --- | --- | --- |
| **Yaw, pitch, roll** | 3 góc: yaw quay quanh z (rẽ trái, phải), pitch quanh y (chúi, ngóc mũi), roll quanh x (nghiêng hai bên) | Hình dung hướng của xe hoặc cảm biến |
| **Ma trận xoay R** | Ma trận 3 × 3 | Tính toán |
| **Quaternion** | 4 số (w, x, y, z) | Lưu trong file, nuScenes dùng cách này |

**Ma trận xoay (rotation matrix).** Có ba phép xoay cơ bản, mỗi phép quay quanh một trục và có một ma trận tương ứng:

![Ba phép xoay roll, pitch, yaw quanh các trục x, y, z và ma trận tương ứng](image/33_ma_tran_xoay.png)

*Ba phép xoay cơ bản và ma trận tương ứng. Mũi tên cong chỉ chiều dương theo quy tắc bàn tay phải: ngón cái chỉ dọc trục, các ngón còn lại cuộn theo chiều xoay.*

Khi xoay theo cả ba trục, ma trận R là tích của ba ma trận trên. Quy ước thường dùng cho xe:

$$
R = R_z(\psi)\,R_y(\theta)\,R_x(\phi)
$$

Ma trận đứng bên phải tác động lên điểm trước, nên thứ tự là roll, pitch rồi yaw, đều quanh các trục gốc cố định. Đổi thứ tự nhân thì ra kết quả khác, vì vậy khi dùng ba góc phải biết chúng theo quy ước nào.

Cách đọc ma trận R: **mỗi cột của R là một trục của cảm biến, viết theo tọa độ của ego**. Nhân R với một điểm là viết lại điểm đó theo hướng trục của ego.

Muốn xoay ngược lại thì dùng ma trận chuyển vị của R, vì với ma trận xoay R⁻¹ = Rᵀ.

Với quaternion, 4 số (w, x, y, z) là một cách ghi gọn “quay bao nhiêu, quay quanh trục nào”, không phải tọa độ vị trí. Khi tính toán, code đổi quaternion ra R. Cần chú ý thứ tự số: nuScenes dùng (w, x, y, z), một số thư viện khác như [SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.transform.Rotation.from_quat.html) mặc định dùng (x, y, z, w).

#### 1.4.3 Extrinsic và ba bước đổi

**Extrinsic parameters** của một cảm biến là bộ hai tham số R và t, cho biết cảm biến được lắp ở đâu và quay về hướng nào so với xe. Nó mô tả cách **lắp**, nên xe chạy hay rẽ thì extrinsic vẫn giữ nguyên.

Khi có extrinsic, đổi một điểm từ LiDAR về ego gồm ba bước:

1. **Lấy extrinsic** của LiDAR. Trong nuScenes, nó nằm ở bảng `calibrated_sensor`, gồm hai cột `translation` và `rotation`.
2. **Xoay** điểm bằng R, để các trục cùng hướng với xe.
3. **Dịch** điểm bằng t, để gốc trùng với gốc của xe.

$$
p_{ego} = R \, p_{lidar} + t
$$

Phải xoay trước rồi mới dịch, vì t được đo theo trục của ego. Đổi thứ tự thì ra kết quả khác.

**Extrinsic lấy từ đâu?** Nó được đo bằng quá trình **calibration** (hiệu chuẩn). nuScenes đo vị trí LiDAR so với ego bằng thiết bị laser. Rung lắc và nhiệt độ làm extrinsic trôi dần, nên phải đo lại định kỳ và dùng đúng bộ số của đoạn dữ liệu đang xét.

#### 1.4.4 Ma trận 4×4

Công thức trên có một phép nhân và một phép cộng. Khi nối nhiều hệ, CT sẽ trở nên dài và phức tạp nên người ta thường đưa về thành 1 phép nhân ma trận sử dụng ma trận 4x4 bằng cách thêm số 1 vào cuối mỗi điểm:

$$
\begin{bmatrix} p_{ego} \\ 1 \end{bmatrix} = \underbrace{\begin{bmatrix} R & t \\ 0 & 1 \end{bmatrix}}_{T_{ego \leftarrow lidar}} \begin{bmatrix} p_{lidar} \\ 1 \end{bmatrix}
$$

Kết quả giống hệt cách làm từng bước xoay rồi dịch. Ma trận 4×4 dùng để **nối chuỗi nhiều lần đổi hệ**: mỗi lần đổi là một ma trận, nối các lần đổi là nhân các ma trận đó với nhau. Ví dụ, đổi từ LiDAR sang ego rồi sang global (hệ gắn với bản đồ, trình bày ở mục 1.5):

$$
T_{global \leftarrow lidar} = T_{global \leftarrow ego}\; T_{ego \leftarrow lidar}
$$

Đối với xe có nhiều LiDAR: mỗi LiDAR lắp một chỗ nên có extrinsic riêng. Mỗi con được đổi về ego bằng extrinsic **của chính nó**, sau đó mới gộp điểm lại. Khi extrinsic đúng, điểm của các LiDAR trên cùng một vật sẽ trùng nhau. Khi extrinsic sai, một vật hiện thành hai lớp.

### 1.5 Đưa điểm từ xe ra bản đồ (ego → global)

Hệ ego di chuyển cùng xe, nên cùng một vật đứng yên sẽ có tọa độ khác nhau ở mỗi thời điểm. Muốn so hoặc ghép dữ liệu của nhiều thời điểm thì cần một hệ không di chuyển.

#### 1.5.1 Hệ global và ego pose

**Hệ global** là hệ tọa độ gắn với bản đồ, có gốc cố định. Vật đứng yên thì tọa độ global của nó không đổi, dù xe chạy tới đâu. Nhãn của nuScenes cũng được lưu trong hệ này.

**Ego pose** là vị trí và hướng của xe trên bản đồ tại một thời điểm. Nó cũng gồm một phần xoay và một phần dịch, nên công thức giống hệt bước LiDAR → ego:

$$
p_{global} = R_{ego} \, p_{ego} + t_{ego}
$$

Nối bước này với bước LiDAR → ego theo chuỗi ở mục 1.4.4 thì được vị trí của điểm LiDAR trên bản đồ.

Để biết mình đang ở đâu trên bản đồ, xe phải **định vị**. Trước hết, xe dựa vào quãng đường vừa đi để đoán vị trí hiện tại. Sau đó, xe so những gì LiDAR đang quét thấy (tòa nhà, cột, lề đường) với bản đồ đã dựng sẵn để chỉnh lại vị trí cho đúng. Kết quả là ego pose. nuScenes đã tính sẵn và lưu trong bảng `ego_pose`, sai số không quá 10 cm.

![Các ego pose của scene-0121 trên bản đồ](image/18_nuscenes_ego_pose_ban_do.png)

*Mỗi chấm đen là ego pose tại một keyframe của scene-0121, vẽ trên bản đồ trong hệ global. Nguồn: nuScenes, Fig. 3.*

#### 1.5.2 Phân biệt extrinsic của cảm biến và ego pose

Hai bộ số này đều gồm R và t nên dễ nhầm:

|  | Extrinsic | Ego pose |
| --- | --- | --- |
| Mô tả | Cảm biến nằm ở đâu trên xe | Xe nằm ở đâu trên bản đồ |
| Đổi từ hệ nào sang hệ nào | Cảm biến → ego | Ego → global |
| Thay đổi khi nào | Khi lắp lại hoặc calibrate lại | Liên tục khi xe chạy |
| Bảng trong nuScenes | `calibrated_sensor`   | `ego_pose`   |
| Dùng để | Ghép các cảm biến trên cùng xe | Ghép các thời điểm khác nhau |

### 1.6 Gộp sweep

Mục này dùng cả hai phép đổi ở trên để ghép điểm đo ở nhiều thời điểm. **Keyframe** là thời điểm được chọn để gán nhãn, trong nuScenes có 2 keyframe mỗi giây. Giữa hai keyframe, LiDAR vẫn quét tiếp nhưng các sweep đó không có nhãn. **Bù chuyển động** là sửa tọa độ của điểm theo quãng đường xe đã đi. **Gộp sweep** là đưa điểm của nhiều sweep vào chung một point cloud. Phải bù trước rồi mới gộp, nếu không vật đứng yên sẽ bị nhòe thành vệt.

**Bù chuyển động của xe.** Trong 50ms, LiDAR quay được 1 vòng, nhưng xe vẫn di chuyển. Do đó điểm đầu và điểm cuối vòng đo được là từ 2 chỗ khác nhau. Nếu coi cả vòng là đo cùng lúc thì cảnh vật sẽ bị méo.

nuScenes đã thực hiện sẵn: biết thời điểm đo và vị trí của điểm cũng như của xe, từ đó đưa mọi điểm về đúng cùng 1 thời điểm (sau khi quét xong 1 vòng).

**Gộp nhiều sweep.** Một sweep quá thưa nên người ta thường chồng vài sweep trước đó vào sweep hiện tại bằng cách đưa về cùng 1 hệ tọa độ. Trong nuScenes, tại keyframe hiện tại có gốc tọa độ (0, 0, 0) nằm ở LiDAR hiện tại, gộp 9 sweep trước đó và bù chuyển động của xe ego khi đó vật đứng im sẽ dày đặc hơn, còn vật chuyển động sẽ có vệt mờ phía sau.

Mỗi điểm thêm thông tin về Δt là thời điểm của nó so với keyframe (cũ bao nhiêu).

![Gộp 10 sweep trước và sau khi bù chuyển động của ego](image/03_lidar_gop_sweep.png)

*Gộp 10 sweep của nuScenes (scene-0796), lúc xe chạy 11.8 m/s. Trái: không bù, hàng cây bên trái bị kéo thành vệt. Phải: đã bù, cây gọn lại. Khung cam là một ô tô đang chạy.*

Kết quả khi chạy model PointPillars trên tập val của nuScenes:

| Số sweep | mAP (%) | NDS (%) | Sai số vận tốc (m/s) |
| --- | --- | --- | --- |
| 1 | 21.9 | 31.8 | 1.21 |
| 5 | 27.7 | 42.9 | 0.34 |
| 10 | 28.8 | 44.8 | 0.30 |

Từ 1 lên 5 sweep cải thiện rất nhiều, từ 5 lên 10 chỉ thêm một ít. Sai số vận tốc giảm mạnh vì một sweep riêng lẻ không cho biết vật đang di chuyển ra sao.

Khi gán nhãn phải gán đúng vật ở thời điểm keyfame, không gán vệt.

### 1.7 Khi nào LiDAR yếu

LiDAR yếu theo hai kiểu: **mất điểm** ở chỗ có vật và **thừa điểm** ở chỗ không có vật. Vật ở xa hoặc bị che khuất luôn bị mất điểm, kể cả khi trời đẹp: xa gấp đôi thì số điểm chỉ còn khoảng 1/4. Mưa to, sương mù và tuyết làm mất thêm điểm, đồng thời tạo điểm giả vì tia laser dội lại từ giọt nước, bông tuyết. Vì vậy khi gán nhãn, gặp chỗ trống hoặc cụm điểm bất thường thì nên đối chiếu với ảnh camera và các sweep trước, sau.

![Camera, LiDAR và radar khi trời quang và khi có sương mù](image/19_lidar_suong_mu.png)

*Cùng một cảnh trong buồng tạo sương. Hàng trên: không sương. Hàng dưới: sương mù, tầm nhìn 23 m. LiDAR (cột 3) mất gần hết điểm ở xa và có cụm điểm giả quanh xe, còn radar gần như không đổi. Nguồn: [Bijelic và cộng sự, 2020](https://arxiv.org/abs/1902.08913), Fig. 3.*

LiDAR cho vị trí 3D chính xác nhưng điểm thưa, không có màu và chữ. Phần thiếu đó cần camera bổ sung.

## 2. Camera

### 2.1 Camera tạo ra ảnh như thế nào

Camera là cảm biến biến ánh sáng thành 1 ô lưới số. Ống kính gom ánh sáng lên 1 tấm cảm biến có hàng triệu ô nhỏ gọi là pixel. Mỗi pixel đo lượng ánh sáng rơi vào nó, rồi camera ghi lại thành các giá trị đỏ, xanh lá, xanh dương. Camera không tự phát sáng như LiDAR mà thu ánh sáng có sẵn từ môi trường.

#### 2.1.1 Quy trình chụp ảnh

Ánh sáng từ vật -> Cảm biến -> Chuyển qua tín hiệu điện -> Mã nhị phân -> Ảnh số

- Vật phản xạ ánh sáng từ mặt trời hoặc đèn. Ống kính gom các tia từ cùng một điểm trên vật được gom về cùng một ô điểm ảnh trên cảm biến.
- Màu sắc được tạo từ 3 màu cơ bản R, G, B. Mỗi pixel trên cảm biến chỉ đo 1 màu. Cứ 4 pixel cạnh nhau (2 × 2) thì có 1 pixel đo đỏ, 1 đo xanh dương, 2 đo xanh lá.
- Ghu lại thông tin 1 màu bằng cách sử dụng bộ lọc màu để giữ lại 1 trong 3 màu cơ bản, sau đó đưa qua điốt quang chuyển ánh sáng thành dòng điện.
- Đo cường độ dòng diện từ đó tính ra độ đậm nhạt của màu và chuyển về mã nhị phân.
- Hai màu còn thiếu của mỗi pixel được tính từ các pixel bên cạnh. Khi đủ 3 màu, các pixel ghép lại thành ảnh hoàn chỉnh.

![Bộ lọc màu Bayer trên cảm biến ảnh](image/20_camera_bo_loc_bayer.png)

*Trái: bộ lọc màu xếp trên cảm biến, mỗi nhóm 2 × 2 ô gồm 1 đỏ, 1 xanh dương, 2 xanh lá. Phải: mỗi bộ lọc chỉ cho một màu đi qua. Nguồn: Wikimedia Commons, Cburnett, [hình trái](https://commons.wikimedia.org/wiki/File:Bayer_pattern_on_sensor.svg) và [hình phải](https://commons.wikimedia.org/wiki/File:Bayer_pattern_on_sensor_profile.svg) (CC BY-SA 3.0), ghép lại.*

Mỗi pixel cho biết ánh sáng đến **từ hướng nào**, không cho biết vật ở hướng đó cách bao xa. Đây là khác biệt lớn nhất so với LiDAR.

**Thời gian phơi sáng** là khoảng thời gian cảm biến thu ánh sáng cho một ảnh. Phơi ngắn thì ảnh tối, phơi lâu thì vật đang chạy bị nhòe. Vì vậy ảnh ban đêm thường vừa tối vừa nhòe.

#### 2.1.2 Camera trên xe tự lái

Camera trên xe tự lái dùng để đo đạc chứ không chỉ để xem ảnh, nên cần ba điều kiện:

- **Biết chính xác hình học:** mỗi pixel nhìn về hướng nào và camera gắn ở đâu trên xe.
- **Biết chính xác thời điểm chụp,** để khớp với LiDAR và chuyển động của xe.
- **Tiêu cự cố định,** vì zoom hoặc lấy nét lại làm thay đổi thông số đã đo.

Cảm biến ảnh có hai cách đọc. **Global shutter** thu sáng mọi hàng pixel cùng lúc. **Rolling shutter** thu từng hàng lần lượt, nên khi xe chạy nhanh ảnh có thể bị nghiêng. nuScenes dùng global shutter nên không gặp lỗi này.

### 2.2 Mô hình hình học của camera

Ảnh tính bằng pixel, còn điểm LiDAR và box 3D tính bằng mét. Để nối hai bên cần một mô hình camera, tức là quy tắc cho biết điểm 3D nào ứng với chỗ nào trên ảnh.

#### 2.2.1 Mô hình pinhole

**Mô hình pinhole (lỗ kim)** thiết kế 1 camera đơn giản để ghi lại ảnh của 1 vật thể trong thế giới 3D bằng cách đặt 1 tấm chắn có lỗ nhỏ nằm giữa vật thể và cảm biến chụp ảnh. Nếu không có tấm chắn, cảm biến sẽ ghi lại mọi ánh sáng từ vật nên không thể tạo ra ảnh vì tia sáng từ các điểm bị trộn lẫn.

![Tấm chắn có lỗ nhỏ chỉ cho vài tia sáng từ mỗi điểm của vật đi tới phim](image/04_camera_tam_chan_lo_kim.png)

Nhờ có tấm chắn, chỉ 1 hoặc 1 vài tia sáng từ một điểm của vật lọt qua lỗ kim và được cảm biến ghi lại trên mặt phẳng ảnh.

![Mô hình pinhole: điểm P trên cây đi qua O tới P' trên mặt phẳng ảnh, có trục nhìn và tiêu cự f](image/05_camera_pinhole.png)

- **Tâm quang học O** là vị trí lỗ kim, nơi mọi tia sáng đi qua. Ở camera thật thường nằm trong cụm ống kính, phía trước cảm biến.
- **Mặt phẳng ảnh** là nơi ảnh hiện ra.
- **Trục nhìn** là đường đi qua O và vuông góc với mặt phẳng ảnh.
- **Tiêu cự f** là khoảng cách từ O đến mặt phẳng ảnh. f càng lớn thì vật trong ảnh càng to và góc nhìn càng hẹp.

#### 2.2.2 Hệ tọa độ camera

**Hệ camera** có gốc tại O, x sang phải, y hướng xuống dưới, z hướng ra phía trước ống kính. Tọa độ z của một điểm gọi là **độ sâu**. Hệ này khác hệ ego (x ra trước, y sang trái, z lên trên).

Giả sử P nằm trên vật có tọa độ (x, y, z) đi qua lỗ kim thu được P’ trên ảnh có tọa độ (x’, y’). Khi đó dùng hai tam giác đồng dạng ta được:

$$
x' = f\,\frac{x}{z}, \qquad y' = f\,\frac{y}{z}
$$

Vì z nằm ở mẫu số, vật càng xa thì ảnh càng nhỏ.

#### 2.2.3 Từ lỗ kim đến ống kính

Lỗ kim thật có một mâu thuẫn: lỗ nhỏ thì ảnh nét nhưng tối, lỗ to thì sáng nhưng nhòe. **Ống kính** giải quyết bằng cách hứng nhiều tia sáng từ một điểm rồi bẻ chúng về lại một điểm trên ảnh, nên ảnh vừa sáng vừa nét.

**Vì sao vẫn tính được như lỗ kim?** Trong các tia từ một điểm của vật, tia đi qua **tâm ống kính** gần như đi thẳng, giống hệt tia đi qua lỗ kim. Các tia còn lại được bẻ về đúng chỗ tia này chạm vào ảnh. Vì vậy các tia từ P chỉ cần xét tia qua tâm cũng có thể xác định được điểm P': coi tâm ống kính là lỗ kim O và dùng lại công thức ở mục 2.2.2.

Đổi lại, ống kính chỉ nét trong một khoảng cách nhất định và làm méo ảnh, nên cần sửa méo trước khi dùng công thức.

#### 2.2.4 Méo ống kính

**Méo ống kính** là hiện tượng đường thẳng ngoài đời thành đường cong trong ảnh, càng xa tâm ảnh càng rõ. Có hai loại:

- **Méo hướng tâm:** ống kính phóng to không đều giữa tâm và rìa. Ảnh phình ra như cái thùng (barrel) hoặc lõm vào như cái gối (pincushion). Đây là loại chính.
- **Méo tiếp tuyến:** ống kính không song song hoàn toàn với cảm biến. Loại này thường ít phổ biến hơn.

![Lưới ô vuông khi không méo, méo thùng và méo gối](image/06_camera_meo.png)

*Cùng một lưới ô vuông qua ba ống kính. Khung nét đứt là vị trí khi không méo.*

**Khử méo** là sửa ảnh để đường thẳng trở lại thẳng, dùng các hệ số méo đo được khi calibration. Ảnh nuScenes đã khử méo sẵn.

### 2.3 Từ điểm 3D đến pixel

Công thức pinhole cần điểm nằm sẵn trong hệ camera và cho kết quả bằng milimét. Thực tế điểm nằm trong hệ ego, còn ảnh đếm bằng pixel. Vì vậy cần hai bước, mỗi bước dùng một bộ thông số:

|  | Bước 1: ego → camera | Bước 2: camera → pixel |
| --- | --- | --- |
| Bộ thông số | **Extrinsic** (R, t) | **Intrinsic** (ma trận K) |
| Trả lời câu hỏi | Camera ở đâu, quay hướng nào trên xe? | Điểm trước ống kính rơi vào pixel nào? |
| Thay đổi khi | Camera bị xê dịch hoặc lắp lại | Đổi ống kính, resize hoặc cắt ảnh |
| Trong nuScenes | `translation`, `rotation` | `camera_intrinsic`   |

#### 2.3.1 Bước 1: ego → camera

Camera cũng có extrinsic như LiDAR, chỉ khác chiều đi. Với LiDAR, ta đi từ cảm biến về xe. Với camera, ta đi từ xe tới cảm biến, nên phải dùng **phép ngược**: trừ t trước, rồi xoay ngược lại.

$$
p_{cam} = R^{\top}\,(p_{ego} - t)
$$

R và t là hai số đọc từ bảng `calibrated_sensor` của camera. nuScenes lưu extrinsic của mọi cảm biến theo chiều cảm biến → ego, nên nếu dùng thẳng mà không đảo lại thì kết quả sai.

#### 2.3.2 Bước 2: camera → pixel

Công thức pinhole cho tọa độ bằng milimét, tính từ điểm trục nhìn cắt ảnh. File ảnh thì đếm bằng pixel, tính từ góc trên bên trái. Cần 2 bước:

- **Đổi đơn vị:** thay f bằng **tiêu cự tính bằng pixel**, ký hiệu fx theo pixel chiều ngang và fy theo pixel chiều dọc. (Camera hiện nay có pixel gần như vuông nên fx ≈ fy).
- **Dời gốc:** cộng thêm (cx, cy), là tọa độ pixel mà trục nhìn cắt ảnh, thường gần giữa ảnh.

![Cùng một điểm ảnh, đo bằng milimét trên cảm biến và bằng pixel trong file ảnh](image/07_camera_mm_pixel.png)

*Cùng một điểm ảnh, đo bằng milimét trên cảm biến và bằng pixel trong file ảnh.*

Tọa độ pixel (u, v) của điểm P(x, y, z) là:

$$
u = f_x\,\frac{x}{z} + c_x, \qquad v = f_y\,\frac{y}{z} + c_y
$$

Để chuyển sang phép nhân ma trận, ta đổi sang hệ tọa độ thuần nhất bằng cách thêm số 1 vào một chiều mới. Khi đó  P(x, y, z) trở thành (x, y, z, 1) và P’(x’, y’) trở thành (x’, y’, 1).

Tương tự, tọa độ pixel (u, v) trở thành (u, v, 1).

**Bước 1. Bỏ mẫu số.** Nhân hai vế của công thức trên với z

$$
\begin{aligned} z\,u &= f_x\,x + c_x\,z \\ z\,v &= f_y\,y + c_y\,z \\ z &= z \end{aligned}
$$

**Bước 2. Viết thành phép nhân ma trận.**

$$
\begin{bmatrix} z\,u \\ z\,v \\ z \end{bmatrix} = \begin{bmatrix} f_x & 0 & c_x & 0 \\ 0 & f_y & c_y & 0 \\ 0 & 0 & 1 & 0 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \\ 1 \end{bmatrix}
$$

**Bước 3. Rút gọn thành K.** Cột cuối toàn số 0 nên số 1 trong (x, y, z, 1) không ảnh hưởng tới kết quả. Bỏ cột này và số 1 đi, phần 3×3 còn lại chính là K. Ở vế trái, đưa z ra ngoài làm thừa số chung.

Bốn số fx, fy, cx, cy tạo thành **ma trận intrinsic K**. Nó mô tả bên trong camera, không phụ thuộc camera gắn ở đâu:

$$
z\begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = \underbrace{\begin{bmatrix} f_x & 0 & c_x \\ 0 & f_y & c_y \\ 0 & 0 & 1 \end{bmatrix}}_{K} \begin{bmatrix} x \\ y \\ z \end{bmatrix}
$$

Nhân K xong phải chia cho độ sâu z mới ra pixel. Phải bỏ các điểm có z âm trước khi chia, vì điểm nằm sau camera vẫn cho ra một tọa độ pixel trông hợp lệ.

K tính bằng pixel nên khi resize hoặc cắt ảnh thì phải sửa K theo. Quên sửa thì code vẫn chạy nhưng mọi điểm chiếu đều lệch.

#### 2.3.3 Gộp hai bước

Ghép extrinsic và intrinsic lại thì được **ma trận chiếu**, đi thẳng từ điểm trên xe p_ego tới pixel trên ảnh:

$$
\begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = \frac{1}{z}\,K\,R^{\top}\,(p_{ego} - t)
$$

![Tâm chiếc xe SUV được chiếu thành một pixel trên ảnh](image/08_camera_chieu_3d_len_anh.png)

*Kết quả chiếu trên ảnh nuScenes. Khung vàng là nhãn 3D có sẵn, chấm cam là tâm xe, dấu cộng trắng là điểm (cx, cy).*

### 2.4 Camera calibration

Đối với các tham số intrinsic ta có quyền hoặc không có quyền truy cập vào các tham số này. Tuy nhiên ta có quyền truy cập vào bức ảnh mà camera đó chụp. Từ đó có thể suy ra các tham số extrinsic và intrinsic bằng cách ước lượng từ ảnh. Đó là bước hiệu chuẩn camera (calibration).

![Khung hiệu chuẩn ba mặt ô cờ: điểm 3D Pi ứng với pixel pi trên ảnh](image/09_camera_calibration.png)

*Tấm bảng ô cờ ba mặt. Mỗi góc ô cờ cho một cặp: tọa độ 3D đã biết và pixel đo được.*

Ý tưởng gồm bốn bước:

1. **Chụp một vật đã biết kích thước,** thường là khung hiệu chuẩn với 3 mặt là bảng ô cờ. Tọa độ 3D của từng góc ô đã biết sẵn.
2. **Tìm các góc ô trong ảnh,** được tọa độ pixel tương ứng.
3. **Tìm ma trận chiếu** khớp nhất với tất cả các cặp 3D và pixel.
4. **Tách ma trận chiếu** thành K, R và t.

Sau đó chiếu lại các điểm 3D lên ảnh và đo khoảng lệch so với pixel thật. Khoảng lệch này gọi là **sai số chiếu lại (reprojection error)**, càng nhỏ thì calibration càng tốt.

nuScenes đã cho sẵn kết quả calibration.

### 2.5 Từ pixel về 3D

Chiếu 3D sang ảnh thì luôn làm được, nhưng đi ngược lại thì thiếu thông tin. Phép chia cho z đã làm mất độ sâu, nên một pixel chỉ xác định được **một tia**. Mọi điểm nằm trên tia đó đều rơi vào cùng một pixel.

Muốn ra điểm 3D phải có thêm độ sâu z từ nguồn khác:

$$
\begin{bmatrix} x \\ y \\ z \end{bmatrix} = z\,K^{-1} \begin{bmatrix} u \\ v \\ 1 \end{bmatrix}
$$

Có hai cách lấy z:

- **Đo bằng LiDAR:** chính xác, nhưng chỉ có ở những chỗ tia laser chạm tới.
- **Đoán từ ảnh:** dựa vào dấu hiệu gián tiếp như vật cao bao nhiêu pixel, chân vật nằm ở đâu trong ảnh. Có ở mọi pixel, nhưng sai số tăng theo bình phương khoảng cách nếu đo chiều cao trong ảnh bị sai.

Đây là lý do nên ghép camera với LiDAR.

### 2.6 Sáu camera của nuScenes và ghép với LiDAR

#### 2.6.1 Sáu camera quanh xe

nuScenes dùng 6 camera đặt quanh xe, mỗi camera chỉ nhìn 1 góc quanh xe và mỗi chiếc có K và extrinsic riêng.

**Góc nhìn ngang (FOV)** là độ rộng của vùng camera thấy được. FOV phụ thuộc chiều rộng ảnh W và tiêu cự f, cả hai tính bằng pixel:

$$
\text{FOV} = 2\arctan\frac{W}{2f}
$$

nuScenes có sáu camera: trước, trước trái, trước phải, sau, sau trái, sau phải. Tính từ K, năm camera có FOV khoảng 65°, riêng camera sau rộng hơn, khoảng 89°. Góc nhìn rộng thì thấy được nhiều hơn nhưng vật ở xa hiện nhỏ hơn.

![Sáu ảnh camera của nuScenes tại cùng một keyframe](image/10_nuscenes_sau_camera.png)

*Sáu ảnh của một keyframe. Hàng trên nhìn về phía trước, hàng dưới nhìn về phía sau.*

Lưu ý:

- **Mỗi camera có K và extrinsic riêng,** không dùng chung được.
- **Các camera cạnh nhau có vùng chồng lấn hẹp.** Vật nằm ở đó hay bị cắt đôi, nên nếu xử lý từng ảnh riêng thì có thể bị đếm hai lần.

#### 2.6.2 Đưa điểm LiDAR lên ảnh

LiDAR và camera **không ghi dữ liệu cùng lúc**. Mỗi camera chụp khi tia LiDAR quét qua giữa góc nhìn của nó, nên thời điểm chụp lệch với timestamp của LiDAR vài chục mili giây. Trong lúc đó xe vẫn chạy, nên phải bù chuyển động của xe giống như khi gộp sweep: đi vòng qua hệ global.

Đường đi đầy đủ của một điểm:

| Bước | Từ hệ → sang hệ | Dùng thông số |
| --- | --- | --- |
| 1 | LiDAR → ego (lúc LiDAR quét) | Extrinsic của LiDAR |
| 2 | Ego → global | Ego pose lúc LiDAR quét |
| 3 | Global → ego (lúc camera chụp) | Ego pose lúc camera chụp, chiều ngược |
| 4 | Ego → camera | Extrinsic của camera, chiều ngược |
| 5 | Camera → pixel | Intrinsic K, rồi chia cho độ sâu |

Viết gọn bốn bước đầu bằng ma trận 4×4, với t_L là lúc LiDAR quét và t_C là lúc camera chụp:

$$
p_{cam}=T_{cam\leftarrow ego}\;T_{ego(t_C)\leftarrow global}\;T_{global\leftarrow ego(t_L)}\;T_{ego\leftarrow lidar}\;p_{lidar}
$$

Bước 2 và 3 trông như đi vòng, nhưng đó chính là phần bù chuyển động của xe. Bỏ hai bước này thì điểm LiDAR rơi lệch khỏi vật trên ảnh.

Ngay cả khi làm đủ các bước trên, điểm LiDAR và ảnh vẫn có thể lệch nhau. Lý do có thể là lỗi xử lý: chưa bù chuyển động của xe, extrinsic bị sai, hoặc ảnh chưa khử méo. Cũng có trường hợp lệch mà không phải lỗi: vật tự di chuyển giữa hai lần đo, hoặc do thị sai (parallax), tức là LiDAR và camera đặt ở hai chỗ khác nhau nên có vật LiDAR thấy mà camera bị che.

#### 2.6.3 Camera và LiDAR bù cho nhau thế nào

| Tiêu chí | Camera | LiDAR |
| --- | --- | --- |
| Độ sâu | Phải đoán, càng xa càng sai | Đo trực tiếp, chính xác |
| Độ chi tiết | Dày, thấy rõ hình dạng | Thưa, càng xa càng ít điểm |
| Màu, chữ, đèn tín hiệu | Có | Không |
| Ban đêm | Yếu | Ít bị ảnh hưởng |
| Mưa to, sương mù | Ảnh mờ, giảm tương phản | Mất điểm, có điểm giả |
| Kính, bề mặt đen hoặc bóng | Vẫn thấy | Có thể mất điểm |

![Ba người đi bộ ở 9 m, 24 m và 45 m với số điểm LiDAR](image/11_camera_lidar_khoang_cach.png)

*Người đi bộ ở ba khoảng cách khác nhau. Chấm cam là điểm LiDAR. Càng xa thì điểm LiDAR càng ít, trong khi ảnh vẫn nhận ra được là người.*

Hai cảm biến yếu ở những tình huống khác nhau nên bù được cho nhau: LiDAR trả lời “ở đâu”, camera trả lời “là gì”. Để kiểm chứng việc phát hiện vật có tốt hay không thì cần dữ liệu có nhãn và một cách chấm điểm chung, đó là nội dung của phần nuScenes tiếp theo.

## 3. nuScenes: dataset và metric

### 3.1 Dataset

Mục này đi theo cách dữ liệu được tạo ra: xe ghi bằng những sensor nào, dữ liệu được cắt theo thời gian ra sao, lưu vào các bảng thế nào, gán nhãn theo quy tắc gì, và cuối cùng bài toán detection dùng phần nào của nhãn.

#### 3.1.1 Bộ sensor

Xe thu dữ liệu có 1 LiDAR, 6 camera và 5 radar, nhìn đủ 360° (paper nuScenes, Bảng 2):

| Sensor | Số lượng | Tần số | Thông số chính |
| --- | --- | --- | --- |
| LiDAR | 1 | 20 Hz | 32 tia, quét ngang 360°, góc dọc từ −30° đến 10°, tầm xa tới 70 m, sai số ±2 cm |
| Camera | 6 | 12 Hz | ảnh màu 1600 × 900 |
| Radar | 5 | 13 Hz | tầm xa tới 250 m, đo vận tốc sai số ±0.1 km/h |
| GPS/IMU | 1 | 1000 Hz | dùng để định vị xe |

**Các sensor không ghi cùng lúc.** Mỗi camera chụp khi tia LiDAR quét ngang giữa góc nhìn của nó. Timestamp của LiDAR là lúc quay **xong** một vòng, nên ảnh thường được chụp trước timestamp LiDAR của cùng keyframe.

LiDAR bắt đầu quét từ phía sau bên trái và quay cùng chiều kim đồng hồ. Khi đó thứ tự camera chụp đầu tiên sẽ là CAM_FRONT_LEFT và CAM_BACK_LEFT chạy cuối.

#### 3.1.2 Scene, sample và sweep

- **Scene:** một đoạn lái xe liên tục 20 giây. Toàn bộ dataset có 1,000 scene, được chọn tay để có giao thông đông, lớp hiếm và tình huống khó.
- **Sample (keyframe):** thời điểm được gán nhãn, 2 lần mỗi giây. Mỗi scene có khoảng 40 sample. Một sample gồm 12 file: 6 ảnh, 1 vòng LiDAR và 5 lần ghi radar.
- **Sweep:** các lần ghi của sensor nằm giữa hai keyframe, không có nhãn.

Nói về LiDAR, một sweep là một vòng quét, kể cả vòng của keyframe. Nói về thư mục dữ liệu, `samples/` chứa file của keyframe, còn `sweeps/` chứa các file nằm giữa.

#### 3.1.3 Các bảng

nuScenes lưu metadata như một cơ sở dữ liệu quan hệ. Mỗi bảng là một file JSON, mỗi dòng có một `token` duy nhất, và các dòng trỏ tới nhau bằng token.

| Bảng | Mỗi dòng là gì | Thông tin chính |
| --- | --- | --- |
| `log`  | một chuyến lái xe thu dữ liệu | xe nào, ngày nào, ở đâu |
| `map`  | một ảnh bản đồ nhìn từ trên xuống | vùng đường xe chạy và vỉa hè |
| `scene`  | một đoạn 20 giây cắt từ log | tên, mô tả, sample đầu và cuối |
| `sample`  | một keyframe | timestamp, thuộc scene nào, `prev`, `next` |
| `sample_data`  | một file: một ảnh, một vòng LiDAR hoặc một lần ghi radar | đường dẫn, timestamp, `is_key_frame` |
| `ego_pose`  | vị trí của xe lúc một file được ghi | dịch và xoay, từ ego sang global |
| `sensor`  | một kênh sensor | tên kênh, loại |
| `calibrated_sensor`  | một sensor đã calibration, trong một scene | extrinsic, và K nếu là camera |
| `instance`  | một vật thể cụ thể trong một scene | thuộc lớp nào, nhãn đầu và cuối |
| `sample_annotation`  | một box 3D của một vật ở một keyframe | tâm, kích thước, góc quay, số điểm LiDAR và radar |
| `category`  | một lớp vật thể | tên lớp, ví dụ vehicle.car |
| `attribute`  | một trạng thái | tên, ví dụ vehicle.moving |
| `visibility`  | một mức nhìn thấy | 0–40%, 40–60%, 60–80%, 80–100% |

![Sơ đồ quan hệ giữa 13 bảng của nuScenes, trung tâm là sample](image/12_nuscenes_cac_bang.png)

#### 3.1.4 Nhãn

Người gán nhãn nhìn cả point cloud và ảnh, rồi đặt một hộp 3D (cuboid) cho mỗi vật ở mỗi keyframe. **Nhãn không phải hình vẽ trên ảnh** mà là các con số trong hệ global: tâm (x, y, z), kích thước (rộng, dài, cao) và quaternion. Các quy tắc chính trong hướng dẫn gán nhãn:

- **Điều kiện tối thiểu:** vật có ít nhất 1 điểm LiDAR hoặc radar, và người gán nhãn đoán được vị trí, hình dạng một cách hợp lý.
- **Box phải ôm sát** nhưng không bỏ sót điểm LiDAR nào của vật. Không tính gương chiếu hậu của ô tô. Tay chân và đồ mang theo của người đi bộ thì có tính.
- **Xe 2 bánh có người ngồi thì box bao cả người.** Cùng một chiếc xe máy, box lúc có người cao hơn hẳn lúc đỗ.
- **Xe ba bánh nhẹ kiểu châu Á được xếp vào motorcycle.**
- **Xe đạp trong bãi đỗ không được gán nhãn riêng**, mà gộp thành một box `bicycle_rack`.
- **Visibility** là phần vật nhìn thấy được từ cả 6 camera, chia 4 mức.

#### 3.1.5 Bài toán detection

**Từ 23 lớp gốc xuống 10 lớp.** Bài detection gộp các lớp giống nhau và bỏ các lớp quá hiếm. Ví dụ bốn lớp người (adult, child, construction_worker, police_officer) gộp thành `pedestrian`.

10 lớp gồm: car, truck, bus, motorcycle, bicycle, pedestrian, trailer, construction_vehicle, barrier và traffic_cone.

- **Mất cân bằng lớp rất nặng.** Trong tập train, cứ 41 box car mới có 1 box motorcycle.
- **Vật nhỏ có rất ít điểm.** Một nửa số người đi bộ và xe đạp được chấm có không quá 5 điểm LiDAR.

**Đầu ra cho mỗi vật:** lớp, tâm, kích thước, hướng, vận tốc, attribute và **điểm tin cậy** (detection score). Attribute là trạng thái của vật: xe 4 bánh có moving, stopped (dừng tạm, có người lái), parked. Xe 2 bánh có with_rider, without_rider. Người đi bộ có moving, standing, sitting_lying_down.

**Cách chia tập:**

| Tập | Số scene | Số keyframe | Nhãn |
| --- | --- | --- | --- |
| train | 700 | 28,130 | công khai |
| val | 150 | 6,019 | công khai, tự chấm được |
| test | 150 | khoảng 6,000 | giữ kín, phải nộp lên server |
| mini | 10 | 404 | công khai, để chạy thử |

Chia theo scene, không chia theo frame, vì hai frame liền nhau gần như giống hệt nhau. Dữ liệu đến từ Boston (467 scene trong trainval) và Singapore (383 scene), thu bằng hai xe khác nhau nên calibration cũng khác nhau.

### 3.2 Metric của nuScenes

Quy trình:

> **Lọc box → ghép với nhãn → precision, recall → AP và 5 lỗi TP → mAP, NDS**

#### 3.2.1 Lọc box và ghép với nhãn

Trước khi tính điểm phải biết box nào được chấm, và box nào đúng, box nào sai.

##### Lọc box

Devkit bỏ bớt box theo ba quy tắc, theo đúng thứ tự sau:

1. **Quá xa:** bỏ nhãn và dự đoán nằm ngoài tầm chấm của lớp (car, truck, bus 50 m, xe 2 bánh và người đi bộ 40 m, cone và barrier 30 m).
2. **Không có điểm:** bỏ nhãn có 0 điểm LiDAR và radar. Dự đoán không bị lọc theo quy tắc này.
3. **Trong bãi xe đạp:** bỏ nhãn và dự đoán bicycle, motorcycle có tâm nằm trong box `bicycle_rack`.

**Hệ quả:** nếu model dự đoán đúng một chiếc xe mà nhãn của nó bị bỏ vì có 0 điểm, dự đoán đó bị tính là sai.

##### Ghép dự đoán với nhãn: TP, FP, FN

- **TP (true positive):** dự đoán khớp với một nhãn.
- **FP (false positive):** dự đoán không khớp nhãn nào, tức là báo thừa.
- **FN (false negative):** nhãn không được dự đoán nào khớp, tức là bỏ sót.

**Tiêu chí ghép là khoảng cách giữa hai tâm trên mặt đất**, bỏ qua z:

$$
d = \sqrt{(x_{pred} - x_{gt})^2 + (y_{pred} - y_{gt})^2}
$$

Hai tâm phải nằm trong cùng một hệ tọa độ, devkit dùng hệ global.

Có bốn ngưỡng khoảng cách: **0.5, 1, 2 và 4 m**. Thuật toán ghép chạy riêng cho từng lớp và từng ngưỡng:

1. Gom mọi dự đoán của lớp đó trên **toàn bộ tập val**, xếp theo điểm tin cậy từ cao xuống thấp.
2. Với từng dự đoán, tìm nhãn **gần nhất** cùng lớp, cùng frame và **chưa bị dự đoán khác lấy**.
3. Nếu khoảng cách **nhỏ hơn** ngưỡng thì đó là TP, và nhãn này bị khóa lại. Ngược lại là FP.

#### 3.2.2 Precision và recall

$$
\text{precision} = \frac{TP}{TP + FP} \qquad \text{recall} = \frac{TP}{TP + FN} = \frac{TP}{N_{gt}}
$$

N_gt là số nhãn.

- **Precision:** trong những box model đưa ra, bao nhiêu phần là đúng?
- **Recall:** trong những vật có thật, model tìm được bao nhiêu phần?

*Ngưỡng khoảng cách* (0.5, 1, 2, 4 m) quyết định một box là đúng hay sai. Ngưỡng *điểm tin cậy* quyết định lấy những box nào ra để tính. Hạ ngưỡng điểm thì nhận thêm box, recall chỉ tăng hoặc giữ nguyên, còn precision thường giảm.

#### 3.2.3 AP và mAP

**AP là diện tích dưới đường precision và recall**, nên nó đánh giá model ở mọi mức điểm tin cậy cùng lúc.

nuScenes tính AP như sau:

1. Lấy precision tại 101 mức recall: 0%, 1%, …, 100%. Giữa hai điểm thì nội suy tuyến tính. Quá recall cao nhất đạt được thì precision bằng 0.
2. Bỏ các mức recall từ 0% đến 10%, còn 90 mức. Vùng này nhiễu vì chỉ dựa trên vài dự đoán đầu tiên.
3. Trừ precision đi 0.1, số âm thì cho bằng 0.
4. Lấy trung bình 90 giá trị rồi chia cho 0.9, để model hoàn hảo được đúng 1.

$$
AP = \frac{1}{0.9} \cdot \frac{1}{90} \sum_{r=11\%}^{100\%} \max\left(p(r) - 0.1,\ 0\right)
$$

AP cho một lớp là trung bình AP của lớp đo trên 4 ngưỡng khoảng cách d = 0.5, 1, 2, 4m.

Lấy trung bình 4 ngưỡng khoảng cách vì một ngưỡng không cho biết model định vị chính xác tới đâu.

**mAP** là trung bình của AP tính trên 10 lớp:

$$
mAP = \frac{1}{10} \sum_{c} \frac{1}{4} \sum_{d \in \{0.5,\, 1,\, 2,\, 4\}} AP_{c,d}
$$

Lưu ý:

- **AP chỉ trả lời "có tìm thấy vật không".** Nó không xét độ cao z, kích thước, hướng và vận tốc của box.
- **AP không cho biết nên dùng ngưỡng điểm nào.** Khi xuất nhãn thật phải chọn một ngưỡng cụ thể cho từng lớp trên tập val, rồi xem precision và recall tại ngưỡng đó.
- **Không lấy hàm AP của thư viện khác để tính cho nuScenes.**

#### 3.2.4 Năm lỗi TP

Năm lỗi này chỉ tính trên các cặp box đã khớp ở **ngưỡng 2 m**. Box báo thừa và vật bị bỏ sót không ảnh hưởng trực tiếp.

| Lỗi | Đo gì | Công thức cho một cặp | Khoảng giá trị |
| --- | --- | --- | --- |
| **ATE** | vị trí | khoảng cách hai tâm trên mặt phẳng xy | 0 đến 2 m |
| **ASE** | kích thước | 1 − IoU 3D sau khi đặt hai box trùng tâm và trùng hướng | 0 đến 1 |
| **AOE** | hướng | góc yaw lệch nhỏ nhất | 0 đến π rad (barrier: 0 đến π/2) |
| **AVE** | vận tốc | độ dài của vector (v dự đoán − v nhãn) | từ 0, không có chặn trên |
| **AAE** | attribute | 0 nếu đúng, 1 nếu sai | 0 đến 1 |

Lấy trung bình lỗi của một lớp trên các mức recall.

Các quy tắc phụ:

- Lớp nào không đạt recall trên 10% thì cả 5 lỗi của lớp đó bằng 1.
- Traffic cone không tính AOE, AVE, AAE. Barrier không tính AVE, AAE.
- Nhãn không có vận tốc hoặc thiếu attribute thì bỏ qua ở lỗi tương ứng.
- mATE, mASE, mAOE, mAVE, mAAE là trung bình trên các lớp có định nghĩa lỗi đó.

#### 3.2.5 NDS

**NDS (nuScenes Detection Score)** trả lời cho câu hỏi “Model có tìm đúng vật thật không và box tìm được có đầy đủ thông tin chính xác không?”

mAP chỉ xét tâm box có gần tâm vật hay không nên vẫn đúng nếu box đúng tâm nhưng lệch hướng hay sai kích thước.

NDS được tính = 50% mAP + 50% 5 lỗi:

$$
NDS = \frac{1}{10} \left[ 5 \cdot mAP + \sum_{e} \left(1 - \min(1,\ e)\right) \right]
$$

trong đó e lần lượt là mATE, mASE, mAOE, mAVE và mAAE. Mỗi lỗi được đổi thành điểm bằng cách lấy 1 trừ đi, và chặn dưới ở 0. mAP có trọng số 5, mỗi lỗi có trọng số 1, nên phát hiện và chất lượng box mỗi bên chiếm một nửa.

### 3.3 IoU so với AP

Nhiều dataset khác quyết định box đúng hay sai bằng độ chồng lấp (IoU) thay vì khoảng cách tâm.

#### 3.3.1 IoU BEV và IoU 3D

**IoU** (Intersection over Union) là phần giao chia cho phần hợp của hai box. Bằng 1 là trùng khít, bằng 0 là không chạm nhau.

![IoU bằng diện tích phần giao chia diện tích phần hợp](image/32_iou.png)

*Tử số là phần giao, mẫu số là phần hợp của hai box. Nguồn: Wikimedia Commons, [Adrian Rosebrock](https://commons.wikimedia.org/wiki/File:Intersection_over_Union_-_visual_equation.png) (CC BY-SA 4.0).*

- **IoU BEV** tính bằng diện tích khi nhìn từ trên xuống, bỏ qua độ cao.
- **IoU 3D** tính bằng thể tích, nên sai z hoặc sai chiều cao cũng bị phạt.

$$
IoU_{3D} = \frac{V_{giao}}{V_{1} + V_{2} - V_{giao}}
$$

#### 3.3.2 AP theo khoảng cách tâm và AP theo IoU

**IoU và AP nằm ở hai bước khác nhau.** IoU không thay cho AP, mà là một cách khác để quyết định box đúng hay sai trước khi tính AP:

| Bước | Câu hỏi | nuScenes | KITTI, Waymo |
| --- | --- | --- | --- |
| 1. Ghép box | Box này đúng hay sai? | Khoảng cách tâm | IoU |
| 2. Tổng hợp | Model tốt đến đâu trên cả tập? | AP | AP |

**Lý do nuScenes chọn khoảng cách tâm**:

- Với vật nhỏ, chỉ lệch một chút là IoU về 0, nên không phân biệt được model gần đúng với model sai hẳn.
- Muốn tách việc phát hiện vật khỏi kích thước và hướng của box. Vị trí, kích thước và góc được đo riêng bằng ATE, ASE, AOE.

nuScenes không dùng IoU để ghép box khi tính AP, nhưng vẫn dùng IoU 3D trong ASE, sau khi đã đặt hai box trùng tâm và trùng hướng.

#### 3.3.3 So sánh tổng quát

|  | AP theo khoảng cách tâm | AP theo IoU BEV | AP theo IoU 3D |
| --- | --- | --- | --- |
| Lệch vị trí trên mặt đất | Có thấy, cùng ngưỡng cho mọi lớp | Có thấy, vật nhỏ bị phạt nặng hơn | Có thấy, vật nhỏ bị phạt nặng hơn |
| Sai dài, rộng | Không | Có | Có |
| Sai hướng | Không | Có, trừ khi quay đúng 180° | Có, trừ khi quay đúng 180° |
| Sai độ cao z, sai chiều cao box | Không | Không | Có |
| Biết sai ở đâu | Có, nhờ 5 lỗi TP đi kèm (trừ z) | Không | Không |
