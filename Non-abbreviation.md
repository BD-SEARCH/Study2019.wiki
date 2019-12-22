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

# Character-Aware Neural Language Models
### abstract
- CNN, highway network, LSTM, RNN-LM을 사용했다.
- 60%적은 파라미터를 사용해도 높은 성능을 낸다
- 형태소가 많은 언어에서 유리하다 (아랍어, 체코어, 프랑스어..)
- character inputs는 언어모델링에 충분하다
### conclusion
- character level의 인풋만을 넣는 모델을 소개했다
- 매개변수가 적음에도 불구하고 이 모델은 인풋 레이어에서 단어/형태소 임베딩을 이용하는 기존 모델보다 우수
- 모델에 단어 임베딩이 꼭 필요한지에 대한 의문을 제기했다
### introduction
- 배경지식
  - 언어 모델은 확률 분포로 공식화된다 : n번째 markov연산, n-gram 확률 추정이 있다.
  - count-based 모델은 훈련시키기 쉽지만 n-gram 확률은 data sparsity로 인해 추정하기 힘들 수가 있다.
  - 워드 임베딩으로 통해 비슷한 의미를 가진 단어는 가까이에 임베딩된다
  - NLM은 형태소와 같은 subword에 약하다. 희귀한 단어들은 잘못 추정될 수도 있다. -> 혼란 야기
  - 형태소가 많아 길게 연관되어 있는 단어에서 문제가 일어날 수 있다.
- 논문에선
  - subword를 아우르는 character level CNN을 제안. 이 output은 RNN-LM의 인풋으로 사용
  - 이 모델에서는 전처리에서 형태소 태깅을 필요로 하지 않는다. 인풋 레이어에서 워드 임베딩을 사용하지 않음
  - 즉, 이 모델에서는 이전의 NLM보다 훨씬 적은 파라미터를 필요로 한다
  - 결과적으로 60%적은 파라미터임에도 불구하고 SOTA수준 결과 얻음. 형태소 풍부한 언어에서 효과적
### method
- 모델
  - tokenize한 후, 임베딩 된 하나의 단어를 가지고 matrix를 만든다
  - 다중필터 적용. 여기서 h={2,3,4}. 총 3+4+5개의 필터
  - highway network를 얻기 위해 max pooling
  - output을 multi layer LSTM의 input으로 넣는다. 
  - softmax를 적용하여 다음 단어에 대한 분포를 얻는다
  - loss func으로 cross entropy를 사용하여 다음 단어에 대한 분포 예측과 실제 결과를 최소화

RNN
- hidden state ht와 함께 모든 것을 기록할 수 있다
- vanilla RNN으로 긴 기간을 학습하는건 vanishing/exploding gradients때문에 어렵다

LSTM
- 위의 문제는 LSTM의 memory cells에서 많이 완화
- LSTM에서는 multiple layers로 확장이 쉽다

RNN-LM
- NLL(negative log-likelihood)를 최소화

Character-level conv neural network
- input
  - character-level cnn의 output이 이 모델의 input
  - word k = [c1, c2, .. , cl]
- conv
  - 단어 k의 i번째 char를 nonlinear f에 통과
  - 필터는 보통 100~1000개
  - 필터는 n-gram역할
  - activation func : tanh
- pooling
  - 주어진 필터에서 가장 중요한 특징을 캐치
### highway network
- word embedding xk를 RNN-LM을 통해 yk로 대체. 멀티레이어 perceptron으로 모델에 넣어봤지만 안좋은 결과를 얻음
- 그것을 highway network에서 해결
- highway layer는 일부 input을 output에 직접 전달(carry)함으로써 deep network트레이닝을 한다 (단점보완)
### experiment
- perplexity로 모델 성능 측정
- 데이터
  - 다양한 언어와 사이즈를 데이터로 사용
    - PTB(Penn Treebank English data)로 선택적 하이퍼파라미터 튜닝
    - 이것을 형태학적인 언어에 적용 (체코, 독일어..)
    - 아랍어가 아닌 것들은 ACL workshop번역기에서 사용
    - small data : 1m개의 토큰
    - large data : PTB의 단어수보다 많은 영어 데이터
  - 1개만 나온 단어는 <unk>로 대체. 그래서 모든 단어 활용~ 하는게 좋지만 여기선 안쓴다. 비교위해!
