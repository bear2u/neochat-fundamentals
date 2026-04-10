# 04. KV Cache And Generation Loop

## 이 개념이 중요한 이유

LLM 추론에서 가장 중요한 최적화 중 하나가 KV cache입니다.

`nanochat`에서 이 개념은 `nanochat/engine.py`에 집중되어 있습니다.

이 파일 하나를 이해하면:

- CLI 추론
- Web UI 스트리밍
- RL rollout 생성

이 모두 같은 엔진 위에 서 있다는 점이 보입니다.

## 중심 파일

- `nanochat/engine.py`
- `nanochat/gpt.py`
- `nanochat/flash_attention.py`

## `Engine.generate()`의 큰 흐름

1. 프롬프트 전체를 한 번 forward 해서 prefill
2. 이때 만든 KV cache를 sample 수만큼 복제
3. 매 step마다 다음 토큰 샘플링
4. 종료 토큰이 나오면 해당 row 종료
5. 필요 시 tool-use 상태 머신 처리

핵심은 "프롬프트 전체를 매번 다시 넣지 않는다"는 점입니다.

## `KVCache`가 저장하는 것

레이어별:

- key cache
- value cache
- 현재 sequence length

즉 각 레이어가 지금까지 본 문맥 정보를 저장해 두고, 새 토큰만 이어 계산할 수 있게 만듭니다.

## prefill과 decode의 차이

### prefill

프롬프트 전체를 한 번에 통과시킵니다.

### decode

그 뒤에는 토큰 1개 또는 몇 개씩만 넣으면서 이전 cache를 재사용합니다.

이 둘을 분리하는 구조 덕분에 실제 추론 속도가 많이 좋아집니다.

## `generate_batch()`는 무엇을 더 해 주나

`generate()`가 토큰 스트림을 yield하는 저수준 API라면, `generate_batch()`는:

- 최종 결과 토큰 시퀀스
- 각 토큰이 sampled인지 forced인지 나타내는 mask

를 모아서 반환합니다.

그래서:

- Web UI는 streaming에 `generate()`
- RL이나 배치 샘플링은 `generate_batch()`

를 쓰기 편합니다.

## tool-use 상태 머신

이 엔진은 일반 텍스트 생성기이면서 동시에 간단한 도구 사용 상태 머신입니다.

흐름:

1. 모델이 `<|python_start|>`를 생성
2. 그 뒤 토큰을 식으로 누적
3. `<|python_end|>`를 만나면 식 해석 시도
4. 성공하면 `<|output_start|> 결과 <|output_end|>`를 강제로 삽입

즉 모델이 "도구를 부르는 척"만 하는 게 아니라, 엔진이 실제로 그 토큰 규약을 실행 semantics와 연결합니다.

## Web UI 스트리밍에서 추가로 하는 일

웹에서는 토큰을 바로 내보내지 않고 누적 decode를 합니다.

이유:

- UTF-8 멀티바이트 문자가 중간에 잘리면 깨짐

그래서 현재까지 누적된 토큰을 매번 decode해서 "완전한 문자열 조각"만 SSE로 내보냅니다.

