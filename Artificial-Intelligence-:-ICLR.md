## Adversarial training methods for semi-supervised text classification

Submit : Miyato, Takeru, Andrew M. Dai, and Ian Goodfellow. *ICLR* (2016)

Paper : https://arxiv.org/abs/1605.07725

- adversarial training: origin sample/noise sample을 모두 정확하게 구분하는 model
만들기 위한 과정
- virtual adversarial training: 모델의 regularization->origin sample & noise sample 모두 같은 출력
- LSTM에 input->word embedding에 noise를 줌으로써 악의적 input에 대한 방어로 작용