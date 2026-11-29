# CLAUDE.md

## 답변 방식
- 한국어로, 결론 먼저, 단계마다 짧게 설명
- 코드는 주석을 달아서. 노트북은 직접 실행해 확인한 뒤 전달
- 확인한 것과 확인하지 않은 것(추정)을 구분해서 말하기

## 나와 작업 환경
- 가천대 인공지능학과 학생. 딥러닝 과제·공부 중 (ResNet-18, Grad-CAM, U-Net → Transformer → ViT)
- 집 컴퓨터: Windows, RTX 5080, 작업 폴더 C:\Users\Aragorn_II\Desktop\ML
  - 가상환경 .venv (Python 3.12, PyTorch 2.11 cu128, numpy, matplotlib, sentencepiece, sacrebleu[ko])
- 밖에서는 노트북 → VS Code 원격 터널(home-5080)로 집 GPU를 씀. 코드·pip·데이터 다운로드는 전부 집 컴퓨터에서 실행됨
- Claude는 클라우드에서 돌아서 집 컴퓨터 파일을 직접 못 봄. 노트북은 Google Drive(Colab 폴더)로 전달하고, 학습은 사용자가 집에서 돌림
- **이 대화창(Transformer 공부)에서 만드는 노트북은 Colab 형식으로 만든다.** VS Code·로컬 경로로 바꾸는 건 다른 대화창에서 함
  - 대신 데이터 폴더 구조는 아래 저장 규칙과 같게 맞춤 (예: Colab `/content/data/koen` ↔ 로컬 `ML\data\koen`, 체크포인트·결과 파일은 노트북과 같은 폴더)
- 실험 결과 기록: transformer/results.md

## 작업 흐름 (Transformer 공부 때 정한 방식, 다른 공부 대화창도 똑같이)
1. **노트북은 클라우드 대화창이 Colab 형식으로 만든다.** 데이터 폴더 구조는 아래 저장 규칙과 같게 (`/content/data/xxx` ↔ `ML\data\xxx`)
2. **전달 전에 클라우드에서 작은 설정(데이터 일부, 작은 모델, 1 epoch)으로 처음부터 끝까지 실행해 확인**한다. 큰 학습은 클라우드에서 돌리지 않는다 (사용자가 집 GPU로 돌림)
3. **Google Drive Colab 폴더(parentId 1r2CWswIAoPB41yP1CLDRNLnMn4L7a0yk)에 올리고 Colab 링크**를 준다
4. **집 컴퓨터 실행은 "VS Code 원격 터널 설정" 대화창에 넘긴다** (session_01Ca3kQghjxz54SSerhLgCYK, 집 컴퓨터에서 도는 로컬 세션). `send_message`로 보내는 인수인계에 넣을 것:
   - Drive 파일 ID·링크, 넣을 폴더(`ML\코랩 코드`), 같은 폴더에 있어야 하는 파일(체크포인트·json)
   - CFG에서 바꿀 경로(`/content/data/xxx` → `C:/Users/Aragorn_II/Desktop/ML/data/xxx`), 필요한 패키지
   - 실행 순서(작은 설정으로 먼저 → 본 실행), 예상 시간, 클라우드에서 확인한 것/못 한 것
   - 끝나면 사용자에게 알려 줄 결과(epoch 로그, 지표 표)
5. **wandb에 처음부터 기록**한다 (Transformer 땐 빠뜨려서 나중에 모아 올림). 프로젝트 예: transformer-study, ViT는 vit-study
6. 결과 숫자는 저장소의 `<주제>/results.md`에 기록하고 커밋·push (main이 아닌 작업 브랜치)
7. 사용자는 결과를 스크린샷으로 보낸다. 노트북은 Ctrl+S로 저장해 출력(로그)을 남기게 안내. "file is newer" 충돌이 나면 Overwrite/Revert 전에 `<이름>_출력.ipynb`로 Save As

