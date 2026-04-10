# 07. SFT And Chat Format

## 왜 중요한가

base LLM과 chat LLM은 다릅니다.

base 모델은 그냥 다음 토큰을 잘 맞히는 모델이고, chat 모델은:

- 역할 구분
- 대화 포맷
- 지시 따르기

를 추가로 배운 모델입니다.

## 이 저장소에서 중요한 것

핵심 파일:

- `scripts/chat_sft.py`
- `nanochat/tokenizer.py`

핵심 개념:

- SFT
- instruction tuning
- user/assistant 토큰
- assistant-only loss

## SFT란

SFT는 supervised fine-tuning입니다.

즉 이미 사전학습된 모델에게:

- 이런 질문엔 이런 형식으로 대답해라
- 이런 역할 구조를 따르라

를 정답 데이터로 가르치는 단계입니다.

## 채팅 포맷의 핵심

대화는 보통 이런 구조로 직렬화됩니다.

- BOS
- user start
- user text
- user end
- assistant start
- assistant text
- assistant end

즉 모델은 채팅도 결국 special token이 포함된 긴 토큰 시퀀스로 봅니다.

## 왜 assistant-only loss가 중요한가

채팅 모델에서 user 토큰까지 맞히게 하면 목적이 흐려집니다.

우리가 정말 원하는 것은:

- user를 보고
- assistant 답변을 생성하는 것

입니다.

그래서 loss는 주로 assistant 쪽 토큰에만 줍니다.

## instruction tuning의 의미

instruction tuning은 "문장을 잘 이어 쓰는 모델"을 "지시를 따르는 모델"로 바꾸는 과정입니다.

즉 SFT는 성능 향상만이 아니라 인터페이스 변환입니다.

## 이 문서를 읽고 나면 알아야 할 것

- base model과 chat model이 왜 다른지
- special token이 채팅 포맷을 어떻게 표현하는지
- SFT에서 왜 assistant-only supervision을 쓰는지

원본 참고:

- [`../05-sft-chat.md`](../05-sft-chat.md)
- [`../concepts/03-special-tokens-and-conversation-format.md`](../concepts/03-special-tokens-and-conversation-format.md)

