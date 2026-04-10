# 01. speedrun.sh Overview

## 이 스크립트의 역할

`runs/speedrun.sh`는 저장소 전체를 한 번에 관통하는 기준 파이프라인입니다.

하는 일:

1. 환경 준비
2. 리포트 초기화
3. 사전학습 데이터 일부 다운로드
4. 토크나이저 학습/평가
5. 나머지 데이터 다운로드 완료 대기
6. base 모델 사전학습
7. base 모델 평가
8. identity 대화 데이터 다운로드
9. SFT
10. chat 평가
11. 최종 리포트 생성

즉, `nanochat`의 "토크나이저부터 채팅 모델까지" 전체 골격을 가장 잘 보여주는 파일입니다.

## 왜 처음에 shard 8개만 먼저 받나

토크나이저 학습에는 약 2B characters 정도가 필요합니다.

그래서 먼저:

- `python -m nanochat.dataset -n 8`

만 수행해서 토크나이저 학습에 필요한 최소량을 확보합니다.

그 뒤:

- `python -m nanochat.dataset -n 170 &`

를 백그라운드로 돌려 놓고, 토크나이저를 학습하는 동안 추가 shard를 받아옵니다.

즉 다운로드와 토크나이저 학습을 겹쳐서 전체 시간을 줄입니다.

## 왜 `torchrun`은 뒤에서만 쓰나

토크나이저 학습과 데이터 다운로드는 굳이 8 GPU DDP를 쓸 이유가 없습니다.

반면:

- `base_train`
- `base_eval`
- `chat_sft`
- `chat_eval`

은 GPU 병렬 이점이 크기 때문에 `torchrun --nproc_per_node=8`로 실행합니다.

즉 `speedrun.sh`는 단계별로 필요한 병렬화 수준을 다르게 둡니다.

## 실제 호출 목록

`speedrun.sh`가 직접 호출하는 Python 모듈:

- `nanochat.report reset`
- `nanochat.dataset -n 8`
- `nanochat.dataset -n 170`
- `scripts.tok_train`
- `scripts.tok_eval`
- `scripts.base_train`
- `scripts.base_eval`
- `scripts.chat_sft`
- `scripts.chat_eval`
- `nanochat.report generate`

참고:

- `scripts.chat_cli`
- `scripts.chat_web`

는 파일 안에 예시로만 남아 있고, 실제로는 실행되지 않습니다.

## 산출물 흐름

대략적인 파일 흐름:

- `nanochat.dataset` -> `base_data_climbmix/`
- `tok_train` -> `tokenizer/`
- `base_train` -> `base_checkpoints/`
- `base_eval` -> report section 기록
- `chat_sft` -> `chatsft_checkpoints/`
- `chat_eval` -> report section 기록
- `report generate` -> `report/report.md`와 현재 디렉터리 `report.md`

즉 speedrun은 "한 스크립트가 다음 스크립트의 입력을 만든다"는 연결형 파이프라인입니다.

