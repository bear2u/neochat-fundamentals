# Speedrun Docs

이 폴더는 [`runs/speedrun.sh`](/Users/symverse/workspaces_llm_study/nanochat/runs/speedrun.sh) 를 기준으로, 그 안에서 실제로 호출되는 스크립트들을 소스 관점에서 설명한 문서 모음입니다.

`speedrun.sh`는 단순한 실행 예제가 아니라, 이 저장소의 "권장 기준 파이프라인"에 가깝습니다.

실행 순서:

1. [01-speedrun-overview.md](01-speedrun-overview.md)
2. [02-report-script.md](02-report-script.md)
3. [03-dataset-script.md](03-dataset-script.md)
4. [04-tokenizer-train-script.md](04-tokenizer-train-script.md)
5. [05-tokenizer-eval-script.md](05-tokenizer-eval-script.md)
6. [06-base-train-script.md](06-base-train-script.md)
7. [07-base-eval-script.md](07-base-eval-script.md)
8. [08-chat-sft-script.md](08-chat-sft-script.md)
9. [09-chat-eval-script.md](09-chat-eval-script.md)

이 문서 세트는 다음 질문에 답합니다.

- `speedrun.sh`는 왜 이 순서로 실행되는가
- 각 스크립트는 입력과 산출물을 무엇으로 기대하는가
- 스크립트 사이에 어떤 파일/체크포인트가 이어지는가
- 기본 인자와 `speedrun.sh`가 추가로 덮어쓰는 인자는 무엇인가

