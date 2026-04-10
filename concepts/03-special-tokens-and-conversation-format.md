# 03. Special Tokens And Conversation Format

## 이 개념이 중요한 이유

채팅형 모델은 "문자열을 그대로 주고 답을 받는 것"처럼 보이지만, 실제로는 special token 규약 위에서 동작합니다.

`nanochat`에서 채팅은 사실상 다음 문법입니다.

- 사용자 시작/끝
- 어시스턴트 시작/끝
- 도구 호출 시작/끝
- 도구 출력 시작/끝

이 규약을 이해하면:

- SFT 데이터가 어떻게 직렬화되는지
- CLI/Web 추론이 어떻게 프롬프트를 만드는지
- RL이 왜 마지막 assistant 답변을 제거하는지

가 동시에 풀립니다.

## 중심 파일

- `nanochat/tokenizer.py`
- `scripts/chat_cli.py`
- `scripts/chat_web.py`

## 핵심 special tokens

- `<|bos|>`
- `<|user_start|>`, `<|user_end|>`
- `<|assistant_start|>`, `<|assistant_end|>`
- `<|python_start|>`, `<|python_end|>`
- `<|output_start|>`, `<|output_end|>`

이 토큰들은 단순 decoration이 아니라, 모델이 역할과 구조를 인식하게 만드는 문법입니다.

## `render_conversation()`의 의미

이 함수는 대화 JSON을 모델 학습용 시퀀스로 바꿉니다.

핵심 작업:

- system 메시지는 현재 규칙상 첫 user에 합침
- user/assistant 순서를 검증
- 역할에 맞는 special token 삽입
- 동시에 supervision mask 생성

즉 이 함수는 "대화 포맷 규약"의 구현체입니다.

## supervision mask가 왜 중요한가

SFT에서 중요한 것은 시퀀스 전체를 넣는 것보다 "어느 위치에서 loss를 줄지"입니다.

규칙:

- user 부분: `mask=0`
- assistant 텍스트: `mask=1`
- python output: `mask=0`

즉 모델은 문맥 전체를 읽지만, 정답으로 맞혀야 하는 위치는 assistant가 실제로 말해야 하는 부분만입니다.

## `render_for_completion()`의 의미

RL과 추론에서는 마지막 assistant 답변을 지우고, `<|assistant_start|>`까지만 남깁니다.

이 상태는 "지금부터 assistant가 이어서 생성해라"는 prompt가 됩니다.

즉:

- 학습용 conversation 직렬화
- completion용 prompt 직렬화

가 명확히 분리되어 있습니다.

## 왜 이렇게 작은 포맷 차이가 중요한가

작은 모델일수록 포맷 일관성에 민감합니다.

예를 들어:

- 공백 위치
- choice letter 토큰화 방식
- role token 배치

같은 세부사항이 결과에 꽤 영향을 줍니다.

이 저장소가 task prompt와 채팅 포맷을 꽤 엄격하게 다루는 이유입니다.

