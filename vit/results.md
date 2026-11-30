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

(1편 재현: 연습문제판 `vit_all_in_one_solution`도 seed만 다르고 같은 설정으로 ViT 0.808 / ResNet 0.929 / ViT 10% 0.556 / ResNet 10% 0.748. 외우기 테스트 256장 50 epoch: 두 노트북 모두 ViT·ResNet train acc 1.000)

## 2편 `vit_cifar_finetune.ipynb`: ImageNet pretrained fine-tuning

설정 (두 모델 같음): torchvision ImageNet-1k 가중치, head만 10 클래스로 교체 (ViT는 0 초기화), CIFAR-10을 224로 확대 + ImageNet 정규화, SGD momentum 0.9, lr 0.01, wd 0, grad clip 1, warmup 200 step + cosine, **5 epoch**, batch 64, fp16 AMP. (처음 3 epoch로 돌렸을 때: vit_ft_full 0.9807, resnet_ft_full 0.947)

| run | params | n_train | test acc (ep1 → ep5) | 분 |
|---|---|---|---|---|
| vit_ft_full | 85,806,346 | 50,000 | 0.958 → **0.981** | 22.2 (*) |
| resnet_ft_full | 11,181,642 | 50,000 | 0.928 → 0.955 | 3.1 |
| vit_ft_10pct | 85,806,346 | 5,000 | 0.928 → **0.960** | 1.8 |
| resnet_ft_10pct | 11,181,642 | 5,000 | 0.688 → 0.897 | 0.6 |

(*) 도중에 다른 프로그램이 GPU를 같이 써서 느려짐. 게임 없을 때 3 epoch 6.4분 (ResNet 3 epoch 2.0분) → 약 3배 느림

## 처음부터 vs pretrained (test acc)

| | 처음부터 (30 epoch) | pretrained (5 epoch) |
|---|---|---|
| ViT, 100% | 0.805 | **0.981** |
| ResNet, 100% | **0.930** | 0.955 |
| ViT, 10% | 0.548 | **0.960** |
| ResNet, 10% | **0.748** | 0.897 |

100% → 10% 하락: 처음부터 ViT 0.257 / ResNet 0.182, pretrained ViT **0.021** / ResNet 0.058

### 해석
- 처음부터는 ResNet > ViT, pretrained는 ViT > ResNet → 논문 Fig.3·4의 역전을 작은 규모로 재현
- pretrained ViT는 데이터 10%에서도 거의 안 떨어짐. ViT 10%(0.960) > ResNet 100%(0.955)
- 한계: 모델 크기가 다름 (ViT-B/16이 ResNet-18의 약 7.7배), 학습 약 3배 느림. 비슷한 크기의 CNN(ResNet-50 등)과 비교는 안 함
- rollout (vit_ft_full, test 8장 모두 정답): airplane·frog·automobile은 물체에 집중, ship 1장과 airplane은 배경(아래쪽)에도 큼

## wandb (vit-study)
- 리포트: https://forge.coreweave.com/ksh04-gachon-university/vit-study/reports/ViT-공부-정리--VmlldzoxODM4MDgyNw==
- 남은 run 12개 (quick_test·3 epoch·중단 run 7개는 삭제)

### run id
- 1편: vit_full x2tn4fr4, resnet_full 3hv35vzi, vit_10pct 2hnnzv2a, resnet_10pct q0e5ai6v
- 연습문제판: vit_small_full fotnm7by, resnet18_full pka549by, vit_small_10pct ib7gztk1, resnet18_10pct 3pugo3yg
- 2편 (5 epoch): vit_ft_full 79ed0imn, resnet_ft_full tu5d7412, vit_ft_10pct v82f2pcq, resnet_ft_10pct 4b1czkmx
