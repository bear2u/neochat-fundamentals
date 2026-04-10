# 04. Pretraining

## 엔트리포인트

사전학습 엔트리포인트는 `scripts/base_train.py`입니다.

이 스크립트가 하는 일은 크게 다섯 단계입니다.

1. 런타임 초기화
2. 토크나이저 로드
3. 모델 생성 또는 resume
4. optimizer/스케줄/배치 크기 계산
5. 학습 루프 수행 및 평가/저장

## 런타임 초기화

가장 먼저 `compute_init()`을 호출합니다.

여기서 처리하는 것:

- 디바이스 선택
- seed 설정
- CUDA matmul precision 설정
- `torchrun` 환경이면 DDP 초기화

즉, 대부분의 실행 스크립트는 같은 공통 초기화 경로를 공유합니다.

## 모델 크기는 어떻게 정해지나

이 저장소의 중요한 철학은 "복잡도 다이얼을 최소화"하는 것입니다.

사용자가 주로 건드리는 값:

- `--depth`

그리고 나머지 값은 이 depth 기준으로 계산됩니다.

예를 들어 `base_train.py`에서는:

- `model_dim = depth * aspect_ratio`를 기본으로 잡고
- head_dim 배수로 올림
- head 수를 자동 결정

합니다.

즉 사용자는 "몇 층짜리 모델을 원하나"를 말하고, 나머지는 자동으로 따라갑니다.

## base 데이터 배치가 만들어지는 방식

사전학습 로더는 `tokenizing_distributed_data_loader_with_state_bos_bestfit()`입니다.

이 로더의 핵심 특징:

- DDP rank별로 다른 row group 읽기
- 문서 앞에 BOS 추가
- best-fit packing
- `(inputs, targets)`를 미리 contiguous buffer에 만들고 GPU로 복사
- resume용 상태(`pq_idx`, `rg_idx`, `epoch`)도 함께 유지

즉, 이 레포는 "데이터 준비가 너무 느려서 GPU가 놀지 않게" 만드는 데 꽤 신경을 씁니다.

## optimizer는 왜 특이한가

`nanochat/optim.py`는 혼합 optimizer를 구현합니다.

- AdamW
- Muon

을 한 optimizer처럼 묶어 사용합니다.

대체로:

- embedding, bias 성격, scalar 파라미터는 AdamW
- 큰 행렬 파라미터는 Muon

을 씁니다.

학습 철학은 "모든 파라미터에 똑같은 optimizer를 쓰지 않는다"에 가깝습니다.

## precision 관리

`nanochat`은 autocast 대신 전역 `COMPUTE_DTYPE`을 씁니다.

기본 동작:

- Ampere/Hopper 이상 CUDA면 보통 bf16
- 그보다 오래된 CUDA 또는 CPU/MPS면 fp32 기본

또한 선택적으로 FP8 학습 경로도 있습니다. 다만 이는 특정 GPU와 조건에서만 의미가 있습니다.

## 학습 중 평가

사전학습 중 주요 평가는 세 가지입니다.

- `val_bpb`
- `CORE metric`
- 샘플 생성

즉, "loss만 내려가면 된다"가 아니라:

- 압축 관점의 지표
- 실제 태스크 성능
- 샘플 품질

을 함께 봅니다.

## 체크포인트 구조

base 체크포인트는 기본적으로 `~/.cache/nanochat/base_checkpoints/<model_tag>` 아래에 저장됩니다.

파일 종류:

- `model_<step>.pt`
- `meta_<step>.json`
- `optim_<step>_rank<rank>.pt`

특징:

- 모델 파라미터와 메타는 rank 0이 중심
- optimizer state는 rank별 shard

즉, DDP 학습을 그대로 이어서 resume할 수 있게 되어 있습니다.

## 공부 포인트

사전학습 코드를 읽을 때는 다음 질문 순서가 좋습니다.

1. 모델 shape는 어디서 결정되는가
2. batch size와 grad accumulation은 어떻게 계산되는가
3. `(inputs, targets)`는 정확히 어떤 규칙으로 만들어지는가
4. 평가 시 모델을 어떻게 다시 inference mode로 돌리는가
5. 저장과 resume는 어떤 파일 규약을 따르는가

