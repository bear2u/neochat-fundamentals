# 03. GPT Structure

## 왜 중요한가

토큰을 만들고 학습 데이터를 준비해도, 결국 중심에는 모델이 있습니다.

이 저장소에서 그 모델은 decoder-only GPT입니다.

## 이 저장소에서 중요한 것

핵심 파일:

- `nanochat/gpt.py`

핵심 블록:

- embedding
- self-attention
- MLP
- residual
- norm
- lm_head

## 큰 흐름

모델 흐름은 대략 이렇습니다.

1. token id -> embedding vector
2. 여러 Transformer block 통과
3. 각 위치에서 다음 토큰 logits 출력

즉 입력은 토큰이고, 출력은 다음 토큰 분포입니다.

## self-attention

self-attention은 현재 토큰이 이전 문맥의 어떤 부분을 참고해야 하는지 계산합니다.

핵심 직관:

- 어떤 단어는 바로 앞 단어를 봐야 하고
- 어떤 단어는 멀리 떨어진 주어를 봐야 함

attention은 이 연결 가중치를 학습합니다.

## MLP

attention이 문맥 연결을 담당한다면, MLP는 각 위치의 표현을 비선형적으로 가공합니다.

즉 block은 보통:

- attention
- MLP

두 덩어리의 반복입니다.

## residual과 norm

깊은 네트워크를 안정적으로 학습하려면:

- residual connection
- normalization

이 중요합니다.

이 저장소도 그 기본 구조를 따릅니다.

## lm_head

마지막에는 hidden state를 vocab 차원으로 투영해서 logits를 만듭니다.

즉 각 위치마다:

- "다음 토큰이 각 vocab일 확률"

을 계산할 수 있게 됩니다.

## 이 저장소의 구현 특징

교과서 GPT와 100% 동일하지는 않습니다.

예:

- rotary embedding
- GQA
- `relu^2`
- bias 없는 linear
- 추가 residual 스케일 파라미터

즉 기본 구조는 GPT지만, 현대적인 실험적 요소가 조금 들어 있습니다.

## 이 문서를 읽고 나면 알아야 할 것

- GPT는 embedding -> block 반복 -> lm_head 구조라는 점
- block 안에 attention과 MLP가 있다는 점
- 출력이 "문장"이 아니라 "다음 토큰 logits"이라는 점

원본 참고:

- [`../03-gpt-model.md`](../03-gpt-model.md)

