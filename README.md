# nanochat Docs

이 폴더는 `nanochat` 코드를 바닥부터 따라 읽기 위한 학습용 문서 모음입니다.

핵심 전제부터 먼저 정리하면, 이 저장소는 "완전히 0부터 모든 것을 직접 구현한 LLM 프레임워크"라기보다:

- 모델 구조, 학습 루프, 추론 엔진, 채팅 포맷, 체크포인트 구조는 직접 구현했고
- PyTorch, FastAPI, wandb, pyarrow, tiktoken/rustbpe 같은 외부 라이브러리는 적극적으로 사용하며
- 데이터셋 자체도 외부에서 준비된 parquet shard를 내려받아 사용합니다.

즉, "실제로 돌아가는 GPT 학습/추론 시스템을 가능한 작고 읽기 쉬운 형태로 구현한 저장소"에 가깝습니다.

권장 읽기 순서는 다음과 같습니다.

1. [01-overview.md](01-overview.md)
2. [02-tokenizer-and-data.md](02-tokenizer-and-data.md)
3. [03-gpt-model.md](03-gpt-model.md)
4. [04-pretraining.md](04-pretraining.md)
5. [05-sft-chat.md](05-sft-chat.md)
6. [06-inference-and-webui.md](06-inference-and-webui.md)
7. [07-rl-and-eval.md](07-rl-and-eval.md)

처음 보는 사람을 위해 가장 중요한 8개 개념만 다시 묶은 학습 경로는 [fundamentals/README.md](fundamentals/README.md) 에 따로 정리했습니다.

개념별 분해 문서는 [concepts/README.md](concepts/README.md) 에 모아 두었습니다.

이쪽은 실행 단계가 아니라 내부 설계 개념 기준입니다.

- 런타임/DDP
- special token과 대화 포맷
- KV cache와 생성 루프
- precision과 attention backend
- 체크포인트 로딩 규약
- optimizer 설계
- 평가 지표
- task abstraction

`runs/speedrun.sh` 기준으로 실제 호출되는 스크립트를 소스 관점에서 설명한 문서는 [speedrun/README.md](speedrun/README.md) 에 모아 두었습니다.

처음 보는 사람에게는 다음 순서를 추천합니다.

- 먼저 `runs/speedrun.sh`가 전체 파이프라인을 어떻게 호출하는지 본다.
- 그다음 `scripts/*.py`가 각 단계의 엔트리포인트라는 점을 이해한다.
- 마지막으로 실제 공용 로직이 들어 있는 `nanochat/*.py`를 따라간다.

한 줄 요약:

- `runs/`: 전체 실행 시나리오
- `scripts/`: 실제 실행 엔트리포인트
- `nanochat/`: 공용 런타임과 핵심 구현
- `tasks/`: SFT/RL/평가용 태스크 정의
