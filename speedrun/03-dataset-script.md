# 03. `nanochat.dataset`

## speedrun에서 언제 호출되나

`speedrun.sh`는 이 스크립트를 두 번 호출합니다.

- `python -m nanochat.dataset -n 8`
- `python -m nanochat.dataset -n 170 &`

두 호출 모두 같은 스크립트지만 목적이 다릅니다.

## 중심 파일

- `nanochat/dataset.py`

## 이 스크립트의 역할

역할은 아주 명확합니다.

- parquet shard를 로컬로 다운로드

그 이상은 하지 않습니다.

즉 토크나이저 학습, 문서 packing, 배치 생성은 다른 파일의 책임이고, 이 스크립트는 로컬 데이터 확보에 집중합니다.

## `-n` 인자의 의미

`-n/--num-files`는 train shard 개수입니다.

중요한 점:

- validation shard는 별도로 항상 추가 다운로드됨

즉 `-n 8`이면 실제론 train shard 8개 + val shard 1개가 내려옵니다.

## 왜 두 번 호출하나

### 첫 번째 호출: `-n 8`

목적:

- 토크나이저 학습에 필요한 최소량만 먼저 확보

### 두 번째 호출: `-n 170`

목적:

- GPT-2 급 pretraining에 필요한 더 많은 데이터 확보
- 토크나이저 학습과 병렬 수행

즉 첫 호출은 "빠른 스타트", 두 번째 호출은 "전체 파이프라인 준비"입니다.

## 코드 구조

중요 함수:

- `download_single_file(index)`
- `list_parquet_files()`
- `parquets_iter_batched(split, start=0, step=1)`

이 중 CLI 실행 시 직접 쓰이는 건 주로 `download_single_file()` 경로입니다.

## 다운로드 전략

특징:

- 파일 존재 시 skip
- `.tmp`에 먼저 저장 후 rename
- 실패 시 재시도와 backoff
- multiprocessing pool로 병렬 다운로드

즉 speedrun 기준으로는 "오래 걸리는 네트워크 I/O를 가능한 단순하고 안전하게" 처리합니다.

## speedrun 이후 누가 이 데이터를 쓰나

- `scripts.tok_train`
- `scripts.tok_eval`
- `scripts.base_train`
- `scripts.base_eval`

즉 dataset 스크립트는 다운로더이고, 실제 소비자는 그 다음 단계 스크립트들입니다.

