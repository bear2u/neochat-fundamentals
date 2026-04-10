# 09. Task Abstractions

## 이 개념이 중요한 이유

이 저장소는 SFT, RL, 평가가 각각 다른 형식의 데이터셋을 쓰는 것처럼 보이지만, 내부적으로는 `Task`라는 꽤 단순한 공통 추상화 위에 올려져 있습니다.

## 중심 파일

- `tasks/common.py`
- `tasks/*.py`

## `Task`란 무엇인가

`Task`는 크게 보면:

- 길이가 있고
- 인덱스로 예시를 꺼낼 수 있고
- 필요하면 completion 평가도 할 수 있는

가벼운 dataset abstraction입니다.

중요 메서드:

- `num_examples()`
- `get_example()`
- `evaluate()`
- `eval_type`

즉 PyTorch `Dataset`보다 더 task 의미가 붙은 얇은 인터페이스입니다.

## `TaskMixture`

SFT에서 특히 중요합니다.

역할:

- 여러 task를 한 목록으로 합침
- 전체 예시를 하나의 index space로 펼침
- deterministic shuffle 수행

재미있는 특징:

- 같은 task를 리스트에 여러 번 넣으면 oversampling 효과

즉 복잡한 sampling scheduler 없이도 데이터 혼합 비율을 조정할 수 있습니다.

## `TaskSequence`

이건 mixture 대신 순차 curriculum이 필요할 때 씁니다.

즉:

- 처음엔 A task
- 그 다음 B task

같은 순차 학습 아이디어를 구현할 수 있습니다.

## 평가 타입 구분

task는 보통 두 타입 중 하나를 가집니다.

- `categorical`
- `generative`

이 정보가 `chat_eval.py`에서 어떤 평가 루프를 탈지 결정합니다.

즉 task abstraction은 단순 데이터 로더가 아니라 "평가 방식 선택 정보"도 담고 있습니다.

## prompt rendering도 task 설계의 일부다

예를 들어 `render_mc()`를 보면 multiple choice prompt 포맷을 꽤 세심하게 다룹니다.

이유:

- 작은 모델은 prompt 형식 변화에 민감함
- 공백 하나, choice 문자 배치 하나가 성능 차이를 만들 수 있음

즉 이 저장소에서 task는 데이터셋만이 아니라 "문제 제시 방식"까지 포함하는 개념입니다.

