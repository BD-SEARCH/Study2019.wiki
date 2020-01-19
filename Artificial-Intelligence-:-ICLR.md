
## A Closer Look at Few-shot Classification

Submit: Wei-Yu Chen, Yen-Cheng Liu, Zsolt Kira, Yu-Chiang Frank Wang, Jia-Bin Huang. __ICLR__ (2019)

paper: https://arxiv.org/abs/1904.04232

- few-shot classification 모델의 테스트 방법 및 비교, baseline 제시
- 

## Adaptive Neural Trees

Submit: Ryutaro Tanno, Kai Arulkumaran, Daniel C. Alexander, Antonio Criminisi, Aditya Nori. _ICLR_ (2019)

Paper: https://arxiv.org/abs/1807.06699

- 정해진 구조에서 학습을 수행하는 Neural Net의 특징과, 미리 정의된 피처를 기반으로 계층적 구조를 학습하는 Tree의 특징을 합친 모델
- binary decision을 하는 Router, 데이터를 변형시키는 Transformer, classification을 수행하는 Solver로 구성되어 있다. 모델을 키우는 Growth Phase, pruning을 통해 크기를 줄이는 Refinement Phase로 학습한다.
- 기존 모델에 비해 더 적은 모델 크기로 비슷한 error rate를 보이는 모델을 만들 수 있다. pruning을 하는 정도를 조절하여 모델 크기와 정확도의 tradeoff를 정할 수 있다.

## Adversarial training methods for semi-supervised text classification

Submit : Miyato, Takeru, Andrew M. Dai, and Ian Goodfellow. *ICLR* (2016)

Paper : https://arxiv.org/abs/1605.07725

- adversarial training: origin sample/noise sample을 모두 정확하게 구분하는 model
만들기 위한 과정
- virtual adversarial training: 모델의 regularization->origin sample & noise sample 모두 같은 출력
- LSTM에 input->word embedding에 noise를 줌으로써 악의적 input에 대한 방어로 작용

## The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks

Submit: J Frankle, M Carbin. *ICLR* (2019)

Paper: https://pdfs.semanticscholar.org/1ff9/a37d766e3a4f39757f5e1b235a42dacf18ff.pdf

Blog: https://hoya012.github.io/blog/ICLR-2019-best-paper-review/
