# 05. Precision And Attention Backends

## 이 개념이 중요한 이유

`nanochat`은 단순히 "PyTorch 기본값으로 돌리는 코드"가 아닙니다. dtype과 attention backend를 명시적으로 관리합니다.

이 설계는 속도와 안정성에 직접 연결됩니다.

## 중심 파일

- `nanochat/common.py`
- `nanochat/gpt.py`
- `nanochat/flash_attention.py`
- `scripts/base_train.py`

## `COMPUTE_DTYPE`

전역 compute dtype은 `nanochat/common.py`에서 결정됩니다.

기본 규칙:

- Ampere/Hopper CUDA: 보통 `bfloat16`
- 오래된 CUDA: 기본 `float32`
- CPU/MPS: `float32`

또한 `NANOCHAT_DTYPE` 환경 변수로 override할 수 있습니다.

## 왜 autocast를 안 쓰나

이 저장소는 `torch.amp.autocast` 대신 custom `Linear`를 씁니다.

의도:

- optimizer용 master weight는 fp32 유지
- 실제 matmul은 activation dtype에 맞춰 수행

즉 mixed precision의 범위를 코드에서 더 직접 통제하려는 방식입니다.

## attention backend 선택

`nanochat/flash_attention.py`는 unified interface를 제공합니다.

구조:

- Hopper + bf16이면 Flash Attention 3 사용
- 아니면 PyTorch SDPA fallback

즉 상위 코드에서는 같은 API를 부르지만, 내부 backend는 하드웨어와 dtype에 따라 바뀝니다.

## sliding window attention

이 저장소는 `window_pattern` 개념을 가지고 있고, 레이어별로 full context와 짧은 window를 섞을 수 있습니다.

하지만 중요한 제약:

- FA3 환경에선 이 최적화가 잘 맞음
- SDPA fallback에선 sliding window가 비효율적일 수 있음

그래서 `base_train.py`도 SDPA 환경에서 `window-pattern=L`을 권장합니다.

## FP8 경로

`scripts/base_train.py`에는 선택적 FP8 학습 경로가 있습니다.

다만 이는:

- CUDA 환경이어야 하고
- 적절한 하드웨어 제약을 만족해야 하며
- 충분히 큰 linear layer에만 적용

됩니다.

즉 "항상 켜는 기본 경로"가 아니라 특정 환경 최적화입니다.

