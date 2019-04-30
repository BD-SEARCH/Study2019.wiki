## [Character-Aware Neural Language Models](https://github.com/BD-SEARCH/Study2019/wiki/0.-non-abbreviation-paper#character-aware-neural-language-models)

paper : [link](https://arxiv.org/pdf/1508.06615.pdf)

AAAI / 2016

- character level만의 input을 넣는 CNN, highway network, LSTM 혼합 모델 사용
- 매개변수가 적음에도 불구하고(60%적다) 이 모델은 인풋 레이어에서 단어/형태소 임베딩을 이용하는 기존 모델보다 우수
- **여기서는** word embedding + charCNN썼을 땐 성능 좋지 않았다

## [Convolutional Neural Networks for Sentence Classification](https://github.com/BD-SEARCH/Study2019/wiki/0.-non-abbreviation-paper#convolutional-neural-networks-for-sentence-classification)

paper : [link](http://www.people.fas.harvard.edu/~yoonkim/data/sent-cnn.pdf)

ACL / 2014

- 기존에 학습된 word vectors와 CNN을 이용하여 문장 단위 분류를 수행한다
- model : n(문장 길이)*k(w2v 차원)의 sentences에 conv layer, max-over-time pooling, fc with dropout, softmax를 거친다. ([2011 Collobert의 CNN model](https://arxiv.org/abs/1103.0398))
- training을 통해서도 그대로인 word vector 채널, backpropagation을 통해 파인튜닝한 non-static 채널과 함께 비교한다
- 1개 layer로 된 CNN이어도 잘 pretrained된 word vector이 있으면 우수한 성능을 보였다.

## [Multi-channel CNN for Korean Sentiment Analysis](https://github.com/BD-SEARCH/Study2019/wiki/0.-non-abbreviation-paper#multi-channel-cnn-for-korean-sentiment-analysis)

HCLT / 2018

paper : [link](https://www.researchgate.net/publication/329609677_Multi-channel_CNN_for_Korean_Sentiment_Analysis)

- 형태소, 음절, 자소를 기준으로 문장을 분리해 각자 다른 conv layer에 통과시키는 Multichannel CNN 제안
- OOV(Out of Vocabulary) 문제 가지는 형태소 기반 CNN 문제점을 대폭 해결
- 구어체 문장, 오타 포함하는 문장에서 효과가 큼 -> 부정 감성 분류 성능이 높아진다 (부정 글에 구어체, 합성어 많기 때문)


## What Does a TextCNN Learn?

paper: https://arxiv.org/abs/1801.06287

MICCAI / 2018

- layer가 2층, window가 3/4/5인 TextCNN으로 구현한 Sentence classifier 모델의 kernel이 가지는 의미를 분석한 모델
- kernel activation에 top-3 sensitive한 n-gram 쌍이 속한 class, 또는 문법적 특성을 비교하면서 kernel의 의미를 추정하였다.
- 절반 이상의 kernel이 단 하나의 class를 분류하기 위한 kernel이었고, 나머지는 여러 class를 분류하기 위한 generic kernel이었다. Generic kernel의 일부는 문법적 특성, 나머지는 n-gram 쌍의 일반적인 topic을 추출하기 위한 kernel이었다. Generic kernel은 두 번째 layer에 더 많았다.
- Activation Value를 기반으로 kernel 간의 correlation(상관관계)을 비교해 보니, 두 번째 layer의 kernel끼리의 correlation이 더 높았다. 한 kernel에 대해서 correlation이 각각 높지만, 서로 간의 correlation이 낮은 bridge kernel은 두 번째 layer에 더 많았다.
- 위와 같은 방법으로 TextCNN의 kernel 출력 값의 의미를 이해할 수 있으면 TextCNN 모델을 분석하는데 도움이 될 것이다.

## Distributed Representations of Sentences and Documents

paper: [link](https://arxiv.org/abs/1405.4053)

ACM / 2014

(Doc2Vec)