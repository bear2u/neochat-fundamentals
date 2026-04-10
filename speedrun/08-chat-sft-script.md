# 08. `scripts.chat_sft`

## speedrun에서 언제 호출되나

base 평가 후, identity 대화 JSONL을 다운로드한 다음 호출됩니다.

호출 인자:

```bash
torchrun --standalone --nproc_per_node=8 -m scripts.chat_sft -- \
  --device-batch-size=16 \
  --run=$WANDB_RUN
```

즉 speedrun의 SFT는 대부분 기본 설정을 따르고, micro batch와 wandb run만 명시적으로 줍니다.

## 중심 파일

- `scripts/chat_sft.py`
- `nanochat/tokenizer.py`
- `tasks/common.py`
- `tasks/*.py`

## 이 스크립트의 역할

하는 일:

1. base checkpoint 로드
2. 일부 학습 설정 상속
3. SFT 데이터 mixture 구성
4. conversation + mask 기반 학습
5. chat 평가용 중간 지표 기록
6. SFT checkpoint 저장

즉 "좋은 base model"을 "말을 걸 수 있는 chat model"로 바꾸는 단계입니다.

## speedrun이 미리 받는 `identity_conversations.jsonl`

이 파일은 personality 주입용 합성 대화 데이터입니다.

SFT mixture에 두 번 넣어 oversample합니다.

즉 speedrun 결과 모델은 단순한 generic assistant가 아니라, 이 저장소가 의도한 캐릭터 성향도 일부 배우게 됩니다.

## 데이터 mixture 구성

핵심 구성:

- SmolTalk
- identity conversations
- MMLU
- GSM8K
- spelling 계열

즉 채팅 말투만 배우는 게 아니라:

- 일반 대화
- 객관식
- 수학
- 간단한 tool-use

를 함께 학습합니다.

## why not pure next-token on chat text?

이 스크립트의 핵심은 단순 chat transcript 학습이 아니라:

- special token 기반 구조화
- assistant-only supervision mask

를 적용한다는 점입니다.

즉 user 토큰까지 무작정 맞히는 게 아니라, assistant가 생성해야 할 부분만 학습합니다.

## speedrun 다음 단계와의 연결

이 스크립트가 끝나면:

- `chatsft_checkpoints`

가 생기고, 다음 `scripts.chat_eval -i sft`가 이 체크포인트를 읽어 평가합니다.

