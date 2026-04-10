# 02. Artifacts And Base Dir

## 이 개념이 중요한 이유

`nanochat`은 현재 작업 디렉터리에 중간 결과를 잔뜩 만들지 않습니다. 거의 모든 산출물을 공통 base dir 아래에 둡니다.

기본 위치:

- `~/.cache/nanochat`

또는 환경 변수:

- `NANOCHAT_BASE_DIR`

## 중심 파일

- `nanochat/common.py`
- `nanochat/checkpoint_manager.py`
- `nanochat/dataset.py`

## 어떤 것들이 저장되나

대표적인 산출물:

- `base_data_climbmix/`: 사전학습 데이터 shard
- `tokenizer/`: 학습된 토크나이저와 `token_bytes.pt`
- `base_checkpoints/`: 사전학습 모델
- `chatsft_checkpoints/`: SFT 모델
- `chatrl_checkpoints/`: RL 모델
- `eval_bundle/`: CORE 평가 번들

즉, 코드 저장소와 모델 산출물을 느슨하게 분리합니다.

## 왜 이런 구조를 쓰나

장점:

- git repo를 깨끗하게 유지하기 쉬움
- 큰 모델 파일이 작업 디렉터리를 더럽히지 않음
- 여러 브랜치를 오가도 같은 캐시/체크포인트를 재사용 가능

단점:

- 초보자는 "모델 파일이 어디 갔지?" 하고 헷갈리기 쉬움

그래서 `nanochat`을 처음 볼 때는 코드 디렉터리만 보지 말고 `~/.cache/nanochat`도 함께 보는 게 중요합니다.

## `runs/speedrun.sh`와의 관계

`runs/speedrun.sh`는 아예 시작부터 `NANOCHAT_BASE_DIR="$HOME/.cache/nanochat"`를 export합니다.

즉 이 저장소는 실행 스크립트 수준에서도 산출물 위치를 명확히 고정하려고 합니다.

