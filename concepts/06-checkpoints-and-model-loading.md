# 06. Checkpoints And Model Loading

## 이 개념이 중요한 이유

이 저장소는 단계별 모델을 이어받습니다.

- base -> SFT -> RL

그래서 체크포인트 규약을 이해하지 못하면 전체 파이프라인을 이해하기 어렵습니다.

## 중심 파일

- `nanochat/checkpoint_manager.py`

## 저장 구조

각 단계별 디렉터리:

- `base_checkpoints`
- `chatsft_checkpoints`
- `chatrl_checkpoints`

각 모델 태그 디렉터리 아래에는 보통 다음이 있습니다.

- `model_<step>.pt`
- `meta_<step>.json`
- `optim_<step>_rank<rank>.pt`

## 왜 model과 meta를 분리하나

`model_*.pt`에는 텐서가 있고, `meta_*.json`에는 구조와 설정 정보가 있습니다.

meta에 들어가는 예:

- model config
- training user config
- 현재 step 등

이 구조 덕분에 모델을 다시 만들 때:

1. meta에서 `GPTConfig` 복원
2. 빈 모델 인스턴스 생성
3. tensor state dict 로드

라는 흐름이 가능합니다.

## `build_model()`의 핵심 아이디어

이 함수는 체크포인트에서 모델을 재구성할 때:

- 오래된 체크포인트의 누락 키를 patch
- CPU/MPS면 bf16 텐서를 float로 변환
- `torch.compile` 접두사 `_orig_mod.` 제거

같은 호환성 처리도 함께 합니다.

즉 단순 `torch.load()`보다 한 단계 더 높은 로더입니다.

## 왜 `model_tag`와 `step`이 선택 사항인가

이 저장소는 기본적으로:

- model tag를 안 주면 가장 큰 모델 또는 최신 모델 추정
- step을 안 주면 마지막 step 추정

을 합니다.

즉 CLI/Web에서 가장 최근 결과를 빨리 시험해 보기 쉽게 되어 있습니다.

## optimizer state는 왜 rank별인가

DDP 학습에서는 optimizer state가 rank별 shard일 수 있습니다.

그래서:

- model은 공용 파일
- optimizer는 rank별 파일

형태를 취합니다.

이게 resume 안정성을 위해 중요합니다.

