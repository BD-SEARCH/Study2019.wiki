## A Structured Self-attentive Sentence Embedding

Submit: Lin, Zhouhan. *arXiv* (2017)

Paper: https://arxiv.org/abs/1703.03130

Github: https://github.com/kaushalshetty/Structured-Self-Attention

- Bi-LSTM과 Self-Attention 매커니즘을 이용해 문장을 하나의 2차원 벡터로 임베딩하는 방법 제시
- Attention이 모든 단어에 골고루 분포되지 않고, 특정 단어에 집중될 수 있는 Penalization Term 제시
- Author profile 등에서 CNN이나 Bi-LSTM을 사용한 기존 모델보다 더 좋은 결과를 보여주었다.


## Attention Branch Network: Learning of Attention Mechanism for Visual Explanation

Submit: Fukui, Hiroshi. *arXiv* (2018)

Paper: https://www.semanticscholar.org/paper/Attention-Branch-Network%3A-Learning-of-Attention-for-Fukui-Hirakawa/5ae575c5089015643382b420fc64c52f22b4b8a2

- ...


## Class-Weighted Convolutional Features for Visual Instance Search

Submit: Jimenez, Albert, Jose M. Alvarez, and Xavier Giro-i-Nieto. *arXiv* (2017)

Paper: https://arxiv.org/abs/1707.02581

Github: https://imatge-upc.github.io/retrieval-2017-cam/

- CAM을 이용해 Image Retrival을 더 잘 할 수 있는 방법을 제안한 논문.
- class별로 inverse channel sparsity에 따라 정규화된 CAM을 Sum-Pooling을 이용해서 k차원 feature 벡터로 변환한다.
- 이 방법으로 이미지 feature를 추출하면 image retrival 성능이 향상된다


## Exploring Randomly Wired Neural Networks for Image Recognition

Submit: Saining Xie, Alexander Kirillov, Ross Girshick, Kaiming He *arXiv* (2019)

Paper: https://arxiv.org/abs/1904.01569

- NAS를 생성하는 generator 제안. 네트워크를 어떻게 배치하느냐가 아닌 어떤 뉴럴 네트워크를 생성하는 가에 초점.
- Erdős–Rényi, Barabási–Albert, Watts–Strogatz와 같은 랜덤 그래프 생성기를 mapping하여 Stochastic network generator 생성
- 기존 regular nn보다 대체적으로 (small, regular computation regime) 높은 정확도를 보였다.


## Google’s Multilingual Neural Machine Translation System: Enabling Zero-Shot Translation

Submit: Johnson, Melvin. *Transactions of the Association for Computational Linguistics* (2017)

Paper: https://arxiv.org/abs/1611.04558

- zero-shot translation 모델 하나로 여러 언어에 대한 신경망 모델을 학습하는 방법 제안


## Google's Neural Machine Translation System: Bridging the Gap between Human and Machine Translation

Submit: Wu, Yonghui. *arXiv* (2016)

Paper: https://arxiv.org/abs/1609.08144

- encoder(8 LSTM layer) + Attention Model + decoder(8 LSTM layer)로 구성된 구글의 신경망 기계 번역 모델 소개
- ...
- 구글의 기존 통계 방식 번역에 비해 60% 정도 번역 오류가 줄어들었다.


## Network in Network

Submit: Lin, Min, Qiang Chen, and Shuicheng Yan. *arXiv* (2013)

Paper: https://arxiv.org/abs/1312.4400

- CNN layer의 filter를 FC layer로 대체한 Mlconv(Multi-layer Conv) layer룰 제시한 논문
- Mlconv의 FC layer를 Convolution의 non-linear filter로 사용한 것이 핵심. 또한, 마지막 layer를 FC layer가 아닌 Average Pooling으로 사용해 classification한 것이 특징
- CIFAR100 등의 데이터셋에서 기존에 비해 향상된 결과를 보여주었다. 또한, 이 논문의 개념은 GoogleNet 등 이후 논문에 큰 영향을 주었다.


## Sent2Vec 문장 임베딩을 통한 한국어 유사 문장 판별 구현

Submit: 박상길. *HCLT* (2018)

Paper: http://docs.likejazz.com/paper/kaonpark-sent2vec-2018.pdf

* Window size가 문장 전체 길이인 CBOW를 이용해 Sent2Vec을 학습한다.
* 문장 내 모든 n-gram 쌍(한 단어 및 그 단어로부터 n만큼 떨어진 단어 간의 쌍)의 벡터값을 평균하면 문장 임베딩 값을 구할 수 있다.
* Sent2vec 값을 코사인 유사도를 이용해 문장 유사도를 구할 수 있다.


## Self-Attention Generative Adversarial Networks

Submit: Zhang, Han. *arXiv* 2018

Paper: https://arxiv.org/pdf/1805.08318.pdf

