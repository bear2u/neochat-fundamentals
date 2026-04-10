# 07. RL And Eval

## RL의 위치

이 저장소에서 RL은 필수 단계가 아닙니다.

기본 경로는:

1. tokenizer
2. pretraining
3. SFT
4. 추론

이고, RL은 그 뒤에 붙는 선택적 개선 단계입니다.

## RL 엔트리포인트

`scripts/chat_rl.py`가 RL 엔트리포인트입니다.

이 스크립트는 SFT 체크포인트를 불러온 뒤, GSM8K를 대상으로 on-policy rollout을 만들고 학습합니다.

## 왜 GSM8K를 쓰나

GSM8K는 정답 판별이 비교적 명확합니다.

즉:

- 문제를 주고
- 여러 답안을 샘플링하고
- 정답인지 아닌지 평가해 reward를 줄 수 있습니다.

이런 태스크가 RL 데모에 적합합니다.

## rollout 흐름

RL 루프는 대략 다음과 같습니다.

1. 문제 하나를 가져온다
2. 마지막 assistant 답변을 비운 completion prompt를 만든다
3. 여러 샘플을 생성한다
4. 각 샘플에 reward를 매긴다
5. reward 평균을 빼 advantage를 만든다
6. 생성된 토큰 위치에 대해서만 업데이트한다

즉, 개념적으로는 "샘플링 기반 policy update"입니다.

## 이 구현은 PPO인가

엄밀히는 전형적인 PPO 구현과는 다릅니다.

코드 주석에도 적혀 있듯이 이 구현은:

- trust region 제거
- KL regularization 없음
- PPO ratio/clip 없음
- 평균 reward를 뺀 advantage 사용

에 더 가깝습니다.

즉 실전 RLHF 프레임워크 전체를 재현한다기보다, "작은 코드로 rollout 기반 policy optimization을 보여주는 구현"이라고 보는 게 맞습니다.

## 평가 체계는 두 갈래다

### base 모델 평가

`scripts/base_eval.py`가 담당합니다.

지원하는 대표 항목:

- `core`
- `bpb`
- `sample`

즉 언어모델 자체 성능과 샘플 품질을 함께 봅니다.

### chat 모델 평가

`scripts/chat_eval.py`가 담당합니다.

지원 태스크 예:

- ARC
- MMLU
- GSM8K
- HumanEval
- SpellingBee

이때 평가는 두 종류로 나뉩니다.

- categorical eval: 정답 선택지 logits 비교
- generative eval: 실제 completion을 생성해서 정답 검사

즉 태스크 성격에 따라 평가 루프가 달라집니다.

## ChatCORE란 무엇인가

채팅 평가 결과를 task별 baseline 대비 중심화한 뒤 평균 낸 값입니다.

의도:

- 서로 성격이 다른 태스크를 하나의 대략적인 종합 지표로 묶기

입니다.

완벽한 지표는 아니지만, SFT나 RL 중간 비교에는 유용합니다.

## 공부 포인트

RL과 평가 코드를 읽을 때는 아래 질문이 좋습니다.

1. 평가가 "샘플 생성" 기반인지 "선택지 분류" 기반인지
2. reward는 텍스트 전체에서 어떻게 계산되는지
3. prompt 토큰과 생성 토큰을 loss에서 어떻게 구분하는지
4. 분산 환경에서 metric aggregation을 어떻게 하는지

이 네 가지를 잡으면 전체 구조가 빠르게 보입니다.