## 발표 자료(PPT) 만들기
- **Artifact의 Slides 타입**으로 만든다 (Artifact `quickstart` intent "slides" → 덱 생성 → `project/deck.json`, `project/deck.css`, `project/slides/<id>.html`). 교수님 발표용, 16:9
- **이전 발표 자료와 같은 형식**: U-Net(https://claude.ai/artifact/7uBXa5E1gZF1uzBYMhfijS), Transformer(https://claude.ai/artifact/9wxF8F2EQpvmKbwRBuuDtq)
  - 표지·마지막은 어두운 배경 #1e1e1e, 본문은 밝은 배경 #fafaf8, 강조 주황 #b23b0e, 두 번째 계열 파랑 #1d4ed8
  - 글꼴: Noto Sans KR(본문), JetBrains Mono(숫자·코드)
  - 제목은 왼쪽 위 56px + 아래 밑줄, 본문은 왼쪽 표/카드 + 오른쪽 설명 2단, 큰 숫자 슬라이드는 160px 주황 숫자
  - Transformer 덱의 `deck.css` 클래스(.t .l .r .full .card .card-acc .hcard .big .tb 등)를 재사용하면 같은 모양이 됨
- **내용은 보고서(`<주제>/report.md`) 기준**. 숫자는 results.md와 맞추고, 확인 안 된 내용은 단정하지 않기 (예: "하드웨어 한계" 대신 실제 확인된 "학습 1회 약 3시간이라 시간·자원 한계")
- 사용자 선호 (Transformer 덱 피드백):
  - 구조도는 **논문 그림과 같은 방향**(아래에서 위로)
  - 실험 슬라이드는 왼쪽 큰 숫자 + 오른쪽 "무엇으로 어떻게 했는지" 표, 예시는 아래에 작게
  - 원인 찾기·시행착오는 2개씩 묶어 **고민 → 바꾼 것 → 결과 → 판단과 다음 의심** 순서로, 고민의 흐름이 보이게
  - 단순 검증 표보다 개념 설명(학습 방법 등)을 선호. 요청 없으면 "다음 단계" 슬라이드는 넣지 않음
  - 슬라이드마다 발표자 노트(한국어 대본)를 넣음. 표지의 날짜 등 모르는 값은 `[발표 날짜]`처럼 남김
- **사용자가 페이지에서 직접 고친 내용을 지키기**: 수정 전에 해당 슬라이드 파일을 `read`로 다시 읽고 그 위에 고친다 (viewer 상태의 edits 숫자가 늘었으면 바뀐 것)
- 그림·표가 있는 슬라이드는 클라우드에서 playwright로 렌더링해 넘침·겹침을 확인한 뒤 전달. SVG 안에 글자(`<text>`)는 쓰지 말고 `<p>`를 위에 올림
- 덱은 비공개로 만들어지므로, 교수님께 보낼 땐 Share 공유 또는 Export(.pptx/PDF)를 안내

## Transformer 공부에서 배운 주의점
- 이 코드(Post-LN 6층)의 **외우기 테스트에서는 bf16·TF32가 fp32보다 훨씬 느리게 배웠지만, 실제 70만 쌍 학습 곡선은 처음 10 epoch 동안 bf16과 fp32가 거의 같았다** (5편 vs 5-2편). 5-2편의 향상은 정밀도보다 학습 길이(10→40 epoch) 효과로 보임. 짧은 테스트 결과를 본 학습에 그대로 일반화하지 말 것
- 큰 학습 전에 **과적합(외우기) 테스트**로 코드가 정상인지 먼저 확인
- 일부 표본만으로 점수를 재면 크게 틀린다 (NLLB 40문장 21.2 vs 전체 13.1)

## 데이터 저장 규칙 (집 컴퓨터, Windows)

- 모든 데이터는 C:\Users\Aragorn_II\Desktop\ML\data 아래에 모음
  - data\MNIST, data\oxford-iiit-pet, data\stanford40
  - data\multi30k: Transformer 2편 (train/val/test.jsonl)
  - data\koen: Transformer 3편·3-1편 (korean-english-park 원문 + SentencePiece 모델 sp_en/sp_ko_8000_all.model, .vocab)
- 노트북은 ML\코랩 코드 에 있고, 체크포인트(.pt)와 결과 파일(json, png)은 노트북과 같은 폴더에 저장됨
  - best_transformer.pt (2편), best_transformer_enko.pt (3편, 3-1편이 불러옴)

## 주의: 코랩 코드를 로컬로 가져올 때
- C:\content 폴더가 있어서, Windows에서는 os.path.isdir("/content")가 True가 됨
  → 코랩인 줄 알고 데이터를 C:\content에 저장하는 문제가 있었음
- 그래서 코랩 판별은 이렇게 씀:
  data_dir = "/content/xxx" if os.path.isdir("/content") and os.name != "nt" else "C:/Users/Aragorn_II/Desktop/ML/data/xxx"
- 경로에 한글이 있으면 SentencePiece가 실패할 수 있음 → 데이터 경로는 ML\data처럼 한글 없는 곳으로
- SentencePiece 모델은 새로 학습하지 말고 3편에서 만든 것을 그대로 써야 함 (조각 번호가 달라지면 체크포인트와 안 맞음)
- C:\content에 예전 복사본이 남아 있지만 지금은 안 씀 (지워도 됨)

## 코드 작성 시 주의
- 모델과 입력은 같은 device로 (예: Sorter(CFG).to(device))
- Jupyter의 %pip 줄 끝에 주석을 달지 않기 (pip에 그대로 넘어가 에러)
- 한국어 BLEU는 sacrebleu tokenize="ko-mecab"을 대표 점수로, chrF를 함께 보고

## Transformer 노트북 (ML\코랩 코드)
1. transformer_all_in_one.ipynb: Attention → Encoder, 장난감 정렬(Sorter), Pre-LN/Post-LN, ViT 연결
2. transformer_2_translation.ipynb: 독→영 (Multi30k), encoder-decoder, d=256, h=8, d_ff=1024, N=3, greedy
3. transformer_3_en2ko.ipynb: 영→한 (korean-parallel-corpora 뉴스), SentencePiece unigram 8000, max_tokens 60
4. transformer_3_1_en2ko_beam.ipynb: 3편 모델을 불러와 greedy vs beam search(beam 4, α=0.6) 비교
5. transformer_4_upper_bound.ipynb: NLLB-600M으로 뉴스 test 상한 재기 (13.1), 정답 품질 분석
6. transformer_4_1_clean_retrain.ipynb: 데이터 정리 후 재학습 (효과 없음, 9.4 → 9.4)
7. transformer_5_opus100.ipynb: OPUS-100 100만 쌍 + 뉴스로 base 모델 학습, FLORES-101 devtest로 평가 (진행 중)
- 보고서: transformer/report.md (가설별 실험 과정), 숫자 기록: transformer/results.md
