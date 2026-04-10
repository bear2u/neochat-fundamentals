# 02. Next-Token Prediction

## LLM의 본질

가장 중요한 한 문장:

- LLM은 지금까지의 토큰을 보고 다음 토큰을 맞히는 모델입니다.

이게 전부의 출발점입니다.

예를 들어:

- 입력: `The capital of France is`
- 모델 목표: 다음 토큰으로 ` Paris`에 해당하는 토큰 확률을 높이기

## 이 저장소에서 중요한 것

핵심 파일:

- `scripts/base_train.py`

핵심 개념:

- `inputs`
- `targets`
- causal prediction
- cross entropy
- `ignore_index`

## `inputs`와 `targets`

언어모델 학습은 보통 같은 시퀀스를 한 칸씩 어긋나게 씁니다.

예:

- `inputs = [A, B, C, D]`
- `targets = [B, C, D, E]`

즉 모델은 각 위치에서 "다음 토큰"을 맞히게 됩니다.

## 왜 causal인가

decoder-only GPT는 미래를 보면 안 됩니다.

즉 현재 위치의 토큰을 예측할 때:

- 과거 토큰은 볼 수 있음
- 미래 토큰은 볼 수 없음

이 제약이 causal mask입니다.

## loss는 어떻게 계산하나

모델은 각 위치에서 vocab 전체에 대한 logits를 출력합니다.

그 다음:

- 정답 target token과 비교
- cross entropy 계산

을 수행합니다.

즉 학습의 핵심은 "정답 다음 토큰에 높은 확률을 주도록" 만드는 것입니다.

## `ignore_index`가 왜 필요한가

모든 토큰 위치를 학습 대상으로 삼으면 안 되는 경우가 있습니다.

예:

- padding 위치
- user message 위치
- 강제 삽입된 tool output 위치

그래서 이 저장소는 `-1` 같은 `ignore_index`를 사용해 loss에서 제외합니다.

즉 "시퀀스 전체를 넣더라도, 모든 위치를 똑같이 학습하지는 않는다"가 중요합니다.

## 이 문서를 읽고 나면 알아야 할 것

- LLM 학습은 next-token prediction이라는 점
- 입력과 타깃이 한 칸씩 밀린 구조라는 점
- 모든 위치를 loss에 포함하지 않을 수 있다는 점

원본 참고:

- [`../04-pretraining.md`](../04-pretraining.md)