- optimization
  - SGD : stochastic gradient descent 사용
  - SGD쓰면서 35단계의 backpropagation. learning rate 1.0로 하다가 perplexity가 1.0아래로 줄지 않으면 rate 절반으로 줄인다.
  - batch size: data-s(20), data-l(100)
  - epoch: non-arabic(25), arabic(30)하고 validation set에서 가장 성능 높은 것을 선택
  - 모델의 파라미터는 -0.05~0.05 안에서 조정
  - 정규화
    - dropout 0.5
      - LSTM의 input - hidden 사이
      - (highway - LSTM 사이에는 X)
      - LSTM의 hidden - output (softmax layer)
    - norm 경사 < 5
      - 만약 5보다 초과한다면 L2 norm = 5를 갖도록 재정규화한다
  - softmax
    - data-l
      - 계층적 softmax
      - 잘 트레이닝 하기 위해 데이터 V를 클러스터c개로 분할. 모두 같은 사이즈
    - data-s
      - 계층적 softmax 없어도 된다

결과
- 훈련모델
  - LSTM-char-small, LSTM-char-large
  - lstm-word-small, lstm-word-large
- 60% 적은 파라미터를 써도 SOTA
- 표3보면 UNK씀에도 불구하고(패널티 있어도) 다른 것들에 비해 좋은 성능!
- word보단 morph모델, 그것보단 char모델이 더 성능 높았다 (파라미터 더 많다)
- 모든 실험에 동일한 아키텍쳐 사용 & 하이퍼파라미터 튜닝 하지 않음

### related works
NLM, FNLM..

### discussion
- char-CNN의 필터가 다른 형태소를 식별하고 다른 식별된 형태소로부터 의미있는 단어 만드는 것을 기대
  - 하지않음
- char-CNN에 n-gram의 문자를 넣고 그 결과를 문자 n-gram에 대응시켰다
  - 접두사, 접미사, 기타, 하이픈 모두를 구분

Highway layers
- CNN에 highway layer가 잘 어울림
- 1-2개의 highway layer가 좋은 성능. 근데 많을수록 좋았다. (데이터 사이즈 역시 영향 끼칠 것)
- max pooling 전 conv레이어 많은건 도움 되지 않음
- input으로 word embedding만을 사용하는 모델은 개선하지 않음

further observations
- 여기서는 word embeddings + charCNN 이 성능 더 안좋았다
  - 일단 여기선 굳이 word embedding이 아니더라도, character inputs만으로도 충분
- 이 모델은 문자에 대한 추가적인 conv 연산이 필요해서, word-level 모델보다 더 느리지만 이 정도는 GPU최적화로 극복 가능
- 평가 때, 이 모델은 pure word-level model과 같은 러닝타임을 가질 수 있다(charCNN output미리 계산 가능하기 때문)
  - 그러나 모델 사이즈가 커지면 비용 발생

- LSTM 조금 더 설명 : https://dgkim5360.tistory.com/entry/understanding-long-short-term-memory-lstm-kr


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

