# 07. Optimizer Design

## 이 개념이 중요한 이유

`nanochat`은 optimizer도 학습 철학의 일부로 봅니다. "모든 파라미터에 AdamW"가 아니라, 파라미터 성격에 따라 optimizer를 나눕니다.

## 중심 파일

- `nanochat/optim.py`
- `nanochat/gpt.py`

## 기본 아이디어

혼합 optimizer:

- AdamW
- Muon

을 함께 씁니다.

대체로:

- embedding, unembedding, scalar류는 AdamW
- 큰 2D matrix는 Muon

으로 보냅니다.

## 왜 Muon을 쓰나

이 저장소는 작은 모델을 빠르게 잘 학습시키는 데 관심이 많고, 행렬 파라미터에 대해서는 Muon류 업데이트가 유리하다고 보는 설계를 채택합니다.

핵심 포인트:

- momentum 기반
- orthogonalization 계열 후처리
- variance reduction

즉 일반 SGD/Adam과 다른 성격의 업데이트를 합니다.

## 구현 스타일의 특징

이 optimizer 구현은:

- compiled fused step 함수 사용
- 0-D CPU tensor로 하이퍼파라미터 전달
- Python 오버헤드를 줄이는 방향

으로 짜여 있습니다.

즉 개념 연구용 코드이면서도, 실제 속도 최적화까지 신경 쓴 편입니다.

## single GPU와 distributed 버전

이 파일에는:

- `MuonAdamW`
- `DistMuonAdamW`

두 계열이 있습니다.

즉 같은 optimizer 철학을 단일 GPU와 분산 학습 양쪽에 맞춰 구현합니다.

## 문서 읽는 팁

이 파일은 수학적 배경이 조금 있기 때문에, 처음엔 세부 수식보다 아래 순서로 보는 편이 좋습니다.

1. 왜 파라미터를 두 optimizer로 나누는가
2. AdamW 경로는 어떤 파라미터에 적용되는가
3. Muon 경로는 어떤 파라미터에 적용되는가
4. 왜 fused/compiled step을 쓰는가

