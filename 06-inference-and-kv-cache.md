# 06. Inference And KV Cache

## 왜 중요한가

학습만 알면 반쪽입니다. 실제로 모델이 답을 생성하는 과정을 이해해야 "LLM이 동작하는 방식"이 완성됩니다.

## 이 저장소에서 중요한 것

핵심 파일:

- `nanochat/engine.py`

핵심 개념:

- generation loop
- sampling
- KV cache

## 생성은 어떻게 일어나나

기본 아이디어:

1. 프롬프트 토큰을 모델에 넣음
2. 다음 토큰 분포를 얻음
3. 하나를 선택함
4. 그 토큰을 다시 입력 뒤에 붙임
5. 반복

즉 문장을 한 번에 쓰는 게 아니라, 토큰을 한 칸씩 생성합니다.

## sampling

다음 토큰 선택 방식:

- greedy
- temperature sampling
- top-k sampling

즉 모델은 확률 분포를 내고, 우리는 그 분포에서 어떻게 뽑을지 정합니다.

## KV cache가 왜 필요한가

프롬프트가 길어질수록 매 step마다 전체 prefix를 다시 계산하면 너무 느립니다.

그래서 이전 토큰들의 key/value를 저장해 두고 재사용합니다.

이게 KV cache입니다.

효과:

- 긴 문맥 추론이 훨씬 빨라짐
- 서비스형 추론에 사실상 필수

## `Engine.generate()`

이 함수는:

- prefill 한 번
- cache 복제
- step별 토큰 생성

구조로 동작합니다.

즉 추론 엔진의 핵심 로직이 여기에 있습니다.

## 이 문서를 읽고 나면 알아야 할 것

- 생성은 토큰 반복 루프라는 점
- sampling이 모델 출력과 별개로 존재한다는 점
- KV cache가 추론 속도의 핵심이라는 점

원본 참고:

- [`../06-inference-and-webui.md`](../06-inference-and-webui.md)
- [`../concepts/04-kv-cache-and-generation-loop.md`](../concepts/04-kv-cache-and-generation-loop.md)

