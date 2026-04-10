# 01. Overview

## 이 저장소는 무엇을 직접 구현하나

`nanochat`은 다음을 한 저장소 안에서 연결합니다.

- 토크나이저 학습
- base model 사전학습
- 채팅형 SFT
- 선택적 RL
- 평가
- CLI/Web 채팅

즉 "사전학습 모델"과 "대화형 모델"이 분리되어 있고, 체크포인트를 단계별로 이어받습니다.

## 가장 중요한 디렉터리

### `runs/`

실행 시나리오를 담은 셸 스크립트입니다.

- `runs/speedrun.sh`: 가장 대표적인 전체 파이프라인
- `runs/runcpu.sh`: CPU/MPS 데모 실행

처음 구조를 파악할 때는 이 파일부터 보는 게 가장 빠릅니다.

## `scripts/`

실제 Python 엔트리포인트입니다.

- `tok_train.py`: 토크나이저 학습
- `base_train.py`: 사전학습
- `base_eval.py`: base 모델 평가
- `chat_sft.py`: 채팅 SFT
- `chat_eval.py`: 채팅 모델 평가
- `chat_rl.py`: RL
- `chat_cli.py`: CLI 채팅
- `chat_web.py`: Web UI 서버

## `nanochat/`

공용 핵심 로직입니다.

- `common.py`: 디바이스/DDP/공통 유틸
- `tokenizer.py`: 토크나이저와 대화 렌더링
- `gpt.py`: GPT 본체
- `dataloader.py`: 사전학습 데이터 로더
- `engine.py`: KV cache 기반 추론 엔진
- `checkpoint_manager.py`: 저장/복원
- `optim.py`: AdamW + Muon optimizer

## 전체 실행 흐름

가장 대표적인 파이프라인은 아래 순서입니다.

1. 데이터 shard 다운로드
2. 토크나이저 학습
3. base GPT 사전학습
4. base 모델 평가
5. SFT용 데이터 혼합 후 채팅형 파인튜닝
6. 채팅 모델 평가
7. CLI 또는 Web UI로 추론

원하는 경우 그 다음에 RL이 추가됩니다.

## 이 저장소를 "바닥부터 GPT"로 볼 수 있는 이유

이 저장소는 다음 핵심을 직접 보여줍니다.

- GPT 블록을 어떻게 만들지
- 토큰 시퀀스를 어떻게 `(inputs, targets)`로 만들지
- 체크포인트를 어떻게 저장하고 이어받을지
- 채팅 데이터를 어떤 special token 형식으로 직렬화할지
- 추론 시 KV cache를 어떻게 돌릴지

반대로 다음은 외부 라이브러리 도움을 받습니다.

- 텐서 연산과 autograd: PyTorch
- 웹 서버: FastAPI
- 토크나이저 내부 구현 일부: rustbpe, tiktoken, HuggingFace tokenizers
- parquet 읽기: pyarrow

즉 "연구/학습용으로 충분히 바닥에 가까운 구현"이라고 보는 편이 정확합니다.

