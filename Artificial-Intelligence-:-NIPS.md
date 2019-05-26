## Consistent Comic Colorization with Pixel-wise Background Classification

Submit: Kang, Sungmin. _NIPS_ (2017)

Paper: https://nips2017creativity.github.io/doc/Consistent_Comic_Colorization.pdf

- 만화 Outline만 있으면, 배경과 전경을 구분하여 보다 자연스럽게 채색할 수 있는 모델을 제안.
- 배경은 원래 색 대신 배경의 색상 값들을 평균낸 값으로 통일시켜, 배경 부분 색상이 얼룩덜룩한 것을 해결하였다.
- 저해상도의 색상 값을 얻는 것은 PixColor, 배경 정보와 outline, 저해상도 색상 값을 합치는 것은 Image-to-Image의 Generator Architecture 이용 

([논문 저자 후기](https://books.google.co.kr/books?id=0_JQDwAAQBAJ&pg=PA186&lpg=PA186&dq=Consistent+Comic+Colorization+with+Pixel-wise+Background+Classification&source=bl&ots=PgR1jpWyTk&sig=ACfU3U0qeJ9W0rBu8_CuVf9XQRuomIVq2w&hl=ko&sa=X&ved=2ahUKEwi2p73kiLniAhUJBKYKHblPCF8Q6AEwB3oECAoQAQ#v=onepage&q&f=false))