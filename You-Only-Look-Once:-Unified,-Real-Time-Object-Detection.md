# You Only Look Once: Unified, Real-Time Object Detection

paper: https://www.cv-foundation.org/openaccess/content_cvpr_2016/html/Redmon_You_Only_Look_CVPR_2016_paper.html

YOLO는 Faster R-CNN보다 성능은 조금 떨어지더라도 속도를 높이는 것이 목적

- Object detection 문제를 regression 문제로 변환하여 해결
- 한 번의 Feedforward로 feature를 추출할 수 있다는 의미. 이미지 일부만 보는 것이 아니라 Global Context를 본다.
- Real-time detection이 가능하다. (45 FPS)
    - 30FPS나 60FPS 정도를 만족하면 real-time으로 보는 것으로 보임

### Object Detection을 Regression Problem으로 보기
- Previous: classifier를 수행한 뒤에 detection을 한다.
- YOLO: Single Regression Problem
    - 이미지 resize
    - CNN
    - Non-max suppersion

### Unified Detection
![image](https://user-images.githubusercontent.com/22881216/81489672-3db08000-92b3-11ea-80e1-6c58919fb181.png)

- 이미지를 SxS gred로 나눈다.
- B: 물체가 있을법한 confidence score가 높을수록 더 진한 bounding box로 표시.
    - x, y, w, h, confidence / Pr(Object)*IOU^truth_pred
- 각 grid cell 별로 class 별 probability map을 구한다.
- Grid 하나당 class에 대한 probability를 구한다.

###Network Desing: YOLO

![image](https://user-images.githubusercontent.com/22881216/81489673-45702480-92b3-11ea-976f-276fe6ac5002.png)

- GoogLeNet을 조금 변형하여 사용
- Channel 수를 원래의 반으로 줄였다가 layer를 거쳐가면서 2배로 늘리는 Conv layer를 사용하고 있음
- 24 layers

### YOLO-tiny

![image](https://user-images.githubusercontent.com/22881216/81489676-4d2fc900-92b3-11ea-8cdb-ec057807c8e1.png)

- YOLO에서 1x1 conv를 삭제

### Training

![image](https://user-images.githubusercontent.com/22881216/81489677-528d1380-92b3-11ea-8deb-fc1e8e62dcb5.png)

- Classify할 때 보통 Fully-connected layer를 몇 개 붙여서 하고 있는데..
- Conv layer를 더 붙여서 classify를 하면 더 잘 된다고 한다..
- 224x224 크기의 1000-class ImageNet 이미지로 pretrain
- Object Detection에 맞춰 input size를 448*448로 ㅡㄹ려서 feature extract하고 object detection

![image](https://user-images.githubusercontent.com/22881216/81489678-5751c780-92b3-11ea-92c2-4925b69534d8.png)


### tensor의 구조

![image](https://user-images.githubusercontent.com/22881216/81489681-646eb680-92b3-11ea-8b08-da1a11a36c2f.png)

Bounding box 1 / bonding box 2 / 20 class에 대한 probability
- 즉 grid마다 bounding box가 2개 있는 형태


### Loss Function

![image](https://user-images.githubusercontent.com/22881216/81489685-6a649780-92b3-11ea-8b73-ce09eb341ceb.png)

- Cell 기준으로 classification을 했기 때문에 coordination에 대한 가중치를 10배 더 높게 주고 있음
- Object가 없는 경우에 그 weight가 너무 크게 전달되는 것을 막기 위해, object가 없는 경우데 대한 가중치를 낮춤
- Size가 큰 bounding box는 error값 변화가 적게, 작은 bounding box는 error 값 변화를 크게 함
- 하나의 grid cell을 대표하는 bounding box는 하나만 두게끔 해서, 그 bounding box만 loss를 전달. 나머지는 다 지워버리면 되므로.

### Train

- 특이점: learning rate를 적게 했다가 한번 크게 했다가 다시 내리는 방식
    - Pretrained model 기반으로 학습하므로?

### Inference
![image](https://user-images.githubusercontent.com/22881216/81489687-7b150d80-92b3-11ea-9786-2111b6eae8d2.png)

- Bounding box의 confidence와 class probability를 곱한다.
- 즉, grid cell별 bounding box 개수 * grid cell 개수 (여기선 7*7*2)만큼의 vector가 생김

![image](https://user-images.githubusercontent.com/22881216/81489690-7fd9c180-92b3-11ea-846b-224a123ccb96.png)

- 각 class별로 묶어서, 각 class별 bounding box 후보군을 볼 수 있다.
- Score가 threshold 이하인 것을 버린다 (score를 0으로 set)
- Score가 높은 순서대로 정렬한다.
- NMS를 이용해 불필요한 bounding box를 제거한다. (score를 0으로 set)
- 이 과정을 각 class마다 모두 반복한다

#### NMS(Non-Maximum Suppression)
- 가장 높은 score의 bounding box를 기준으로 본다.
- 가장 높은 score의 bounding box와, 그 bbox보다 score가 낮은 bbox의 IoU가 0.5 이상인 경우 --> 같은 물체라고 본다. 즉, score를 0으로 set. 이 과정을 계속 반복하다보면 불필요한 bounding box가 사라지게 된다.
- 이 과정을 두 번째로 높은 score의 bounding box, 세 번째로 높은 score의 bounding box, .. 순으로 계속 수행한다.

### Limitation
- Grid보다 작은 size의 object 인식이 어려움
- Bbox ratio가 다를 경우 잘 동작하지 못함

![image](https://user-images.githubusercontent.com/22881216/81489694-86683900-92b3-11ea-8a28-d17cd1b767e3.png)

