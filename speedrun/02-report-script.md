# 02. `nanochat.report`

## speedrun에서 언제 호출되나

`speedrun.sh`는 이 모듈을 두 번 호출합니다.

1. 시작 시: `python -m nanochat.report reset`
2. 끝날 때: `python -m nanochat.report generate`

즉 이 모듈은 학습 자체를 하지 않고, 실행 전후의 기록을 관리합니다.

## 중심 파일

- `nanochat/report.py`

## `reset`이 하는 일

역할:

- 기존 report section 파일 삭제
- `header.md` 생성
- 시작 시각 기록
- git 정보, 하드웨어 정보, 대략적인 코드 bloat 정보 기록

즉 `speedrun`의 시작 지점을 문서적으로 고정하는 작업입니다.

## `generate_header()`에서 뽑는 정보

대표 항목:

- git branch / commit / dirty 여부
- GPU 수와 VRAM
- CUDA 버전
- Python / PyTorch 버전
- 대략적인 코드 규모

이 저장소는 학습 리포트를 단순 metric 표가 아니라 "실행 환경 스냅샷"으로도 남기려고 합니다.

## `log()`는 어떻게 쓰이나

각 학습/평가 스크립트가 끝날 때 `get_report().log(...)`를 호출합니다.

즉 `report.py`는 직접 학습을 몰라도 되고, 각 스크립트가 자기 결과를 markdown section 파일로 떨어뜨리면 됩니다.

이 구조의 장점:

- 각 스크립트는 자기 결과만 기록
- 마지막에 `generate()`가 이를 합쳐 최종 보고서 생성

## `generate()`가 하는 일

주요 동작:

1. `header.md` 읽기
2. 미리 정한 순서의 section 파일 읽기
3. 중요 metric 추출
4. summary table 생성
5. wall clock time 계산
6. 최종 `report.md` 생성

즉 단순한 파일 concat이 아니라, 마지막에 요약 테이블도 따로 만듭니다.

## speedrun에서 이게 중요한 이유

`speedrun.sh`는 여러 단계가 길게 이어집니다.

그래서 나중에 회고하려면:

- 어떤 환경에서 돌았는지
- 어떤 metric이 나왔는지
- 전체 시간은 얼마였는지

를 한 파일에 모아 두는 게 유용합니다.

