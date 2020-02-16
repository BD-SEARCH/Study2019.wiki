## introduction

<img width="784" alt="스크린샷 2020-02-16 오후 5 09 50" src="https://user-images.githubusercontent.com/13168096/74601882-49423f80-50e6-11ea-9720-19f5bc2c0c54.png">

- adversarial examples
  - deep learning network는 조잡한 perturbation에 취약
    - ex) 돼지 -> 91돼지 / 돼지+노이즈 -> 비행기
  - adversarial attacks exist?
    - model approach
      - boundary tilting
      - local linearity
    - data approach
      - 이미지 앞에는 이미 로버스트하지 않은 데이터가 존재.
- classifier 학습하면 하나의 클래스에 대해 클래스를 분류하기 위해 유용한 피쳐와 그렇지 않은 피쳐가 존재
- adversarial transferability
  - 다른 모델, 다른 데이터셋을 줘도 adversarial attacks를 줄 수 있다 : adversarial transferability

## the robust features model

<img width="453" alt="스크린샷 2020-02-16 오후 5 12 55" src="https://user-images.githubusercontent.com/13168096/74601883-4ba49980-50e6-11ea-9e35-c376c0573ebc.png">

- mislabeled에 대해 분류하고 원래 데이터셋에 대해 학습하면 제대로 나오는 상황
- robust/non-robust
  - robust feature : 사람이 인지할 수 있는 피쳐
  - non-robust feature : 인지할 때 이해할 수는 없지만 useful feature
- robust 한 feature만 select하도록 트레이닝

## finding robust features

<img width="586" alt="스크린샷 2020-02-16 오후 5 26 28" src="https://user-images.githubusercontent.com/13168096/74601884-4e06f380-50e6-11ea-922e-8e232d6f967c.png">

- 데이터 안의 피쳐가 오직 robust feature가 useful하다면 일반적인 트레이닝 결과는 robust한 분류
- 데이터 안의 피쳐가 오직 non-robust가 useful하다면 일반적인 트레이닝 결과는 non-robust한 분류

## conclusion

<img width="455" alt="스크린샷 2020-02-16 오후 5 27 51" src="https://user-images.githubusercontent.com/13168096/74601885-4fd0b700-50e6-11ea-829c-924b88117930.png">

- 이미지 안에는 이미 robust뿐만 아니라 non-robust feature가 존재
  - 그렇게되면 ML model은 intuitive feature, unintuitive feature를 사용할 수 있음
- 사람이 봤을 때 직관적인 피쳐가 존재할 수 있는데 그렇지 않은 것도 있음
- ml에선 useful만 학습, 그것만 사용
  - 그러므로 adversarial attack에 취약 -> **즉 모델이 아니고 데이터에 문제가 있다**




