# ViT: An Image is Worth 16x16 Words

U-Net, Transformer 다음 단계입니다. Transformer encoder를 이미지에 그대로 쓰는 ViT를 직접 구현하고, CIFAR-10에서 처음부터 학습해 ResNet-18과 비교합니다.

## 파일

| 파일 | 내용 |
|---|---|
| `vit_cifar.ipynb` | **깔끔한 버전 (문제·채점 없음).** ViT 구현 → torchvision과 비교 → 외우기 테스트 → CIFAR-10에서 ViT vs ResNet-18 (100% / 10%) → 결과 json |
| `vit_cifar_finetune.ipynb` | 2편: ImageNet pretrained ViT-B/16 vs ResNet-18을 CIFAR-10(224로 확대)에 fine-tuning (100% / 10%), 1편 결과와 비교, attention rollout |
| `vit_all_in_one.ipynb` | 연습문제 버전. A~F: ViT-B/16 직접 구현 (patch embedding, CLS, position embedding, Pre-LN block) → torchvision `vit_b_16`과 파라미터 수(86,567,656)·출력 비교<br>G~L: CIFAR-10 처음부터 학습, 작은 ViT vs ResNet-18, 데이터 100% / 10%, wandb |
| `solutions/` | 정답 (막혔을 때만) |

## 푸는 방법
1. `# TODO`를 채우고 바로 아래 채점 셀 실행 → ✅면 통과.
2. A~J는 CPU로도 됩니다. K·L 학습은 Colab **T4 GPU** (모델당 약 15~20분).
3. 학습 전에 `QUICK_TEST = True`로 1 epoch 돌려 코드가 도는지 먼저 확인.

## 논문에서 볼 곳
- https://arxiv.org/abs/2010.11929
- 3.1절 모델 구조, 식 (1)~(4), Fig.1 → A~F
- 3.1절 "Inductive bias", 4.2~4.3절, Fig.3·4 → G~L

## 구현 참고
- timm: https://github.com/huggingface/pytorch-image-models/blob/main/timm/models/vision_transformer.py
- torchvision `vit_b_16`: https://pytorch.org/vision/stable/models/vision_transformer.html
