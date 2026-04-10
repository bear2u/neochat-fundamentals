# 08. Evaluation

## 왜 중요한가

loss만 보면 모델을 잘못 이해하기 쉽습니다.

실제로는:

- 텍스트를 얼마나 잘 예측하는가
- 실제 태스크를 얼마나 잘 푸는가
- 채팅 모델로서 얼마나 쓸 만한가

를 따로 봐야 합니다.

## 이 저장소에서 중요한 것

핵심 문서:

- `docs/07-rl-and-eval.md`
- `docs/concepts/08-metrics-and-evaluation.md`

핵심 지표:

- `bpb`
- `CORE`
- `ChatCORE`
- task eval

## `bpb`

bits per byte입니다.

의미:

- 토크나이저가 달라져도 비교가 더 쉬운 언어모델링 지표

즉 단순 loss보다 더 해석 가능한 경우가 있습니다.

## `CORE`

base 모델의 종합 능력을 보는 지표입니다.

즉 "텍스트를 잘 이어 쓰는가"를 넘어, 여러 태스크에서 어느 정도 일반 능력이 있는지 봅니다.

## `ChatCORE`

채팅형 모델의 여러 태스크 성능을 baseline 대비 중심화해서 평균낸 종합 지표입니다.

즉 SFT나 RL 이후의 채팅 모델을 한눈에 비교하기 쉽게 만듭니다.

## task eval

태스크에 따라 평가 방식이 다릅니다.

- 객관식: 선택지 logits 비교
- 생성형: 실제 completion 생성 후 정답 검사

즉 평가는 모델 종류와 태스크 종류에 맞춰 설계해야 합니다.

## 이 문서를 읽고 나면 알아야 할 것

- loss 하나만으로 모델을 평가하면 부족하다는 점
- base 모델과 chat 모델은 다른 지표를 같이 봐야 한다는 점
- 생성형 태스크와 객관식 태스크의 평가 루프가 다르다는 점

원본 참고:

- [`../07-rl-and-eval.md`](../07-rl-and-eval.md)
- [`../concepts/08-metrics-and-evaluation.md`](../concepts/08-metrics-and-evaluation.md)

