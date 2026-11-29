# ViT: An Image is Worth 16x16 Words (4일)

U-Net, Transformer 다음 단계입니다. Transformer encoder를 이미지에 그대로 쓰는 ViT를 논문으로 읽고, 직접 구현하고, CNN(ResNet-18)과 비교합니다.

## 파일

| 일차 | 파일 | 내용 | GPU |
|---|---|---|---|
| 1 | `vit_1_model.ipynb` | patch embedding(Conv2d = flatten+Linear 확인), CLS, position embedding, Pre-LN block, ViT-B/16 → 파라미터 86,567,656개로 torchvision과 비교, 가중치 옮겨 출력 비교 | 필요 없음 |
| 2 | `vit_2_cifar.ipynb` | CIFAR-10 처음부터: 작은 ViT(patch 4, dim 192, 6층) vs ResNet-18, 데이터 100% / 10%, wandb | T4 |
| 3 | `vit_3_finetune.ipynb` | pretrained ViT-B/16 → Stanford40 fine-tuning, ResNet-18과 정확도·시간·파라미터 비교, 가중치 Drive에 저장 | T4 |
| 4 | `vit_4_visualize.ipynb` | attention rollout, ViT Grad-CAM(`reshape_transform`), ResNet Grad-CAM과 같은 사진 비교, attention distance(Fig.7), 슬라이드 정리 | T4 권장 |
| | `solutions/` | 정답 | 막혔을 때만 |

## 푸는 방법
1. 위에서부터 차례로. 1일차 클래스를 2·4일차에, 2일차 학습 함수를 3일차에 붙여 넣습니다.
2. `# TODO`를 채우고 바로 아래 채점 셀 실행 → ✅면 통과.
3. 학습 노트북은 맨 위 `QUICK_TEST = True`로 먼저 1 epoch 돌려 코드가 도는지 확인한 뒤 `False`로 본 학습.
4. 3·4일차는 Drive의 `Colab_Notebooks/data/Stanford40.zip`을 Colab 로컬로 풀어 씁니다. 체크포인트와 그림은 `Colab_Notebooks/vit_ckpt/`에 저장됩니다.

## 논문에서 볼 곳
- https://arxiv.org/abs/2010.11929
- 3.1절 모델 구조, 식 (1)~(4), Fig.1 → 1일차
- 3.1절 "Inductive bias", 4.2~4.3절, Fig.3·4 → 2·3일차
- 4.5절, Fig.6·7, Appendix D.8 → 4일차

## 구현 참고
- timm: https://github.com/huggingface/pytorch-image-models/blob/main/timm/models/vision_transformer.py
- torchvision `vit_b_16`: https://pytorch.org/vision/stable/models/vision_transformer.html
- Grad-CAM ViT 예제: https://github.com/jacobgil/pytorch-grad-cam (`usage_examples/vit_example.py`)
