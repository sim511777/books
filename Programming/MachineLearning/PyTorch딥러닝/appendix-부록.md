# 부록. 치트 시트 및 트러블슈팅 가이드

[◀ 이전: 18장. 실전 멀티모달 분류 엔드투엔드 프로젝트](ch18-실전멀티모달분류엔드투엔드프로젝트.md) | [📖 목차](00-목차.md)

---

실전 코드 작성 중 자주 찾아보는 **텐서·레이어·학습 API 치트 시트**, **CUDA OOM 및 학습 오류 트러블슈팅 가이드**, 그리고 **추천 학습 자료**를 한곳에 정리했습니다.

---

## A.1 PyTorch 핵심 텐서·shape 치트 시트

| 작업 | 코드 | 비고 |
| :--- | :--- | :--- |
| 텐서 생성 | `torch.zeros(B, C, H, W, device=device, dtype=torch.float32)` | CPU 생성 후 이동보다 빠름 |
| shape 변환 (복사 없음 시도) | `x.reshape(B, -1)` / `x.view(B, -1)` | 비연속 텐서는 `reshape`가 안전 |
| 축 순서 변경 | `x.permute(0, 2, 3, 1)` / `x.transpose(1, 2)` | `[B, C, H, W]` ↔ `[B, H, W, C]` |
| 차원 추가 / 제거 | `x.unsqueeze(-1)` / `x.squeeze(1)` | 브로드캐스팅 정렬용 |
| 병합 / 적층 | `torch.cat([a, b], dim=-1)` / `torch.stack([a, b], dim=0)` | `stack`은 새 차원 생성 |
| 조건 선택 | `torch.where(mask, a, b)` | `torch.export` 친화적 분기 |
| 인덱스 수집 | `torch.gather(logits, dim=1, index=idx)` | 토큰/클래스 확률 추출 |
| 기울기 차단 | `x.detach()` / `with torch.inference_mode():` | 추론·로깅 시 메모리 절약 |
| 디바이스 이동 | `x.to(device, non_blocking=True)` | `pin_memory=True`와 병행 |

---

## A.2 자주 쓰는 `nn.Module` / 손실 함수 / 옵티마이저

| 목적 | 모듈 / API | 핵심 주의점 |
| :--- | :--- | :--- |
| 이미지 특징 추출 | `nn.Conv2d(in_c, out_c, 3, stride, padding, bias=False)` | 뒤에 `BatchNorm2d`가 오면 `bias=False` 권장 |
| 정규화 | `nn.BatchNorm2d` (CNN) / `nn.LayerNorm` (Transformer) | `BatchNorm`은 작은 배치에서 불안정 |
| 활성화 | `nn.ReLU()`, `nn.GELU()`, `nn.SiLU()` | 최신 Transformer·ConvNeXt는 주로 `GELU`/`SiLU` |
| 다중 클래스 분류 손실 | `nn.CrossEntropyLoss(label_smoothing=0.05)` | **Softmax 통과 전 logits** 입력 필수 |
| 이진/다중 라벨 손실 | `nn.BCEWithLogitsLoss()` | Sigmoid + BCE 결합으로 수치 안정 |
| 회귀 손실 | `nn.MSELoss()` / `nn.SmoothL1Loss()` | 이상치 많으면 `SmoothL1Loss`(Huber) |
| 기본 옵티마이저 | `torch.optim.AdamW(params, lr=3e-4, weight_decay=1e-2)` | `bias`/`LayerNorm`은 `weight_decay=0` 권장 |
| 기울기 클리핑 | `torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)` | AMP `fp16`에서는 `scaler.unscale_` 이후 호출 |
| 학습률 스케줄러 | `CosineAnnealingLR` / `OneCycleLR` / Linear Warmup | Transformer 계열은 Warmup 필수 |

---

## A.3 표준 학습·추론 스니펫

```python
# 재현성 시드 고정
def seed_everything(seed: int = 42) -> None:
    import random
    import numpy as np
    import torch

    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)


# 체크포인트 안전 로드 (PyTorch 2.4+ 권장)
ckpt = torch.load("best.pt", map_location=device, weights_only=True)
model.load_state_dict(ckpt["model_state_dict"])
model.eval()
```

---

## A.4 CUDA OOM(Out of Memory) 트러블슈팅 가이드

```text
torch.OutOfMemoryError: CUDA out of memory. Tried to allocate ... MiB
```