Github: https://github.com/heykeetae/Self-Attention-GAN

- 전형적인 GAN의 한계를, Attention Map을 이용해 극복하는 방법을 제시한 논문
- 기존 GAN은 저해상도의 특정 feature map만 보고 고해상도의 디테일을 만들어낸다.
- feature map을 각각 1x1 Conv를 통과시켜 행렬곱한 뒤 softmax를 통과시켜 attention map을 만든다. 이 map응 1x1 conv를 통과한 feature map과 곱해서 만든 self-attention map을 GAN의 Generator에 적용하는 방법을 제시하였다.
- 결과: GAN의 품질을 측정하는 Inception Score가 다른 모델보다 훨씬 높은 52점 기록. ImageNet을 기반으로 새로운 이미지를 생성하는 것도 잘 작동한다.
- 요약: GAN에 Attention Mechanism을 적용하면 성능이 향상된다.


## [[Multi-channel CNN for Korean Sentiment Analysis]]

Submit: Kim, Min. *HCLT* (2018)

Paper : https://www.researchgate.net/publication/329609677_Multi-channel_CNN_for_Korean_Sentiment_Analysis

- 형태소, 음절, 자소를 기준으로 문장을 분리해 각자 다른 conv layer에 통과시키는 Multichannel CNN 제안
- OOV(Out of Vocabulary) 문제 가지는 형태소 기반 CNN 문제점을 대폭 해결
- 구어체 문장, 오타 포함하는 문장에서 효과가 큼 -> 부정 감성 분류 성능이 높아진다 (부정 글에 구어체, 합성어 많기 때문)


## What Does a TextCNN Learn?

Submit: L Gong, *MICCAI* (2018)

Paper: https://arxiv.org/abs/1801.06287

- layer가 2층, window가 3/4/5인 TextCNN으로 구현한 Sentence classifier 모델의 kernel이 가지는 의미를 분석한 모델
- kernel activation에 top-3 sensitive한 n-gram 쌍이 속한 class, 또는 문법적 특성을 비교하면서 kernel의 의미를 추정하였다.
- 절반 이상의 kernel이 단 하나의 class를 분류하기 위한 kernel이었고, 나머지는 여러 class를 분류하기 위한 generic kernel이었다. Generic kernel의 일부는 문법적 특성, 나머지는 n-gram 쌍의 일반적인 topic을 추출하기 위한 kernel이었다. Generic kernel은 두 번째 layer에 더 많았다.
- Activation Value를 기반으로 kernel 간의 correlation(상관관계)을 비교해 보니, 두 번째 layer의 kernel끼리의 correlation이 더 높았다. 한 kernel에 대해서 correlation이 각각 높지만, 서로 간의 correlation이 낮은 bridge kernel은 두 번째 layer에 더 많았다.
- 위와 같은 방법으로 TextCNN의 kernel 출력 값의 의미를 이해할 수 있으면 TextCNN 모델을 분석하는데 도움이 될 것이다.


## Distributed Representations of Sentences and Documents

Submit: Le, Quoc, and Tomas Mikolov. *ACM* (2014)

Paper: https://arxiv.org/abs/1405.4053

(Doc2Vec)


## Why do deep convolutional networks generalize so poorly to small image transformations?

Submit : Azulay, Aharon, and Yair Weiss. *arXiv* (2018)

Paper: https://arxiv.org/abs/1805.12177

한국어 해설: https://norman3.github.io/papers/docs/poor_convolution_network.html

- 현대 CNN 모델(vgg, resnet 등)은 stride 때문에 sampling 이론에 위배되어 이미지 변형에 취약하다는 점을 소개한 논문
- 모델이 깊으면 깊을수록 이미지 변형(픽셀 shift 등)에 취약함. 그래서 픽셀을 하나만 움직여도 전혀 다른 class로 classification되기도 함
- stride를 사용하는 한 학습 데이터를 증가시키더라도 불변성을 학습하지 못해서, 이미지 변형에 취약함

## [[ObamaNet: Photo-realistic lip-sync from text]]

Submit: Rithesh Kumar, Jose Sotelo, Kundan Kumar, Alexandre de Brebisson, Yoshua Bengio, *ArXiv* (2018)

Paper: https://arxiv.org/abs/1801.01442

- 텍스트를 및 사람 얼굴이 있는 영상을 입력으로 받아, 그 텍스트를 말하는 영상을 출력하는 모델
- Char2Wav를 이용해 텍스트를 오디오를 바꾸고, Time-Delayed LSTM으로 Keypoint를 추출하여, Pix2Pix 기반의 U-net을 이용해 비디오 프레임을 생성한다.
- keypoint 추출시 Time-Delayed LSTM을 쓴 이유: 말을 하기 전에 이미 입술이 움직이기 떄문