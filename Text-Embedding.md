

## Sent2Vec 문장 임베딩을 통한 한국어 유사 문장 판별 구현

paper: http://docs.likejazz.com/paper/kaonpark-sent2vec-2018.pdf


* Window size가 문장 전체 길이인 CBOW를 이용해 Sent2Vec을 학습한다.
* 문장 내 모든 n-gram 쌍(한 단어 및 그 단어로부터 n만큼 떨어진 단어 간의 쌍)의 벡터값을 평균하면 문장 임베딩 값을 구할 수 있다.
* Sent2vec 값을 코사인 유사도를 이용해 문장 유사도를 구할 수 있다.