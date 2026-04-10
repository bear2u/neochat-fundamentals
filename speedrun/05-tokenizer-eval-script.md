# 05. `scripts.tok_eval`

## speedrun에서 언제 호출되나

`tok_train` 직후 호출됩니다.

즉 이 시점에는:

- 학습된 우리 토크나이저가 있고
- GPT-2 / GPT-4 토크나이저와 비교할 수 있습니다

## 중심 파일

- `scripts/tok_eval.py`

## 이 스크립트의 역할

핵심 역할:

- 여러 종류의 텍스트에 대해 토크나이저 압축률 비교

비교 대상:

- GPT-2 tokenizer
- GPT-4 tokenizer (`cl100k_base`)
- ours

즉 성능이라기보다 "우리 토크나이저가 얼마나 효율적으로 텍스트를 토큰화하는가"를 보는 스크립트입니다.

## 어떤 텍스트를 비교하나

파일 안에 직접 준비된 샘플:

- news
- korean
- code
- math
- science

그리고 실제 dataset 일부:

- `fwe-train`
- `fwe-val`

즉 toy 예시와 실제 학습 데이터 둘 다 비교합니다.

## 비교 지표

기본 계산:

- text bytes 길이
- token 개수
- bytes / token ratio

해석:

- 같은 텍스트를 더 적은 토큰으로 표현할수록 압축률이 좋음

## 왜 speedrun에 이 단계가 있나

토크나이저는 학습됐다 해도, 그게 실제로 합리적인지 확인이 필요합니다.

이 스크립트는:

- 우리 토크나이저가 GPT-2/GPT-4 대비 어느 정도인지
- 영어만이 아니라 한국어, 코드, 수식에서도 어떠한지

를 간단히 보여줍니다.

## report와의 연결

이 스크립트는 최종 비교 표를 report section으로도 기록합니다.

즉 `speedrun`의 최종 report에 tokenizer 품질 참고 자료가 포함됩니다.

