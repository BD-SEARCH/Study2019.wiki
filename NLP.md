## Adversarial training methods for semi-supervised text classification

paper : [link](https://arxiv.org/abs/1605.07725)

- adversarial training: origin sample/noise sample을 모두 정확하게 구분하는 model
만들기 위한 과정
- virtual adversarial training: 모델의 regularization->origin sample & noise sample 모두 같은 출력
- LSTM에 input->word embedding에 noise를 줌으로써 악의적 input에 대한 방어로 작용


## Google's Neural Machine Translation System: Bridging the Gap between Human and Machine Translation

paper: https://arxiv.org/abs/1609.08144

- encoder(8 LSTM layer) + Attention Model + decoder(8 LSTM layer)로 구성된 구글의 신경망 기계 번역 모델 소개
- ...
- 구글의 기존 통계 방식 번역에 비해 60% 정도 번역 오류가 줄어들었다.


## Google’s Multilingual Neural Machine Translation System: Enabling Zero-Shot Translation

paper: https://arxiv.org/abs/1611.04558

- zero-shot translation 모델 하나로 여러 언어에 대한 신경망 모델을 학습하는 방법 제안