# Multi-channel CNN for Korean Sentiment Analysis
### abstract
- 한국어 문장의 형태소, 음절, 자소를 동시에 각자 다른 conv layer를 통과시키는 Multi-channel CNN 제안
- 오타 포함하는 구어체 문장들의 경우에 형태소 기반 CNN으로 추출할 수 없는 특징들을 음절, 자소에서 추출할 수 있다.
### conclusion
- 형태소, 자소, 음절 기반 Multichannel CNN 제안
- OOV 문제 가지는 형태소 기반 CNN 문제점 대폭 해결
- 음절과 자소에서 추출한 특징 벡터를 형태소 기반의 특징벡터와 상호보완적으로 사용 가능
### introduction
- 비젼을 위해 고안된 CNN이지만, 이후 NLP에도 쓸모가 있다는 것이 증명되었다
- 1개의 conv layer를 가진 CNN을 unsupervised neural language model에서 얻은 word vectors로 훈련
- 사용된 word vector : from google news, 1000억 개의 단어
- 아주 조금의 파라미터 조정. word vector는 static하게 -> 훌륭한 결과
- multiple channel를 가짐으로써 pre-trained & task-specific voector를 함께 사용할 수 있게 모델 조금 수정
- Naive Bayes, Logistic Regression 등으로 기계 학습을 사용했지만 최근에는 딥러닝 기반 기술 사용
- 대부분의 감정분석 연구들은 영어에 초점
- 영어 대상 모델을 그대로 한국어 감정분석에 적용하면 부정확한 결과 나올 수 있다
### method
- 형태소, 자소, 음절 모두를 이용하는 multi-channel model을 통해 감정분류 성능을 높임
- 특징이 다른 두개의 데이터 셋에 실험 -> 2.4%, 1.12% 향상
- 여러 한국어 단위를 조합한 CNN에 대한 실험을 통하여 최적화 된 CNN의 한국어 문장 입력 단위 조합을 제시
- 구성
  - 3개의 입력 채널
    - 형태소 : 길이 50token
    - 음절 : 길이 50token
    - 자소 : 길이 150token
    - word embedding : 300차원으로 랜덤 초기화됨
    - conv layer : 서로 다른 크기의 filter window로 구성 (총 3개)
    - max pooling O
    - 활성화 함수 : softmax
### experiment
- 어절 단위로 문장 분리해 CNN에 인풋으로
- 형태소 단위로 문장 분리(사내 형태소 분석기)해 CNN에 인풋으로
- 음절 단위로 문장 분리해 CNN에 인풋으로
- 자소 단위로 문장 분리해 CNN에 인풋으로
- (fin) 형태소, 음절, 자소 단위로 문장 분리해 CNN에 인풋으로 (가장 뛰어난 성과)

실험 결과
- 형태소 기반 CNN이 올바르게 분류하지 못한 문장을 음절/자소서 기반 CNN이 분류하기도 함
- 형태소, 음절, 자소를 함께 사용하기에 OOV(Out of Vocabulary) 문제를 많이 해결
- 구어체 문장, 오타 포함하는 문장에서 효과적인 성과
- 부정 감정 분류 성능이 많이 높아짐 -> 부정적인 댓글들에 구어체, 합성어가 많아서
### related works
- 영화 리뷰 w2v, CNN분석
  - 네이버 영화 리뷰를 twitter 형태소 분석기를 사용해 형태소로 나눔, word2vec 학습
  - CNN input으로 사용
  - Bayes model보다 8% 정확
- 음절 기반 CNN 모델 제안
- 단어와 character 같이 사용하는 multi-channel CNN (단어기반, 글자기반 CNN보다 뛰어남)
- 감정분류에서 word2vec, glove 등의 word embedding을 multi-channel CNN에 동시 사용하면 하나 사용하는 것보다 성능 향상
- 한국어) 문장의 자소, 형태소를 동시 사용해 분류
  - 문장의 음절 고려 X
  - 이미 정형화 된 데이터 사용
### discussion

# Quo Vadis, Action Recognition? A New Model and the Kinetics Dataset

### abstract

### introduction

- imagenet으로 이미지 분류를 하면서 알게된게 굉장히 큰 데이터셋으로 프리트레이닝하면 다른 도메인의 문제로도 확대 적용하는데 굉장히 많은 도움 된다
- 네트워크 구조 바뀌어도 도움된다
- 큰 비디오 데이터셋이 있다면 → 프리트레이닝으로 퍼포먼스 높일 수 있지 않을까
- kinetics라는 큰 비디오 데이터셋 만듦
    - SOTA 아키텍쳐 다시 구현
    - HMDB-51, UCF-101인 작은 데이터셋으로 프리트레이닝하고 하니 소타
- I3D 모델 제안

---

![https://user-images.githubusercontent.com/13168096/62291206-4b241880-b49e-11e9-883a-04ead978d77b.png](https://user-images.githubusercontent.com/13168096/62291206-4b241880-b49e-11e9-883a-04ead978d77b.png)

action recognition에서 유명했던 모델들

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled.png)

(e) 여기서 제안한 I3D 

그전까지의 architecture들은 선두주자는 없었다. 

