## [Character-Aware Neural Language Models](https://github.com/BD-SEARCH/Study2019/wiki/0.-non-abbreviation-paper#character-aware-neural-language-models)

Submit: Yoon Kim, AAAI, 2016

Paper : [link](https://arxiv.org/pdf/1508.06615.pdf)

- character level만의 input을 넣는 CNN, highway network, LSTM 혼합 모델 사용
- 매개변수가 적음에도 불구하고(60%적다) 이 모델은 인풋 레이어에서 단어/형태소 임베딩을 이용하는 기존 모델보다 우수
- **여기서는** word embedding + charCNN썼을 땐 성능 좋지 않았다
