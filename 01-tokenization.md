# 01. Tokenization

## 왜 제일 먼저 봐야 하나

LLM은 문자를 직접 보지 않습니다. 언제나 "정수 토큰 id 시퀀스"를 봅니다.

즉 모델의 실제 입력은:

- 문자열

이 아니라

- `[1542, 91, 338, ...]`

같은 토큰 시퀀스입니다.

이걸 이해하지 못하면:

- 입력이 왜 그렇게 생겼는지
- special token이 왜 필요한지
- 채팅 데이터가 어떻게 모델에 들어가는지

를 이해하기 어렵습니다.

## 이 저장소에서 중요한 것

핵심 파일:

- `nanochat/tokenizer.py`

핵심 개념:

- BPE
- special token
- conversation rendering
- `token_bytes`

## BPE가 하는 일

BPE는 자주 함께 나오는 문자 조각을 하나의 토큰으로 합칩니다.

목표:

- 너무 긴 문자 시퀀스를 줄이고
- 완전한 단어 사전 방식보다 유연하게
- 다양한 언어와 코드도 처리

즉 문자와 단어의 중간쯤 되는 표현을 만든다고 보면 됩니다.

## special token이 왜 중요한가

`nanochat`은 일반 텍스트 말고도 구조를 표현해야 합니다.

대표 토큰:

- `<|bos|>`
- `<|user_start|>`, `<|user_end|>`
- `<|assistant_start|>`, `<|assistant_end|>`
- `<|python_start|>`, `<|python_end|>`
- `<|output_start|>`, `<|output_end|>`

이 토큰들이 있어야 채팅과 tool-use를 한 시퀀스 안에 표현할 수 있습니다.

## 채팅 데이터 직렬화

중요 함수:

- `render_conversation()`
- `render_for_completion()`

`render_conversation()`은 대화 JSON을:

- token ids
- loss mask

로 바꿉니다.

`render_for_completion()`은 마지막 assistant 답변을 제거하고, assistant가 이어서 말할 준비가 된 프롬프트를 만듭니다.

즉:

- SFT 학습용 포맷
- 추론/RL completion용 포맷

이 분리되어 있습니다.

## `token_bytes`는 왜 필요한가

이 저장소는 loss만 보지 않고 `bits per byte`를 봅니다.

그래서 토큰마다 "이 토큰이 실제로 몇 byte를 표현하는지"를 미리 계산해 둡니다.

즉 토크나이저는 vocab만 만드는 게 아니라, 평가를 위한 메타데이터도 함께 만듭니다.

## 이 문서를 읽고 나면 알아야 할 것

- 문자열이 어떻게 토큰 시퀀스로 바뀌는가
- special token이 왜 필요한가
- 채팅 데이터를 왜 단순 텍스트가 아니라 구조화된 시퀀스로 바꾸는가

원본 참고:

- [`../02-tokenizer-and-data.md`](../02-tokenizer-and-data.md)
- [`../concepts/03-special-tokens-and-conversation-format.md`](../concepts/03-special-tokens-and-conversation-format.md)

