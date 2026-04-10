# 04. Batch Construction

## 왜 중요한가

좋은 모델 구조만으로는 부족합니다. 학습에 어떤 토큰 묶음을 어떤 모양으로 넣는지가 매우 중요합니다.

즉 실제로 GPU에 들어가는 것은:

- 문자열 목록

이 아니라

- `(B, T)` 모양의 토큰 텐서

입니다.

## 이 저장소에서 중요한 것

핵심 파일:

- `nanochat/dataloader.py`

핵심 개념:

- BOS
- packing
- cropping
- padding
- `(inputs, targets)`

## `B`와 `T`

보통:

- `B`: batch size
- `T`: sequence length

즉 `(B, T)`는 "한 번에 몇 개의 시퀀스를, 몇 토큰 길이로 학습하느냐"입니다.

## BOS가 왜 필요한가

이 저장소는 문서나 대화의 시작을 BOS로 맞추는 것을 중요하게 봅니다.

이유:

- 문서 경계를 모델이 더 명확히 알 수 있음
- pack된 row 안에서도 시작점 신호가 있음

즉 학습 데이터의 문맥 구조를 더 잘 보존하려는 의도입니다.

## packing이란

짧은 문서가 많으면, 그냥 하나씩 넣으면 GPU가 낭비됩니다.

그래서 여러 문서를 하나의 row 안에 최대한 효율적으로 채웁니다.

이 저장소는 best-fit 방식으로:

- 남은 공간에 가장 잘 맞는 문서를 넣고
- 안 맞으면 일부는 자르거나
- SFT에서는 padding 처리

합니다.

## pretraining과 SFT의 차이

### pretraining

- 토큰 낭비를 줄이는 게 중요
- 일부 cropping 허용

### SFT

- 대화 단위를 보존하는 게 더 중요
- 안 맞는 부분은 padding + ignore mask

즉 같은 "배치 만들기"라도 목적이 다릅니다.

## 결과적으로 무엇이 만들어지나

마지막에는 보통:

- `inputs`
- `targets`

두 텐서가 만들어집니다.

그리고 학습 루프는 이 텐서를 바로 모델에 넣습니다.

## 이 문서를 읽고 나면 알아야 할 것

- batch는 토큰 텐서라는 점
- packing/cropping/padding이 왜 필요한지
- pretraining과 SFT에서 배치 구성 목적이 다르다는 점

원본 참고:

- [`../02-tokenizer-and-data.md`](../02-tokenizer-and-data.md)

