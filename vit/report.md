# ViT 보고서: 구현과 CIFAR-10 실험

숫자는 `results.md`와 같음. 실행: 집 RTX 5080, wandb `vit-study`.

## 1. 목표
- 논문 An Image is Worth 16x16 Words (Dosovitskiy et al., ICLR 2021) 3.1절을 이해하고 PyTorch로 직접 구현
- 구현이 맞는지 torchvision `vit_b_16`과 비교
- 논문의 핵심 주장 "ViT는 inductive bias가 적어서 데이터가 작으면 CNN에 지고, 큰 데이터로 pre-training 하면 이긴다"(4.2~4.3절, Fig.3·4)를 CIFAR-10에서 작은 규모로 확인

## 2. 아이디어와 구조
- 이미지를 P×P patch로 잘라 토큰으로 보고, Transformer **encoder**에 그대로 넣음 (번역의 단어 자리에 patch)
- Patch embedding: kernel = stride = P인 Conv 한 층 = "patch를 펼쳐서 같은 Linear를 곱하기" (식 (1)의 E). 직접 펼쳐서 비교, 차이 6e-7
- 맨 앞에 학습되는 [CLS] 토큰, 학습되는 1D 위치 임베딩(N+1개)을 더함
- Encoder block은 Pre-LN: x = x + MSA(LN(x)), x = x + MLP(LN(x)), MLP 활성화 GELU (식 (2)(3))
- 마지막 LN 후 [CLS] 하나만 Linear head로 분류 (식 (4)). mask 없음, decoder 없음
- 확인: ViT-B/16 설정으로 만들면 파라미터 86,567,656개로 torchvision과 같고, torchvision 가중치를 옮기면 출력 차이 0.0

## 3. 핵심 개념: inductive bias
- CNN(ResNet): 3×3 conv라 가까운 픽셀끼리만 봄(locality), 같은 필터를 모든 위치에 공유(translation equivariance). 이 가정이 구조에 들어 있음
- ViT: self-attention이 첫 층부터 모든 patch 쌍을 봄. 2D 구조를 쓰는 곳은 patch로 자를 때와 위치 임베딩뿐. 공간 관계를 데이터로 배워야 함
- 예상: 데이터가 작으면 CNN이 유리, 크면 ViT가 유리

## 4. 실험 1: CIFAR-10 처음부터 학습 (`vit_cifar.ipynb`)
설정 (두 모델 같음): AdamW lr 1e-3, wd 0.05, batch 128, warmup 5 epoch + cosine, 30 epoch, RandomCrop+Flip, fp16. 작은 ViT: patch 4(토큰 64+1), d 192, head 3, MLP 384, 6층, 1,806,538개. ResNet-18: CIFAR용(첫 conv 3×3 stride 1, maxpool 제거), 11,173,962개. 외우기 테스트(256장 50 epoch): 둘 다 train acc 1.000 → 코드 정상.

| run | n_train | train acc | test acc |
|---|---|---|---|
| ViT | 50,000 | 0.834 | 0.805 |
| ResNet-18 | 50,000 | 0.995 | 0.930 |
| ViT | 5,000 | 0.614 | 0.548 |
| ResNet-18 | 5,000 | 0.969 | 0.748 |

- 처음부터 학습하면 ResNet이 이김 (0.930 vs 0.805)
- 데이터 10%로 줄이면 하락: ViT 0.257, ResNet 0.182 → ViT가 더 떨어짐
- train acc를 같이 보면: ResNet은 5,000장도 거의 외움(0.969, 과적합). ViT는 train조차 0.614 → 학습 자체가 덜 됨(underfitting)
- 해석: 공간 구조를 데이터로 배워야 하는 ViT는 데이터가 적으면 배우지 못함
- 주의: 10% run은 epoch이 같아 step도 1/10. 하락에 "데이터 부족"과 "step 부족"이 섞여 있음 (구분 실험 안 함)
- 연습문제판 노트북으로 다시 돌려도 거의 같음 (ViT 0.808 / ResNet 0.929 / 0.556 / 0.748)

## 5. 실험 2: ImageNet pretrained fine-tuning (`vit_cifar_finetune.ipynb`)
설정 (두 모델 같음, 논문 Appendix B.1.1 방식): torchvision ImageNet-1k 가중치, head만 10 클래스로 교체(ViT는 0 초기화), CIFAR-10을 224로 확대 + ImageNet 정규화, SGD momentum 0.9, lr 0.01, wd 0, grad clip 1, 5 epoch, batch 64. ViT-B/16 85,806,346개, ResNet-18 11,181,642개.

| test acc | 처음부터 (30 epoch) | pretrained (5 epoch) |
|---|---|---|
| ViT, 100% | 0.805 | 0.981 |
| ResNet, 100% | 0.930 | 0.955 |
| ViT, 10% | 0.548 | 0.960 |
| ResNet, 10% | 0.748 | 0.897 |

- 순위 역전: pretrained는 ViT > ResNet (100%: 0.981 vs 0.955, 10%: 0.960 vs 0.897)
- 10% 하락: pretrained ViT 0.021, ResNet 0.058 (처음부터는 0.257, 0.182)
- pretrained ViT 10%(5,000장) 0.960 > pretrained ResNet 100% 0.955
- 1 epoch 뒤 ViT 10% 0.928, ResNet 10% 0.688 → ViT의 pretrained 특징이 거의 바로 쓰임
- attention rollout (test 8장 모두 정답): airplane·frog·automobile은 물체에 집중, ship 1장과 airplane은 배경(아래쪽)에도 큼
- 해석: ImageNet 130만 장으로 공간 구조를 이미 배워 와서 약점이 사라짐. 제약이 없는 구조라 큰 데이터로 배우면 더 잘 됨 → 논문 Fig.3·4를 작은 규모로 재현

## 6. 한계
- 모델 크기가 다름: 처음부터 ViT 180만 vs ResNet 1,120만, pretrained ViT-B/16 8,580만 vs ResNet-18 1,120만(약 7.7배). 비슷한 크기의 CNN(ResNet-50 등)과는 비교 안 함
- 비용: fine-tuning 3 epoch 기준 ViT 6.4분, ResNet 2.0분(약 3배). attention 계산량은 토큰 수의 제곱
- ViT에 유리한 강한 augmentation(RandAugment, Mixup 등)과 긴 학습을 쓰지 않음 (처음부터 ViT는 train 0.834로 덜 학습)
- 10% 실험은 데이터와 학습 step이 같이 줄어 원인이 섞임
- CIFAR(32×32)를 224로 키워도 정보는 늘지 않음. pre-training도 ImageNet-1k(130만 장)뿐이라 논문의 JFT-300M보다 훨씬 작음

## 7. 배운 점
- ViT = Transformer encoder 그대로 + 입력만 patch로. 번역에서 만든 부품을 거의 그대로 재사용
- inductive bias는 데이터로 대신할 수 있다: 작은 데이터에서는 약점, 큰 데이터로 미리 배우면 오히려 장점
- test acc만 보면 "ViT가 더 떨어졌다"까지만 보임. train acc를 같이 봐야 "외우지도 못했다"(underfitting)는 원인이 보임
- 공정한 비교는 어렵다: 모델 크기, 학습 레시피, step 수를 다 맞추기 힘들어 한계로 밝혀야 함
- 큰 학습 전 외우기 테스트로 코드를 먼저 검증 (둘 다 train acc 1.000)
