# 07. `scripts.base_eval`

## speedrun에서 언제 호출되나

`base_train` 직후 바로 호출됩니다.

호출 인자:

```bash
torchrun --standalone --nproc_per_node=8 -m scripts.base_eval -- --device-batch-size=16
```

즉 speedrun은 base 모델을 학습하자마자 곧바로 정량 평가와 샘플 확인까지 수행합니다.

## 중심 파일

- `scripts/base_eval.py`
- `nanochat/core_eval.py`
- `nanochat/loss_eval.py`
- `nanochat/checkpoint_manager.py`

## 기본 평가 모드

`base_eval.py`의 기본 `--eval` 값은:

- `core,bpb,sample`

입니다.

따라서 speedrun은 별도 지정 없이 세 가지를 모두 실행합니다.

## 무엇을 평가하나

### `core`

ICL task 기반 종합 능력 지표입니다.

### `bpb`

train/val split에 대한 bits per byte.

### `sample`

몇 개의 고정 프롬프트와 unconditional sample 출력.

즉 "한 숫자"만 보는 게 아니라, 성능과 샘플 품질을 같이 봅니다.

## `core_eval.py`가 하는 일

핵심 구조:

- CORE bundle 다운로드
- task별 few-shot prompt 렌더링
- task 타입별로 prompt batching
- 정답 선택지 또는 continuation 평가

즉 base 모델을 실제 능력 벤치마크 위에서 측정합니다.

## 왜 `bpb`가 중요한가

loss 대신 `bits per byte`를 보는 이유:

- tokenizer vocab 크기에 덜 민감
- byte 단위 기준으로 비교 가능

speedrun에서 이 값은 "모델이 실제 텍스트를 얼마나 효율적으로 설명하는가"를 보는 지표입니다.

## speedrun에서 이 단계의 의미

이 단계가 끝나면:

- base 모델이 GPT-2 급에 얼마나 가까운지
- 샘플이 어느 정도 그럴듯한지

를 확인할 수 있습니다.

그 뒤 SFT로 넘어가는 것은 "언어모델 능력" 위에 "채팅 포맷과 추가 능력"을 덧입히는 과정입니다.