- 2d할지 3d할지의 차이뿐. RGB만 넣어서 처리할지
- optical flow를 새로운 feature로 집어넣어서 활용할 것인지
- 2d로 frame by frame할지 어떻게 aggregation할지

### related works

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%201.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%201.png)

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%202.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%202.png)

- 2D conv + LSTM
    - 2d conv으로 frame by frame. 장당 conv에 넣음
    - 그 결과를 aggregation해서 (풀링) average/sum/max pooling해서 하나로 aggregation해서 판정
    - pooling대신 아웃풋을 LSTM연결 temporal modeling
    - 시간축 다르게 모델링 → 성능이 그렇게 좋지는 않았다
    - RNN은 시퀀셜하게 해야하기때문에 연산이 어려웠다

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%203.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%203.png)

- C3D
    - 비디오를 이해하기위한 3d사용
    - 3d: time축으로도 dimension연장
    - parameter 많아져서 training 어려워진다
    - 3차원에서 상하좌우앞뒤 움직이며 3conv 네트워크 모델링
    - 8개의 conv layer, 5 max pooling, 2 fc layer했음에도 불구하고 많은 연산량
    - Sports1M 데이터셋 사용. 트레이닝: 한달 걸림
    - 2d conv는 resnet, inception과 같은 효율적인거 사용 그러나 3d는 그게 없음
    - 가장 기본적으로 하면 연산량 굉장히 많음, 좋은 결과 나오진 않음

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%204.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%204.png)

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%205.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%205.png)

- optical flow 적용한 two-stream network (c)
    - 3d보다 (c3d) 훨씬 좋은 결과
    - 2d image (RGB비트맵) + optical flow
    - 두 conv의 architecture는 똑같음
    - optical flow?
        - 화면 안에서 어떤 픽셀이 이동했을 때 얼마만큼 움직였는지 보여주는 벡터
        - motion vectore라는 개념과 유사. (블락단위의 하나 벡터) optical flow는 픽셀단위. 계산하기 어려움
        - 3d motion → 2d 에 대해 pixel의 움직임을 vector로 모델링
        - 이게 pixel 자체의 움직임도 고려 해야하지만 시청자(카메라의 시점 움직임)를 고려해야 해서 어렵다
        - optical flow + rgb 같이 적용하면 아주 좋다
        - 문제점은 optical flow가 계산하기 굉장히 어렵다 . 오늘 말하는 I3D 연구자들은 optical flow는 계산이 많기 때문에 end-to-end어렵고 precomputation해서 다른데서 계산해오면 그 후에 처리하겠다
    - 이미지 한 장에 대해서 비디오에서 이미지 몇장을 추출해서 2stream network에 통한 결과를 가지고 다시 pooling을해서 평균값으로 판정
    - 하나하나 이미지에 대해서는 inception V1사용. optical flow는 10개 프레임에서 나온 걸 사용
    - conv에 넣어서 나온 결과값을 평균취하거나 또는 SVM에 classifier로 넣어서 하나의 액션을 판정
    - single frame image에 대해 conv 결과와 / optical flow를 거쳐서 하나의 액션을 정함
    - 연산량 적고 정확도 굉장히 높음

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%206.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%206.png)

- two-stream network (d)
    - c와 다른건 3d를 한번 더 붙임 (뒤에)
    - feature extract를 위한게 아니고 양쪽 conv에서 나온 loss function의 joint loss를 minimize를 하기 위한 방법을 잘 모르겠으니 **3d conv 필터가 학습해서 joint한걸 minimize하겠지 하는 마음**
    - 계산 굉장히 복잡
    - 결과는 c와 수치적으로 큰 차이는 나지 않음

### method

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%207.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%207.png)

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%208.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%208.png)

