# 04. `scripts.tok_train`

## speedrun에서 언제 호출되나

`nanochat.dataset -n 8` 이후 바로 호출됩니다.

즉 이 스크립트는:

- 일부 shard가 준비된 상태
- 토크나이저는 아직 없는 상태

를 전제로 시작합니다.

## 중심 파일

- `scripts/tok_train.py`
- `nanochat/tokenizer.py`

## 이 스크립트의 역할

하는 일:

1. parquet train 문서 iterator 준비
2. 문서 길이 cap 적용
3. 최대 문자 수까지 텍스트 공급
4. BPE 토크나이저 학습
5. 토크나이저 저장
6. `token_bytes.pt` 생성
7. report에 토크나이저 학습 정보 기록

즉 speedrun에서 토크나이저 관련 핵심 생산물을 만드는 스크립트입니다.

## 핵심 인자

기본값:

- `--max-chars=2_000_000_000`
- `--doc-cap=10_000`
- `--vocab-size=32768`

speedrun은 이 기본값을 그대로 씁니다.

즉 별도 override 없이 "2B chars, 32K vocab"을 기준으로 학습합니다.

## 왜 `doc_cap`을 두나

문서가 지나치게 길면:

- 토크나이저 학습 데이터 분포가 왜곡될 수 있고
- 처리 시간도 늘어납니다

그래서 각 문서를 적당한 길이까지만 잘라서 공급합니다.

## `RustBPETokenizer.train_from_iterator(...)`

실제 학습은 `nanochat/tokenizer.py`의 RustBPE + tiktoken 조합을 사용합니다.

흐름:

1. rustbpe로 merge 학습
2. special token 추가
3. tiktoken `Encoding` 객체 생성

즉 학습과 추론 효율을 모두 고려한 구현입니다.

## `token_bytes.pt`는 왜 꼭 만드나

이 파일은 후속 `base_eval`과 학습 중 `bpb` 평가에 필요합니다.

여기서 각 token id가 몇 byte를 표현하는지 계산해 저장합니다.

즉 토크나이저 스크립트는 vocab만 만드는 게 아니라, "평가용 보조 메타데이터"도 같이 만듭니다.

## speedrun에서 다음 단계와의 연결

이 스크립트가 끝나면 다음 단계들이 가능해집니다.

- `scripts.tok_eval`
- `scripts.base_train`
- `scripts.base_eval`

이후 거의 모든 경로가 `get_tokenizer()`를 통해 이 결과물을 사용합니다.

