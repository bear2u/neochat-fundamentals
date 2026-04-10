# 08. Metrics And Evaluation

## 이 개념이 중요한 이유

이 저장소는 단순 training loss 하나로 모델을 판단하지 않습니다.

주요 지표:

- `bpb`
- `CORE`
- `ChatCORE`
- 태스크별 accuracy/pass@k

즉 "언어모델링 성능", "실제 문제 해결 성능", "채팅형 종합 성능"을 나눠서 봅니다.

## 중심 파일

- `nanochat/loss_eval.py`
- `nanochat/core_eval.py`
- `scripts/base_eval.py`
- `scripts/chat_eval.py`

## 왜 `bpb`를 보나

일반 cross entropy는 tokenizer vocab 설계에 영향을 받습니다.

반면 `bits per byte`는:

- 타겟 토큰이 실제 몇 byte를 표현하는지로 정규화
- special token은 제외
- ignore index도 제외

합니다.

즉 tokenizer가 바뀌어도 비교가 더 공정합니다.

## CORE metric이란

`nanochat`의 base 모델 성능 판단에서 중요한 종합 지표입니다.

구조:

- 여러 ICL task를 평가
- task별 random baseline 대비 centered score 계산
- 평균을 CORE로 사용

즉 "한 태스크만 잘하는 모델"보다 전반적인 base capability를 보려는 지표입니다.

## Chat evaluation은 왜 두 갈래인가

채팅형 평가는 태스크에 따라 방법이 다릅니다.

### categorical eval

- 객관식
- 전체 선택지에 대한 logits 비교

### generative eval

- 실제 completion 생성
- 정답 판정 함수로 검사

즉 평가 루프 자체가 task 타입에 따라 달라집니다.

## ChatCORE

여러 채팅 태스크 결과를 baseline 대비 중심화한 뒤 평균 낸 값입니다.

의도:

- ARC, MMLU, GSM8K, HumanEval, SpellingBee 같은 서로 다른 태스크를 한 숫자로 대략 묶기

입니다.

완벽한 지표는 아니지만, SFT나 RL 중간 비교에는 실용적입니다.