- I3D (오늘의 것)
    - 3d conv활용. (앞에서 나온 3d는 네트워크를 새롭게 정의)
    - 여기서는 이미 잘 연구 잘돼있었던 3d네트워크 구조 그대로 가져오겠다
    - inceptionV1사용
    - 효율적인 네트워크의 구조도 있지만 이미지넷에서 프리트레이닝한 웨이트를 가져올 수 있기 때문
        - 성능을 많이 올리겠다
    - 2d → 3d how? inflation이라는 단어 사용
    - conv filter를 타임축으로 확정 (웨이트를 똑같이 복사)
    - 필터의 경우 타임축으로 n번 복제하면 이걸 나중에 1/n해서 스케일링 → 타임축으로 복제를 해주자
    - nxn을 타임축으로 n배 해주자 → 말이 안된다.
    - 가로세로축은 픽셀단위인데 시간축은 프레임단위. 이건 말이 안됨
    - 그래서 inceptionV1으로 아키텍쳐 만들었을 때 7x7 → 7x7x7 , 1x1 → 1x1x1이 기본 정의
    - 그래서! 앞에있는 맥스풀링 두개는 시간축으로 맥스풀링 하지 않는다

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%209.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%209.png)

요약

- 3d썼지만 2d를 확장했기 때문에 imagenet에서 pretrained된 weight를 그대로 가져와 쓸 수 있고 3d는 그게 불가.
- 가지고 온 3d conv구조가 효율적이라 image resolution도 그대로
- time축도 64개까지 볼 수 있음

**Kinetics dataset**

- 400개 클래스 대해서 최소 400개, 10초 비디오 클립이 있는 dataset (30만개)
- 당시 dataset에 비해 100배 이상 많은 데이터셋
- 실제로 sports1M이 있기 떄문에 용량은 더 큼 (스포츠에 대해서만)
- kinetics는 범용 카테고리를 가지고 있음.
- 지금도 딥마인드 웹페이지 가면 키네틱스는 지속적으로 확장. 올해 700개 클래스로 발전(65만개)

만든 방법

- 만들고싶은 action class 정의
- 유투브에 대해 구글 이미지 검색으로 액션들을 query 날림
- mechanical turk사용해서 하나의 비디오에 대해 5사람한테 대해서 비디오
- 5명으로부터 최소 3표이상 얻은 데이터만 라벨링 작업

### experiment

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2010.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2010.png)

- kinetics

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2011.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2011.png)

- 3가지 데이터 사용
- 5가지의 액션 architecture 사용
- I3D가 가장 높은 결과를 보여줌 (셋 다)
- optical flow를 쓰는 3가지 (c,d,e)가 성능 좋았다는걸 알 수 있다

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2012.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2012.png)

- kinetics에서 실험
    - ImageNet으로 pretraining 한 것이 과연 도움이 되었는가? 실험
    - 아주 많이는 아니지만 조금씩, 대략 2~3정도 상승
    - 3d conv같은 경우 이미지에 대한 pretraining 가져올 순 없었지만 다른건 가능

---

kinetics로 프리트레이닝했을 때 과연 효과가 있었을까?

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2013.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2013.png)

transfer learning (크게 두가지 방법)

- Fixed
    - 큰 dataset으로 pretraining 한 후에 weight를 fix하고 마지막에 classfier layer만 새로 트레이닝
- Full-FT
    - 모든 layer에 대해 새로운 타겟 dataset으로 다 업데이트 해주는 fine tuning
- UCF101, HMDB-51사용
- pretraining 안했을 때보다 했을 때 성능 좋음
- Fixed < Full-FT
- 데이터가 두개씩 있는데 ~~/~~는 imageNet pretraining 값 가지고 갈까말까 : 큰차이는 안나더라

![Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2014.png](Quo%20Vadis%20Action%20Recognition%20A%20New%20Model%20and%20the%20K/Untitled%2014.png)

SOTA 알고리즘 비교했을 때, I3D가 가장 높은 성능을 보임

그 전까지는 ST-ResNet + IDT 가 SOTA

- 2스트림 네트워크 사용했는데 기본적으로 ResNet 사용. 두개의 ResNet을 서로 왔다갔다 하는 연결

### conclusion

kinetics처럼 큰 dataset을 사용했더니 pretraining하는 효과가 있었다

최적이라고 생각하는 architecture 제안

2017년에 나옴

올해는 facebook에서는 slow fast (optical flow사용하지 않는 network)가 좋음

다른 task에 적용했을 때도 이런 방법이 효과가 있을지는 모르겠으니 한번 해봐라~