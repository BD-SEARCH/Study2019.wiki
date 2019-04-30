

## Sent2Vec 문장 임베딩을 통한 한국어 유사 문장 판별 구현

paper: http://docs.likejazz.com/paper/kaonpark-sent2vec-2018.pdf

... / 2018

* Window size가 문장 전체 길이인 CBOW를 이용해 Sent2Vec을 학습한다.
* 문장 내 모든 n-gram 쌍(한 단어 및 그 단어로부터 n만큼 떨어진 단어 간의 쌍)의 벡터값을 평균하면 문장 임베딩 값을 구할 수 있다.
* Sent2vec 값을 코사인 유사도를 이용해 문장 유사도를 구할 수 있다.

## Latent Embeddings for Zero-shot Classification

paper : https://arxiv.org/abs/1603.08895?context=cs

IEEE / 2016

* text corpora를 이용해 만든 w2v과 image space를 한 공간에 두기로 함
* 비슷하면 끌어당기고 다르면 밀어내는 성질을 이용 (ex. 구글 실험)
* 모델 수 K 정하기 : W 늘린 후 5회 알고리즘 돌리고 결과 5%미만인 W 제거


## A Structured Self-attentive Sentence Embedding

paper: https://arxiv.org/abs/1703.03130

github: https://github.com/kaushalshetty/Structured-Self-Attention

.... / 2017

- Bi-LSTM과 Self-Attention 매커니즘을 이용해 문장을 하나의 2차원 벡터로 임베딩하는 방법 제시
- Attention이 모든 단어에 골고루 분포되지 않고, 특정 단어에 집중될 수 있는 Penalization Term 제시
- Author profile 등에서 CNN이나 Bi-LSTM을 사용한 기존 모델보다 더 좋은 결과를 보여주었다.
