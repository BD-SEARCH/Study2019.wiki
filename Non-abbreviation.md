# 축약하지 못한 논문들

본래 목적인 **축약**을 하지 못하고 많은 양을 기록했을 시, 이 곳에 옮겨둔다.

대신 link를 남겨두어 바로 그 위치로 이동할 수 있게 한다.

없음 말궁.

### How to write?

> \# 논문 제목
>
> (자유 양식)
> * 나는 이런 문제를 풀거야 (abstract)
> * 사실 이 문제는 이런 동기에서 연구가 시작된건데 (introduction)
> * 관련해서 이런저런 접근들이 있었지 (related works)
> * 난 이런 새로운 방식으로 접근해보려고 하는데 (method)
> * 정말 이게 잘 먹히는지 실험도 해봤어 (experiment)
> * 이를 통해 이런 사실도 알아냈지만 한계점도 있지 (discussion
> * 마지막으로 귀찮은 너를 위해 요약 (conclusion)

* 논문 제목은 abc 순서대로 한다.
* 한글 제목일 시 a-z 다음에 ㄱ-ㅎ 으로 정렬하도록 한다.

선배님 왈
```
논문 읽을때는 abstract -> conclusion -> introduction -> method -> experiment+result -> related work 순으로 읽으렴
```

------

# Convolutional Neural Networks for Sentence Classification
### 나는 이런 문제를 풀거야 (abstract)
- 기존에 학습된 word vector와 CNN을 이용하여 sentence classification을 수행
  - unsupervised NL모델에서 얻은 워드벡터로 하나의 층을 가진 CNN 훈련
  - 다중채널(2중)을 보유함으로써 pre-trained 벡터와 일에 특화된 벡터를 함께 쓸 수 있도록 한다
### 마지막으로 귀찮은 너를 위해 요약 (conclusion)
- 1개 레이어로 된 CNN이어도 잘 pretrained된 word2vec 있으면 우수한 성능을 보인다
### 사실 이 문제는 이런 동기에서 연구가 시작된건데 (introduction)
### 난 이런 새로운 방식으로 접근해보려고 하는데 (method)
- word vector의 2가지 채널을 갖는 것을 제시!
  - 트레이닝을 통해서도 static을 유지한 것(그대로인 것)
  - backpropagation을 통해 파인튜닝 한 것
- 필터를 2채널에 모두 적용. c를 계산하는 데 사용
### 정말 이게 잘 먹히는지 실험도 해봤어 (experiment)
- regularization : constant on l2-norms, dropout
- h (window) : 3,4,5 with 100 feature maps each (300)
- p (dropout) : 0.5
- s (l2 constraint) : 3

모델비교
- CNN-rand : w2v없이 성능 나쁘다
- CNN-static : w2v있으면 훨씬 개선
- CNN-non-static : 큰 차이는 ㄴ
- CNN-multichannel : static, non-static 다 써도 큰차이ㄴ
### 관련해서 이런저런 접근들이 있었지 (related works)
- 2011년 Collobert가 지필한 CNN 모델이 있었다.
- n * k 의 문장 
  -> (conv layer with multiple filter width, feature maps) 
  -> (max-over-time pooling) 
  -> (fc with dropout, softmax)
- max-over-time pooling을 적용하고 (2011 기존방식), c의 최대값을 특정 필터에 적용
### 이를 통해 이런 사실도 알아냈지만 한계점도 있지 (discussion)
