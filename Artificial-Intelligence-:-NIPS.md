## [[Adversarial Examples Are Not Bugs, They Are Features]]

Submit: Ilyas, Andrew. **NIPS** (2019)

Paper: http://papers.nips.cc/paper/8307-adversarial-examples-are-not-bugs-they-are-features

* 이미지 안에는 robust뿐만 아니라 non-robust feature가 존재
* ML에서 모델은 useful을 기준으로 학습
* 그러므로 adversarial attack에 취약하다 -> 즉 모델이 아니고 데이터에 문제가 있다는 점

## Attention is All you need

Submit: Vaswani, Ashish. **NIPS** (2017)

Paper: http://papers.nips.cc/paper/7181-attention-is-all-you-need

* 기존의 seq2seq 구조인 인코더-디코더를 따르면서도 attention만으로 구현한 모델, Transformer를 제안
* 기존의 RNN, CNN 구조의 한계를 탈피하기 위함
* encoder와 decoder, residual connection을 사용


## Consistent Comic Colorization with Pixel-wise Background Classification

Submit: [Sungmin Kang](https://books.google.co.kr/books?id=0_JQDwAAQBAJ&pg=PA186&lpg=PA186&dq=Consistent+Comic+Colorization+with+Pixel-wise+Background+Classification&source=bl&ots=PgR1jpWyTk&sig=ACfU3U0qeJ9W0rBu8_CuVf9XQRuomIVq2w&hl=ko&sa=X&ved=2ahUKEwi2p73kiLniAhUJBKYKHblPCF8Q6AEwB3oECAoQAQ#v=onepage&q&f=false). **NIPS** (2017)

Paper: https://nips2017creativity.github.io/doc/Consistent_Comic_Colorization.pdf

* 만화 Outline만 있으면, 배경과 전경을 구분하여 보다 자연스럽게 채색할 수 있는 모델을 제안.
* 배경은 원래 색 대신 배경의 색상 값들을 평균낸 값으로 통일시켜, 배경 부분 색상이 얼룩덜룩한 것을 해결하였다.
* 저해상도의 색상 값을 얻는 것은 PixColor, 배경 정보와 outline, 저해상도 색상 값을 합치는 것은 Image-to-Image의 Generator Architecture 이용 


## Two-stream convolutional networks for action recognition in videos

Submit: Simonyan, Karen, and Andrew Zisserman. **NIPS** (2014)

Paper: http://papers.nips.cc/paper/5353-two-stream-convolutional

Blog1: https://medium.com/@g789872001darren/action-recognition-paper-note-two-stream-convolutional-networks-for-action-recognition-in-videos-8974c99ac719

Blog2: https://slideplayer.com/slide/14835945/

* 2 stream의 convNet을 제안
* spatial stream convNet : 인풋으로 비디오의 개별 프레임 받음
* temporal stream convNet : multi-frame optical flow를 인풋으로 사용

