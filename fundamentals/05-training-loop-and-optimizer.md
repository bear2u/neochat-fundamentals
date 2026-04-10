# 05. Training Loop And Optimizer

## 왜 중요한가

모델 구조를 알아도 실제로 학습을 돌리는 코드를 이해하지 못하면 LLM을 "만든다"고 보기 어렵습니다.

핵심은:

- batch를 가져오고
- forward 하고
- loss를 계산하고
- backward 하고
- optimizer step을 하고
- 저장하고 재개하는 것

입니다.

## 이 저장소에서 중요한 것

핵심 파일:

- `scripts/base_train.py`
- `nanochat/optim.py`

핵심 개념:

- optimizer
- learning rate
- batch size
- grad accumulation
- checkpoint

## training loop의 최소 구조

가장 단순한 형태:

1. batch 로드
2. 모델 forward
3. loss 계산
4. `loss.backward()`
5. `optimizer.step()`
6. `optimizer.zero_grad()`

실전 코드는 여기에:

- eval
- logging
- checkpoint save
- grad accumulation

이 붙습니다.

## grad accumulation

GPU 메모리가 부족하면 큰 batch를 한 번에 못 올립니다.

그래서 여러 micro-batch를 누적한 뒤 한 번 optimizer step을 할 수 있습니다.

즉:

- 실제로는 작은 batch 여러 번
- 논리적으로는 큰 batch 한 번

처럼 동작시킬 수 있습니다.

## optimizer

이 저장소는 AdamW 하나만 쓰지 않습니다.

- AdamW
- Muon

을 파라미터 종류별로 섞어서 씁니다.

즉 optimizer도 모델 설계의 일부입니다.

## learning rate

학습률은 모델이 얼마나 크게 업데이트할지 정하는 핵심 값입니다.

너무 크면 발산하고, 너무 작으면 느립니다.

이 저장소는:

- warmup
- warmdown
- final lr fraction

같은 스케줄 개념도 함께 씁니다.

## checkpoint

오래 걸리는 학습에서는 저장/재개가 필수입니다.

이 저장소는:

- 모델 파라미터
- optimizer state
- 메타데이터

를 나눠 저장합니다.

즉 학습이 중단돼도 이어서 갈 수 있습니다.

## 이 문서를 읽고 나면 알아야 할 것

- 학습 루프의 기본 구조
- 큰 batch를 grad accumulation으로 흉내낼 수 있다는 점
- optimizer와 lr schedule이 왜 중요한지
- checkpoint가 왜 꼭 필요한지

원본 참고:

- [`../04-pretraining.md`](../04-pretraining.md)
- [`../concepts/07-optimizer-design.md`](../concepts/07-optimizer-design.md)

