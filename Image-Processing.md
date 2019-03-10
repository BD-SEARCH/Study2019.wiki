## Learning Deep Features for Discriminative Localization

paper: https://arxiv.org/abs/1512.04150

* 기존 CNN 모델의 feature layer에 channel 수가 class 개수인 CNN layer를 추가해서, 각각의 channel을 Class Activation Map(CAM)으로 사용하는 방법 제안. 각각의 CAM을 GAP(Global Average Pooling)하여 classification에 사용.
* 기존 CNN 모델의, 어떤 부분 때문에 특정 class로 분류되었는지 설명할 수 없던 문제 해결.
* VGGNet, GoogleNet 등에 CAM을 적용했을 때, 원래 VGGNet이나 GoogleNet에 비해 classification error는 조금 증가했다. 그러나 localization 단계에선, [이전 논문](https://arxiv.org/pdf/1312.6034.pdf)에 비해 localization error가 감소했다.