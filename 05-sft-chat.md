# 05. SFT Chat

## SFT의 역할

사전학습 base 모델은 "다음 토큰 예측"을 잘하는 모델입니다.

하지만 채팅 모델이 되려면 추가로 배워야 할 것이 있습니다.

- 사용자/어시스턴트 역할 구분
- 대화 포맷
- multiple choice 응답 형식
- 수학/툴 사용 습관
- 저장소가 원하는 personality

이 단계를 담당하는 것이 `scripts/chat_sft.py`입니다.

## 어디서 시작하나

SFT는 base 모델 체크포인트를 불러와 시작합니다.

즉 흐름은:

1. `load_model("base", ...)`
2. pretrained 하이퍼파라미터 일부 상속
3. SFT 데이터 혼합
4. 채팅용 loss 마스킹 기반 학습

입니다.

## base 학습 설정을 상속하는 이유

`chat_sft.py`는 `max_seq_len`, `device_batch_size`, `total_batch_size`, 일부 LR 값을 base 체크포인트 메타에서 가져옵니다.

의도는 간단합니다.

- 이미 잘 맞던 학습 설정을 크게 깨지 않는다
- 필요하면 CLI 인자로 override 한다

즉 SFT는 완전히 새 프로젝트가 아니라, base 학습의 연장선입니다.

## SFT 데이터는 무엇으로 구성되나

`TaskMixture`로 여러 태스크를 합칩니다.

주요 구성:

- `SmolTalk`: 일반 대화
- `CustomJSON(identity_conversations.jsonl)`: personality 주입
- `MMLU`: 객관식 지식 문제
- `GSM8K`: 수학과 tool use
- `SimpleSpelling`, `SpellingBee`: 철자/문자 세기

즉 "그냥 채팅 말투만" 학습하는 게 아니라, 채팅 포맷 안에서 꽤 다양한 능력을 함께 심습니다.

## loss는 어디에만 걸리나

가장 중요한 부분은 tokenizer의 `render_conversation()`이 만든 mask입니다.

원칙:

- user 토큰은 정답으로 맞히지 않음
- assistant 텍스트는 맞혀야 함
- python output 같은 강제 삽입 영역은 맞히지 않음

그래서 모델은 "문맥 전체를 보되, 어시스턴트가 실제로 말해야 하는 부분만" 학습합니다.

이게 채팅형 SFT의 핵심입니다.

## pretraining과 다른 점

사전학습과 SFT의 차이:

- pretraining은 문서 덩어리를 예측
- SFT는 역할이 구분된 대화 시퀀스를 예측

사전학습은 문서 packing이 중요하고, SFT는 대화 경계와 loss masking이 더 중요합니다.

또한 `chat_sft.py`의 데이터 로더는 pretraining과 달리:

- 대화를 자르지 않으려고 하고
- 안 맞는 자리는 padding으로 채우고
- padding 위치는 `ignore_index` 처리

하는 쪽에 가깝습니다.

즉, 문서 학습보다 "대화 단위 보존"을 더 중시합니다.

## 평가

SFT 중에는 두 계열 평가가 들어갑니다.

- `val_bpb`
- `ChatCORE` 계열 평가

채팅 모델 평가는 `scripts/chat_eval.py`를 통해 태스크별로 돌립니다.

즉 SFT는 단순히 loss만 보는 단계가 아니라, 실제 대화형/문제 해결형 능력으로 계속 체크하는 단계입니다.

## 결과 산출물

SFT 체크포인트는 `~/.cache/nanochat/chatsft_checkpoints` 아래에 저장됩니다.

이후:

- `chat_cli.py`
- `chat_web.py`
- `chat_rl.py`

가 이 SFT 체크포인트를 이어받아 사용합니다.

