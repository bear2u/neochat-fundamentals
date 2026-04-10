# 03. GPT Model

## 모델 정의는 어디에 있나

핵심 모델은 `nanochat/gpt.py`의 `GPT` 클래스입니다.

이 파일은 "가능한 작고 읽기 쉬운 GPT 구현"을 목표로 합니다.

## 큰 구조

모델의 큰 흐름은 전형적인 decoder-only GPT입니다.

1. token embedding
2. 여러 개의 Transformer block
3. 마지막에 `lm_head`로 vocab logits 출력

하지만 구현 디테일은 최신 최적화가 조금 섞여 있습니다.

## 이 구현의 특징

주요 특징:

- positional embedding 대신 rotary embedding
- RMSNorm 계열의 정규화
- bias 없는 linear
- GQA 지원
- Flash Attention 3 또는 SDPA fallback
- MLP activation으로 `relu^2`
- embedding과 lm_head 가중치 untied

즉 "옛날 GPT-2를 그대로 재현"하는 파일은 아니고, 현대적인 실용 최적화가 들어간 작은 GPT 구현입니다.

## `GPTConfig`가 하는 일

`GPTConfig`는 모델의 핵심 shape를 정합니다.

- `sequence_len`
- `vocab_size`
- `n_layer`
- `n_head`
- `n_kv_head`
- `n_embd`
- `window_pattern`

특히 이 저장소는 `depth`를 가장 중요한 복잡도 다이얼로 둡니다. 실제 `base_train.py`에서는 depth와 몇 개의 규칙으로 나머지 차원을 계산합니다.

## Attention block

`CausalSelfAttention`은 다음 순서를 따릅니다.

1. `q`, `k`, `v` projection
2. rotary 적용
3. QK norm
4. Flash Attention 호출
5. output projection

학습과 추론의 차이는 여기서 갈립니다.

- 학습 시: 일반 causal attention
- 추론 시: KV cache를 넘겨서 incremental decoding

즉, 같은 모델 클래스를 쓰되 `kv_cache` 유무로 경로가 달라집니다.

## MLP block

MLP는 비교적 단순합니다.

- `c_fc`
- `relu(x)^2`
- `c_proj`

전형적인 GELU 기반 GPT보다 약간 다른 설계지만, 구현은 더 단순합니다.

## Residual 관련 추가 파라미터

이 구현에는 일반 GPT보다 더 들어간 값이 있습니다.

- `resid_lambdas`
- `x0_lambdas`
- `smear_lambda`
- `backout_lambda`
- value embeddings

이들은 전형적인 "교과서 GPT"보다 더 실험적인 요소입니다.

따라서 이 레포를 공부할 때는:

1. 먼저 decoder-only transformer 큰 구조를 이해하고
2. 그 다음 이 저장소의 추가 실험 요소를 읽는 순서

가 좋습니다.

## 초기화 방식

`GPT.__init__()`는 meta device 위에서 shape만 만들고, 실제 값 초기화는 `init_weights()`가 담당합니다.

이 패턴의 장점:

- 아주 큰 모델도 먼저 shape만 만들 수 있음
- 그 뒤 원하는 디바이스에 `to_empty()`로 올린 뒤 초기화 가능

즉, 메모리 관점에서 더 안전하게 모델을 세웁니다.

## 왜 custom `Linear`를 쓰나

이 저장소는 `torch.amp.autocast` 대신 custom `Linear`가 forward 시점에 weight dtype을 입력 dtype에 맞춥니다.

의도는:

- master weight는 fp32 유지
- 실제 matmul은 bf16/float16 등 compute dtype으로 수행

즉, mixed precision을 더 명시적으로 관리하려는 설계입니다.

## Optimizer와의 관계

모델 자체는 optimizer를 직접 구현하지 않지만, 파라미터 종류별로 그룹을 나눠 Muon과 AdamW를 섞어 쓰도록 설계돼 있습니다.

대략:

- embedding, scalar류: AdamW
- 큰 2D matrix 파라미터: Muon

이 로직은 `nanochat/optim.py`와 모델의 optimizer setup 경로에서 연결됩니다.

