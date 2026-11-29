# ViT 실험 결과

wandb 프로젝트: `vit-study`. 집 RTX 5080에서 실행.

## 1편 `vit_cifar.ipynb`: CIFAR-10 처음부터 학습

설정 (두 모델 같음): AdamW lr 1e-3, wd 0.05, batch 128, warmup 5 epoch + cosine, 30 epoch, RandomCrop+Flip, fp16 AMP, seed 0.
작은 ViT: patch 4, d 192, h 3, d_ff 384, 6층, dropout 0.1. ResNet-18: CIFAR용 (conv1 3×3 s1, maxpool 제거).

| run | params | n_train | train acc | test acc (마지막) | best | 분 |
|---|---|---|---|---|---|---|
| vit_full | 1,806,538 | 50,000 | 0.834 | 0.805 | 0.805 | 4.4 |
| resnet_full | 11,173,962 | 50,000 | 0.995 | 0.930 | 0.931 | 4.5 |
| vit_10pct | 1,806,538 | 5,000 | 0.614 | 0.548 | 0.548 | 0.7 |
| resnet_10pct | 11,173,962 | 5,000 | 0.969 | 0.748 | 0.751 | 0.8 |

데이터 100% → 10% test 정확도 하락: ViT 0.257, ResNet 0.182

### 해석
- ResNet은 10%에서도 train 0.969 (외움, 과적합: train−test 0.22). ViT는 10%에서 train 0.614로 **학습 자체가 덜 됨** (underfitting). 100%에서도 train 0.834
- inductive bias(locality, translation equivariance)가 없는 ViT는 공간 구조를 데이터로 배워야 해서 데이터가 적으면 불리 (논문 3.1절)
- 주의: 10% run은 epoch이 같아서 step도 1/10 (11,700 → 1,170). 하락 중 "데이터 부족"과 "학습 step 부족"이 섞여 있음 (구분 안 됨)
- 확인 방법 (미실행): 10%를 300 epoch으로 step 수를 맞춰 다시 학습

## 2편 `vit_cifar_finetune.ipynb`: ImageNet pretrained fine-tuning

(결과 대기)
