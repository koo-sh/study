# U-Net 실험 결과 (Oxford-IIIT Pet, trimap 3클래스)

데이터: train 3,312 / val 368 / test 3,669 (trainval을 시드 42로 9:1 분할)
모델: 직접 구현한 U-Net (padding=1, BatchNorm, 파라미터 31,037,763)
공통 설정: 256×256, 좌우 뒤집기, Adam lr 1e-3 + CosineAnnealing, 배치 16, 20 epoch
평가: test는 best val mIoU 체크포인트 기준, 가중치 없는 CE와 IoU로 동일하게 측정

## 1. 첫 학습 (unet_2_train.ipynb, CE만)

| 지표 | val (best) | test |
|---|---|---|
| mIoU | 0.735 | 0.744 |
| mDice | 0.834 | 0.841 |
| IoU pet | 0.820 | 0.822 |
| IoU background | 0.902 | 0.903 |
| IoU border | 0.483 | 0.507 |

- val mIoU 0.455 (ep1) → 0.735 (ep20), 최종 loss train 0.219 / val 0.254
- epoch당 약 50초 (집 PC GPU), wandb run `polished-elevator-1` (`4xhd50ob`)

## 2. weight map 비교 (unet_weightmap.ipynb, 2026-11-30)

경계 IoU가 가장 낮아서, 논문의 weight map을 Pet에 맞게 바꿔 비교했다.
- `class_w3`: CrossEntropy에 클래스 가중치 [1, 1, 3] (경계 벌점 3배)
- `weight_map`: w(x) = 1 + w0·exp(−d(x)² / 2σ²), d = 가장 가까운 경계 픽셀까지 거리, w0 = 10, σ = 5. 픽셀별 CE의 가중 평균 (Σ CE·w / Σ w)
- 세 실험 모두 시드 0, AMP, RTX 5080. 바꾼 곳은 `!pip install wandb` 주석 처리뿐

| 실험 | best val mIoU | test mIoU | test mDice | test mIoU (TTA) | IoU pet | IoU bg | IoU border |
|---|---|---|---|---|---|---|---|
| baseline (CE) | 0.731 | 0.738 | 0.837 | 0.742 | 0.819 | 0.899 | 0.497 |
| class_w3 ([1,1,3]) | 0.734 | 0.750 | 0.848 | 0.754 | 0.806 | 0.903 | 0.540 |
| weight_map | 0.753 | **0.756** | **0.851** | **0.761** | **0.826** | **0.906** | 0.537 |

baseline 대비 (test)
- class_w3: mIoU +0.011, border +0.043, pet −0.013
- weight_map: mIoU +0.018, border +0.040, pet +0.007

ep20 로그 (train loss / val loss / val mIoU / val mDice / val border)
- baseline: 0.239 / 0.260 / 0.731 / 0.830 / 0.476 (best @ ep20)
- class_w3: 0.277 / 0.272 / 0.733 / 0.834 / 0.502 (best 0.734 @ ep18)
- weight_map: 0.397 / 0.245 / 0.753 / 0.848 / 0.520 (best @ ep20, 아직 오르는 중)
- train loss는 loss 종류가 달라서 실험끼리 비교하지 않음

학습 시간(체크포인트 저장 시각 기준, 대략): baseline 13분, class_w3 12분, weight_map 14분
wandb `unet-oxford-pet`: baseline `51wtvfgf`, class_w3 `4div2j3s`, weight_map `lp52s76m`
체크포인트: 집 PC `ML\코랩 코드\UNet\` (unet_baseline.pt, unet_class_w3.pt, unet_weight_map.pt, 각 124MB)

val loss (ep20, 세 실험 모두 가중치 없는 CE라 비교 가능): weight_map 0.245 < baseline 0.260 < class_w3 0.272

### baseline 흔들림 (같은 CE 설정, 20 epoch, best val mIoU)

| run | best val mIoU |
|---|---|
| polished-elevator-1 (첫 학습, `4xhd50ob`) | 0.735 |
| astral-valley-4 | 0.727 |
| baseline (`51wtvfgf`) | 0.731 |

→ 세 번 사이 폭 약 0.008. 경계 IoU +0.04는 이보다 훨씬 크다.

wandb 리포트: [U-Net 공부 정리](https://forge.coreweave.com/ksh04-gachon-university/unet-oxford-pet/reports/U-Net-공부-정리--VmlldzoxODM4MDgyOA==) (문제, 설정, 비교 표, val mIoU·border·pet·val loss 그래프, baseline 흔들림). 3 epoch 테스트 run 2개는 지움.

## 해석

- 두 방법 모두 경계 IoU를 약 +0.04 올렸다. baseline은 같은 설정으로 세 번 돌렸을 때 val mIoU가 약 0.008 흔들렸으므로(0.735 / 0.727 / 0.731), 경계 +0.04는 흔들림보다 확실히 크다. mIoU 차이(+0.011, +0.018)는 흔들림의 1~2배라 덜 확실하다. 개선 실험은 시드 하나씩만 돌렸다.
- 가중치 없는 CE로 잰 val loss도 weight_map이 가장 낮았다(0.245). 학습 loss를 바꿨는데도 평가 기준에서 더 좋아졌다는 뜻이다.
- class_w3는 경계는 가장 많이 올렸지만 동물 IoU가 떨어졌다(−0.013). 경계 클래스 자체만 무겁게 봐서 경계를 넓게 칠하는 쪽으로 치우쳤을 가능성이 있다(예측 그림으로 확인 필요).
- weight_map은 경계 근처의 동물·배경 픽셀까지 무겁게 봐서, 경계를 올리면서 동물·배경도 떨어지지 않았고 모든 지표가 가장 좋았다. 논문의 weight map 아이디어가 Pet에서도 효과가 있었다.
- weight_map은 20 epoch에서 val mIoU가 아직 오르는 중이라, 더 길게 학습하면 더 오를 여지가 있다.
- TTA(좌우 뒤집기 평균)는 세 실험 모두 test mIoU를 약 +0.004~0.005 올렸다.

## 다음 후보

- weight_map 40 epoch
- 시드 2~3개로 반복해 흔들림 폭 확인
- weight_map + 사전학습 encoder (unet_improve.ipynb의 resnet34)
