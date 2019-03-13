## [Character-Aware Neural Language Models](https://github.com/BD-SEARCH/Study2019/wiki/0.-non-abbreviation-paper#character-aware-neural-language-models)

paper : [link](https://arxiv.org/pdf/1508.06615.pdf)

- character level만의 input을 넣는 CNN, highway network, LSTM 혼합 모델 사용
- 매개변수가 적음에도 불구하고(60%적다) 이 모델은 인풋 레이어에서 단어/형태소 임베딩을 이용하는 기존 모델보다 우수
- **여기서는** word embedding + charCNN썼을 땐 성능 좋지 않았다

## [Convolutional Neural Networks for Sentence Classification](https://github.com/BD-SEARCH/Study2019/wiki/0.-non-abbreviation-paper#convolutional-neural-networks-for-sentence-classification)

paper : [link](http://www.people.fas.harvard.edu/~yoonkim/data/sent-cnn.pdf)

- 기존에 학습된 word vectors와 CNN을 이용하여 문장 단위 분류를 수행한다
- model : n(문장 길이)*k(w2v 차원)의 sentences에 conv layer, max-over-time pooling, fc with dropout, softmax를 거친다. ([2011 Collobert의 CNN model](https://arxiv.org/abs/1103.0398))
- training을 통해서도 그대로인 word vector 채널, backpropagation을 통해 파인튜닝한 non-static 채널과 함께 비교한다
- 1개 layer로 된 CNN이어도 잘 pretrained된 word vector이 있으면 우수한 성능을 보였다.

## [Multi-channel CNN for Korean Sentiment Analysis](https://github.com/BD-SEARCH/Study2019/wiki/0.-non-abbreviation-paper#multi-channel-cnn-for-korean-sentiment-analysis)

paper : [link](https://www.researchgate.net/publication/329609677_Multi-channel_CNN_for_Korean_Sentiment_Analysis)

- 형태소, 음절, 자소를 기준으로 문장을 분리해 각자 다른 conv layer에 통과시키는 Multichannel CNN 제안
- OOV(Out of Vocabulary) 문제 가지는 형태소 기반 CNN 문제점을 대폭 해결
- 구어체 문장, 오타 포함하는 문장에서 효과가 큼 -> 부정 감성 분류 성능이 높아진다 (부정 글에 구어체, 합성어 많기 때문)