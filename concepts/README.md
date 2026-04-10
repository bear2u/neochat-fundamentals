# Concept Docs

이 폴더는 `nanochat` 내부 소스를 "실행 단계"가 아니라 "중요 개념" 기준으로 분해한 문서 모음입니다.

추천 순서:

1. [01-runtime-and-ddp.md](01-runtime-and-ddp.md)
2. [02-artifacts-and-base-dir.md](02-artifacts-and-base-dir.md)
3. [03-special-tokens-and-conversation-format.md](03-special-tokens-and-conversation-format.md)
4. [04-kv-cache-and-generation-loop.md](04-kv-cache-and-generation-loop.md)
5. [05-precision-and-attention-backends.md](05-precision-and-attention-backends.md)
6. [06-checkpoints-and-model-loading.md](06-checkpoints-and-model-loading.md)
7. [07-optimizer-design.md](07-optimizer-design.md)
8. [08-metrics-and-evaluation.md](08-metrics-and-evaluation.md)
9. [09-task-abstractions.md](09-task-abstractions.md)

이 문서들은 다음 질문에 답하도록 구성했습니다.

- 이 저장소가 공통으로 기대하는 런타임 규칙은 무엇인가
- 채팅 포맷은 어떤 토큰 규약 위에 서 있나
- 추론 엔진은 왜 빠른가
- 체크포인트는 어떤 규약으로 저장되고 다시 로드되나
- 왜 loss 대신 bpb, CORE, ChatCORE 같은 지표를 보나

