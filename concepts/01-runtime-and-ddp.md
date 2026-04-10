# 01. Runtime And DDP

## 이 개념이 중요한 이유

`nanochat`의 거의 모든 스크립트는 각자 따로 런타임을 세팅하지 않습니다. 공통 규약을 공유합니다.

핵심 공통점:

- 디바이스 자동 감지
- seed 초기화
- 필요 시 DDP 초기화
- rank 0만 로그 출력

이 규약을 이해하면 `base_train.py`, `chat_sft.py`, `chat_rl.py`, `chat_eval.py`, `chat_web.py`가 왜 비슷한 구조로 시작하는지 바로 보입니다.

## 중심 파일

- `nanochat/common.py`

## 핵심 함수

### `autodetect_device_type()`

우선순위:

- CUDA 가능하면 `cuda`
- 아니면 MPS
- 아니면 CPU

즉 대부분의 스크립트는 `--device-type`을 비워 두면 하드웨어에 맞춰 자동 선택됩니다.

### `compute_init(device_type)`

실질적인 런타임 초기화 함수입니다.

역할:

- 디바이스 타입 유효성 검사
- 전역 seed 설정
- CUDA면 matmul precision 설정
- `torchrun` 환경이면 process group 초기화

이 함수의 반환값은 모든 스크립트에서 거의 동일하게 받습니다.

- `ddp`
- `ddp_rank`
- `ddp_local_rank`
- `ddp_world_size`
- `device`

즉, 이 프로젝트는 "지금 내가 몇 번째 프로세스인가"를 명시적으로 다루는 스타일입니다.

### `print0()`

rank 0에서만 출력합니다.

이 패턴 덕분에 DDP 환경에서 로그가 8배, 16배 중복되는 문제를 피합니다.

## DDP가 실제로 쓰이는 방식

이 저장소의 DDP는 주로 학습과 분산 평가에서 쓰입니다.

예:

- pretraining
- SFT
- RL 일부 통계 집계
- CORE/Chat eval 집계

구조는 단순합니다.

- 데이터는 rank별로 나눠 읽음
- 각 rank가 forward/backward 수행
- 필요한 metric만 `all_reduce`

즉 거대한 추상화 계층보다, rank와 world size를 직접 써서 제어하는 쪽입니다.

## 중요한 구분

학습용 DDP와 서비스용 멀티 GPU는 다릅니다.

- 학습: `torchrun` 기반 DDP
- 웹 추론: GPU별 모델 복제 + worker pool

이 둘을 구분하지 않으면 `chat_web.py`가 왜 DDP를 직접 활용하지 않는지 혼동하기 쉽습니다.

