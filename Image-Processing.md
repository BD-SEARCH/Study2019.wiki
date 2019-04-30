## Learning Deep Features for Discriminative Localization

paper: https://arxiv.org/abs/1512.04150

IEEE / 2015

* 기존 CNN 모델이 이미지 feature의 위치 정보를 무시하고 동작하던 문제를 해결한 논문.
* 기존 CNN 모델의 feature layer에 channel 수가 class 개수인 CNN layer를 추가해서, 각각의 channel을 _Class Activation Map(CAM)_으로 사용하는 방법 제안. 각각의 CAM을 _GAP(Global Average Pooling_)하여 classification에 사용.
* VGGNet, GoogleNet 등에 CAM을 적용했을 때, 원래 VGGNet이나 GoogleNet에 비해 classification error는 조금 증가했다. 그러나 localization 단계에선, [이전 논문](https://arxiv.org/pdf/1312.6034.pdf)에 비해 localization error가 감소했다.

## Class-Weighted Convolutional Features for Visual Instance Search

paper: https://arxiv.org/abs/1707.02581

Github: https://imatge-upc.github.io/retrieval-2017-cam/

- / 2017

* CAM을 이용해 Image Retrival을 더 잘 할 수 있는 방법을 제안한 논문.
* class별로 inverse channel sparsity에 따라 정규화된 CAM을 Sum-Pooling을 이용해서 k차원 feature 벡터로 변환한다.
* 이 방법으로 이미지 feature를 추출하면 image retrival 성능이 향상된다


## Learning Deep Structure-Preserving Image-Text Embeddings

Paper: https://arxiv.org/abs/1511.06078

Github: https://github.com/lwwang/Two_branch_network

IEEE / 2016

* Linear Projection과 nonlinear activation function으로 구성된 two-branch neural network를 이용하여, image와 text의 join embedding을 학습하는 방법 제안
* 같은 category에 속한 이미지끼리/텍스트끼리 거리를 좁히는 "structure preservation"을 위한 Loss Function 사용
* Image-to-text, text-to-image retrieval의 accuracy 향상


## Learning Deep Structure-Preserving Image-Text Embeddings

Paper: https://arxiv.org/abs/1511.06078

Github: https://github.com/lwwang/Two_branch_network

IEEE / 2016

* Linear projection & nonlinear activation function으로 구성된 two-branch neural network를 이용해 image와 text의 join embedding을 학습하는 방법 제안
* Canonical Correlation Anaslysis, Ranking Loss, 딥러닝을 기반으로 한 join embedding을 시도한 논문이 있었음.
* 같은 category에 속한 이미지 벡터 간/텍스트 벡터 간의 거리가 가까워야 한다는 것을 의미하는 "structure-preserving constraints"를 제안.
* 기존 모델에 비해 더 나은 결과를 보여주었음.

## Learning Two-Branch Neural Networks for Image-Text Matching Task

paper: https://arxiv.org/abs/1704.03470

IEEE / 2017

* Two-branck neural network를 기반으로 한 임베딩을 통해, Image-Text 매칭을 수행하는 방법 제안
* 텍스트/이미지 임베딩 벡터를 element-size product하고, FC layer를 통과시키는 모델로, logistic loss 이용
* 기존 방법에 비해 Image-Text retrival 성능이 향상되었다.

## Why do deep convolutional networks generalize so poorly to small image transformations?

paper: https://arxiv.org/abs/1805.12177

한국어 해설: https://norman3.github.io/papers/docs/poor_convolution_network.html

- / 2018

- 현대 CNN 모델(vgg, resnet 등)은 stride 때문에 sampling 이론에 위배되어 이미지 변형에 취약하다는 점을 소개한 논문
- 모델이 깊으면 깊을수록 이미지 변형(픽셀 shift 등)에 취약함. 그래서 픽셀을 하나만 움직여도 전혀 다른 class로 classification되기도 함
- stride를 사용하는 한 학습 데이터를 증가시키더라도 불변성을 학습하지 못해서, 이미지 변형에 취약함


## An End-to-End Trainable Neural Network for Image-based Sequence Recognition and Its Application to Scene Text Recognition

paper: https://arxiv.org/abs/1507.05717

한국어 해설: https://medium.com/@mldevhong/논문-번역-rcnn-an-end-to-end-trainable-neural-network-for-image-based-sequence-recognition-and-its-f6456886d6f8

IEEE / 2017

- CNN과 RNN이 결합된 CRNN(Convolutional Recurrent Neural Network)을 제안한 논문
- CNN으로 이미지 피처를 추출하고, 이 피처를 양방향 LSTM에 집어넣은 뒤 label sequence로 변환해서 글자 인식하는 모델 제안
- 이미지에서 문자열을 추출하거나 이미지로 된 악보를 인식하는데 유용하게 사용할 수 있음

## Attention Branch Network: Learning of Attention Mechanism for Visual Explanation

paper: https://www.semanticscholar.org/paper/Attention-Branch-Network%3A-Learning-of-Attention-for-Fukui-Hirakawa/5ae575c5089015643382b420fc64c52f22b4b8a2

- / 2018

- ...

## Network in Network

Paper: https://arxiv.org/abs/1312.4400

submit: - / 2013

- CNN layer의 filter를 FC layer로 대체한 Mlconv(Multi-layer Conv) layer룰 제시한 논문
- Mlconv의 FC layer를 Convolution의 non-linear filter로 사용한 것이 핵심. 또한, 마지막 layer를 FC layer가 아닌 Average Pooling으로 사용해 classification한 것이 특징
- CIFAR100 등의 데이터셋에서 기존에 비해 향상된 결과를 보여주었다. 또한, 이 논문의 개념은 GoogleNet 등 이후 논문에 큰 영향을 주었다.

## Multimodal Deep Learning

ICML / 2011

paper: https://people.csail.mit.edu/khosla/papers/icml2011_ngiam.pdf