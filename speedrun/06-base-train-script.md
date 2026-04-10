# 06. `scripts.base_train`

## speedrun에서 언제 호출되나

`speedrun.sh`는 background dataset 다운로드가 끝날 때까지 기다린 뒤 이 스크립트를 실행합니다.

호출 인자:

```bash
torchrun --standalone --nproc_per_node=8 -m scripts.base_train -- \
  --depth=24 \
  --target-param-data-ratio=8 \
  --device-batch-size=16 \
  --fp8 \
  --run=$WANDB_RUN
```

즉 speedrun에서 이 스크립트는 "기준 d24 base model 사전학습"을 담당합니다.

## 중심 파일

- `scripts/base_train.py`
- `nanochat/gpt.py`
- `nanochat/dataloader.py`
- `nanochat/optim.py`

## speedrun이 덮어쓰는 핵심 인자

### `--depth=24`

모델 깊이를 24층으로 둡니다.

이 저장소는 depth를 가장 중요한 복잡도 다이얼로 보기 때문에, speedrun은 사실상 "d24 기준 실험"입니다.

### `--target-param-data-ratio=8`

README 설명대로, compute-optimal 기본값보다 약간 적게 학습시켜 GPT-2를 빠르게 넘기는 쪽으로 조정한 값입니다.

즉 순수 최적 학습보다 "스피드런 목적"에 맞춘 세팅입니다.

### `--device-batch-size=16`

per-device micro batch 크기입니다.

### `--fp8`

가능하면 FP8 경로를 켜서 속도를 더 끌어올립니다.

### `--run=$WANDB_RUN`

wandb run 이름 또는 `dummy`.

## 이 스크립트가 내부에서 하는 일

주요 단계:

1. DDP 초기화
2. tokenizer와 `token_bytes` 로드
3. depth 기준으로 GPT config 계산
4. meta device 위에 모델 생성 후 실제 디바이스로 materialize
5. optimizer 구성
6. pretraining dataloader 준비
7. 학습 루프 수행
8. 중간 평가와 샘플 생성
9. checkpoint 저장

즉 `speedrun`의 연산량 대부분은 여기서 사용됩니다.

## 왜 `torch.compile`을 쓰나

이 스크립트는 모델을 `torch.compile(dynamic=False)`로 감쌉니다.

의도:

- 반복 shape가 거의 고정인 학습 경로에서 Python 오버헤드 감소
- 커널 최적화 활용

즉 speedrun의 시간을 줄이기 위한 핵심 선택 중 하나입니다.

## 데이터는 어떻게 들어오나

`tokenizing_distributed_data_loader_bos_bestfit`를 사용합니다.

즉:

- 문서 앞에 BOS
- best-fit packing
- DDP rank별 샤딩

구조로 학습 배치를 만듭니다.

## speedrun 다음 단계와의 연결

이 스크립트가 끝나면:

- `base_checkpoints/<model_tag>`

가 생기고, 다음 `scripts.base_eval`이 이 체크포인트를 읽습니다.

