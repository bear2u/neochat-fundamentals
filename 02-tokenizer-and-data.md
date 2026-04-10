# 02. Tokenizer And Data

## 왜 토크나이저가 먼저 필요한가

모델은 문자열을 직접 보지 않습니다. 언제나 정수 토큰 시퀀스를 봅니다.

그래서 이 저장소의 첫 단계는:

1. 텍스트 데이터를 모으고
2. BPE 토크나이저를 학습하고
3. 모든 학습/평가/추론을 그 토크나이저 기준으로 맞추는 것

입니다.

## 사전학습 데이터는 어디서 오나

`nanochat/dataset.py`는 HuggingFace에 올라간 parquet shard를 내려받습니다.

핵심 포인트:

- 데이터는 `BASE_URL`에서 shard 단위로 내려받음
- 기본 저장 위치는 `~/.cache/nanochat/base_data_climbmix`
- 마지막 shard는 validation 용도로 예약

이 파일의 역할은 두 가지입니다.

- 필요한 shard를 로컬에 다운로드
- parquet 파일에서 `text` 컬럼을 배치 단위로 읽어오기

즉, 이 레포는 데이터 전처리 파이프라인 전체를 다시 만들지는 않고, "학습 가능한 shard를 읽는 부분"에 집중합니다.

## 토크나이저 학습 흐름

엔트리포인트는 `scripts/tok_train.py`입니다.

동작 순서:

1. `parquets_iter_batched(split="train")`로 문서를 읽음
2. 각 문서를 너무 길면 `doc_cap`으로 자름
3. 전체 누적 문자 수가 `max_chars`를 넘기면 중단
4. `RustBPETokenizer.train_from_iterator(...)`로 vocab 학습
5. 결과를 `~/.cache/nanochat/tokenizer` 아래에 저장

이 저장소의 기본 설정은:

- `max_chars = 2B`
- `vocab_size = 32768`

입니다.

## special token 설계

`nanochat/tokenizer.py`에서 중요한 것은 일반 텍스트 토큰보다 special token 설계입니다.

주요 토큰:

- `<|bos|>`
- `<|user_start|>`, `<|user_end|>`
- `<|assistant_start|>`, `<|assistant_end|>`
- `<|python_start|>`, `<|python_end|>`
- `<|output_start|>`, `<|output_end|>`

이 토큰들이 있기 때문에, 단순한 언어모델을 "채팅형 모델"처럼 쓸 수 있습니다.

## 대화 데이터는 어떻게 토큰으로 바뀌나

가장 중요한 함수는 `render_conversation()`입니다.

이 함수는 대화 JSON을 받아 두 개를 돌려줍니다.

- `ids`: 실제 토큰 id 시퀀스
- `mask`: 어떤 토큰에 loss를 줄지 나타내는 0/1 마스크

핵심 아이디어:

- 사용자 메시지는 컨텍스트이므로 보통 `mask=0`
- 어시스턴트가 생성해야 하는 답변 토큰은 `mask=1`
- Python tool output 같은 강제 삽입 값은 학습 타겟이 아니므로 `mask=0`

즉, SFT는 "대화 전체를 넣되, 정답으로 맞혀야 하는 위치만 loss를 주는 방식"으로 구현됩니다.

## RL용 렌더링은 왜 다르나

`render_for_completion()`은 마지막 assistant 답변을 제거하고, 대신 `<|assistant_start|>`까지만 붙입니다.

이 상태는 "이제부터 모델이 답을 이어서 생성하라"는 추론 프롬프트가 됩니다.

그래서:

- SFT는 `render_conversation()`
- RL/추론은 `render_for_completion()`

를 주로 사용합니다.

## token_bytes는 왜 따로 저장하나

`scripts/tok_train.py`는 토크나이저 저장 후 `token_bytes.pt`도 함께 저장합니다.

이 값은 각 토큰이 UTF-8 기준 몇 바이트인지 담고 있습니다.

이게 필요한 이유:

- 일반 loss는 vocab 크기에 영향을 받음
- `bits per byte`는 토크나이저가 달라도 비교가 쉬움

즉, 이 저장소는 단순 cross entropy 대신 `bpb`를 중요한 지표로 사용하려고 token-bytes 캐시를 만들어 둡니다.

## 사전학습 로더는 어떻게 배치를 만드나

`nanochat/dataloader.py`의 핵심은 BOS-aligned best-fit packing입니다.

아이디어는 다음과 같습니다.

1. 각 문서 앞에 BOS를 붙인다.
2. 길이 `T+1`짜리 row를 채워야 한다.
3. 버퍼 안 문서들 중 현재 남은 공간에 "가장 크게 맞는" 문서를 넣는다.
4. 아무 문서도 안 맞으면 가장 짧은 문서를 잘라서 남은 공간을 채운다.

이 방식의 목표:

- padding 없이 100% 토큰 사용
- 모든 row가 BOS로 시작
- 대신 일부 문서는 잘려 나감

즉, "문서 경계를 어느 정도 보존하면서도 GPU를 낭비하지 않는" 실용적인 설계입니다.

