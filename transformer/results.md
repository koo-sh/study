# Transformer 실험 결과 기록

집 컴퓨터(RTX 5080)에서 돌린 결과. 새 결과가 나올 때마다 추가.

집 컴퓨터에 저장된 파일: `enko_loss_40ep.png`(loss 그래프), `enko_result_40ep.json`(지표·epoch별 loss·번역 예시 20개)

## 2편: 독일어 → 영어 (Multi30k)

| 설정 | epoch | test BLEU | 비고 |
|---|---|---|---|
| d=256, h=8, d_ff=1024, N=3, Post-LN, warmup 1000, LS 0.1, greedy | 15 | 39.6 | 소문자·직접 토큰화 기준. 예시 번역 거의 완벽 |

## 3편: 영어 → 한국어 (korean-parallel-corpora 뉴스)

공통: 2편과 같은 모델, SentencePiece unigram vocab 8000, max_tokens 60, warmup 2000, greedy, epoch당 약 16초

| 실험 | best epoch | best val loss (ppl) | test | 어절 BLEU | subword BLEU | **ko-mecab BLEU** | chrF |
|---|---|---|---|---|---|---|---|
| 15 epoch | 15 | 3.730 (41.7) | 전체 2000 | 1.2 | 4.5 | - | - |
| 15 epoch | 15 | 3.730 (41.7) | 60조각 이하 1820 | 1.3 | 4.8 | - | - |
| 40 epoch | 34 | 3.702 (40.5) | 60조각 이하 1820 | 1.5 | 5.6 | **9.3** | 14.5 |

### 3-1편: greedy vs beam search (3편 best 모델, 재학습 없음)

test 60조각 이하 1820쌍. 정답 평균 14.4어절

| 디코딩 | ko-mecab BLEU | chrF | 어절 BLEU | 반복 비율 | 평균 어절 수 | 시간 |
|---|---|---|---|---|---|---|
| greedy | 9.3 | 14.5 | 1.5 | 17.3% | 13.4 | 103초 |
| beam 4 (α=0.6) | 9.4 | 14.5 | 1.8 | 15.1% | 10.9 | 149초 |

beam size 비교 (앞 300문장)

| beam | ko-mecab BLEU | chrF | 반복 비율 |
|---|---|---|---|
| 1 | 8.2 | 13.4 | 15.0% |
| 2 | 8.1 | 13.5 | 14.3% |
| 4 | 8.2 | 13.5 | 12.0% |
| 8 | 7.7 | 12.8 | 11.0% |

- beam 4: BLEU는 거의 그대로(+0.1), 반복은 줄어듦(17.3→15.1%, 반복이 사라진 문장 196개)
- beam이 번역을 짧게 만듦(13.4→10.9어절, 정답 14.4) → α를 키우면 길이 보정 가능
- beam 8은 BLEU가 오히려 내려감 (큰 beam이 짧고 무난한 문장을 고르는 경향)
- 예시 번역은 여전히 뜻이 틀림. 어떤 문장은 beam에서 반복이 더 심해짐([3] "궤도를 이동하는 궤도를…")
- 결론: 디코딩 방법은 병목이 아님. 병목은 모델이 원문 뜻을 못 배운 것(데이터 양·품질)

### 관찰
- test를 60조각 이하로 걸러도 BLEU가 거의 같음 (1.2→1.3) → 긴 문장·번역 잘림은 주원인이 아님
- test 쌍은 대부분 잘 정렬됨. 일부만 어긋남 (내용 추가, "..."만 있는 쌍, 잘린 문장)
- 번역은 한국어로 자연스럽지만 원문과 뜻이 다름(지어내기), 반복("궤도에 있는 궤도에…"), 드문 단어 틀림("하누카")
- 40 epoch: val loss가 15 epoch 이후 3.70~3.73에서 정체, train loss만 계속 감소 → 데이터 부족이 한계. 25 epoch 더 학습해도 BLEU +0.2 / +0.8
- chrF 14.5: 조사 차이에 너그러운 글자 단위 지표로도 낮음 → 지표 탓이 아니라 번역 품질 자체가 낮음
- ko-mecab BLEU(sacrebleu `tokenize="ko-mecab"`, 한국어 BLEU의 표준)가 9.3: 어절 BLEU 1.5보다 6배 높음 → 어절 단위는 한국어를 크게 과소평가. 그래도 10 미만이라 품질은 낮음. 보고서 대표 점수로 사용
- 측정 메모: 어절·subword BLEU는 직접 구현 함수, chrF·ko-mecab은 sacrebleu. 번역 결과는 집 컴퓨터 `enko_outs_refs.json`에 저장
- 쉬운 예시: "The government announced a new economic policy today." → "정부는 오늘 새로운 경제 정책을 발표했다." (완벽)

### 남은 할 일
- 비교 실험: warmup 없음, Pre-LN, label_smoothing=0, vocab 4000/16000, dropout 0.3, 한→영
- 보고서 작성
