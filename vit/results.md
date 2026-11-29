# ViT 실험 결과

노트북: `vit_all_in_one.ipynb` (집 RTX 5080). wandb 프로젝트: `vit-study`

## CIFAR-10 처음부터 학습 (AdamW lr 1e-3, wd 0.05, batch 128, warmup 5 + cosine, 30 epoch)

| run | params | data | train acc | test acc | 시간(분) |
|---|---|---|---|---|---|
| vit_small_full | 1,806,538 | 50,000 | | | |
| resnet18_full | 11,173,962 | 50,000 | | | |
| vit_small_10pct | 1,806,538 | 5,000 | | | |
| resnet18_10pct | 11,173,962 | 5,000 | | | |

## 외우기 테스트 (256장, 50 epoch)

| model | train acc |
|---|---|
| ViT | |
| ResNet-18 | |
