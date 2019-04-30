## Self-Attention Generative Adversarial Networks

Submit : Arxiv, 2018

Paper: https://arxiv.org/pdf/1805.08318.pdf

Github Repo: https://github.com/heykeetae/Self-Attention-GAN

* 전형적인 GAN의 한계를, Attention Map을 이용해 극복하는 방법을 제시한 논문
* 기존 GAN은 저해상도의 특정 feature map만 보고 고해상도의 디테일을 만들어낸다.
* feature map을 각각 1x1 Conv를 통과시켜 행렬곱한 뒤 softmax를 통과시켜 attention map을 만든다. 이 map응 1x1 conv를 통과한 feature map과 곱해서 만든 self-attention map을 GAN의 Generator에 적용하는 방법을 제시하였다.
* 결과: GAN의 품질을 측정하는 Inception Score가 다른 모델보다 훨씬 높은 52점 기록. ImageNet을 기반으로 새로운 이미지를 생성하는 것도 잘 작동한다.
* 요약: GAN에 Attention Mechanism을 적용하면 성능이 향상된다.
