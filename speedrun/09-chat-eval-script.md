# 09. `scripts.chat_eval`

## speedrun에서 언제 호출되나

SFT 직후 호출됩니다.

호출 인자:

```bash
torchrun --standalone --nproc_per_node=8 -m scripts.chat_eval -- -i sft
```

즉 speedrun은 RL 없이, SFT 체크포인트를 기준으로 채팅 모델 성능을 측정합니다.

## 중심 파일

- `scripts/chat_eval.py`
- `tasks/*.py`
- `nanochat/engine.py`

## `-i sft`의 의미

`--source sft`는:

- `chatsft_checkpoints`에서 모델 로드

를 뜻합니다.

즉 base 모델이 아니라 채팅형 모델을 평가합니다.

## 지원 태스크

기본 평가 대상:

- ARC-Easy
- ARC-Challenge
- MMLU
- GSM8K
- HumanEval
- SpellingBee

즉 "대화 가능한가"만 보는 게 아니라, 채팅 포맷 안에서 여러 능력을 함께 봅니다.

## 두 가지 평가 경로

### categorical

객관식 계열은 실제 문장을 길게 생성하지 않고, 답변 위치에서 선택지 token logits를 비교합니다.

즉 더 싸고 안정적인 평가입니다.

### generative

GSM8K, HumanEval 같은 태스크는 실제 completion을 생성한 뒤 정답 판정 함수를 태웁니다.

즉 더 비싸지만 실제 사용에 가깝습니다.

## 왜 `Engine`을 재사용하나

generative eval은 실제 채팅 추론과 거의 같은 문제입니다.

그래서 이 스크립트도 `nanochat.engine.Engine`을 그대로 사용합니다.

즉 Web UI에서 쓰는 추론 경로와 평가 경로가 크게 다르지 않습니다.

## ChatCORE

모든 task 결과를 baseline 대비 중심화해서 평균 낸 종합 지표입니다.

speedrun에서는 이 값이 "SFT 이후 채팅 모델이 전체적으로 얼마나 올라왔는가"를 요약하는 데 쓰입니다.

## speedrun의 마지막 단계와의 연결

이 스크립트가 report section을 남기면, 마지막 `nanochat.report generate`가:

- tokenizer
- base
- sft

결과를 하나의 `report.md`로 합칩니다.

