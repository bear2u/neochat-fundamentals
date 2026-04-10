# 06. Inference And WebUI

## 추론의 중심은 `Engine`

실제 추론 핵심은 `nanochat/engine.py`의 `Engine`입니다.

중요한 점:

- 토크나이저는 문자열을 토큰으로 바꾸고
- 모델은 logits를 내고
- `Engine`은 그 사이에서 "반복 생성 루프"를 담당합니다.

즉, CLI/Web/RL rollout이 모두 같은 추론 엔진을 공유합니다.

## `generate()`가 하는 일

`Engine.generate()`는 대략 다음 순서로 동작합니다.

1. 프롬프트 토큰을 batch=1로 한 번 prefill
2. 그때 만든 KV cache를 샘플 수만큼 복제
3. step마다 다음 토큰 샘플링
4. 토큰을 상태 머신에 반영
5. 종료 토큰이 나오거나 길이 제한에 걸릴 때까지 반복

이 구조 때문에 긴 프롬프트가 있어도 매 step마다 전체 prefix를 다시 계산하지 않습니다.

## KV cache가 왜 중요한가

Transformer decoder 추론에서 가장 비싼 낭비는 "이전 토큰을 매번 다시 계산하는 것"입니다.

KV cache는 레이어별 key/value를 저장해 두고:

- 새 토큰 1개만 넣어도
- 이전 문맥 정보를 재사용

하게 해 줍니다.

그래서 실제 서비스형 추론에서는 거의 필수입니다.

## sampling은 어떻게 하나

다음 토큰은 `sample_next_token()`이 고릅니다.

지원하는 방식:

- `temperature=0`: greedy
- `top_k > 0`: top-k sampling
- 그 외: 전체 vocab softmax sampling

즉 구현 자체는 단순하지만, 실전에서 필요한 기본 sampling knob는 다 있습니다.

## tool use는 어떻게 들어가 있나

이 엔진은 작은 tool-use 상태 머신을 내장합니다.

모델이 아래 토큰을 생성하면:

- `<|python_start|>`
- `<|python_end|>`

그 사이 내용을 수식/문자열 연산으로 해석하고, 성공하면 결과를:

- `<|output_start|> ... <|output_end|>`

형태로 강제 삽입합니다.

중요한 점:

- 일반적인 코드 실행 에이전트 수준은 아님
- 현재는 사실상 제한된 계산기 도구에 가까움

즉 "채팅 중 툴 토큰을 이해하고 이어서 생성하는 구조"를 보여주는 교육용 예제로 보면 됩니다.

## CLI 추론 구조

`scripts/chat_cli.py`는 가장 단순한 사용자 인터페이스입니다.

대화 상태는 `conversation_tokens` 리스트 하나로 유지합니다.

동작 순서:

1. 사용자 입력 받기
2. `<|user_start|> ... <|user_end|>`로 감싸기
3. `<|assistant_start|>`를 붙여 모델 시작
4. `Engine.generate()`로 토큰 스트리밍
5. 생성 결과를 대화 히스토리에 다시 append

즉, 서버도 DB도 없이 "토큰 리스트를 계속 이어 붙이는 방식"입니다.

## Web UI 구조

`scripts/chat_web.py`는 FastAPI 서버 하나로:

- 정적 UI 제공
- `/chat/completions` API 제공

을 같이 처리합니다.

핵심 설계는 `WorkerPool`입니다.

구조:

- GPU마다 모델 복제본 하나 로드
- 요청이 오면 빈 worker를 하나 할당
- 응답 스트리밍이 끝나면 worker 반환

즉, 학습 때의 DDP와 달리 추론은 "모델 복제 + 요청 분배" 방식입니다.

## 왜 멀티 GPU 추론이 DDP가 아닌가

서비스형 추론에서는 여러 요청을 병렬 처리하는 게 목표입니다.

그래서 여기서는:

- 한 요청을 여러 GPU가 협력해서 계산하는 대신
- GPU마다 모델 하나씩 띄우고
- 요청 단위로 분배

합니다.

이게 Web UI에 더 자연스럽습니다.

## 스트리밍 응답

웹 응답은 SSE(`text/event-stream`)로 보냅니다.

주의 깊게 구현한 부분:

- UTF-8 멀티바이트 문자가 깨지지 않도록 누적 decode
- 새로 완성된 텍스트만 이벤트로 emit

즉 토큰을 그대로 쏘는 게 아니라, 브라우저에서 자연스럽게 보이는 문자열 단위로 다듬어 보냅니다.