| 우선순위 | 해결 방법 | 효과 및 설명 |
| :---: | :--- | :--- |
| 1 | **배치 크기 축소 + Gradient Accumulation** | `micro_batch`를 절반으로 줄이고 `accum_steps=2`로 유효 배치 유지 |
| 2 | **혼합 정밀도(AMP) 활성화** | `autocast(dtype=torch.bfloat16)` 또는 `float16`으로 활성화 메모리 ~40~50% 절감 |
| 3 | **로깅용 텐서 분리(`.detach()` / `.item()`)** | `running_loss += loss`처럼 그래프가 붙은 텐서를 누적하면 메모리 누수 발생 |
| 4 | **Gradient Checkpointing** | `model.gradient_checkpointing_enable()` (속도 소폭 감소, 메모리 대폭 절감) |
| 5 | **`optimizer.zero_grad(set_to_none=True)`** | 기울기 버퍼를 0으로 채우는 대신 `None`으로 해제 |
| 6 | **추론 시 `torch.inference_mode()`** | 검증 루프에 빠뜨리면 중간 활성화가 모두 쌓여 OOM 유발 |
| 7 | **시퀀스 길이 제한 / 버킷팅** | 긴 이상치 시퀀스 1개가 전체 배치 메모리를 폭발시킴 |

```python
# GPU 메모리 사용량 빠른 진단
if torch.cuda.is_available():
    print(f"allocated: {torch.cuda.memory_allocated() / 1e6:.1f} MB")
    print(f"reserved : {torch.cuda.memory_reserved() / 1e6:.1f} MB")
    print(f"max_alloc: {torch.cuda.max_memory_allocated() / 1e6:.1f} MB")
```

> [!WARNING]
> `torch.cuda.empty_cache()`는 **단편화된 예약 메모리를 OS로 반환할 뿐, 텐서가 참조 중인 메모리는 비우지 못합니다.** 학습 루프 안에서 매 스텝 호출하면 속도만 느려지므로, 큰 모델 전환·에포크 종료 시에만 제한적으로 사용하세요.

---

## A.5 자주 만나는 학습·런타임 오류 체크리스트

| 오류 / 증상 | 대표 원인 | 즉시 확인 / 해결 |
| :--- | :--- | :--- |
| `RuntimeError: Expected all tensors to be on the same device` | 모델/입력/라벨 중 일부가 CPU에 남음 | `batch = {k: v.to(device) for k, v in batch.items()}` |
| `RuntimeError: mat1 and mat2 shapes cannot be multiplied` | `Linear`의 `in_features` 불일치, `Flatten` 누락 | `x.shape`를 `forward` 진입/직전에 출력 |
| `IndexError: Target 4 is out of bounds` | 라벨 범위가 `0 ~ C-1`이 아님(`1 ~ C` 등) | `y.min()`, `y.max()`, `num_classes` 확인 |
| `loss = nan` / `inf` | 너무 큰 `lr`, `log(0)`, FP16 오버플로우 | 16장 `detect_anomaly`, `clip_grad_norm_`, `bfloat16` |
| 검증 정확도가 학습보다 훨씬 낮음 | `model.eval()` 누락, 전처리 불일치(정규화 평균/표준편차) | 학습/검증 `transform` 비교, `eval()` 확인 |
| `DataLoader`가 Windows에서 멈추거나 오류 | `if __name__ == "__main__":` 가드 누락 | 메인 가드 추가 또는 임시로 `num_workers=0` 확인 |
| `torch.compile` 첫 실행이 매우 느림 | Triton/Inductor 초기 그래프 컴파일 | 정상 동작; 워밍업 이후 스텝 시간으로 비교 |
| ONNX Runtime 수치 오차(`max_diff > 1e-3`) | `eval()` 누락, FP16 반올림, opset 연산 차이 | `model.eval()` 후 재변환, `opset_version=17+` 점검 |

---

## A.6 추천 공식 문서 및 학습 자료

- **PyTorch 공식 문서 및 튜토리얼**: [https://pytorch.org/docs/stable/](https://pytorch.org/docs/stable/) / [https://pytorch.org/tutorials/](https://pytorch.org/tutorials/)
- **torch.export 공식 가이드**: [https://pytorch.org/docs/stable/export.html](https://pytorch.org/docs/stable/export.html)
- **torch.compile 및 성능 튜닝 가이드**: [https://pytorch.org/tutorials/recipes/recipes/tuning_guide.html](https://pytorch.org/tutorials/recipes/recipes/tuning_guide.html)
- **ONNX Runtime 공식 문서**: [https://onnxruntime.ai/docs/](https://onnxruntime.ai/docs/)
- **Hugging Face Transformers & timm**: [https://huggingface.co/docs/transformers](https://huggingface.co/docs/transformers) / [https://huggingface.co/docs/timm](https://huggingface.co/docs/timm)
- **PyTorch Profiler 튜토리얼**: [https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html](https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)

---

[◀ 이전: 18장. 실전 멀티모달 분류 엔드투엔드 프로젝트](ch18-실전멀티모달분류엔드투엔드프로젝트.md) | [📖 목차](00-목차.md)
