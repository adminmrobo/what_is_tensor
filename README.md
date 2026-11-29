**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 텐서 연구실 — 축을 세면 보이는 것

텐서를 "축이 여러 개인 숫자 상자"로 시작해, 분야별 쓰임·연산·분해·학습을 거쳐 격투 게임 특별편까지 **직접 돌려 보며** 배우는 초보자용 해설 시리즈입니다. 박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행합니다.

- **바로 보기 (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/
- 글 · 안상선 ((주)M-Robo 대표) · 2026-11-07 · v1.0 · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 차례

| 장 | 페이지 | 핵심 질문 | 다루는 것 | 대결 |
|---|---|---|---|---|
| 목차 | [index.html](index.html) | — | 시리즈 안내, 배우는 길, 대결 성적표, W01 바로가기 | — |
| 1장 | [텐서란 무엇인가](01_what_is_tensor.html) | 숫자에 축을 하나씩 더하면 무엇을 담을까? | 스칼라·벡터·행렬·3차·4차(큐브의 줄), shape, 슬라이스, 배치 | 펴고 다시 접기 → 초파리 승 |
| 2장 | [좌표판](02_tensor_map.html) | 같은 축 세기가 분야마다 무엇을 담을까? | 차수 × 분야 20칸 좌표판, 피벗, 임베딩·패딩, 공분산, 좌표 변환 | 흑백 vs 컬러 → 주판봇 승 |
| 3장 | [텐서 연산](03_tensor_ops.html) | 어떤 축이 짝지어지고 어떤 축이 사라질까? | 브로드캐스트, y = Ax, 행렬곱과 곱하는 순서, permute·reshape, einsum | 반복문 vs 벡터화 → 주판봇 승 |
| 4장 | [분해와 변화](04_decompose_change.html) | 큰 텐서를 쪼개고 조금씩 바꿀 수 있을까? | 고유벡터, SVD, CP 분해(ALS), 경사하강, 기울기 텐서, 계량 텐서(심화) | 학습률 → 조건부 |
| 특별편 | [박사 vs 조수 텐서 대전](sp_tensor_fight.html) | 한 판의 격투 게임에서 어떤 텐서를 다룰까? | 커맨드 원-핫(특성공학), 다음 기술 예측(딥러닝), 콤보·밸런스(최적화), 빈칸 장면 추천(텐서 완성) | 최종 대전 → 박사 2승 1패 |

## 다음 시리즈
- [뉴런 반응 연구실](https://github.com/adminmrobo/neuron_reaction) — 4장 경사하강에서 이어지는 활성화 함수(01편), 연구실 반응속도 대회(특별편), 역전파(02편, 준비 중). [바로 보기](https://adminmrobo.github.io/neuron_reaction/)

## 페이지에 들어 있는 것
- **시뮬레이션:** 모든 그림과 계산(SVD, CP-ALS, 경사하강, 소프트맥스 회귀, 완전 탐색)을 페이지 안에서 직접 합니다. 데이터는 시드를 고정한 설명용 모형입니다.
- **대결:** 장마다 초파리 연구원(의심하는 쪽)과 주판봇(확신하는 쪽)이 맞붙고, 승패는 페이지가 계산한 숫자로 정합니다. 특별편은 박사와 조수가 선수이고, 초파리 연구원이 심판, 주판봇이 점수판을 맡습니다.
- **학습 도우미:** 용어 말풍선, 확인 퀴즈 46문항, 진행 막대.
- **지식 색인·꾸러미:** 장마다 개념 그래프 검색과, 온톨로지(JSON-LD·Turtle·CSV)와 참고문헌(CSL-JSON·BibTeX·RIS)을 ZIP으로 내려받는 섹션이 있습니다.
- 파일 하나로 동작하며, 외부 요청은 웹 글꼴(Google Fonts)뿐입니다. 브라우저 저장소를 쓰지 않습니다.

## 저장소 구조
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 표지 그림 현황
| 키 | 상태 | 지시문 |
|---|---|---|
| cover_index | 대체 표지 사용 중 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 대체 표지 사용 중 | docs/COVER_01~04_*.md |
| cover_SP | 대체 표지 사용 중 | docs/COVER_sp_tensor_fight.md |

그림을 받으면 각 HTML의 `<!-- lab-cover -->` 블록 안 `data-img` 자리에 WebP(1600×900)로 넣습니다.

## 출처와 참고
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 개념 구성에 참고한 공개 인포그래픽(Sciences KL, Mathematics Learning Page, @eeanimation, matharium 등)은 각 장 바닥글에 적었습니다. 그림은 옮기지 않고 새로 그렸습니다.
- 캐릭터 그림: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 확인이 필요한 서지 항목(쪽수·DOI 등)은 각 장 꾸러미 섹션의 "확인 필요 목록"에 있습니다.

## 인용
안상선 (2026). 텐서 연구실 (1~4장, 특별편), v1.0. https://adminmrobo.github.io/what_is_tensor/

## 라이선스
저자가 정할 예정입니다. 정하기 전에는 개인 학습 목적의 열람만 허용합니다.

---

## 같은 저장소 · 단어 주소 연구실 (W01)

글 · 안상선 ((주)M-Robo 대표)

박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행하는 연구실 해설 대시보드입니다.

![서가 앞의 네 캐릭터](assets/img/sc_w01_hero.webp)

### 페이지

| 번호 | 제목 | 파일 |
|---|---|---|
| W01 | 단어에 주소를 붙이는 법 — 원-핫 인코딩에서 워드 임베딩까지 | [W01_word_embedding.html](W01_word_embedding.html) |

W01은 단어를 숫자로 바꾸는 네 가지 방법을 사다리처럼 올라갑니다.

1. **정수 번호** — 도서관 등록번호. 번호에 뜻 없는 순서가 생긴다.
2. **원-핫 인코딩** — 책마다 체크칸 하나. 모든 단어 쌍의 유사도가 0이고, 단어가 늘면 행렬이 V²으로 커진다.
3. **손으로 정한 좌표** — 성별·지위·나이 세 축. 비슷한 단어가 가깝고 벡터 연산으로 유추가 된다. 새 단어는 좌표 3개만 늘어난다.
4. **문맥에서 배운 좌표** — 동시출현 횟수 → PPMI → SVD. 축을 데이터가 정한다.

대결: 유추 8문제에서 원-핫(초파리) 0.20, 3축 임베딩(주판봇) 1.00.

### 폴더

| 경로 | 내용 |
|---|---|
| `W01_word_embedding.html` | 해설 페이지 (캐릭터 표정은 파일 안에, 장면 그림은 `assets/img/`) |
| `index.html` | 목차 |
| `assets/img/` | 배경·장면 WebP, 썸네일, 공유 미리보기 |
| `assets/img/src/` | 받은 그림 원본 |
| `docs/IMG_W01_word_embedding.md` | 이미지 제작 명세서 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 지식 그래프, 시리즈 등록부 |

온톨로지·서지 꾸러미(JSON-LD·Turtle·CSV·BibTeX·RIS)는 페이지 맨 아래 「꾸러미」에서 ZIP으로 받을 수 있습니다.

### 출처

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

페이지의 좌표·문장·정확도는 설명용 예시값입니다.

### 캐릭터

캐릭터 그림: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (캐릭터 팩 1.3, 주판봇 v2)

### 채워 넣을 것

- 라이선스
- 공개 주소 (GitHub Pages를 켜면 `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="en"></a>

# Tensor Lab — what you see when you count the axes

A beginner-friendly series that starts with tensors as "number boxes with several axes" and works through uses in each field, operations, decomposition, and learning, all the way to the fighting-game special, **by running everything yourself**. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Page | Core question | What it covers | Showdown |
|---|---|---|---|---|
| Index | [index.html](index.en.html) | — | Series guide, how to study, showdown scorecard, shortcut to W01 | — |
| Ch. 1 | [What is a tensor?](01_what_is_tensor.en.html) | What do you get when you add one axis at a time to a number? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold and fold again → Fruit Fly wins |
| Ch. 2 | [Tensor map](02_tensor_map.en.html) | What does the same axis count hold in each field? | A 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs. color → AbaBot wins |
| Ch. 3 | [Tensor operations](03_tensor_ops.en.html) | Which axes get paired, and which ones disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs. vectorization → AbaBot wins |
| Ch. 4 | [Decomposition and change](04_decompose_change.en.html) | Can a large tensor be split apart and changed little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| Special episode | [Doctor vs. Assistant tensor showdown](sp_tensor_fight.en.html) | What tensors show up in a single match of a fighting game? | Command one-hot (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank scene recommendation (tensor completion) | Final showdown → Doctor wins 2–1 |

## Next series
- [Neuron Reaction Lab](https://github.com/adminmrobo/neuron_reaction) — activation functions (episode 01), which follow on from Chapter 4 gradient descent; lab reaction-speed contest (special episode); backpropagation (episode 02, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulations:** every figure and calculation (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) runs directly on the page. The data are illustrative models with fixed seeds.
- **Showdowns:** in each chapter the Fruit Fly Researcher (the skeptic) and AbaBot (the confident one) face off, and the page computes the verdict from the numbers. In the special episode the Doctor and the Assistant are the players, the Fruit Fly Researcher is the referee, and AbaBot keeps score.
- **Learning aids:** term tooltips, 46 check-your-understanding quiz questions, and a progress bar.
- **Knowledge index and bundle:** each chapter has a concept-graph search and a section to download the ontology (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It runs from a single file, and the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository layout
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When an image arrives, place it as WebP (1600×900) in the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Public infographics referenced for concept design (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed at the bottom of each chapter. Figures were not copied; they were redrawn from scratch.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items that need checking (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's bundle section.

## Citation
Ahn, S. (2026). Tensor Lab (Chapters 1–4, special episode), v1.0. https://adminmrobo.github.io/what_is_tensor/index.en.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · Word-address lab (W01)

Written by Ahn Sangsun (CEO, M-Robo Inc.)

A lab commentary dashboard hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

![Four characters in front of a bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | Files |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.en.html) |

W01 climbs a ladder of four ways to turn words into numbers.

1. **Integer ID** — a library accession number. It creates an order among IDs that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and as the vocabulary grows the matrix grows as V².
3. **Hand-set coordinates** — three axes: gender, status, age. Similar words sit close together, and analogies work with vector arithmetic. A new word only needs 3 new coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Showdown: on 8 analogy questions, one-hot (Fruit Fly) scores 0.20, the 3-axis embedding (AbaBot) scores 1.00.

### Folder

| Path | Content |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions inside the files, scene images in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received images |
| `docs/IMG_W01_word_embedding.md` | Image production specification |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

The ontology and bibliography package (JSON-LD, Turtle, CSV, BibTeX, RIS) can be downloaded as a ZIP from "Package" at the bottom of the page.

### Sources

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

The coordinates, sentences, and accuracy figures on this page are illustrative example values.

### Characters

Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack 1.3, AbaBot v2)

### Items to fill in

- License
- Public address (once GitHub Pages is enabled: `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="zh"></a>

# 张量实验室 — 数清楚轴，就能看见东西

这是一个面向初学者的系列讲解，从“带有多个轴的数字盒子”开始，经过各领域用途、运算、分解与学习，最终在格斗游戏特别篇中**亲手运行**。由博士、助手（Haru）、果蝇研究员和算盘宝主持。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/what_is_tensor/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · 2026-11-07 · v1.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 页面 | 核心问题 | 内容 | 对决 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | 系列导览、学习路径、对决成绩单、W01 快捷入口 | — |
| 第 1 章 | [什么是张量](01_what_is_tensor.zh.html) | 给数字增加一个轴，会装下什么？ | 标量·向量·矩阵·3 阶·4 阶（立方体的一条线），形状、切片、批次 | 展开后再折叠 → 果蝇胜 |
| 第 2 章 | [张量地图](02_tensor_map.zh.html) | 同样的轴数在各领域分别装载什么？ | 阶数 × 领域 20 格地图、枢轴、嵌入与填充、协方差、坐标变换 | 黑白 vs 彩色 → 算盘宝胜 |
| 第 3 章 | [张量运算](03_tensor_ops.zh.html) | 哪些轴会配对，哪些轴会消失？ | 广播、y = Ax、矩阵乘法与相乘顺序、permute·reshape、einsum | 循环 vs 向量化 → 算盘宝胜 |
| 第 4 章 | [分解与变化](04_decompose_change.zh.html) | 能否把大张量拆开，并一点点改变它？ | 特征向量、SVD、CP 分解（ALS）、梯度下降、梯度张量、度量张量（进阶） | 学习率 → 有条件 |
| 特别篇 | [博士 vs 助手 张量对决](sp_tensor_fight.zh.html) | 一场格斗游戏中会用到什么样的张量？ | 指令独热（特征工程）、下一招预测（深度学习）、连击与平衡（最优化）、空格场景推荐（张量补全） | 最终对决 → 博士 2 胜 1 负 |

## 下一系列
- [神经元反应实验室](https://github.com/adminmrobo/neuron_reaction) — 从第 4 章梯度下降延伸出的激活函数（第 01 篇）、实验室反应速度大赛（特别篇）、反向传播（第 02 篇，筹备中）。[直接查看](https://adminmrobo.github.io/neuron_reaction/)

## 页面内容
- **模拟：**所有图表与计算（SVD、CP-ALS、梯度下降、softmax 回归、穷举搜索）都在页面内直接进行。数据为固定种子的说明用模型。
- **对决：**每章由果蝇研究员（持怀疑态度的一方）与算盘宝（持确信态度的一方）对决，胜负由页面计算的数字决定。特别篇中博士与助手为选手，果蝇研究员担任裁判，算盘宝担任记分板。
- **学习辅助：**术语气泡、46 道随堂测验、进度条。
- **知识索引与资料包：**每章有概念图检索，以及可下载 ZIP 的本体（JSON-LD·Turtle·CSV）与参考文献（CSL-JSON·BibTeX·RIS）板块。
- 单个文件即可运行，除网页字体（Google Fonts）外不发出外部请求。不使用浏览器存储。

## 仓库结构
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 封面图片现状
| 键 | 状态 | 说明 |
|---|---|---|
| cover_index | 正在使用替代封面 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 正在使用替代封面 | docs/COVER_01~04_*.md |
| cover_SP | 正在使用替代封面 | docs/COVER_sp_tensor_fight.md |

收到图片后，请将其（WebP，1600×900）放入各 HTML 中 `<!-- lab-cover -->` 块内的 `data-img` 位置。

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 构思时参考的公开信息图（Sciences KL、Mathematics Learning Page、@eeanimation、matharium 等）已列在各章页脚。图片未搬用，均为重新绘制。
- 角色画作：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 需要确认的文献条目（页码、DOI 等）列在各章资料包板块的“待确认列表”中。

## 引用
安相善 (2026). 张量实验室（第 1–4 章、特别篇）, v1.0. https://adminmrobo.github.io/what_is_tensor/index.zh.html

## 许可
将由作者另行确定。确定之前，仅允许个人学习用途的阅览。

---

## 同一仓库 · 词语地址 实验室（W01）

作者 · 安相善（M-Robo 公司 CEO）

由博士、助手（Haru）、果蝇研究员和算盘宝主持的实验室讲解仪表板。

![书架前的四个角色](assets/img/sc_w01_hero.webp)

### 页面

| 编号 | 标题 | 文件 |
|---|---|---|
| W01 | 为单词赋予地址 — 从独热编码到词嵌入 | [W01_word_embedding.html](W01_word_embedding.zh.html) |

W01 以阶梯的方式介绍将单词转换为数字的四种方法。

1. **整数编号** — 如图书馆的登记号。编号中会产生没有意义的顺序。
2. **独热编码** — 每本书一个勾选框。任意两个单词的相似度都为 0，且单词增加时矩阵会以 V² 增长。
3. **人工指定坐标** — 性别、地位、年龄三个轴。相近的单词靠近，并可通过向量运算进行类比。新增单词只需增加 3 个坐标。
4. **从上下文学到的坐标** — 共现次数 → PPMI → SVD。轴由数据决定。

对决：8 道类比题中，独热（果蝇）0.20，3 轴嵌入（算盘宝）1.00。

### 文件夹

| 路径 | 内容 |
|---|---|
| `W01_word_embedding.html` | 讲解页面（角色表情在文件内，场景图片在 `assets/img/`） |
| `index.html` | 目录 |
| `assets/img/` | 背景与场景 WebP、缩略图、分享预览 |
| `assets/img/src/` | 收到的图片原件 |
| `docs/IMG_W01_word_embedding.md` | 图片制作规范 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 知识图谱、系列登记簿 |

本体·文献包（JSON-LD、Turtle、CSV、BibTeX、RIS）可在页面底部的「数据包」中以 ZIP 下载。

### 出处

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

页面中的坐标、句子和准确率均为说明用示例值。

### 角色

角色插画：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 1.3，算盘宝 v2）

### 待填写内容

- 许可
- 公开地址（开启 GitHub Pages 后为 `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="ja"></a>

# テンソル研究室 — 軸を数えると見えるもの

A beginner's guide that starts from tensors as "number boxes with several axes" and, through field applications, operations, decomposition, and learning, takes you **hands-on** all the way to the fighting-game special edition. Professor · Assistant (Hal) · Fruit-fly researcher · Abbabot are your guides.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ja.html
- Written by Ahn Sangsun (M-Robo Co., Ltd. CEO) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. If you arrive at a translated URL, it opens as is.
- Append something like `?lang=en` to the URL to open directly in that language.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| 言語 | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | Page | Core question | What it covers | Match |
|---|---|---|---|---|
| Index | [index.html](index.ja.html) | — | Series guide, learning path, match scorecard, W01 link | — |
| 1章 | [What is a tensor](01_what_is_tensor.ja.html) | What do you hold when you add one axis to a number at a time? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold then refold → Fruit fly wins |
| 2章 | [Tensor map](02_tensor_map.ja.html) | What does the same axis count hold in different fields? | 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs color → Abbabot wins |
| 3章 | [Tensor operations](03_tensor_ops.ja.html) | Which axes are paired, and which disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs vectorization → Abbabot wins |
| 4章 | [Decomposition and change](04_decompose_change.ja.html) | Can you split a big tensor and change it little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| 特別編 | [Professor vs Assistant tensor battle](sp_tensor_fight.ja.html) | What tensors show up in one fighting-game match? | One-hot command (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank-scene recommendation (tensor completion) | Final battle → Professor wins 2–1 |

## 次のシリーズ
- [Neuron reaction lab](https://github.com/adminmrobo/neuron_reaction) — continues from Chapter 4's gradient descent with activation functions (Part 1), the lab reaction-speed contest (special edition), and backpropagation (Part 2, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulation:** all figures and computations (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) run directly on the page. Data are illustrative models with fixed seeds.
- **Battles:** each chapter pits the fruit-fly researcher (the skeptic) against Abbabot (the confident one), and the winner is decided by numbers the page computes. The special edition has the professor and assistant as the fighters, with the fruit-fly researcher as referee and Abbabot as scorekeeper.
- **Learning aids:** term tooltips, 46 check-yourself quiz questions, and a progress bar.
- **Knowledge index and kits:** each chapter has a concept-graph search, and a section to download ontologies (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It works from a single file; the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository structure
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When a picture arrives, put it as WebP (1600×900) into the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- The public infographics referenced for the concept outlines (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed in each chapter's footer. The figures were redrawn rather than reproduced.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items needing verification (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's kit section.

## Citation
Ahn Sangsun (2026). Tensor Lab (Ch. 1–4, special edition), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ja.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · word-address lab (W01)

Written by Ahn Sangsun (M-Robo Co., Ltd. CEO)

A lab commentary dashboard hosted by the Professor, Assistant (Hal), the Fruit-fly researcher, and Abbabot.

![Four characters in front of the bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | ファイル |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.ja.html) |

W01 climbs four rungs of a ladder for turning words into numbers.

1. **Integer IDs** — like library accession numbers. The numbering introduces an order that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and the matrix grows as V² as vocabulary grows.
3. **Hand-chosen coordinates** — three axes: gender, status, age. Similar words sit close, and analogies work via vector arithmetic. A new word needs only 3 more coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Battle: on 8 analogy problems, one-hot (fruit fly) scores 0.20, the 3-axis embedding (Abbabot) scores 1.00.

### Folder

| Path | 内容 |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions are in the file, scene pictures in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received pictures |
| `docs/IMG_W01_word_embedding.md` | Image production spec |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

オントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・BibTeX・RIS）は、ページ最下部の「パッケージ」からZIPでダウンロードできます。

### 出典

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

ページ内の座標・文・正解率は説明用の例示値です。

### キャラクター

キャラクター画像: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック1.3、アバボットv2）

### 記入欄

- License
- 公開URL（GitHub Pagesを有効にすると `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="uz"></a>

# Tensor laboratoriyasi — o‘qlarni sanasak ko‘rinadigan narsalar

Tenzorni «bir necha oʻqli raqamlar qutisi» sifatida boshlab, sohalar boʻyicha qoʻllanilishi, amallar, dekompozitsiya va oʻqitishdan oʻtib, jang oʻyini maxsus sonigacha **oʻzingiz ishga tushirib koʻrib** oʻrganadigan boshlovchilar uchun tushuntirish turkumi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradi.

- **To‘g‘ridan-to‘g‘ri ochish (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-07 · v1.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Sahifa | Asosiy savol | Nimalar ko‘rib chiqiladi | Jang |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | Seriya haqida, o‘rganish yo‘li, jang hisobi, W01 havolasi | — |
| 1-bob | [Tensor nima](01_what_is_tensor.uz.html) | Sonlarga bitta-bitta o‘q qo‘shsak nimani saqlaymiz? | Skalyar, vektor, matritsa, 3 o‘lchovli, 4 o‘lchovli (kubning qatori), shakl, kesim, partiya | Ochish va qayta yopish → Meva pashshasi g‘alaba |
| 2-bob | [Tensor xaritasi](02_tensor_map.uz.html) | Bir xil o‘q soni sohalarda nimani saqlaydi? | O‘q soni × soha 20 katakli xarita, asosiy o‘q, joylashtirish va to‘ldirish, kovariatsiya, koordinata o‘zgarishi | Qora-oq va rangli → AbaBot g‘alaba |
| 3-bob | [Tensor amallari](03_tensor_ops.uz.html) | Qaysi o‘qlar juftlashadi, qaysilari yo‘qoladi? | Broadcast, y = Ax, matritsa ko‘paytmasi va tartibi, permute va reshape, einsum | Sikl va vektorlashtirish → AbaBot g‘alaba |
| 4-bob | [Dekompozitsiya va o‘zgarish](04_decompose_change.uz.html) | Katta tensorni bo‘lakka ajratib asta-sekin o‘zgartirish mumkinmi? | Xos vektorlar, SVD, CP dekompozitsiyasi (ALS), gradient tushish, gradient tensori, metrik tensor (chuqur) | O‘rganish tezligi → shartli |
| Maxsus qism | [Doktor vs Yordamchi tensor jangi](sp_tensor_fight.uz.html) | Bitta jang o‘yinida qanday tensorlar ishlatiladi? | Buyruq one-hot (xususiyat muhandisligi), keyingi harakatni bashorat (chuqur o‘rganish), kombo va balans (optimallashtirish), bo‘sh sahna tavsiyasi (tensor to‘ldirish) | Yakuniy jang → Doktor 2 g‘alaba 1 mag‘lubiyat |

## Keyingi seriya
- [Neyron reaksiya laboratoriyasi](https://github.com/adminmrobo/neuron_reaction) — 4-bob gradient tushishidan keyin faollashtirish funksiyasi (1-qism), laboratoriya reaksiya tezligi musobaqasi (maxsus qism), orqaga tarqalish (2-qism, tayyorlanmoqda). [Ochish](https://adminmrobo.github.io/neuron_reaction/)

## Sahifada nima bor
- **Simulyatsiya:** barcha rasmlar va hisoblar (SVD, CP-ALS, gradient tushish, softmax regressiya, to‘liq qidiruv) sahifa ichida bajariladi. Ma’lumotlar urug‘i belgilangan tushuntirish modeli.
- **Jang:** har bobda Meva pashshasi tadqiqotchisi (shubhalanuvchi) va AbaBot (ishonchli) to‘qnashadi, g‘olib sahifa hisoblagan raqamlar bilan aniqlanadi. Maxsus qismda Doktor va Yordamchi o‘yinchi, Meva pashshasi tadqiqotchisi hakam, AbaBot hisob taxtasi.
- **O‘rganish yordamchisi:** atamalar uchun izohlar, 46 ta savoldan iborat tekshiruv, progress paneli.
- **Bilimlar indeksi va to‘plam:** har bobda tushunchalar grafi bo‘yicha qidiruv va ontologiya (JSON-LD·Turtle·CSV) hamda adabiyotlar (CSL-JSON·BibTeX·RIS) ZIP ko‘rinishida yuklab olinadigan bo‘lim bor.
- Bitta fayl bilan ishlaydi, tashqi so‘rovlar faqat veb shriftlar (Google Fonts). Brauzer xotirasidan foydalanmaydi.

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Muqova rasmlari holati
| Kalit | Holat | Ko‘rsatma |
|---|---|---|
| cover_index | Almashtirish muqovasi ishlatilmoqda | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Almashtirish muqovasi ishlatilmoqda | docs/COVER_01~04_*.md |
| cover_SP | Almashtirish muqovasi ishlatilmoqda | docs/COVER_sp_tensor_fight.md |

Rasm kelganda, har bir HTML dagi `<!-- lab-cover -->` bloki ichidagi `data-img` joyiga WebP (1600×900) sifatida joylang.

## Manbalar va adabiyotlar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Tushunchalar tuzilishida foydalanilgan ochiq infografikalar (Sciences KL, Mathematics Learning Page, @eeanimation, matharium va boshqalar) har bobning pastki qismida ko‘rsatilgan. Rasmlar ko‘chirilmagan, qaytadan chizilgan.
- Belgi rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Tekshirish kerak bo‘lgan adabiyot yozuvlari (sahifa, DOI va boshqalar) har bob to‘plam bo‘limidagi “Tekshirish ro‘yxati”da.

## Iqtibos
Ahn Sangsun (2026). Tensor laboratoriyasi (1–4-boblar, maxsus qism), v1.0. https://adminmrobo.github.io/what_is_tensor/index.uz.html

## Litsenziya
Muallif belgilaydi. Belgilanmaguncha faqat shaxsiy o‘rganish uchun ko‘rishga ruxsat.

---

## Bir repozitoriy · so‘z manzili laboratoriyasi (W01)

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradigan laboratoriya tushuntirish paneli.

![Kitob javonidagi to‘rt belgi](assets/img/sc_w01_hero.webp)

### Sahifa

| Raqam | Sarlavha | Fayllar |
|---|---|---|
| W01 | So‘zga manzil berish — one-hot kodlashdan so‘z embeddingigacha | [W01_word_embedding.html](W01_word_embedding.uz.html) |

W01 so‘zlarni sonlarga aylantirishning to‘rt usulini zina kabi ko‘taradi.

1. **Butun son** — kutubxona ro‘yxat raqami. Raqamning ma’nosi yo‘q tartib paydo bo‘ladi.
2. **One-hot kodlash** — har kitobga bitta katak. Barcha so‘z juftlari orasida o‘xshashlik 0, so‘zlar ko‘paysa matritsa V² bo‘lib o‘sadi.
3. **Qo‘lda belgilangan koordinatalar** — jins, maqom, yosh uchta o‘q. O‘xshash so‘zlar yaqin, vektor amallari bilan analogiya qilinadi. Yangi so‘z uchun atigi 3 ta koordinata qo‘shiladi.
4. **Kontekstdan o‘rganilgan koordinatalar** — birga uchrash soni → PPMI → SVD. O‘qlarni ma’lumot belgilaydi.

Jang: 8 ta analogiya masalasida one-hot (Meva pashshasi) 0.20, 3 o‘lchovli embedding (AbaBot) 1.00.

### Papka

| Yo‘l | Mazmun |
|---|---|
| `W01_word_embedding.html` | Tushuntirish sahifalari (belgi ifodalari fayl ichida, sahna rasmlari `assets/img/` da) |
| `index.html` | Mundarija |
| `assets/img/` | Fon va sahna WebP, kichik rasmlar, ulashish oldindan ko‘rinishi |
| `assets/img/src/` | Olingan rasm asllari |
| `docs/IMG_W01_word_embedding.md` | Tasvir ishlab chiqarish texnik topshirig‘i |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Bilim grafi, seriya ro‘yxati |

Ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, BibTeX, RIS) sahifaning eng pastidagi «Toʻplam» boʻlimidan ZIP shaklida yuklab olinishi mumkin.

### Manba

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Sahifadagi koordinatalar, gaplar va aniqlik qiymatlari tushuntirish uchun misol qiymatlar hisoblanadi.

### Belgi

Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami 1.3, AbaBot v2)

### Toʻldirilishi kerak

- Litsenziya
- Ochiq manzil (GitHub Pages yoqilganda `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ru"></a>

# Лаборатория тензоров — что видно, когда считаешь оси

Вводная серия для начинающих о тензорах: начинаем с «ящика с числами, у которого несколько осей», идём через применения в разных областях, операции, разложение и обучение и доходим до спецвыпуска про файтинг — **с живыми расчётами**. Ведущие: Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · 2026-11-07 · v1.0 · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в оригинале на корейском и в 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроет перевод на этом языке. Если вы зашли по адресу перевода, он откроется без перенаправления.
- Добавьте в конце адреса, например, `?lang=en`, чтобы сразу открыть на этом языке.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание

| Глава | Страница | Ключевой вопрос | Что рассматривается | Поединок |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | Введение в серию, путь обучения, таблица поединков, ссылка на W01 | — |
| Глава 1 | [Что такое тензор](01_what_is_tensor.ru.html) | Что будет, если добавить к числу ещё одну ось? | Скаляр, вектор, матрица, тензор 3-го и 4-го порядка (строка кубика), форма, срезы, батчи | Раскрыть и свернуть обратно → Победа дрозофилы |
| Глава 2 | [Карта тензоров](02_tensor_map.ru.html) | Что означает одна и та же ось в разных областях? | Карта 20 клеток: порядок × область, опорные точки, эмбеддинги и паддинг, ковариация, преобразование координат | Чёрно-белое или цветное → Победил АбаБот |
| Глава 3 | [Операции с тензорами](03_tensor_ops.ru.html) | Какие оси спариваются, а какие исчезают? | Broadcasting, y = Ax, матричное умножение и порядок умножения, permute и reshape, einsum | Цикл или векторизация → Победил АбаБот |
| Глава 4 | [Разложение и изменение](04_decompose_change.ru.html) | Можно ли разбить большой тензор на части и менять его понемногу? | Собственные векторы, SVD, CP-разложение (ALS), градиентный спуск, тензор градиента, метрический тензор (углублённо) | Скорость обучения → условно |
| Спецвыпуск | [Тензорный поединок Доктор против ассистента](sp_tensor_fight.ru.html) | Какой тензор используется в одном поединке файтинга? | One-hot команды (конструирование признаков), предсказание следующего приёма (глубокое обучение), комбо и баланс (оптимизация), рекомендация пустых сцен (заполнение тензора) | Финальный поединок → Доктор 2 : 1 |

## Следующая серия
- [Лаборатория нейронных реакций](https://github.com/adminmrobo/neuron_reaction) — продолжение градиентного спуска из главы 4: функции активации (ч. 1), спецвыпуск про соревнование по скорости реакции в лаборатории, обратное распространение ошибки (ч. 2, готовится). [Открыть](https://adminmrobo.github.io/neuron_reaction/)

## Что есть на странице
- **Симуляция:** все графики и вычисления (SVD, CP-ALS, градиентный спуск, softmax-регрессия, полный перебор) выполняются прямо на странице. Данные — иллюстративные модели с фиксированным seed.
- **Поединки:** в каждой главе Исследователь-дрозофила (сомневающийся) и АбаБот (уверенный) сражаются, а победителя определяют числа, которые вычисляет страница. В спецвыпуске бойцы — Доктор и ассистент, судья — Исследователь-дрозофила, табло — АбаБот.
- **Помощник в обучении:** всплывающие подсказки с терминами, 46 вопросов для проверки, индикатор прогресса.
- **Индекс знаний и пакет:** в каждой главе есть поиск по графу понятий и раздел, где можно скачать онтологию (JSON-LD, Turtle, CSV) и библиографию (CSL-JSON, BibTeX, RIS) в ZIP.
- Работает из одного файла; внешние запросы — только веб-шрифты (Google Fonts). Хранилище браузера не используется.

## Структура репозитория
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Статус обложек
| Ключ | Статус | Инструкция |
|---|---|---|
| cover_index | Используется запасная обложка | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Используется запасная обложка | docs/COVER_01~04_*.md |
| cover_SP | Используется запасная обложка | docs/COVER_sp_tensor_fight.md |

Когда картинка будет получена, вставьте её в WebP (1600×900) в место `data-img` внутри блока `<!-- lab-cover -->` каждого HTML.

## Источники и ссылки
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Открытые инфографики, на которые опирались при составлении понятий (Sciences KL, Mathematics Learning Page, @eeanimation, matharium и др.), указаны внизу каждой главы. Картинки не перенесены, нарисованы заново.
- Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Библиографические записи, требующие проверки (страницы, DOI и т. п.), перечислены в разделе «Список для проверки» пакета каждой главы.

## Цитирование
Ан Сансон (2026). Лаборатория тензоров (главы 1–4, спецвыпуск), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ru.html

## Лицензия
Будет определена автором. До тех пор разрешён только просмотр для личного обучения.

---

## Тот же репозиторий · лаборатория адресов слов (W01)

Текст · Ан Сансон (генеральный директор M-Robo)

Панель исследовательских разборов, которую ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

![Четыре персонажа у полки](assets/img/sc_w01_hero.webp)

### Страница

| Номер | Название | Файлы |
|---|---|---|
| W01 | Присваиваем адреса словам — от one-hot кодирования до векторов слов | [W01_word_embedding.html](W01_word_embedding.ru.html) |

W01 идёт по лестнице из четырёх способов превратить слова в числа.

1. **Целочисленный номер** — регистрационный номер в библиотеке. У номеров появляется порядок, которого нет по смыслу.
2. **One-hot кодирование** — у каждой книги свой чекбокс. Схожесть любой пары слов равна 0, а при росте словаря матрица разрастается до V².
3. **Вручную заданные координаты** — три оси: пол, статус, возраст. Похожие слова оказываются рядом, и через векторные операции можно делать аналогии. Новое слово добавляет лишь 3 координаты.
4. **Координаты, выученные из контекста** — счёт совместной встречаемости → PPMI → SVD. Оси задаёт сами данные.

Поединок: на 8 задачах аналогии one-hot (дрозофила) — 0.20, 3-осевой эмбеддинг (АбаБот) — 1.00.

### Папка

| Путь | Содержание |
|---|---|
| `W01_word_embedding.html` | Страницы разборов (выражения персонажей — внутри файла, картинки сцен — в `assets/img/`) |
| `index.html` | Оглавление |
| `assets/img/` | Фоны и сцены в WebP, миниатюры, предпросмотр для шаринга |
| `assets/img/src/` | Исходные полученные картинки |
| `docs/IMG_W01_word_embedding.md` | Спецификация для создания изображений |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Граф знаний, реестр серий |

Пакет онтологии и библиографии (JSON-LD, Turtle, CSV, BibTeX, RIS) можно скачать архивом ZIP в разделе «Пакет» внизу страницы.

### Источник

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Координаты, формулировки и точность на странице — примерные значения для пояснения.

### Персонаж

Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей 1.3, АбаБот v2)

### Что нужно заполнить

- Лицензия
- Публичный адрес (после включения GitHub Pages — `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="vi"></a>

# Phòng nghiên cứu tensor — đếm trục để thấy

Loạt bài hướng dẫn cho người mới, bắt đầu từ "hộp số có nhiều trục", qua các lĩnh vực ứng dụng, phép tính, phân rã và học, đến phần đặc biệt về game đối kháng — **vừa xem vừa tự chạy thử**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

- **Xem ngay (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 2026-11-07 · v1.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc banner 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Trang | Câu hỏi chính | Nội dung | Đối đầu |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | Hướng dẫn loạt bài, lộ trình học, bảng điểm đối đầu, đường tắt W01 | — |
| Chương 1 | [Tensor là gì](01_what_is_tensor.vi.html) | Thêm một trục vào con số thì sẽ chứa gì? | Vô hướng·vector·ma trận·tensor 3 chiều·4 chiều (dãy khối), shape, lát cắt, batch | Mở ra rồi gấp lại → Ruồi giấm thắng |
| Chương 2 | [Bản đồ tensor](02_tensor_map.vi.html) | Cùng số trục thì mỗi lĩnh vực chứa gì? | Bản đồ 20 ô bậc × lĩnh vực, pivot, embedding·padding, hiệp phương sai, biến đổi tọa độ | Đen trắng vs màu → AbaBot thắng |
| Chương 3 | [Phép toán tensor](03_tensor_ops.vi.html) | Trục nào được ghép cặp và trục nào biến mất? | Broadcast, y = Ax, nhân ma trận và thứ tự nhân, permute·reshape, einsum | Vòng lặp vs vector hóa → AbaBot thắng |
| Chương 4 | [Phân rã và thay đổi](04_decompose_change.vi.html) | Có thể chia nhỏ tensor lớn và thay đổi dần không? | Vector riêng, SVD, phân rã CP (ALS), hạ gradient, tensor gradient, tensor metric (nâng cao) | Tốc độ học → có điều kiện |
| Phần đặc biệt | [Tiến sĩ vs Trợ lý — trận đấu tensor](sp_tensor_fight.vi.html) | Trong một trận game đối kháng sẽ xử lý tensor nào? | Lệnh one-hot (kỹ thuật đặc trưng), dự đoán kỹ thuật tiếp theo (học sâu), combo·cân bằng (tối ưu), gợi ý cảnh trống (hoàn thiện tensor) | Trận chung kết → Tiến sĩ thắng 2–1 |

## Loạt bài tiếp theo
- [Phòng nghiên cứu phản xạ nơ-ron](https://github.com/adminmrobo/neuron_reaction) — hàm kích hoạt (tập 01) tiếp nối hạ gradient ở chương 4, phần đặc biệt thi phản xạ, lan truyền ngược (tập 02, sắp ra). [Xem ngay](https://adminmrobo.github.io/neuron_reaction/)

## Những gì có trong trang
- **Mô phỏng:** Mọi hình và phép tính (SVD, CP-ALS, hạ gradient, hồi quy softmax, vét cạn) đều được chạy ngay trên trang. Dữ liệu là mô hình minh họa với hạt giống cố định.
- **Đối đầu:** Mỗi chương, Nhà nghiên cứu Ruồi giấm (bên hoài nghi) và AbaBot (bên tự tin) đối đầu, kết quả do trang tính bằng con số. Phần đặc biệt có Tiến sĩ và Trợ lý làm tuyển thủ, Nhà nghiên cứu Ruồi giấm làm trọng tài, AbaBot làm bảng điểm.
- **Trợ giúp học:** Bong bóng giải thích thuật ngữ, 46 câu hỏi kiểm tra, thanh tiến độ.
- **Chỉ mục tri thức·gói tải:** Mỗi chương có tìm kiếm trong đồ thị khái niệm, và mục tải về ZIP gồm ontology (JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).
- Chạy bằng một tệp duy nhất, ngoài ra chỉ tải phông web (Google Fonts). Không dùng bộ nhớ trình duyệt.

## Cấu trúc kho
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Tình trạng ảnh bìa
| Khóa | Trạng thái | Hướng dẫn |
|---|---|---|
| cover_index | Đang dùng ảnh bìa thay thế | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Đang dùng ảnh bìa thay thế | docs/COVER_01~04_*.md |
| cover_SP | Đang dùng ảnh bìa thay thế | docs/COVER_sp_tensor_fight.md |

Khi có ảnh, đặt WebP (1600×900) vào ô `data-img` trong khối `<!-- lab-cover -->` của từng HTML.

## Nguồn và tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Các infographic công khai tham khảo khi xây dựng khái niệm (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, v.v.) được ghi ở chân trang từng chương. Hình không sao chép mà vẽ lại mới.
- Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Các mục thư mục cần kiểm tra (số trang, DOI, v.v.) có trong "Danh sách cần kiểm tra" ở phần gói của từng chương.

## Trích dẫn
Ahn Sangsun (2026). Phòng nghiên cứu tensor (chương 1–4, phần đặc biệt), v1.0. https://adminmrobo.github.io/what_is_tensor/index.vi.html

## Giấy phép
Tác giả sẽ quyết định. Cho đến lúc đó chỉ cho phép xem với mục đích học tập cá nhân.

---

## Cùng kho · Phòng nghiên cứu địa chỉ từ (W01)

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Bảng điều khiển giải thích của phòng nghiên cứu do Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

![Bốn nhân vật trước kệ sách](assets/img/sc_w01_hero.webp)

### Trang

| Số | Tiêu đề | Tệp |
|---|---|---|
| W01 | Gắn địa chỉ cho từ — từ one-hot đến word embedding | [W01_word_embedding.html](W01_word_embedding.vi.html) |

W01 leo qua bốn bậc để biến từ thành số.

1. **Số thứ tự** — như số đăng ký thư viện. Thứ tự không có ý nghĩa.
2. **One-hot** — mỗi sách một ô đánh dấu. Độ tương đồng mọi cặp từ bằng 0, và khi số từ tăng ma trận lớn lên V².
3. **Tọa độ đặt bằng tay** — ba trục giới tính·địa vị·tuổi. Từ gần nhau thì gần nhau, và phép toán vector cho phép suy luận. Từ mới chỉ thêm 3 tọa độ.
4. **Tọa độ học từ ngữ cảnh** — số lần đồng xuất hiện → PPMI → SVD. Trục do dữ liệu quyết định.

Đối đầu: trong 8 bài suy luận, one-hot (Ruồi giấm) 0,20, embedding 3 trục (AbaBot) 1,00.

### Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `W01_word_embedding.html` | Trang giải thích (biểu cảm nhân vật nằm trong tệp, ảnh cảnh trong `assets/img/`) |
| `index.html` | Mục lục |
| `assets/img/` | Ảnh nền·cảnh WebP, ảnh thu nhỏ, ảnh xem trước khi chia sẻ |
| `assets/img/src/` | Ảnh gốc đã nhận |
| `docs/IMG_W01_word_embedding.md` | Bản đặc tả tạo ảnh |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Đồ thị tri thức, danh mục loạt bài |

Gói bản thể học · thư mục (JSON-LD, Turtle, CSV, BibTeX, RIS) có thể tải về dưới dạng ZIP trong mục "Gói" ở cuối trang.

### Nguồn

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Tọa độ, câu chữ và độ chính xác trên trang chỉ là giá trị ví dụ minh họa.

### Nhân vật

Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật 1.3, AbaBot v2)

### Cần điền vào

- Giấy phép
- Địa chỉ công khai (khi bật GitHub Pages là `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Tensor Lab — what you see when you count the axes

A beginner-friendly series that starts with tensors as "number boxes with several axes" and works through uses in each field, operations, decomposition, and learning, all the way to the fighting-game special, **by running everything yourself**. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Page | Core question | What it covers | Showdown |
|---|---|---|---|---|
| Index | [index.html](index.en.html) | — | Series guide, how to study, showdown scorecard, shortcut to W01 | — |
| Ch. 1 | [What is a tensor?](01_what_is_tensor.en.html) | What do you get when you add one axis at a time to a number? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold and fold again → Fruit Fly wins |
| Ch. 2 | [Tensor map](02_tensor_map.en.html) | What does the same axis count hold in each field? | A 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs. color → AbaBot wins |
| Ch. 3 | [Tensor operations](03_tensor_ops.en.html) | Which axes get paired, and which ones disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs. vectorization → AbaBot wins |
| Ch. 4 | [Decomposition and change](04_decompose_change.en.html) | Can a large tensor be split apart and changed little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| Special episode | [Doctor vs. Assistant tensor showdown](sp_tensor_fight.en.html) | What tensors show up in a single match of a fighting game? | Command one-hot (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank scene recommendation (tensor completion) | Final showdown → Doctor wins 2–1 |

## Next series
- [Neuron Reaction Lab](https://github.com/adminmrobo/neuron_reaction) — activation functions (episode 01), which follow on from Chapter 4 gradient descent; lab reaction-speed contest (special episode); backpropagation (episode 02, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulations:** every figure and calculation (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) runs directly on the page. The data are illustrative models with fixed seeds.
- **Showdowns:** in each chapter the Fruit Fly Researcher (the skeptic) and AbaBot (the confident one) face off, and the page computes the verdict from the numbers. In the special episode the Doctor and the Assistant are the players, the Fruit Fly Researcher is the referee, and AbaBot keeps score.
- **Learning aids:** term tooltips, 46 check-your-understanding quiz questions, and a progress bar.
- **Knowledge index and bundle:** each chapter has a concept-graph search and a section to download the ontology (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It runs from a single file, and the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository layout
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When an image arrives, place it as WebP (1600×900) in the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Public infographics referenced for concept design (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed at the bottom of each chapter. Figures were not copied; they were redrawn from scratch.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items that need checking (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's bundle section.

## Citation
Ahn, S. (2026). Tensor Lab (Chapters 1–4, special episode), v1.0. https://adminmrobo.github.io/what_is_tensor/index.en.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · Word-address lab (W01)

Written by Ahn Sangsun (CEO, M-Robo Inc.)

A lab commentary dashboard hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

![Four characters in front of a bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | Files |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.en.html) |

W01 climbs a ladder of four ways to turn words into numbers.

1. **Integer ID** — a library accession number. It creates an order among IDs that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and as the vocabulary grows the matrix grows as V².
3. **Hand-set coordinates** — three axes: gender, status, age. Similar words sit close together, and analogies work with vector arithmetic. A new word only needs 3 new coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Showdown: on 8 analogy questions, one-hot (Fruit Fly) scores 0.20, the 3-axis embedding (AbaBot) scores 1.00.

### Folder

| Path | Content |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions inside the files, scene images in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received images |
| `docs/IMG_W01_word_embedding.md` | Image production specification |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

The ontology and bibliography package (JSON-LD, Turtle, CSV, BibTeX, RIS) can be downloaded as a ZIP from "Package" at the bottom of the page.

### Sources

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

The coordinates, sentences, and accuracy figures on this page are illustrative example values.

### Characters

Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack 1.3, AbaBot v2)

### Items to fill in

- License
- Public address (once GitHub Pages is enabled: `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="en"></a>

# Tensor Lab — what you see when you count the axes

A beginner-friendly series that starts with tensors as "number boxes with several axes" and works through uses in each field, operations, decomposition, and learning, all the way to the fighting-game special, **by running everything yourself**. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Page | Core question | What it covers | Showdown |
|---|---|---|---|---|
| Index | [index.html](index.en.html) | — | Series guide, how to study, showdown scorecard, shortcut to W01 | — |
| Ch. 1 | [What is a tensor?](01_what_is_tensor.en.html) | What do you get when you add one axis at a time to a number? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold and fold again → Fruit Fly wins |
| Ch. 2 | [Tensor map](02_tensor_map.en.html) | What does the same axis count hold in each field? | A 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs. color → AbaBot wins |
| Ch. 3 | [Tensor operations](03_tensor_ops.en.html) | Which axes get paired, and which ones disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs. vectorization → AbaBot wins |
| Ch. 4 | [Decomposition and change](04_decompose_change.en.html) | Can a large tensor be split apart and changed little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| Special episode | [Doctor vs. Assistant tensor showdown](sp_tensor_fight.en.html) | What tensors show up in a single match of a fighting game? | Command one-hot (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank scene recommendation (tensor completion) | Final showdown → Doctor wins 2–1 |

## Next series
- [Neuron Reaction Lab](https://github.com/adminmrobo/neuron_reaction) — activation functions (episode 01), which follow on from Chapter 4 gradient descent; lab reaction-speed contest (special episode); backpropagation (episode 02, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulations:** every figure and calculation (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) runs directly on the page. The data are illustrative models with fixed seeds.
- **Showdowns:** in each chapter the Fruit Fly Researcher (the skeptic) and AbaBot (the confident one) face off, and the page computes the verdict from the numbers. In the special episode the Doctor and the Assistant are the players, the Fruit Fly Researcher is the referee, and AbaBot keeps score.
- **Learning aids:** term tooltips, 46 check-your-understanding quiz questions, and a progress bar.
- **Knowledge index and bundle:** each chapter has a concept-graph search and a section to download the ontology (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It runs from a single file, and the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository layout
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When an image arrives, place it as WebP (1600×900) in the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Public infographics referenced for concept design (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed at the bottom of each chapter. Figures were not copied; they were redrawn from scratch.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items that need checking (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's bundle section.

## Citation
Ahn, S. (2026). Tensor Lab (Chapters 1–4, special episode), v1.0. https://adminmrobo.github.io/what_is_tensor/index.en.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · Word-address lab (W01)

Written by Ahn Sangsun (CEO, M-Robo Inc.)

A lab commentary dashboard hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

![Four characters in front of a bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | Files |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.en.html) |

W01 climbs a ladder of four ways to turn words into numbers.

1. **Integer ID** — a library accession number. It creates an order among IDs that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and as the vocabulary grows the matrix grows as V².
3. **Hand-set coordinates** — three axes: gender, status, age. Similar words sit close together, and analogies work with vector arithmetic. A new word only needs 3 new coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Showdown: on 8 analogy questions, one-hot (Fruit Fly) scores 0.20, the 3-axis embedding (AbaBot) scores 1.00.

### Folder

| Path | Content |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions inside the files, scene images in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received images |
| `docs/IMG_W01_word_embedding.md` | Image production specification |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

The ontology and bibliography package (JSON-LD, Turtle, CSV, BibTeX, RIS) can be downloaded as a ZIP from "Package" at the bottom of the page.

### Sources

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

The coordinates, sentences, and accuracy figures on this page are illustrative example values.

### Characters

Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack 1.3, AbaBot v2)

### Items to fill in

- License
- Public address (once GitHub Pages is enabled: `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="zh"></a>

# 张量实验室 — 数清楚轴，就能看见东西

这是一个面向初学者的系列讲解，从“带有多个轴的数字盒子”开始，经过各领域用途、运算、分解与学习，最终在格斗游戏特别篇中**亲手运行**。由博士、助手（Haru）、果蝇研究员和算盘宝主持。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/what_is_tensor/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · 2026-11-07 · v1.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 页面 | 核心问题 | 内容 | 对决 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | 系列导览、学习路径、对决成绩单、W01 快捷入口 | — |
| 第 1 章 | [什么是张量](01_what_is_tensor.zh.html) | 给数字增加一个轴，会装下什么？ | 标量·向量·矩阵·3 阶·4 阶（立方体的一条线），形状、切片、批次 | 展开后再折叠 → 果蝇胜 |
| 第 2 章 | [张量地图](02_tensor_map.zh.html) | 同样的轴数在各领域分别装载什么？ | 阶数 × 领域 20 格地图、枢轴、嵌入与填充、协方差、坐标变换 | 黑白 vs 彩色 → 算盘宝胜 |
| 第 3 章 | [张量运算](03_tensor_ops.zh.html) | 哪些轴会配对，哪些轴会消失？ | 广播、y = Ax、矩阵乘法与相乘顺序、permute·reshape、einsum | 循环 vs 向量化 → 算盘宝胜 |
| 第 4 章 | [分解与变化](04_decompose_change.zh.html) | 能否把大张量拆开，并一点点改变它？ | 特征向量、SVD、CP 分解（ALS）、梯度下降、梯度张量、度量张量（进阶） | 学习率 → 有条件 |
| 特别篇 | [博士 vs 助手 张量对决](sp_tensor_fight.zh.html) | 一场格斗游戏中会用到什么样的张量？ | 指令独热（特征工程）、下一招预测（深度学习）、连击与平衡（最优化）、空格场景推荐（张量补全） | 最终对决 → 博士 2 胜 1 负 |

## 下一系列
- [神经元反应实验室](https://github.com/adminmrobo/neuron_reaction) — 从第 4 章梯度下降延伸出的激活函数（第 01 篇）、实验室反应速度大赛（特别篇）、反向传播（第 02 篇，筹备中）。[直接查看](https://adminmrobo.github.io/neuron_reaction/)

## 页面内容
- **模拟：**所有图表与计算（SVD、CP-ALS、梯度下降、softmax 回归、穷举搜索）都在页面内直接进行。数据为固定种子的说明用模型。
- **对决：**每章由果蝇研究员（持怀疑态度的一方）与算盘宝（持确信态度的一方）对决，胜负由页面计算的数字决定。特别篇中博士与助手为选手，果蝇研究员担任裁判，算盘宝担任记分板。
- **学习辅助：**术语气泡、46 道随堂测验、进度条。
- **知识索引与资料包：**每章有概念图检索，以及可下载 ZIP 的本体（JSON-LD·Turtle·CSV）与参考文献（CSL-JSON·BibTeX·RIS）板块。
- 单个文件即可运行，除网页字体（Google Fonts）外不发出外部请求。不使用浏览器存储。

## 仓库结构
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 封面图片现状
| 键 | 状态 | 说明 |
|---|---|---|
| cover_index | 正在使用替代封面 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 正在使用替代封面 | docs/COVER_01~04_*.md |
| cover_SP | 正在使用替代封面 | docs/COVER_sp_tensor_fight.md |

收到图片后，请将其（WebP，1600×900）放入各 HTML 中 `<!-- lab-cover -->` 块内的 `data-img` 位置。

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 构思时参考的公开信息图（Sciences KL、Mathematics Learning Page、@eeanimation、matharium 等）已列在各章页脚。图片未搬用，均为重新绘制。
- 角色画作：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 需要确认的文献条目（页码、DOI 等）列在各章资料包板块的“待确认列表”中。

## 引用
安相善 (2026). 张量实验室（第 1–4 章、特别篇）, v1.0. https://adminmrobo.github.io/what_is_tensor/index.zh.html

## 许可
将由作者另行确定。确定之前，仅允许个人学习用途的阅览。

---

## 同一仓库 · 词语地址 实验室（W01）

作者 · 安相善（M-Robo 公司 CEO）

由博士、助手（Haru）、果蝇研究员和算盘宝主持的实验室讲解仪表板。

![书架前的四个角色](assets/img/sc_w01_hero.webp)

### 页面

| 编号 | 标题 | 文件 |
|---|---|---|
| W01 | 为单词赋予地址 — 从独热编码到词嵌入 | [W01_word_embedding.html](W01_word_embedding.zh.html) |

W01 以阶梯的方式介绍将单词转换为数字的四种方法。

1. **整数编号** — 如图书馆的登记号。编号中会产生没有意义的顺序。
2. **独热编码** — 每本书一个勾选框。任意两个单词的相似度都为 0，且单词增加时矩阵会以 V² 增长。
3. **人工指定坐标** — 性别、地位、年龄三个轴。相近的单词靠近，并可通过向量运算进行类比。新增单词只需增加 3 个坐标。
4. **从上下文学到的坐标** — 共现次数 → PPMI → SVD。轴由数据决定。

对决：8 道类比题中，独热（果蝇）0.20，3 轴嵌入（算盘宝）1.00。

### 文件夹

| 路径 | 内容 |
|---|---|
| `W01_word_embedding.html` | 讲解页面（角色表情在文件内，场景图片在 `assets/img/`） |
| `index.html` | 目录 |
| `assets/img/` | 背景与场景 WebP、缩略图、分享预览 |
| `assets/img/src/` | 收到的图片原件 |
| `docs/IMG_W01_word_embedding.md` | 图片制作规范 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 知识图谱、系列登记簿 |

本体·文献包（JSON-LD、Turtle、CSV、BibTeX、RIS）可在页面底部的「数据包」中以 ZIP 下载。

### 出处

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

页面中的坐标、句子和准确率均为说明用示例值。

### 角色

角色插画：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 1.3，算盘宝 v2）

### 待填写内容

- 许可
- 公开地址（开启 GitHub Pages 后为 `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="ja"></a>

# テンソル研究室 — 軸を数えると見えるもの

A beginner's guide that starts from tensors as "number boxes with several axes" and, through field applications, operations, decomposition, and learning, takes you **hands-on** all the way to the fighting-game special edition. Professor · Assistant (Hal) · Fruit-fly researcher · Abbabot are your guides.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ja.html
- Written by Ahn Sangsun (M-Robo Co., Ltd. CEO) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. If you arrive at a translated URL, it opens as is.
- Append something like `?lang=en` to the URL to open directly in that language.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| 言語 | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | Page | Core question | What it covers | Match |
|---|---|---|---|---|
| Index | [index.html](index.ja.html) | — | Series guide, learning path, match scorecard, W01 link | — |
| 1章 | [What is a tensor](01_what_is_tensor.ja.html) | What do you hold when you add one axis to a number at a time? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold then refold → Fruit fly wins |
| 2章 | [Tensor map](02_tensor_map.ja.html) | What does the same axis count hold in different fields? | 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs color → Abbabot wins |
| 3章 | [Tensor operations](03_tensor_ops.ja.html) | Which axes are paired, and which disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs vectorization → Abbabot wins |
| 4章 | [Decomposition and change](04_decompose_change.ja.html) | Can you split a big tensor and change it little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| 特別編 | [Professor vs Assistant tensor battle](sp_tensor_fight.ja.html) | What tensors show up in one fighting-game match? | One-hot command (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank-scene recommendation (tensor completion) | Final battle → Professor wins 2–1 |

## 次のシリーズ
- [Neuron reaction lab](https://github.com/adminmrobo/neuron_reaction) — continues from Chapter 4's gradient descent with activation functions (Part 1), the lab reaction-speed contest (special edition), and backpropagation (Part 2, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulation:** all figures and computations (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) run directly on the page. Data are illustrative models with fixed seeds.
- **Battles:** each chapter pits the fruit-fly researcher (the skeptic) against Abbabot (the confident one), and the winner is decided by numbers the page computes. The special edition has the professor and assistant as the fighters, with the fruit-fly researcher as referee and Abbabot as scorekeeper.
- **Learning aids:** term tooltips, 46 check-yourself quiz questions, and a progress bar.
- **Knowledge index and kits:** each chapter has a concept-graph search, and a section to download ontologies (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It works from a single file; the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository structure
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When a picture arrives, put it as WebP (1600×900) into the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- The public infographics referenced for the concept outlines (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed in each chapter's footer. The figures were redrawn rather than reproduced.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items needing verification (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's kit section.

## Citation
Ahn Sangsun (2026). Tensor Lab (Ch. 1–4, special edition), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ja.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · word-address lab (W01)

Written by Ahn Sangsun (M-Robo Co., Ltd. CEO)

A lab commentary dashboard hosted by the Professor, Assistant (Hal), the Fruit-fly researcher, and Abbabot.

![Four characters in front of the bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | ファイル |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.ja.html) |

W01 climbs four rungs of a ladder for turning words into numbers.

1. **Integer IDs** — like library accession numbers. The numbering introduces an order that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and the matrix grows as V² as vocabulary grows.
3. **Hand-chosen coordinates** — three axes: gender, status, age. Similar words sit close, and analogies work via vector arithmetic. A new word needs only 3 more coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Battle: on 8 analogy problems, one-hot (fruit fly) scores 0.20, the 3-axis embedding (Abbabot) scores 1.00.

### Folder

| Path | 内容 |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions are in the file, scene pictures in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received pictures |
| `docs/IMG_W01_word_embedding.md` | Image production spec |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

オントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・BibTeX・RIS）は、ページ最下部の「パッケージ」からZIPでダウンロードできます。

### 出典

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

ページ内の座標・文・正解率は説明用の例示値です。

### キャラクター

キャラクター画像: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック1.3、アバボットv2）

### 記入欄

- License
- 公開URL（GitHub Pagesを有効にすると `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="uz"></a>

# Tensor laboratoriyasi — o‘qlarni sanasak ko‘rinadigan narsalar

Tenzorni «bir necha oʻqli raqamlar qutisi» sifatida boshlab, sohalar boʻyicha qoʻllanilishi, amallar, dekompozitsiya va oʻqitishdan oʻtib, jang oʻyini maxsus sonigacha **oʻzingiz ishga tushirib koʻrib** oʻrganadigan boshlovchilar uchun tushuntirish turkumi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradi.

- **To‘g‘ridan-to‘g‘ri ochish (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-07 · v1.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Sahifa | Asosiy savol | Nimalar ko‘rib chiqiladi | Jang |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | Seriya haqida, o‘rganish yo‘li, jang hisobi, W01 havolasi | — |
| 1-bob | [Tensor nima](01_what_is_tensor.uz.html) | Sonlarga bitta-bitta o‘q qo‘shsak nimani saqlaymiz? | Skalyar, vektor, matritsa, 3 o‘lchovli, 4 o‘lchovli (kubning qatori), shakl, kesim, partiya | Ochish va qayta yopish → Meva pashshasi g‘alaba |
| 2-bob | [Tensor xaritasi](02_tensor_map.uz.html) | Bir xil o‘q soni sohalarda nimani saqlaydi? | O‘q soni × soha 20 katakli xarita, asosiy o‘q, joylashtirish va to‘ldirish, kovariatsiya, koordinata o‘zgarishi | Qora-oq va rangli → AbaBot g‘alaba |
| 3-bob | [Tensor amallari](03_tensor_ops.uz.html) | Qaysi o‘qlar juftlashadi, qaysilari yo‘qoladi? | Broadcast, y = Ax, matritsa ko‘paytmasi va tartibi, permute va reshape, einsum | Sikl va vektorlashtirish → AbaBot g‘alaba |
| 4-bob | [Dekompozitsiya va o‘zgarish](04_decompose_change.uz.html) | Katta tensorni bo‘lakka ajratib asta-sekin o‘zgartirish mumkinmi? | Xos vektorlar, SVD, CP dekompozitsiyasi (ALS), gradient tushish, gradient tensori, metrik tensor (chuqur) | O‘rganish tezligi → shartli |
| Maxsus qism | [Doktor vs Yordamchi tensor jangi](sp_tensor_fight.uz.html) | Bitta jang o‘yinida qanday tensorlar ishlatiladi? | Buyruq one-hot (xususiyat muhandisligi), keyingi harakatni bashorat (chuqur o‘rganish), kombo va balans (optimallashtirish), bo‘sh sahna tavsiyasi (tensor to‘ldirish) | Yakuniy jang → Doktor 2 g‘alaba 1 mag‘lubiyat |

## Keyingi seriya
- [Neyron reaksiya laboratoriyasi](https://github.com/adminmrobo/neuron_reaction) — 4-bob gradient tushishidan keyin faollashtirish funksiyasi (1-qism), laboratoriya reaksiya tezligi musobaqasi (maxsus qism), orqaga tarqalish (2-qism, tayyorlanmoqda). [Ochish](https://adminmrobo.github.io/neuron_reaction/)

## Sahifada nima bor
- **Simulyatsiya:** barcha rasmlar va hisoblar (SVD, CP-ALS, gradient tushish, softmax regressiya, to‘liq qidiruv) sahifa ichida bajariladi. Ma’lumotlar urug‘i belgilangan tushuntirish modeli.
- **Jang:** har bobda Meva pashshasi tadqiqotchisi (shubhalanuvchi) va AbaBot (ishonchli) to‘qnashadi, g‘olib sahifa hisoblagan raqamlar bilan aniqlanadi. Maxsus qismda Doktor va Yordamchi o‘yinchi, Meva pashshasi tadqiqotchisi hakam, AbaBot hisob taxtasi.
- **O‘rganish yordamchisi:** atamalar uchun izohlar, 46 ta savoldan iborat tekshiruv, progress paneli.
- **Bilimlar indeksi va to‘plam:** har bobda tushunchalar grafi bo‘yicha qidiruv va ontologiya (JSON-LD·Turtle·CSV) hamda adabiyotlar (CSL-JSON·BibTeX·RIS) ZIP ko‘rinishida yuklab olinadigan bo‘lim bor.
- Bitta fayl bilan ishlaydi, tashqi so‘rovlar faqat veb shriftlar (Google Fonts). Brauzer xotirasidan foydalanmaydi.

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Muqova rasmlari holati
| Kalit | Holat | Ko‘rsatma |
|---|---|---|
| cover_index | Almashtirish muqovasi ishlatilmoqda | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Almashtirish muqovasi ishlatilmoqda | docs/COVER_01~04_*.md |
| cover_SP | Almashtirish muqovasi ishlatilmoqda | docs/COVER_sp_tensor_fight.md |

Rasm kelganda, har bir HTML dagi `<!-- lab-cover -->` bloki ichidagi `data-img` joyiga WebP (1600×900) sifatida joylang.

## Manbalar va adabiyotlar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Tushunchalar tuzilishida foydalanilgan ochiq infografikalar (Sciences KL, Mathematics Learning Page, @eeanimation, matharium va boshqalar) har bobning pastki qismida ko‘rsatilgan. Rasmlar ko‘chirilmagan, qaytadan chizilgan.
- Belgi rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Tekshirish kerak bo‘lgan adabiyot yozuvlari (sahifa, DOI va boshqalar) har bob to‘plam bo‘limidagi “Tekshirish ro‘yxati”da.

## Iqtibos
Ahn Sangsun (2026). Tensor laboratoriyasi (1–4-boblar, maxsus qism), v1.0. https://adminmrobo.github.io/what_is_tensor/index.uz.html

## Litsenziya
Muallif belgilaydi. Belgilanmaguncha faqat shaxsiy o‘rganish uchun ko‘rishga ruxsat.

---

## Bir repozitoriy · so‘z manzili laboratoriyasi (W01)

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradigan laboratoriya tushuntirish paneli.

![Kitob javonidagi to‘rt belgi](assets/img/sc_w01_hero.webp)

### Sahifa

| Raqam | Sarlavha | Fayllar |
|---|---|---|
| W01 | So‘zga manzil berish — one-hot kodlashdan so‘z embeddingigacha | [W01_word_embedding.html](W01_word_embedding.uz.html) |

W01 so‘zlarni sonlarga aylantirishning to‘rt usulini zina kabi ko‘taradi.

1. **Butun son** — kutubxona ro‘yxat raqami. Raqamning ma’nosi yo‘q tartib paydo bo‘ladi.
2. **One-hot kodlash** — har kitobga bitta katak. Barcha so‘z juftlari orasida o‘xshashlik 0, so‘zlar ko‘paysa matritsa V² bo‘lib o‘sadi.
3. **Qo‘lda belgilangan koordinatalar** — jins, maqom, yosh uchta o‘q. O‘xshash so‘zlar yaqin, vektor amallari bilan analogiya qilinadi. Yangi so‘z uchun atigi 3 ta koordinata qo‘shiladi.
4. **Kontekstdan o‘rganilgan koordinatalar** — birga uchrash soni → PPMI → SVD. O‘qlarni ma’lumot belgilaydi.

Jang: 8 ta analogiya masalasida one-hot (Meva pashshasi) 0.20, 3 o‘lchovli embedding (AbaBot) 1.00.

### Papka

| Yo‘l | Mazmun |
|---|---|
| `W01_word_embedding.html` | Tushuntirish sahifalari (belgi ifodalari fayl ichida, sahna rasmlari `assets/img/` da) |
| `index.html` | Mundarija |
| `assets/img/` | Fon va sahna WebP, kichik rasmlar, ulashish oldindan ko‘rinishi |
| `assets/img/src/` | Olingan rasm asllari |
| `docs/IMG_W01_word_embedding.md` | Tasvir ishlab chiqarish texnik topshirig‘i |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Bilim grafi, seriya ro‘yxati |

Ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, BibTeX, RIS) sahifaning eng pastidagi «Toʻplam» boʻlimidan ZIP shaklida yuklab olinishi mumkin.

### Manba

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Sahifadagi koordinatalar, gaplar va aniqlik qiymatlari tushuntirish uchun misol qiymatlar hisoblanadi.

### Belgi

Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami 1.3, AbaBot v2)

### Toʻldirilishi kerak

- Litsenziya
- Ochiq manzil (GitHub Pages yoqilganda `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ru"></a>

# Лаборатория тензоров — что видно, когда считаешь оси

Вводная серия для начинающих о тензорах: начинаем с «ящика с числами, у которого несколько осей», идём через применения в разных областях, операции, разложение и обучение и доходим до спецвыпуска про файтинг — **с живыми расчётами**. Ведущие: Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · 2026-11-07 · v1.0 · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в оригинале на корейском и в 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроет перевод на этом языке. Если вы зашли по адресу перевода, он откроется без перенаправления.
- Добавьте в конце адреса, например, `?lang=en`, чтобы сразу открыть на этом языке.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание

| Глава | Страница | Ключевой вопрос | Что рассматривается | Поединок |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | Введение в серию, путь обучения, таблица поединков, ссылка на W01 | — |
| Глава 1 | [Что такое тензор](01_what_is_tensor.ru.html) | Что будет, если добавить к числу ещё одну ось? | Скаляр, вектор, матрица, тензор 3-го и 4-го порядка (строка кубика), форма, срезы, батчи | Раскрыть и свернуть обратно → Победа дрозофилы |
| Глава 2 | [Карта тензоров](02_tensor_map.ru.html) | Что означает одна и та же ось в разных областях? | Карта 20 клеток: порядок × область, опорные точки, эмбеддинги и паддинг, ковариация, преобразование координат | Чёрно-белое или цветное → Победил АбаБот |
| Глава 3 | [Операции с тензорами](03_tensor_ops.ru.html) | Какие оси спариваются, а какие исчезают? | Broadcasting, y = Ax, матричное умножение и порядок умножения, permute и reshape, einsum | Цикл или векторизация → Победил АбаБот |
| Глава 4 | [Разложение и изменение](04_decompose_change.ru.html) | Можно ли разбить большой тензор на части и менять его понемногу? | Собственные векторы, SVD, CP-разложение (ALS), градиентный спуск, тензор градиента, метрический тензор (углублённо) | Скорость обучения → условно |
| Спецвыпуск | [Тензорный поединок Доктор против ассистента](sp_tensor_fight.ru.html) | Какой тензор используется в одном поединке файтинга? | One-hot команды (конструирование признаков), предсказание следующего приёма (глубокое обучение), комбо и баланс (оптимизация), рекомендация пустых сцен (заполнение тензора) | Финальный поединок → Доктор 2 : 1 |

## Следующая серия
- [Лаборатория нейронных реакций](https://github.com/adminmrobo/neuron_reaction) — продолжение градиентного спуска из главы 4: функции активации (ч. 1), спецвыпуск про соревнование по скорости реакции в лаборатории, обратное распространение ошибки (ч. 2, готовится). [Открыть](https://adminmrobo.github.io/neuron_reaction/)

## Что есть на странице
- **Симуляция:** все графики и вычисления (SVD, CP-ALS, градиентный спуск, softmax-регрессия, полный перебор) выполняются прямо на странице. Данные — иллюстративные модели с фиксированным seed.
- **Поединки:** в каждой главе Исследователь-дрозофила (сомневающийся) и АбаБот (уверенный) сражаются, а победителя определяют числа, которые вычисляет страница. В спецвыпуске бойцы — Доктор и ассистент, судья — Исследователь-дрозофила, табло — АбаБот.
- **Помощник в обучении:** всплывающие подсказки с терминами, 46 вопросов для проверки, индикатор прогресса.
- **Индекс знаний и пакет:** в каждой главе есть поиск по графу понятий и раздел, где можно скачать онтологию (JSON-LD, Turtle, CSV) и библиографию (CSL-JSON, BibTeX, RIS) в ZIP.
- Работает из одного файла; внешние запросы — только веб-шрифты (Google Fonts). Хранилище браузера не используется.

## Структура репозитория
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Статус обложек
| Ключ | Статус | Инструкция |
|---|---|---|
| cover_index | Используется запасная обложка | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Используется запасная обложка | docs/COVER_01~04_*.md |
| cover_SP | Используется запасная обложка | docs/COVER_sp_tensor_fight.md |

Когда картинка будет получена, вставьте её в WebP (1600×900) в место `data-img` внутри блока `<!-- lab-cover -->` каждого HTML.

## Источники и ссылки
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Открытые инфографики, на которые опирались при составлении понятий (Sciences KL, Mathematics Learning Page, @eeanimation, matharium и др.), указаны внизу каждой главы. Картинки не перенесены, нарисованы заново.
- Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Библиографические записи, требующие проверки (страницы, DOI и т. п.), перечислены в разделе «Список для проверки» пакета каждой главы.

## Цитирование
Ан Сансон (2026). Лаборатория тензоров (главы 1–4, спецвыпуск), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ru.html

## Лицензия
Будет определена автором. До тех пор разрешён только просмотр для личного обучения.

---

## Тот же репозиторий · лаборатория адресов слов (W01)

Текст · Ан Сансон (генеральный директор M-Robo)

Панель исследовательских разборов, которую ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

![Четыре персонажа у полки](assets/img/sc_w01_hero.webp)

### Страница

| Номер | Название | Файлы |
|---|---|---|
| W01 | Присваиваем адреса словам — от one-hot кодирования до векторов слов | [W01_word_embedding.html](W01_word_embedding.ru.html) |

W01 идёт по лестнице из четырёх способов превратить слова в числа.

1. **Целочисленный номер** — регистрационный номер в библиотеке. У номеров появляется порядок, которого нет по смыслу.
2. **One-hot кодирование** — у каждой книги свой чекбокс. Схожесть любой пары слов равна 0, а при росте словаря матрица разрастается до V².
3. **Вручную заданные координаты** — три оси: пол, статус, возраст. Похожие слова оказываются рядом, и через векторные операции можно делать аналогии. Новое слово добавляет лишь 3 координаты.
4. **Координаты, выученные из контекста** — счёт совместной встречаемости → PPMI → SVD. Оси задаёт сами данные.

Поединок: на 8 задачах аналогии one-hot (дрозофила) — 0.20, 3-осевой эмбеддинг (АбаБот) — 1.00.

### Папка

| Путь | Содержание |
|---|---|
| `W01_word_embedding.html` | Страницы разборов (выражения персонажей — внутри файла, картинки сцен — в `assets/img/`) |
| `index.html` | Оглавление |
| `assets/img/` | Фоны и сцены в WebP, миниатюры, предпросмотр для шаринга |
| `assets/img/src/` | Исходные полученные картинки |
| `docs/IMG_W01_word_embedding.md` | Спецификация для создания изображений |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Граф знаний, реестр серий |

Пакет онтологии и библиографии (JSON-LD, Turtle, CSV, BibTeX, RIS) можно скачать архивом ZIP в разделе «Пакет» внизу страницы.

### Источник

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Координаты, формулировки и точность на странице — примерные значения для пояснения.

### Персонаж

Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей 1.3, АбаБот v2)

### Что нужно заполнить

- Лицензия
- Публичный адрес (после включения GitHub Pages — `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="vi"></a>

# Phòng nghiên cứu tensor — đếm trục để thấy

Loạt bài hướng dẫn cho người mới, bắt đầu từ "hộp số có nhiều trục", qua các lĩnh vực ứng dụng, phép tính, phân rã và học, đến phần đặc biệt về game đối kháng — **vừa xem vừa tự chạy thử**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

- **Xem ngay (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 2026-11-07 · v1.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc banner 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Trang | Câu hỏi chính | Nội dung | Đối đầu |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | Hướng dẫn loạt bài, lộ trình học, bảng điểm đối đầu, đường tắt W01 | — |
| Chương 1 | [Tensor là gì](01_what_is_tensor.vi.html) | Thêm một trục vào con số thì sẽ chứa gì? | Vô hướng·vector·ma trận·tensor 3 chiều·4 chiều (dãy khối), shape, lát cắt, batch | Mở ra rồi gấp lại → Ruồi giấm thắng |
| Chương 2 | [Bản đồ tensor](02_tensor_map.vi.html) | Cùng số trục thì mỗi lĩnh vực chứa gì? | Bản đồ 20 ô bậc × lĩnh vực, pivot, embedding·padding, hiệp phương sai, biến đổi tọa độ | Đen trắng vs màu → AbaBot thắng |
| Chương 3 | [Phép toán tensor](03_tensor_ops.vi.html) | Trục nào được ghép cặp và trục nào biến mất? | Broadcast, y = Ax, nhân ma trận và thứ tự nhân, permute·reshape, einsum | Vòng lặp vs vector hóa → AbaBot thắng |
| Chương 4 | [Phân rã và thay đổi](04_decompose_change.vi.html) | Có thể chia nhỏ tensor lớn và thay đổi dần không? | Vector riêng, SVD, phân rã CP (ALS), hạ gradient, tensor gradient, tensor metric (nâng cao) | Tốc độ học → có điều kiện |
| Phần đặc biệt | [Tiến sĩ vs Trợ lý — trận đấu tensor](sp_tensor_fight.vi.html) | Trong một trận game đối kháng sẽ xử lý tensor nào? | Lệnh one-hot (kỹ thuật đặc trưng), dự đoán kỹ thuật tiếp theo (học sâu), combo·cân bằng (tối ưu), gợi ý cảnh trống (hoàn thiện tensor) | Trận chung kết → Tiến sĩ thắng 2–1 |

## Loạt bài tiếp theo
- [Phòng nghiên cứu phản xạ nơ-ron](https://github.com/adminmrobo/neuron_reaction) — hàm kích hoạt (tập 01) tiếp nối hạ gradient ở chương 4, phần đặc biệt thi phản xạ, lan truyền ngược (tập 02, sắp ra). [Xem ngay](https://adminmrobo.github.io/neuron_reaction/)

## Những gì có trong trang
- **Mô phỏng:** Mọi hình và phép tính (SVD, CP-ALS, hạ gradient, hồi quy softmax, vét cạn) đều được chạy ngay trên trang. Dữ liệu là mô hình minh họa với hạt giống cố định.
- **Đối đầu:** Mỗi chương, Nhà nghiên cứu Ruồi giấm (bên hoài nghi) và AbaBot (bên tự tin) đối đầu, kết quả do trang tính bằng con số. Phần đặc biệt có Tiến sĩ và Trợ lý làm tuyển thủ, Nhà nghiên cứu Ruồi giấm làm trọng tài, AbaBot làm bảng điểm.
- **Trợ giúp học:** Bong bóng giải thích thuật ngữ, 46 câu hỏi kiểm tra, thanh tiến độ.
- **Chỉ mục tri thức·gói tải:** Mỗi chương có tìm kiếm trong đồ thị khái niệm, và mục tải về ZIP gồm ontology (JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).
- Chạy bằng một tệp duy nhất, ngoài ra chỉ tải phông web (Google Fonts). Không dùng bộ nhớ trình duyệt.

## Cấu trúc kho
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Tình trạng ảnh bìa
| Khóa | Trạng thái | Hướng dẫn |
|---|---|---|
| cover_index | Đang dùng ảnh bìa thay thế | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Đang dùng ảnh bìa thay thế | docs/COVER_01~04_*.md |
| cover_SP | Đang dùng ảnh bìa thay thế | docs/COVER_sp_tensor_fight.md |

Khi có ảnh, đặt WebP (1600×900) vào ô `data-img` trong khối `<!-- lab-cover -->` của từng HTML.

## Nguồn và tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Các infographic công khai tham khảo khi xây dựng khái niệm (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, v.v.) được ghi ở chân trang từng chương. Hình không sao chép mà vẽ lại mới.
- Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Các mục thư mục cần kiểm tra (số trang, DOI, v.v.) có trong "Danh sách cần kiểm tra" ở phần gói của từng chương.

## Trích dẫn
Ahn Sangsun (2026). Phòng nghiên cứu tensor (chương 1–4, phần đặc biệt), v1.0. https://adminmrobo.github.io/what_is_tensor/index.vi.html

## Giấy phép
Tác giả sẽ quyết định. Cho đến lúc đó chỉ cho phép xem với mục đích học tập cá nhân.

---

## Cùng kho · Phòng nghiên cứu địa chỉ từ (W01)

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Bảng điều khiển giải thích của phòng nghiên cứu do Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

![Bốn nhân vật trước kệ sách](assets/img/sc_w01_hero.webp)

### Trang

| Số | Tiêu đề | Tệp |
|---|---|---|
| W01 | Gắn địa chỉ cho từ — từ one-hot đến word embedding | [W01_word_embedding.html](W01_word_embedding.vi.html) |

W01 leo qua bốn bậc để biến từ thành số.

1. **Số thứ tự** — như số đăng ký thư viện. Thứ tự không có ý nghĩa.
2. **One-hot** — mỗi sách một ô đánh dấu. Độ tương đồng mọi cặp từ bằng 0, và khi số từ tăng ma trận lớn lên V².
3. **Tọa độ đặt bằng tay** — ba trục giới tính·địa vị·tuổi. Từ gần nhau thì gần nhau, và phép toán vector cho phép suy luận. Từ mới chỉ thêm 3 tọa độ.
4. **Tọa độ học từ ngữ cảnh** — số lần đồng xuất hiện → PPMI → SVD. Trục do dữ liệu quyết định.

Đối đầu: trong 8 bài suy luận, one-hot (Ruồi giấm) 0,20, embedding 3 trục (AbaBot) 1,00.

### Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `W01_word_embedding.html` | Trang giải thích (biểu cảm nhân vật nằm trong tệp, ảnh cảnh trong `assets/img/`) |
| `index.html` | Mục lục |
| `assets/img/` | Ảnh nền·cảnh WebP, ảnh thu nhỏ, ảnh xem trước khi chia sẻ |
| `assets/img/src/` | Ảnh gốc đã nhận |
| `docs/IMG_W01_word_embedding.md` | Bản đặc tả tạo ảnh |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Đồ thị tri thức, danh mục loạt bài |

Gói bản thể học · thư mục (JSON-LD, Turtle, CSV, BibTeX, RIS) có thể tải về dưới dạng ZIP trong mục "Gói" ở cuối trang.

### Nguồn

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Tọa độ, câu chữ và độ chính xác trên trang chỉ là giá trị ví dụ minh họa.

### Nhân vật

Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật 1.3, AbaBot v2)

### Cần điền vào

- Giấy phép
- Địa chỉ công khai (khi bật GitHub Pages là `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 张量实验室 — 数清楚轴，就能看见东西

这是一个面向初学者的系列讲解，从“带有多个轴的数字盒子”开始，经过各领域用途、运算、分解与学习，最终在格斗游戏特别篇中**亲手运行**。由博士、助手（Haru）、果蝇研究员和算盘宝主持。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/what_is_tensor/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · 2026-11-07 · v1.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 页面 | 核心问题 | 内容 | 对决 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | 系列导览、学习路径、对决成绩单、W01 快捷入口 | — |
| 第 1 章 | [什么是张量](01_what_is_tensor.zh.html) | 给数字增加一个轴，会装下什么？ | 标量·向量·矩阵·3 阶·4 阶（立方体的一条线），形状、切片、批次 | 展开后再折叠 → 果蝇胜 |
| 第 2 章 | [张量地图](02_tensor_map.zh.html) | 同样的轴数在各领域分别装载什么？ | 阶数 × 领域 20 格地图、枢轴、嵌入与填充、协方差、坐标变换 | 黑白 vs 彩色 → 算盘宝胜 |
| 第 3 章 | [张量运算](03_tensor_ops.zh.html) | 哪些轴会配对，哪些轴会消失？ | 广播、y = Ax、矩阵乘法与相乘顺序、permute·reshape、einsum | 循环 vs 向量化 → 算盘宝胜 |
| 第 4 章 | [分解与变化](04_decompose_change.zh.html) | 能否把大张量拆开，并一点点改变它？ | 特征向量、SVD、CP 分解（ALS）、梯度下降、梯度张量、度量张量（进阶） | 学习率 → 有条件 |
| 特别篇 | [博士 vs 助手 张量对决](sp_tensor_fight.zh.html) | 一场格斗游戏中会用到什么样的张量？ | 指令独热（特征工程）、下一招预测（深度学习）、连击与平衡（最优化）、空格场景推荐（张量补全） | 最终对决 → 博士 2 胜 1 负 |

## 下一系列
- [神经元反应实验室](https://github.com/adminmrobo/neuron_reaction) — 从第 4 章梯度下降延伸出的激活函数（第 01 篇）、实验室反应速度大赛（特别篇）、反向传播（第 02 篇，筹备中）。[直接查看](https://adminmrobo.github.io/neuron_reaction/)

## 页面内容
- **模拟：**所有图表与计算（SVD、CP-ALS、梯度下降、softmax 回归、穷举搜索）都在页面内直接进行。数据为固定种子的说明用模型。
- **对决：**每章由果蝇研究员（持怀疑态度的一方）与算盘宝（持确信态度的一方）对决，胜负由页面计算的数字决定。特别篇中博士与助手为选手，果蝇研究员担任裁判，算盘宝担任记分板。
- **学习辅助：**术语气泡、46 道随堂测验、进度条。
- **知识索引与资料包：**每章有概念图检索，以及可下载 ZIP 的本体（JSON-LD·Turtle·CSV）与参考文献（CSL-JSON·BibTeX·RIS）板块。
- 单个文件即可运行，除网页字体（Google Fonts）外不发出外部请求。不使用浏览器存储。

## 仓库结构
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 封面图片现状
| 键 | 状态 | 说明 |
|---|---|---|
| cover_index | 正在使用替代封面 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 正在使用替代封面 | docs/COVER_01~04_*.md |
| cover_SP | 正在使用替代封面 | docs/COVER_sp_tensor_fight.md |

收到图片后，请将其（WebP，1600×900）放入各 HTML 中 `<!-- lab-cover -->` 块内的 `data-img` 位置。

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 构思时参考的公开信息图（Sciences KL、Mathematics Learning Page、@eeanimation、matharium 等）已列在各章页脚。图片未搬用，均为重新绘制。
- 角色画作：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 需要确认的文献条目（页码、DOI 等）列在各章资料包板块的“待确认列表”中。

## 引用
安相善 (2026). 张量实验室（第 1–4 章、特别篇）, v1.0. https://adminmrobo.github.io/what_is_tensor/index.zh.html

## 许可
将由作者另行确定。确定之前，仅允许个人学习用途的阅览。

---

## 同一仓库 · 词语地址 实验室（W01）

作者 · 安相善（M-Robo 公司 CEO）

由博士、助手（Haru）、果蝇研究员和算盘宝主持的实验室讲解仪表板。

![书架前的四个角色](assets/img/sc_w01_hero.webp)

### 页面

| 编号 | 标题 | 文件 |
|---|---|---|
| W01 | 为单词赋予地址 — 从独热编码到词嵌入 | [W01_word_embedding.html](W01_word_embedding.zh.html) |

W01 以阶梯的方式介绍将单词转换为数字的四种方法。

1. **整数编号** — 如图书馆的登记号。编号中会产生没有意义的顺序。
2. **独热编码** — 每本书一个勾选框。任意两个单词的相似度都为 0，且单词增加时矩阵会以 V² 增长。
3. **人工指定坐标** — 性别、地位、年龄三个轴。相近的单词靠近，并可通过向量运算进行类比。新增单词只需增加 3 个坐标。
4. **从上下文学到的坐标** — 共现次数 → PPMI → SVD。轴由数据决定。

对决：8 道类比题中，独热（果蝇）0.20，3 轴嵌入（算盘宝）1.00。

### 文件夹

| 路径 | 内容 |
|---|---|
| `W01_word_embedding.html` | 讲解页面（角色表情在文件内，场景图片在 `assets/img/`） |
| `index.html` | 目录 |
| `assets/img/` | 背景与场景 WebP、缩略图、分享预览 |
| `assets/img/src/` | 收到的图片原件 |
| `docs/IMG_W01_word_embedding.md` | 图片制作规范 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 知识图谱、系列登记簿 |

本体·文献包（JSON-LD、Turtle、CSV、BibTeX、RIS）可在页面底部的「数据包」中以 ZIP 下载。

### 出处

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

页面中的坐标、句子和准确率均为说明用示例值。

### 角色

角色插画：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 1.3，算盘宝 v2）

### 待填写内容

- 许可
- 公开地址（开启 GitHub Pages 后为 `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="en"></a>

# Tensor Lab — what you see when you count the axes

A beginner-friendly series that starts with tensors as "number boxes with several axes" and works through uses in each field, operations, decomposition, and learning, all the way to the fighting-game special, **by running everything yourself**. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Page | Core question | What it covers | Showdown |
|---|---|---|---|---|
| Index | [index.html](index.en.html) | — | Series guide, how to study, showdown scorecard, shortcut to W01 | — |
| Ch. 1 | [What is a tensor?](01_what_is_tensor.en.html) | What do you get when you add one axis at a time to a number? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold and fold again → Fruit Fly wins |
| Ch. 2 | [Tensor map](02_tensor_map.en.html) | What does the same axis count hold in each field? | A 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs. color → AbaBot wins |
| Ch. 3 | [Tensor operations](03_tensor_ops.en.html) | Which axes get paired, and which ones disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs. vectorization → AbaBot wins |
| Ch. 4 | [Decomposition and change](04_decompose_change.en.html) | Can a large tensor be split apart and changed little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| Special episode | [Doctor vs. Assistant tensor showdown](sp_tensor_fight.en.html) | What tensors show up in a single match of a fighting game? | Command one-hot (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank scene recommendation (tensor completion) | Final showdown → Doctor wins 2–1 |

## Next series
- [Neuron Reaction Lab](https://github.com/adminmrobo/neuron_reaction) — activation functions (episode 01), which follow on from Chapter 4 gradient descent; lab reaction-speed contest (special episode); backpropagation (episode 02, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulations:** every figure and calculation (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) runs directly on the page. The data are illustrative models with fixed seeds.
- **Showdowns:** in each chapter the Fruit Fly Researcher (the skeptic) and AbaBot (the confident one) face off, and the page computes the verdict from the numbers. In the special episode the Doctor and the Assistant are the players, the Fruit Fly Researcher is the referee, and AbaBot keeps score.
- **Learning aids:** term tooltips, 46 check-your-understanding quiz questions, and a progress bar.
- **Knowledge index and bundle:** each chapter has a concept-graph search and a section to download the ontology (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It runs from a single file, and the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository layout
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When an image arrives, place it as WebP (1600×900) in the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Public infographics referenced for concept design (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed at the bottom of each chapter. Figures were not copied; they were redrawn from scratch.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items that need checking (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's bundle section.

## Citation
Ahn, S. (2026). Tensor Lab (Chapters 1–4, special episode), v1.0. https://adminmrobo.github.io/what_is_tensor/index.en.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · Word-address lab (W01)

Written by Ahn Sangsun (CEO, M-Robo Inc.)

A lab commentary dashboard hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

![Four characters in front of a bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | Files |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.en.html) |

W01 climbs a ladder of four ways to turn words into numbers.

1. **Integer ID** — a library accession number. It creates an order among IDs that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and as the vocabulary grows the matrix grows as V².
3. **Hand-set coordinates** — three axes: gender, status, age. Similar words sit close together, and analogies work with vector arithmetic. A new word only needs 3 new coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Showdown: on 8 analogy questions, one-hot (Fruit Fly) scores 0.20, the 3-axis embedding (AbaBot) scores 1.00.

### Folder

| Path | Content |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions inside the files, scene images in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received images |
| `docs/IMG_W01_word_embedding.md` | Image production specification |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

The ontology and bibliography package (JSON-LD, Turtle, CSV, BibTeX, RIS) can be downloaded as a ZIP from "Package" at the bottom of the page.

### Sources

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

The coordinates, sentences, and accuracy figures on this page are illustrative example values.

### Characters

Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack 1.3, AbaBot v2)

### Items to fill in

- License
- Public address (once GitHub Pages is enabled: `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="zh"></a>

# 张量实验室 — 数清楚轴，就能看见东西

这是一个面向初学者的系列讲解，从“带有多个轴的数字盒子”开始，经过各领域用途、运算、分解与学习，最终在格斗游戏特别篇中**亲手运行**。由博士、助手（Haru）、果蝇研究员和算盘宝主持。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/what_is_tensor/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · 2026-11-07 · v1.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 页面 | 核心问题 | 内容 | 对决 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | 系列导览、学习路径、对决成绩单、W01 快捷入口 | — |
| 第 1 章 | [什么是张量](01_what_is_tensor.zh.html) | 给数字增加一个轴，会装下什么？ | 标量·向量·矩阵·3 阶·4 阶（立方体的一条线），形状、切片、批次 | 展开后再折叠 → 果蝇胜 |
| 第 2 章 | [张量地图](02_tensor_map.zh.html) | 同样的轴数在各领域分别装载什么？ | 阶数 × 领域 20 格地图、枢轴、嵌入与填充、协方差、坐标变换 | 黑白 vs 彩色 → 算盘宝胜 |
| 第 3 章 | [张量运算](03_tensor_ops.zh.html) | 哪些轴会配对，哪些轴会消失？ | 广播、y = Ax、矩阵乘法与相乘顺序、permute·reshape、einsum | 循环 vs 向量化 → 算盘宝胜 |
| 第 4 章 | [分解与变化](04_decompose_change.zh.html) | 能否把大张量拆开，并一点点改变它？ | 特征向量、SVD、CP 分解（ALS）、梯度下降、梯度张量、度量张量（进阶） | 学习率 → 有条件 |
| 特别篇 | [博士 vs 助手 张量对决](sp_tensor_fight.zh.html) | 一场格斗游戏中会用到什么样的张量？ | 指令独热（特征工程）、下一招预测（深度学习）、连击与平衡（最优化）、空格场景推荐（张量补全） | 最终对决 → 博士 2 胜 1 负 |

## 下一系列
- [神经元反应实验室](https://github.com/adminmrobo/neuron_reaction) — 从第 4 章梯度下降延伸出的激活函数（第 01 篇）、实验室反应速度大赛（特别篇）、反向传播（第 02 篇，筹备中）。[直接查看](https://adminmrobo.github.io/neuron_reaction/)

## 页面内容
- **模拟：**所有图表与计算（SVD、CP-ALS、梯度下降、softmax 回归、穷举搜索）都在页面内直接进行。数据为固定种子的说明用模型。
- **对决：**每章由果蝇研究员（持怀疑态度的一方）与算盘宝（持确信态度的一方）对决，胜负由页面计算的数字决定。特别篇中博士与助手为选手，果蝇研究员担任裁判，算盘宝担任记分板。
- **学习辅助：**术语气泡、46 道随堂测验、进度条。
- **知识索引与资料包：**每章有概念图检索，以及可下载 ZIP 的本体（JSON-LD·Turtle·CSV）与参考文献（CSL-JSON·BibTeX·RIS）板块。
- 单个文件即可运行，除网页字体（Google Fonts）外不发出外部请求。不使用浏览器存储。

## 仓库结构
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 封面图片现状
| 键 | 状态 | 说明 |
|---|---|---|
| cover_index | 正在使用替代封面 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 正在使用替代封面 | docs/COVER_01~04_*.md |
| cover_SP | 正在使用替代封面 | docs/COVER_sp_tensor_fight.md |

收到图片后，请将其（WebP，1600×900）放入各 HTML 中 `<!-- lab-cover -->` 块内的 `data-img` 位置。

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 构思时参考的公开信息图（Sciences KL、Mathematics Learning Page、@eeanimation、matharium 等）已列在各章页脚。图片未搬用，均为重新绘制。
- 角色画作：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 需要确认的文献条目（页码、DOI 等）列在各章资料包板块的“待确认列表”中。

## 引用
安相善 (2026). 张量实验室（第 1–4 章、特别篇）, v1.0. https://adminmrobo.github.io/what_is_tensor/index.zh.html

## 许可
将由作者另行确定。确定之前，仅允许个人学习用途的阅览。

---

## 同一仓库 · 词语地址 实验室（W01）

作者 · 安相善（M-Robo 公司 CEO）

由博士、助手（Haru）、果蝇研究员和算盘宝主持的实验室讲解仪表板。

![书架前的四个角色](assets/img/sc_w01_hero.webp)

### 页面

| 编号 | 标题 | 文件 |
|---|---|---|
| W01 | 为单词赋予地址 — 从独热编码到词嵌入 | [W01_word_embedding.html](W01_word_embedding.zh.html) |

W01 以阶梯的方式介绍将单词转换为数字的四种方法。

1. **整数编号** — 如图书馆的登记号。编号中会产生没有意义的顺序。
2. **独热编码** — 每本书一个勾选框。任意两个单词的相似度都为 0，且单词增加时矩阵会以 V² 增长。
3. **人工指定坐标** — 性别、地位、年龄三个轴。相近的单词靠近，并可通过向量运算进行类比。新增单词只需增加 3 个坐标。
4. **从上下文学到的坐标** — 共现次数 → PPMI → SVD。轴由数据决定。

对决：8 道类比题中，独热（果蝇）0.20，3 轴嵌入（算盘宝）1.00。

### 文件夹

| 路径 | 内容 |
|---|---|
| `W01_word_embedding.html` | 讲解页面（角色表情在文件内，场景图片在 `assets/img/`） |
| `index.html` | 目录 |
| `assets/img/` | 背景与场景 WebP、缩略图、分享预览 |
| `assets/img/src/` | 收到的图片原件 |
| `docs/IMG_W01_word_embedding.md` | 图片制作规范 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 知识图谱、系列登记簿 |

本体·文献包（JSON-LD、Turtle、CSV、BibTeX、RIS）可在页面底部的「数据包」中以 ZIP 下载。

### 出处

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

页面中的坐标、句子和准确率均为说明用示例值。

### 角色

角色插画：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 1.3，算盘宝 v2）

### 待填写内容

- 许可
- 公开地址（开启 GitHub Pages 后为 `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="ja"></a>

# テンソル研究室 — 軸を数えると見えるもの

A beginner's guide that starts from tensors as "number boxes with several axes" and, through field applications, operations, decomposition, and learning, takes you **hands-on** all the way to the fighting-game special edition. Professor · Assistant (Hal) · Fruit-fly researcher · Abbabot are your guides.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ja.html
- Written by Ahn Sangsun (M-Robo Co., Ltd. CEO) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. If you arrive at a translated URL, it opens as is.
- Append something like `?lang=en` to the URL to open directly in that language.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| 言語 | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | Page | Core question | What it covers | Match |
|---|---|---|---|---|
| Index | [index.html](index.ja.html) | — | Series guide, learning path, match scorecard, W01 link | — |
| 1章 | [What is a tensor](01_what_is_tensor.ja.html) | What do you hold when you add one axis to a number at a time? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold then refold → Fruit fly wins |
| 2章 | [Tensor map](02_tensor_map.ja.html) | What does the same axis count hold in different fields? | 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs color → Abbabot wins |
| 3章 | [Tensor operations](03_tensor_ops.ja.html) | Which axes are paired, and which disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs vectorization → Abbabot wins |
| 4章 | [Decomposition and change](04_decompose_change.ja.html) | Can you split a big tensor and change it little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| 特別編 | [Professor vs Assistant tensor battle](sp_tensor_fight.ja.html) | What tensors show up in one fighting-game match? | One-hot command (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank-scene recommendation (tensor completion) | Final battle → Professor wins 2–1 |

## 次のシリーズ
- [Neuron reaction lab](https://github.com/adminmrobo/neuron_reaction) — continues from Chapter 4's gradient descent with activation functions (Part 1), the lab reaction-speed contest (special edition), and backpropagation (Part 2, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulation:** all figures and computations (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) run directly on the page. Data are illustrative models with fixed seeds.
- **Battles:** each chapter pits the fruit-fly researcher (the skeptic) against Abbabot (the confident one), and the winner is decided by numbers the page computes. The special edition has the professor and assistant as the fighters, with the fruit-fly researcher as referee and Abbabot as scorekeeper.
- **Learning aids:** term tooltips, 46 check-yourself quiz questions, and a progress bar.
- **Knowledge index and kits:** each chapter has a concept-graph search, and a section to download ontologies (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It works from a single file; the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository structure
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When a picture arrives, put it as WebP (1600×900) into the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- The public infographics referenced for the concept outlines (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed in each chapter's footer. The figures were redrawn rather than reproduced.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items needing verification (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's kit section.

## Citation
Ahn Sangsun (2026). Tensor Lab (Ch. 1–4, special edition), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ja.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · word-address lab (W01)

Written by Ahn Sangsun (M-Robo Co., Ltd. CEO)

A lab commentary dashboard hosted by the Professor, Assistant (Hal), the Fruit-fly researcher, and Abbabot.

![Four characters in front of the bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | ファイル |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.ja.html) |

W01 climbs four rungs of a ladder for turning words into numbers.

1. **Integer IDs** — like library accession numbers. The numbering introduces an order that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and the matrix grows as V² as vocabulary grows.
3. **Hand-chosen coordinates** — three axes: gender, status, age. Similar words sit close, and analogies work via vector arithmetic. A new word needs only 3 more coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Battle: on 8 analogy problems, one-hot (fruit fly) scores 0.20, the 3-axis embedding (Abbabot) scores 1.00.

### Folder

| Path | 内容 |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions are in the file, scene pictures in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received pictures |
| `docs/IMG_W01_word_embedding.md` | Image production spec |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

オントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・BibTeX・RIS）は、ページ最下部の「パッケージ」からZIPでダウンロードできます。

### 出典

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

ページ内の座標・文・正解率は説明用の例示値です。

### キャラクター

キャラクター画像: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック1.3、アバボットv2）

### 記入欄

- License
- 公開URL（GitHub Pagesを有効にすると `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="uz"></a>

# Tensor laboratoriyasi — o‘qlarni sanasak ko‘rinadigan narsalar

Tenzorni «bir necha oʻqli raqamlar qutisi» sifatida boshlab, sohalar boʻyicha qoʻllanilishi, amallar, dekompozitsiya va oʻqitishdan oʻtib, jang oʻyini maxsus sonigacha **oʻzingiz ishga tushirib koʻrib** oʻrganadigan boshlovchilar uchun tushuntirish turkumi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradi.

- **To‘g‘ridan-to‘g‘ri ochish (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-07 · v1.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Sahifa | Asosiy savol | Nimalar ko‘rib chiqiladi | Jang |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | Seriya haqida, o‘rganish yo‘li, jang hisobi, W01 havolasi | — |
| 1-bob | [Tensor nima](01_what_is_tensor.uz.html) | Sonlarga bitta-bitta o‘q qo‘shsak nimani saqlaymiz? | Skalyar, vektor, matritsa, 3 o‘lchovli, 4 o‘lchovli (kubning qatori), shakl, kesim, partiya | Ochish va qayta yopish → Meva pashshasi g‘alaba |
| 2-bob | [Tensor xaritasi](02_tensor_map.uz.html) | Bir xil o‘q soni sohalarda nimani saqlaydi? | O‘q soni × soha 20 katakli xarita, asosiy o‘q, joylashtirish va to‘ldirish, kovariatsiya, koordinata o‘zgarishi | Qora-oq va rangli → AbaBot g‘alaba |
| 3-bob | [Tensor amallari](03_tensor_ops.uz.html) | Qaysi o‘qlar juftlashadi, qaysilari yo‘qoladi? | Broadcast, y = Ax, matritsa ko‘paytmasi va tartibi, permute va reshape, einsum | Sikl va vektorlashtirish → AbaBot g‘alaba |
| 4-bob | [Dekompozitsiya va o‘zgarish](04_decompose_change.uz.html) | Katta tensorni bo‘lakka ajratib asta-sekin o‘zgartirish mumkinmi? | Xos vektorlar, SVD, CP dekompozitsiyasi (ALS), gradient tushish, gradient tensori, metrik tensor (chuqur) | O‘rganish tezligi → shartli |
| Maxsus qism | [Doktor vs Yordamchi tensor jangi](sp_tensor_fight.uz.html) | Bitta jang o‘yinida qanday tensorlar ishlatiladi? | Buyruq one-hot (xususiyat muhandisligi), keyingi harakatni bashorat (chuqur o‘rganish), kombo va balans (optimallashtirish), bo‘sh sahna tavsiyasi (tensor to‘ldirish) | Yakuniy jang → Doktor 2 g‘alaba 1 mag‘lubiyat |

## Keyingi seriya
- [Neyron reaksiya laboratoriyasi](https://github.com/adminmrobo/neuron_reaction) — 4-bob gradient tushishidan keyin faollashtirish funksiyasi (1-qism), laboratoriya reaksiya tezligi musobaqasi (maxsus qism), orqaga tarqalish (2-qism, tayyorlanmoqda). [Ochish](https://adminmrobo.github.io/neuron_reaction/)

## Sahifada nima bor
- **Simulyatsiya:** barcha rasmlar va hisoblar (SVD, CP-ALS, gradient tushish, softmax regressiya, to‘liq qidiruv) sahifa ichida bajariladi. Ma’lumotlar urug‘i belgilangan tushuntirish modeli.
- **Jang:** har bobda Meva pashshasi tadqiqotchisi (shubhalanuvchi) va AbaBot (ishonchli) to‘qnashadi, g‘olib sahifa hisoblagan raqamlar bilan aniqlanadi. Maxsus qismda Doktor va Yordamchi o‘yinchi, Meva pashshasi tadqiqotchisi hakam, AbaBot hisob taxtasi.
- **O‘rganish yordamchisi:** atamalar uchun izohlar, 46 ta savoldan iborat tekshiruv, progress paneli.
- **Bilimlar indeksi va to‘plam:** har bobda tushunchalar grafi bo‘yicha qidiruv va ontologiya (JSON-LD·Turtle·CSV) hamda adabiyotlar (CSL-JSON·BibTeX·RIS) ZIP ko‘rinishida yuklab olinadigan bo‘lim bor.
- Bitta fayl bilan ishlaydi, tashqi so‘rovlar faqat veb shriftlar (Google Fonts). Brauzer xotirasidan foydalanmaydi.

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Muqova rasmlari holati
| Kalit | Holat | Ko‘rsatma |
|---|---|---|
| cover_index | Almashtirish muqovasi ishlatilmoqda | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Almashtirish muqovasi ishlatilmoqda | docs/COVER_01~04_*.md |
| cover_SP | Almashtirish muqovasi ishlatilmoqda | docs/COVER_sp_tensor_fight.md |

Rasm kelganda, har bir HTML dagi `<!-- lab-cover -->` bloki ichidagi `data-img` joyiga WebP (1600×900) sifatida joylang.

## Manbalar va adabiyotlar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Tushunchalar tuzilishida foydalanilgan ochiq infografikalar (Sciences KL, Mathematics Learning Page, @eeanimation, matharium va boshqalar) har bobning pastki qismida ko‘rsatilgan. Rasmlar ko‘chirilmagan, qaytadan chizilgan.
- Belgi rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Tekshirish kerak bo‘lgan adabiyot yozuvlari (sahifa, DOI va boshqalar) har bob to‘plam bo‘limidagi “Tekshirish ro‘yxati”da.

## Iqtibos
Ahn Sangsun (2026). Tensor laboratoriyasi (1–4-boblar, maxsus qism), v1.0. https://adminmrobo.github.io/what_is_tensor/index.uz.html

## Litsenziya
Muallif belgilaydi. Belgilanmaguncha faqat shaxsiy o‘rganish uchun ko‘rishga ruxsat.

---

## Bir repozitoriy · so‘z manzili laboratoriyasi (W01)

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradigan laboratoriya tushuntirish paneli.

![Kitob javonidagi to‘rt belgi](assets/img/sc_w01_hero.webp)

### Sahifa

| Raqam | Sarlavha | Fayllar |
|---|---|---|
| W01 | So‘zga manzil berish — one-hot kodlashdan so‘z embeddingigacha | [W01_word_embedding.html](W01_word_embedding.uz.html) |

W01 so‘zlarni sonlarga aylantirishning to‘rt usulini zina kabi ko‘taradi.

1. **Butun son** — kutubxona ro‘yxat raqami. Raqamning ma’nosi yo‘q tartib paydo bo‘ladi.
2. **One-hot kodlash** — har kitobga bitta katak. Barcha so‘z juftlari orasida o‘xshashlik 0, so‘zlar ko‘paysa matritsa V² bo‘lib o‘sadi.
3. **Qo‘lda belgilangan koordinatalar** — jins, maqom, yosh uchta o‘q. O‘xshash so‘zlar yaqin, vektor amallari bilan analogiya qilinadi. Yangi so‘z uchun atigi 3 ta koordinata qo‘shiladi.
4. **Kontekstdan o‘rganilgan koordinatalar** — birga uchrash soni → PPMI → SVD. O‘qlarni ma’lumot belgilaydi.

Jang: 8 ta analogiya masalasida one-hot (Meva pashshasi) 0.20, 3 o‘lchovli embedding (AbaBot) 1.00.

### Papka

| Yo‘l | Mazmun |
|---|---|
| `W01_word_embedding.html` | Tushuntirish sahifalari (belgi ifodalari fayl ichida, sahna rasmlari `assets/img/` da) |
| `index.html` | Mundarija |
| `assets/img/` | Fon va sahna WebP, kichik rasmlar, ulashish oldindan ko‘rinishi |
| `assets/img/src/` | Olingan rasm asllari |
| `docs/IMG_W01_word_embedding.md` | Tasvir ishlab chiqarish texnik topshirig‘i |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Bilim grafi, seriya ro‘yxati |

Ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, BibTeX, RIS) sahifaning eng pastidagi «Toʻplam» boʻlimidan ZIP shaklida yuklab olinishi mumkin.

### Manba

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Sahifadagi koordinatalar, gaplar va aniqlik qiymatlari tushuntirish uchun misol qiymatlar hisoblanadi.

### Belgi

Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami 1.3, AbaBot v2)

### Toʻldirilishi kerak

- Litsenziya
- Ochiq manzil (GitHub Pages yoqilganda `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ru"></a>

# Лаборатория тензоров — что видно, когда считаешь оси

Вводная серия для начинающих о тензорах: начинаем с «ящика с числами, у которого несколько осей», идём через применения в разных областях, операции, разложение и обучение и доходим до спецвыпуска про файтинг — **с живыми расчётами**. Ведущие: Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · 2026-11-07 · v1.0 · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в оригинале на корейском и в 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроет перевод на этом языке. Если вы зашли по адресу перевода, он откроется без перенаправления.
- Добавьте в конце адреса, например, `?lang=en`, чтобы сразу открыть на этом языке.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание

| Глава | Страница | Ключевой вопрос | Что рассматривается | Поединок |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | Введение в серию, путь обучения, таблица поединков, ссылка на W01 | — |
| Глава 1 | [Что такое тензор](01_what_is_tensor.ru.html) | Что будет, если добавить к числу ещё одну ось? | Скаляр, вектор, матрица, тензор 3-го и 4-го порядка (строка кубика), форма, срезы, батчи | Раскрыть и свернуть обратно → Победа дрозофилы |
| Глава 2 | [Карта тензоров](02_tensor_map.ru.html) | Что означает одна и та же ось в разных областях? | Карта 20 клеток: порядок × область, опорные точки, эмбеддинги и паддинг, ковариация, преобразование координат | Чёрно-белое или цветное → Победил АбаБот |
| Глава 3 | [Операции с тензорами](03_tensor_ops.ru.html) | Какие оси спариваются, а какие исчезают? | Broadcasting, y = Ax, матричное умножение и порядок умножения, permute и reshape, einsum | Цикл или векторизация → Победил АбаБот |
| Глава 4 | [Разложение и изменение](04_decompose_change.ru.html) | Можно ли разбить большой тензор на части и менять его понемногу? | Собственные векторы, SVD, CP-разложение (ALS), градиентный спуск, тензор градиента, метрический тензор (углублённо) | Скорость обучения → условно |
| Спецвыпуск | [Тензорный поединок Доктор против ассистента](sp_tensor_fight.ru.html) | Какой тензор используется в одном поединке файтинга? | One-hot команды (конструирование признаков), предсказание следующего приёма (глубокое обучение), комбо и баланс (оптимизация), рекомендация пустых сцен (заполнение тензора) | Финальный поединок → Доктор 2 : 1 |

## Следующая серия
- [Лаборатория нейронных реакций](https://github.com/adminmrobo/neuron_reaction) — продолжение градиентного спуска из главы 4: функции активации (ч. 1), спецвыпуск про соревнование по скорости реакции в лаборатории, обратное распространение ошибки (ч. 2, готовится). [Открыть](https://adminmrobo.github.io/neuron_reaction/)

## Что есть на странице
- **Симуляция:** все графики и вычисления (SVD, CP-ALS, градиентный спуск, softmax-регрессия, полный перебор) выполняются прямо на странице. Данные — иллюстративные модели с фиксированным seed.
- **Поединки:** в каждой главе Исследователь-дрозофила (сомневающийся) и АбаБот (уверенный) сражаются, а победителя определяют числа, которые вычисляет страница. В спецвыпуске бойцы — Доктор и ассистент, судья — Исследователь-дрозофила, табло — АбаБот.
- **Помощник в обучении:** всплывающие подсказки с терминами, 46 вопросов для проверки, индикатор прогресса.
- **Индекс знаний и пакет:** в каждой главе есть поиск по графу понятий и раздел, где можно скачать онтологию (JSON-LD, Turtle, CSV) и библиографию (CSL-JSON, BibTeX, RIS) в ZIP.
- Работает из одного файла; внешние запросы — только веб-шрифты (Google Fonts). Хранилище браузера не используется.

## Структура репозитория
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Статус обложек
| Ключ | Статус | Инструкция |
|---|---|---|
| cover_index | Используется запасная обложка | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Используется запасная обложка | docs/COVER_01~04_*.md |
| cover_SP | Используется запасная обложка | docs/COVER_sp_tensor_fight.md |

Когда картинка будет получена, вставьте её в WebP (1600×900) в место `data-img` внутри блока `<!-- lab-cover -->` каждого HTML.

## Источники и ссылки
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Открытые инфографики, на которые опирались при составлении понятий (Sciences KL, Mathematics Learning Page, @eeanimation, matharium и др.), указаны внизу каждой главы. Картинки не перенесены, нарисованы заново.
- Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Библиографические записи, требующие проверки (страницы, DOI и т. п.), перечислены в разделе «Список для проверки» пакета каждой главы.

## Цитирование
Ан Сансон (2026). Лаборатория тензоров (главы 1–4, спецвыпуск), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ru.html

## Лицензия
Будет определена автором. До тех пор разрешён только просмотр для личного обучения.

---

## Тот же репозиторий · лаборатория адресов слов (W01)

Текст · Ан Сансон (генеральный директор M-Robo)

Панель исследовательских разборов, которую ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

![Четыре персонажа у полки](assets/img/sc_w01_hero.webp)

### Страница

| Номер | Название | Файлы |
|---|---|---|
| W01 | Присваиваем адреса словам — от one-hot кодирования до векторов слов | [W01_word_embedding.html](W01_word_embedding.ru.html) |

W01 идёт по лестнице из четырёх способов превратить слова в числа.

1. **Целочисленный номер** — регистрационный номер в библиотеке. У номеров появляется порядок, которого нет по смыслу.
2. **One-hot кодирование** — у каждой книги свой чекбокс. Схожесть любой пары слов равна 0, а при росте словаря матрица разрастается до V².
3. **Вручную заданные координаты** — три оси: пол, статус, возраст. Похожие слова оказываются рядом, и через векторные операции можно делать аналогии. Новое слово добавляет лишь 3 координаты.
4. **Координаты, выученные из контекста** — счёт совместной встречаемости → PPMI → SVD. Оси задаёт сами данные.

Поединок: на 8 задачах аналогии one-hot (дрозофила) — 0.20, 3-осевой эмбеддинг (АбаБот) — 1.00.

### Папка

| Путь | Содержание |
|---|---|
| `W01_word_embedding.html` | Страницы разборов (выражения персонажей — внутри файла, картинки сцен — в `assets/img/`) |
| `index.html` | Оглавление |
| `assets/img/` | Фоны и сцены в WebP, миниатюры, предпросмотр для шаринга |
| `assets/img/src/` | Исходные полученные картинки |
| `docs/IMG_W01_word_embedding.md` | Спецификация для создания изображений |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Граф знаний, реестр серий |

Пакет онтологии и библиографии (JSON-LD, Turtle, CSV, BibTeX, RIS) можно скачать архивом ZIP в разделе «Пакет» внизу страницы.

### Источник

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Координаты, формулировки и точность на странице — примерные значения для пояснения.

### Персонаж

Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей 1.3, АбаБот v2)

### Что нужно заполнить

- Лицензия
- Публичный адрес (после включения GitHub Pages — `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="vi"></a>

# Phòng nghiên cứu tensor — đếm trục để thấy

Loạt bài hướng dẫn cho người mới, bắt đầu từ "hộp số có nhiều trục", qua các lĩnh vực ứng dụng, phép tính, phân rã và học, đến phần đặc biệt về game đối kháng — **vừa xem vừa tự chạy thử**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

- **Xem ngay (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 2026-11-07 · v1.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc banner 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Trang | Câu hỏi chính | Nội dung | Đối đầu |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | Hướng dẫn loạt bài, lộ trình học, bảng điểm đối đầu, đường tắt W01 | — |
| Chương 1 | [Tensor là gì](01_what_is_tensor.vi.html) | Thêm một trục vào con số thì sẽ chứa gì? | Vô hướng·vector·ma trận·tensor 3 chiều·4 chiều (dãy khối), shape, lát cắt, batch | Mở ra rồi gấp lại → Ruồi giấm thắng |
| Chương 2 | [Bản đồ tensor](02_tensor_map.vi.html) | Cùng số trục thì mỗi lĩnh vực chứa gì? | Bản đồ 20 ô bậc × lĩnh vực, pivot, embedding·padding, hiệp phương sai, biến đổi tọa độ | Đen trắng vs màu → AbaBot thắng |
| Chương 3 | [Phép toán tensor](03_tensor_ops.vi.html) | Trục nào được ghép cặp và trục nào biến mất? | Broadcast, y = Ax, nhân ma trận và thứ tự nhân, permute·reshape, einsum | Vòng lặp vs vector hóa → AbaBot thắng |
| Chương 4 | [Phân rã và thay đổi](04_decompose_change.vi.html) | Có thể chia nhỏ tensor lớn và thay đổi dần không? | Vector riêng, SVD, phân rã CP (ALS), hạ gradient, tensor gradient, tensor metric (nâng cao) | Tốc độ học → có điều kiện |
| Phần đặc biệt | [Tiến sĩ vs Trợ lý — trận đấu tensor](sp_tensor_fight.vi.html) | Trong một trận game đối kháng sẽ xử lý tensor nào? | Lệnh one-hot (kỹ thuật đặc trưng), dự đoán kỹ thuật tiếp theo (học sâu), combo·cân bằng (tối ưu), gợi ý cảnh trống (hoàn thiện tensor) | Trận chung kết → Tiến sĩ thắng 2–1 |

## Loạt bài tiếp theo
- [Phòng nghiên cứu phản xạ nơ-ron](https://github.com/adminmrobo/neuron_reaction) — hàm kích hoạt (tập 01) tiếp nối hạ gradient ở chương 4, phần đặc biệt thi phản xạ, lan truyền ngược (tập 02, sắp ra). [Xem ngay](https://adminmrobo.github.io/neuron_reaction/)

## Những gì có trong trang
- **Mô phỏng:** Mọi hình và phép tính (SVD, CP-ALS, hạ gradient, hồi quy softmax, vét cạn) đều được chạy ngay trên trang. Dữ liệu là mô hình minh họa với hạt giống cố định.
- **Đối đầu:** Mỗi chương, Nhà nghiên cứu Ruồi giấm (bên hoài nghi) và AbaBot (bên tự tin) đối đầu, kết quả do trang tính bằng con số. Phần đặc biệt có Tiến sĩ và Trợ lý làm tuyển thủ, Nhà nghiên cứu Ruồi giấm làm trọng tài, AbaBot làm bảng điểm.
- **Trợ giúp học:** Bong bóng giải thích thuật ngữ, 46 câu hỏi kiểm tra, thanh tiến độ.
- **Chỉ mục tri thức·gói tải:** Mỗi chương có tìm kiếm trong đồ thị khái niệm, và mục tải về ZIP gồm ontology (JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).
- Chạy bằng một tệp duy nhất, ngoài ra chỉ tải phông web (Google Fonts). Không dùng bộ nhớ trình duyệt.

## Cấu trúc kho
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Tình trạng ảnh bìa
| Khóa | Trạng thái | Hướng dẫn |
|---|---|---|
| cover_index | Đang dùng ảnh bìa thay thế | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Đang dùng ảnh bìa thay thế | docs/COVER_01~04_*.md |
| cover_SP | Đang dùng ảnh bìa thay thế | docs/COVER_sp_tensor_fight.md |

Khi có ảnh, đặt WebP (1600×900) vào ô `data-img` trong khối `<!-- lab-cover -->` của từng HTML.

## Nguồn và tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Các infographic công khai tham khảo khi xây dựng khái niệm (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, v.v.) được ghi ở chân trang từng chương. Hình không sao chép mà vẽ lại mới.
- Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Các mục thư mục cần kiểm tra (số trang, DOI, v.v.) có trong "Danh sách cần kiểm tra" ở phần gói của từng chương.

## Trích dẫn
Ahn Sangsun (2026). Phòng nghiên cứu tensor (chương 1–4, phần đặc biệt), v1.0. https://adminmrobo.github.io/what_is_tensor/index.vi.html

## Giấy phép
Tác giả sẽ quyết định. Cho đến lúc đó chỉ cho phép xem với mục đích học tập cá nhân.

---

## Cùng kho · Phòng nghiên cứu địa chỉ từ (W01)

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Bảng điều khiển giải thích của phòng nghiên cứu do Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

![Bốn nhân vật trước kệ sách](assets/img/sc_w01_hero.webp)

### Trang

| Số | Tiêu đề | Tệp |
|---|---|---|
| W01 | Gắn địa chỉ cho từ — từ one-hot đến word embedding | [W01_word_embedding.html](W01_word_embedding.vi.html) |

W01 leo qua bốn bậc để biến từ thành số.

1. **Số thứ tự** — như số đăng ký thư viện. Thứ tự không có ý nghĩa.
2. **One-hot** — mỗi sách một ô đánh dấu. Độ tương đồng mọi cặp từ bằng 0, và khi số từ tăng ma trận lớn lên V².
3. **Tọa độ đặt bằng tay** — ba trục giới tính·địa vị·tuổi. Từ gần nhau thì gần nhau, và phép toán vector cho phép suy luận. Từ mới chỉ thêm 3 tọa độ.
4. **Tọa độ học từ ngữ cảnh** — số lần đồng xuất hiện → PPMI → SVD. Trục do dữ liệu quyết định.

Đối đầu: trong 8 bài suy luận, one-hot (Ruồi giấm) 0,20, embedding 3 trục (AbaBot) 1,00.

### Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `W01_word_embedding.html` | Trang giải thích (biểu cảm nhân vật nằm trong tệp, ảnh cảnh trong `assets/img/`) |
| `index.html` | Mục lục |
| `assets/img/` | Ảnh nền·cảnh WebP, ảnh thu nhỏ, ảnh xem trước khi chia sẻ |
| `assets/img/src/` | Ảnh gốc đã nhận |
| `docs/IMG_W01_word_embedding.md` | Bản đặc tả tạo ảnh |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Đồ thị tri thức, danh mục loạt bài |

Gói bản thể học · thư mục (JSON-LD, Turtle, CSV, BibTeX, RIS) có thể tải về dưới dạng ZIP trong mục "Gói" ở cuối trang.

### Nguồn

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Tọa độ, câu chữ và độ chính xác trên trang chỉ là giá trị ví dụ minh họa.

### Nhân vật

Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật 1.3, AbaBot v2)

### Cần điền vào

- Giấy phép
- Địa chỉ công khai (khi bật GitHub Pages là `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# テンソル研究室 — 軸を数えると見えるもの

A beginner's guide that starts from tensors as "number boxes with several axes" and, through field applications, operations, decomposition, and learning, takes you **hands-on** all the way to the fighting-game special edition. Professor · Assistant (Hal) · Fruit-fly researcher · Abbabot are your guides.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ja.html
- Written by Ahn Sangsun (M-Robo Co., Ltd. CEO) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. If you arrive at a translated URL, it opens as is.
- Append something like `?lang=en` to the URL to open directly in that language.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| 言語 | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | Page | Core question | What it covers | Match |
|---|---|---|---|---|
| Index | [index.html](index.ja.html) | — | Series guide, learning path, match scorecard, W01 link | — |
| 1章 | [What is a tensor](01_what_is_tensor.ja.html) | What do you hold when you add one axis to a number at a time? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold then refold → Fruit fly wins |
| 2章 | [Tensor map](02_tensor_map.ja.html) | What does the same axis count hold in different fields? | 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs color → Abbabot wins |
| 3章 | [Tensor operations](03_tensor_ops.ja.html) | Which axes are paired, and which disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs vectorization → Abbabot wins |
| 4章 | [Decomposition and change](04_decompose_change.ja.html) | Can you split a big tensor and change it little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| 特別編 | [Professor vs Assistant tensor battle](sp_tensor_fight.ja.html) | What tensors show up in one fighting-game match? | One-hot command (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank-scene recommendation (tensor completion) | Final battle → Professor wins 2–1 |

## 次のシリーズ
- [Neuron reaction lab](https://github.com/adminmrobo/neuron_reaction) — continues from Chapter 4's gradient descent with activation functions (Part 1), the lab reaction-speed contest (special edition), and backpropagation (Part 2, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulation:** all figures and computations (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) run directly on the page. Data are illustrative models with fixed seeds.
- **Battles:** each chapter pits the fruit-fly researcher (the skeptic) against Abbabot (the confident one), and the winner is decided by numbers the page computes. The special edition has the professor and assistant as the fighters, with the fruit-fly researcher as referee and Abbabot as scorekeeper.
- **Learning aids:** term tooltips, 46 check-yourself quiz questions, and a progress bar.
- **Knowledge index and kits:** each chapter has a concept-graph search, and a section to download ontologies (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It works from a single file; the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository structure
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When a picture arrives, put it as WebP (1600×900) into the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- The public infographics referenced for the concept outlines (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed in each chapter's footer. The figures were redrawn rather than reproduced.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items needing verification (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's kit section.

## Citation
Ahn Sangsun (2026). Tensor Lab (Ch. 1–4, special edition), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ja.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · word-address lab (W01)

Written by Ahn Sangsun (M-Robo Co., Ltd. CEO)

A lab commentary dashboard hosted by the Professor, Assistant (Hal), the Fruit-fly researcher, and Abbabot.

![Four characters in front of the bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | ファイル |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.ja.html) |

W01 climbs four rungs of a ladder for turning words into numbers.

1. **Integer IDs** — like library accession numbers. The numbering introduces an order that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and the matrix grows as V² as vocabulary grows.
3. **Hand-chosen coordinates** — three axes: gender, status, age. Similar words sit close, and analogies work via vector arithmetic. A new word needs only 3 more coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Battle: on 8 analogy problems, one-hot (fruit fly) scores 0.20, the 3-axis embedding (Abbabot) scores 1.00.

### Folder

| Path | 内容 |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions are in the file, scene pictures in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received pictures |
| `docs/IMG_W01_word_embedding.md` | Image production spec |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

オントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・BibTeX・RIS）は、ページ最下部の「パッケージ」からZIPでダウンロードできます。

### 出典

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

ページ内の座標・文・正解率は説明用の例示値です。

### キャラクター

キャラクター画像: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック1.3、アバボットv2）

### 記入欄

- License
- 公開URL（GitHub Pagesを有効にすると `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="en"></a>

# Tensor Lab — what you see when you count the axes

A beginner-friendly series that starts with tensors as "number boxes with several axes" and works through uses in each field, operations, decomposition, and learning, all the way to the fighting-game special, **by running everything yourself**. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Page | Core question | What it covers | Showdown |
|---|---|---|---|---|
| Index | [index.html](index.en.html) | — | Series guide, how to study, showdown scorecard, shortcut to W01 | — |
| Ch. 1 | [What is a tensor?](01_what_is_tensor.en.html) | What do you get when you add one axis at a time to a number? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold and fold again → Fruit Fly wins |
| Ch. 2 | [Tensor map](02_tensor_map.en.html) | What does the same axis count hold in each field? | A 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs. color → AbaBot wins |
| Ch. 3 | [Tensor operations](03_tensor_ops.en.html) | Which axes get paired, and which ones disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs. vectorization → AbaBot wins |
| Ch. 4 | [Decomposition and change](04_decompose_change.en.html) | Can a large tensor be split apart and changed little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| Special episode | [Doctor vs. Assistant tensor showdown](sp_tensor_fight.en.html) | What tensors show up in a single match of a fighting game? | Command one-hot (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank scene recommendation (tensor completion) | Final showdown → Doctor wins 2–1 |

## Next series
- [Neuron Reaction Lab](https://github.com/adminmrobo/neuron_reaction) — activation functions (episode 01), which follow on from Chapter 4 gradient descent; lab reaction-speed contest (special episode); backpropagation (episode 02, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulations:** every figure and calculation (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) runs directly on the page. The data are illustrative models with fixed seeds.
- **Showdowns:** in each chapter the Fruit Fly Researcher (the skeptic) and AbaBot (the confident one) face off, and the page computes the verdict from the numbers. In the special episode the Doctor and the Assistant are the players, the Fruit Fly Researcher is the referee, and AbaBot keeps score.
- **Learning aids:** term tooltips, 46 check-your-understanding quiz questions, and a progress bar.
- **Knowledge index and bundle:** each chapter has a concept-graph search and a section to download the ontology (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It runs from a single file, and the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository layout
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When an image arrives, place it as WebP (1600×900) in the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Public infographics referenced for concept design (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed at the bottom of each chapter. Figures were not copied; they were redrawn from scratch.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items that need checking (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's bundle section.

## Citation
Ahn, S. (2026). Tensor Lab (Chapters 1–4, special episode), v1.0. https://adminmrobo.github.io/what_is_tensor/index.en.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · Word-address lab (W01)

Written by Ahn Sangsun (CEO, M-Robo Inc.)

A lab commentary dashboard hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

![Four characters in front of a bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | Files |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.en.html) |

W01 climbs a ladder of four ways to turn words into numbers.

1. **Integer ID** — a library accession number. It creates an order among IDs that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and as the vocabulary grows the matrix grows as V².
3. **Hand-set coordinates** — three axes: gender, status, age. Similar words sit close together, and analogies work with vector arithmetic. A new word only needs 3 new coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Showdown: on 8 analogy questions, one-hot (Fruit Fly) scores 0.20, the 3-axis embedding (AbaBot) scores 1.00.

### Folder

| Path | Content |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions inside the files, scene images in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received images |
| `docs/IMG_W01_word_embedding.md` | Image production specification |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

The ontology and bibliography package (JSON-LD, Turtle, CSV, BibTeX, RIS) can be downloaded as a ZIP from "Package" at the bottom of the page.

### Sources

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

The coordinates, sentences, and accuracy figures on this page are illustrative example values.

### Characters

Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack 1.3, AbaBot v2)

### Items to fill in

- License
- Public address (once GitHub Pages is enabled: `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="zh"></a>

# 张量实验室 — 数清楚轴，就能看见东西

这是一个面向初学者的系列讲解，从“带有多个轴的数字盒子”开始，经过各领域用途、运算、分解与学习，最终在格斗游戏特别篇中**亲手运行**。由博士、助手（Haru）、果蝇研究员和算盘宝主持。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/what_is_tensor/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · 2026-11-07 · v1.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 页面 | 核心问题 | 内容 | 对决 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | 系列导览、学习路径、对决成绩单、W01 快捷入口 | — |
| 第 1 章 | [什么是张量](01_what_is_tensor.zh.html) | 给数字增加一个轴，会装下什么？ | 标量·向量·矩阵·3 阶·4 阶（立方体的一条线），形状、切片、批次 | 展开后再折叠 → 果蝇胜 |
| 第 2 章 | [张量地图](02_tensor_map.zh.html) | 同样的轴数在各领域分别装载什么？ | 阶数 × 领域 20 格地图、枢轴、嵌入与填充、协方差、坐标变换 | 黑白 vs 彩色 → 算盘宝胜 |
| 第 3 章 | [张量运算](03_tensor_ops.zh.html) | 哪些轴会配对，哪些轴会消失？ | 广播、y = Ax、矩阵乘法与相乘顺序、permute·reshape、einsum | 循环 vs 向量化 → 算盘宝胜 |
| 第 4 章 | [分解与变化](04_decompose_change.zh.html) | 能否把大张量拆开，并一点点改变它？ | 特征向量、SVD、CP 分解（ALS）、梯度下降、梯度张量、度量张量（进阶） | 学习率 → 有条件 |
| 特别篇 | [博士 vs 助手 张量对决](sp_tensor_fight.zh.html) | 一场格斗游戏中会用到什么样的张量？ | 指令独热（特征工程）、下一招预测（深度学习）、连击与平衡（最优化）、空格场景推荐（张量补全） | 最终对决 → 博士 2 胜 1 负 |

## 下一系列
- [神经元反应实验室](https://github.com/adminmrobo/neuron_reaction) — 从第 4 章梯度下降延伸出的激活函数（第 01 篇）、实验室反应速度大赛（特别篇）、反向传播（第 02 篇，筹备中）。[直接查看](https://adminmrobo.github.io/neuron_reaction/)

## 页面内容
- **模拟：**所有图表与计算（SVD、CP-ALS、梯度下降、softmax 回归、穷举搜索）都在页面内直接进行。数据为固定种子的说明用模型。
- **对决：**每章由果蝇研究员（持怀疑态度的一方）与算盘宝（持确信态度的一方）对决，胜负由页面计算的数字决定。特别篇中博士与助手为选手，果蝇研究员担任裁判，算盘宝担任记分板。
- **学习辅助：**术语气泡、46 道随堂测验、进度条。
- **知识索引与资料包：**每章有概念图检索，以及可下载 ZIP 的本体（JSON-LD·Turtle·CSV）与参考文献（CSL-JSON·BibTeX·RIS）板块。
- 单个文件即可运行，除网页字体（Google Fonts）外不发出外部请求。不使用浏览器存储。

## 仓库结构
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 封面图片现状
| 键 | 状态 | 说明 |
|---|---|---|
| cover_index | 正在使用替代封面 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 正在使用替代封面 | docs/COVER_01~04_*.md |
| cover_SP | 正在使用替代封面 | docs/COVER_sp_tensor_fight.md |

收到图片后，请将其（WebP，1600×900）放入各 HTML 中 `<!-- lab-cover -->` 块内的 `data-img` 位置。

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 构思时参考的公开信息图（Sciences KL、Mathematics Learning Page、@eeanimation、matharium 等）已列在各章页脚。图片未搬用，均为重新绘制。
- 角色画作：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 需要确认的文献条目（页码、DOI 等）列在各章资料包板块的“待确认列表”中。

## 引用
安相善 (2026). 张量实验室（第 1–4 章、特别篇）, v1.0. https://adminmrobo.github.io/what_is_tensor/index.zh.html

## 许可
将由作者另行确定。确定之前，仅允许个人学习用途的阅览。

---

## 同一仓库 · 词语地址 实验室（W01）

作者 · 安相善（M-Robo 公司 CEO）

由博士、助手（Haru）、果蝇研究员和算盘宝主持的实验室讲解仪表板。

![书架前的四个角色](assets/img/sc_w01_hero.webp)

### 页面

| 编号 | 标题 | 文件 |
|---|---|---|
| W01 | 为单词赋予地址 — 从独热编码到词嵌入 | [W01_word_embedding.html](W01_word_embedding.zh.html) |

W01 以阶梯的方式介绍将单词转换为数字的四种方法。

1. **整数编号** — 如图书馆的登记号。编号中会产生没有意义的顺序。
2. **独热编码** — 每本书一个勾选框。任意两个单词的相似度都为 0，且单词增加时矩阵会以 V² 增长。
3. **人工指定坐标** — 性别、地位、年龄三个轴。相近的单词靠近，并可通过向量运算进行类比。新增单词只需增加 3 个坐标。
4. **从上下文学到的坐标** — 共现次数 → PPMI → SVD。轴由数据决定。

对决：8 道类比题中，独热（果蝇）0.20，3 轴嵌入（算盘宝）1.00。

### 文件夹

| 路径 | 内容 |
|---|---|
| `W01_word_embedding.html` | 讲解页面（角色表情在文件内，场景图片在 `assets/img/`） |
| `index.html` | 目录 |
| `assets/img/` | 背景与场景 WebP、缩略图、分享预览 |
| `assets/img/src/` | 收到的图片原件 |
| `docs/IMG_W01_word_embedding.md` | 图片制作规范 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 知识图谱、系列登记簿 |

本体·文献包（JSON-LD、Turtle、CSV、BibTeX、RIS）可在页面底部的「数据包」中以 ZIP 下载。

### 出处

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

页面中的坐标、句子和准确率均为说明用示例值。

### 角色

角色插画：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 1.3，算盘宝 v2）

### 待填写内容

- 许可
- 公开地址（开启 GitHub Pages 后为 `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="ja"></a>

# テンソル研究室 — 軸を数えると見えるもの

A beginner's guide that starts from tensors as "number boxes with several axes" and, through field applications, operations, decomposition, and learning, takes you **hands-on** all the way to the fighting-game special edition. Professor · Assistant (Hal) · Fruit-fly researcher · Abbabot are your guides.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ja.html
- Written by Ahn Sangsun (M-Robo Co., Ltd. CEO) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. If you arrive at a translated URL, it opens as is.
- Append something like `?lang=en` to the URL to open directly in that language.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| 言語 | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | Page | Core question | What it covers | Match |
|---|---|---|---|---|
| Index | [index.html](index.ja.html) | — | Series guide, learning path, match scorecard, W01 link | — |
| 1章 | [What is a tensor](01_what_is_tensor.ja.html) | What do you hold when you add one axis to a number at a time? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold then refold → Fruit fly wins |
| 2章 | [Tensor map](02_tensor_map.ja.html) | What does the same axis count hold in different fields? | 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs color → Abbabot wins |
| 3章 | [Tensor operations](03_tensor_ops.ja.html) | Which axes are paired, and which disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs vectorization → Abbabot wins |
| 4章 | [Decomposition and change](04_decompose_change.ja.html) | Can you split a big tensor and change it little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| 特別編 | [Professor vs Assistant tensor battle](sp_tensor_fight.ja.html) | What tensors show up in one fighting-game match? | One-hot command (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank-scene recommendation (tensor completion) | Final battle → Professor wins 2–1 |

## 次のシリーズ
- [Neuron reaction lab](https://github.com/adminmrobo/neuron_reaction) — continues from Chapter 4's gradient descent with activation functions (Part 1), the lab reaction-speed contest (special edition), and backpropagation (Part 2, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulation:** all figures and computations (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) run directly on the page. Data are illustrative models with fixed seeds.
- **Battles:** each chapter pits the fruit-fly researcher (the skeptic) against Abbabot (the confident one), and the winner is decided by numbers the page computes. The special edition has the professor and assistant as the fighters, with the fruit-fly researcher as referee and Abbabot as scorekeeper.
- **Learning aids:** term tooltips, 46 check-yourself quiz questions, and a progress bar.
- **Knowledge index and kits:** each chapter has a concept-graph search, and a section to download ontologies (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It works from a single file; the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository structure
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When a picture arrives, put it as WebP (1600×900) into the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- The public infographics referenced for the concept outlines (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed in each chapter's footer. The figures were redrawn rather than reproduced.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items needing verification (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's kit section.

## Citation
Ahn Sangsun (2026). Tensor Lab (Ch. 1–4, special edition), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ja.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · word-address lab (W01)

Written by Ahn Sangsun (M-Robo Co., Ltd. CEO)

A lab commentary dashboard hosted by the Professor, Assistant (Hal), the Fruit-fly researcher, and Abbabot.

![Four characters in front of the bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | ファイル |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.ja.html) |

W01 climbs four rungs of a ladder for turning words into numbers.

1. **Integer IDs** — like library accession numbers. The numbering introduces an order that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and the matrix grows as V² as vocabulary grows.
3. **Hand-chosen coordinates** — three axes: gender, status, age. Similar words sit close, and analogies work via vector arithmetic. A new word needs only 3 more coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Battle: on 8 analogy problems, one-hot (fruit fly) scores 0.20, the 3-axis embedding (Abbabot) scores 1.00.

### Folder

| Path | 内容 |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions are in the file, scene pictures in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received pictures |
| `docs/IMG_W01_word_embedding.md` | Image production spec |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

オントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・BibTeX・RIS）は、ページ最下部の「パッケージ」からZIPでダウンロードできます。

### 出典

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

ページ内の座標・文・正解率は説明用の例示値です。

### キャラクター

キャラクター画像: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック1.3、アバボットv2）

### 記入欄

- License
- 公開URL（GitHub Pagesを有効にすると `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="uz"></a>

# Tensor laboratoriyasi — o‘qlarni sanasak ko‘rinadigan narsalar

Tenzorni «bir necha oʻqli raqamlar qutisi» sifatida boshlab, sohalar boʻyicha qoʻllanilishi, amallar, dekompozitsiya va oʻqitishdan oʻtib, jang oʻyini maxsus sonigacha **oʻzingiz ishga tushirib koʻrib** oʻrganadigan boshlovchilar uchun tushuntirish turkumi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradi.

- **To‘g‘ridan-to‘g‘ri ochish (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-07 · v1.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Sahifa | Asosiy savol | Nimalar ko‘rib chiqiladi | Jang |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | Seriya haqida, o‘rganish yo‘li, jang hisobi, W01 havolasi | — |
| 1-bob | [Tensor nima](01_what_is_tensor.uz.html) | Sonlarga bitta-bitta o‘q qo‘shsak nimani saqlaymiz? | Skalyar, vektor, matritsa, 3 o‘lchovli, 4 o‘lchovli (kubning qatori), shakl, kesim, partiya | Ochish va qayta yopish → Meva pashshasi g‘alaba |
| 2-bob | [Tensor xaritasi](02_tensor_map.uz.html) | Bir xil o‘q soni sohalarda nimani saqlaydi? | O‘q soni × soha 20 katakli xarita, asosiy o‘q, joylashtirish va to‘ldirish, kovariatsiya, koordinata o‘zgarishi | Qora-oq va rangli → AbaBot g‘alaba |
| 3-bob | [Tensor amallari](03_tensor_ops.uz.html) | Qaysi o‘qlar juftlashadi, qaysilari yo‘qoladi? | Broadcast, y = Ax, matritsa ko‘paytmasi va tartibi, permute va reshape, einsum | Sikl va vektorlashtirish → AbaBot g‘alaba |
| 4-bob | [Dekompozitsiya va o‘zgarish](04_decompose_change.uz.html) | Katta tensorni bo‘lakka ajratib asta-sekin o‘zgartirish mumkinmi? | Xos vektorlar, SVD, CP dekompozitsiyasi (ALS), gradient tushish, gradient tensori, metrik tensor (chuqur) | O‘rganish tezligi → shartli |
| Maxsus qism | [Doktor vs Yordamchi tensor jangi](sp_tensor_fight.uz.html) | Bitta jang o‘yinida qanday tensorlar ishlatiladi? | Buyruq one-hot (xususiyat muhandisligi), keyingi harakatni bashorat (chuqur o‘rganish), kombo va balans (optimallashtirish), bo‘sh sahna tavsiyasi (tensor to‘ldirish) | Yakuniy jang → Doktor 2 g‘alaba 1 mag‘lubiyat |

## Keyingi seriya
- [Neyron reaksiya laboratoriyasi](https://github.com/adminmrobo/neuron_reaction) — 4-bob gradient tushishidan keyin faollashtirish funksiyasi (1-qism), laboratoriya reaksiya tezligi musobaqasi (maxsus qism), orqaga tarqalish (2-qism, tayyorlanmoqda). [Ochish](https://adminmrobo.github.io/neuron_reaction/)

## Sahifada nima bor
- **Simulyatsiya:** barcha rasmlar va hisoblar (SVD, CP-ALS, gradient tushish, softmax regressiya, to‘liq qidiruv) sahifa ichida bajariladi. Ma’lumotlar urug‘i belgilangan tushuntirish modeli.
- **Jang:** har bobda Meva pashshasi tadqiqotchisi (shubhalanuvchi) va AbaBot (ishonchli) to‘qnashadi, g‘olib sahifa hisoblagan raqamlar bilan aniqlanadi. Maxsus qismda Doktor va Yordamchi o‘yinchi, Meva pashshasi tadqiqotchisi hakam, AbaBot hisob taxtasi.
- **O‘rganish yordamchisi:** atamalar uchun izohlar, 46 ta savoldan iborat tekshiruv, progress paneli.
- **Bilimlar indeksi va to‘plam:** har bobda tushunchalar grafi bo‘yicha qidiruv va ontologiya (JSON-LD·Turtle·CSV) hamda adabiyotlar (CSL-JSON·BibTeX·RIS) ZIP ko‘rinishida yuklab olinadigan bo‘lim bor.
- Bitta fayl bilan ishlaydi, tashqi so‘rovlar faqat veb shriftlar (Google Fonts). Brauzer xotirasidan foydalanmaydi.

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Muqova rasmlari holati
| Kalit | Holat | Ko‘rsatma |
|---|---|---|
| cover_index | Almashtirish muqovasi ishlatilmoqda | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Almashtirish muqovasi ishlatilmoqda | docs/COVER_01~04_*.md |
| cover_SP | Almashtirish muqovasi ishlatilmoqda | docs/COVER_sp_tensor_fight.md |

Rasm kelganda, har bir HTML dagi `<!-- lab-cover -->` bloki ichidagi `data-img` joyiga WebP (1600×900) sifatida joylang.

## Manbalar va adabiyotlar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Tushunchalar tuzilishida foydalanilgan ochiq infografikalar (Sciences KL, Mathematics Learning Page, @eeanimation, matharium va boshqalar) har bobning pastki qismida ko‘rsatilgan. Rasmlar ko‘chirilmagan, qaytadan chizilgan.
- Belgi rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Tekshirish kerak bo‘lgan adabiyot yozuvlari (sahifa, DOI va boshqalar) har bob to‘plam bo‘limidagi “Tekshirish ro‘yxati”da.

## Iqtibos
Ahn Sangsun (2026). Tensor laboratoriyasi (1–4-boblar, maxsus qism), v1.0. https://adminmrobo.github.io/what_is_tensor/index.uz.html

## Litsenziya
Muallif belgilaydi. Belgilanmaguncha faqat shaxsiy o‘rganish uchun ko‘rishga ruxsat.

---

## Bir repozitoriy · so‘z manzili laboratoriyasi (W01)

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradigan laboratoriya tushuntirish paneli.

![Kitob javonidagi to‘rt belgi](assets/img/sc_w01_hero.webp)

### Sahifa

| Raqam | Sarlavha | Fayllar |
|---|---|---|
| W01 | So‘zga manzil berish — one-hot kodlashdan so‘z embeddingigacha | [W01_word_embedding.html](W01_word_embedding.uz.html) |

W01 so‘zlarni sonlarga aylantirishning to‘rt usulini zina kabi ko‘taradi.

1. **Butun son** — kutubxona ro‘yxat raqami. Raqamning ma’nosi yo‘q tartib paydo bo‘ladi.
2. **One-hot kodlash** — har kitobga bitta katak. Barcha so‘z juftlari orasida o‘xshashlik 0, so‘zlar ko‘paysa matritsa V² bo‘lib o‘sadi.
3. **Qo‘lda belgilangan koordinatalar** — jins, maqom, yosh uchta o‘q. O‘xshash so‘zlar yaqin, vektor amallari bilan analogiya qilinadi. Yangi so‘z uchun atigi 3 ta koordinata qo‘shiladi.
4. **Kontekstdan o‘rganilgan koordinatalar** — birga uchrash soni → PPMI → SVD. O‘qlarni ma’lumot belgilaydi.

Jang: 8 ta analogiya masalasida one-hot (Meva pashshasi) 0.20, 3 o‘lchovli embedding (AbaBot) 1.00.

### Papka

| Yo‘l | Mazmun |
|---|---|
| `W01_word_embedding.html` | Tushuntirish sahifalari (belgi ifodalari fayl ichida, sahna rasmlari `assets/img/` da) |
| `index.html` | Mundarija |
| `assets/img/` | Fon va sahna WebP, kichik rasmlar, ulashish oldindan ko‘rinishi |
| `assets/img/src/` | Olingan rasm asllari |
| `docs/IMG_W01_word_embedding.md` | Tasvir ishlab chiqarish texnik topshirig‘i |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Bilim grafi, seriya ro‘yxati |

Ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, BibTeX, RIS) sahifaning eng pastidagi «Toʻplam» boʻlimidan ZIP shaklida yuklab olinishi mumkin.

### Manba

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Sahifadagi koordinatalar, gaplar va aniqlik qiymatlari tushuntirish uchun misol qiymatlar hisoblanadi.

### Belgi

Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami 1.3, AbaBot v2)

### Toʻldirilishi kerak

- Litsenziya
- Ochiq manzil (GitHub Pages yoqilganda `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ru"></a>

# Лаборатория тензоров — что видно, когда считаешь оси

Вводная серия для начинающих о тензорах: начинаем с «ящика с числами, у которого несколько осей», идём через применения в разных областях, операции, разложение и обучение и доходим до спецвыпуска про файтинг — **с живыми расчётами**. Ведущие: Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · 2026-11-07 · v1.0 · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в оригинале на корейском и в 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроет перевод на этом языке. Если вы зашли по адресу перевода, он откроется без перенаправления.
- Добавьте в конце адреса, например, `?lang=en`, чтобы сразу открыть на этом языке.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание

| Глава | Страница | Ключевой вопрос | Что рассматривается | Поединок |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | Введение в серию, путь обучения, таблица поединков, ссылка на W01 | — |
| Глава 1 | [Что такое тензор](01_what_is_tensor.ru.html) | Что будет, если добавить к числу ещё одну ось? | Скаляр, вектор, матрица, тензор 3-го и 4-го порядка (строка кубика), форма, срезы, батчи | Раскрыть и свернуть обратно → Победа дрозофилы |
| Глава 2 | [Карта тензоров](02_tensor_map.ru.html) | Что означает одна и та же ось в разных областях? | Карта 20 клеток: порядок × область, опорные точки, эмбеддинги и паддинг, ковариация, преобразование координат | Чёрно-белое или цветное → Победил АбаБот |
| Глава 3 | [Операции с тензорами](03_tensor_ops.ru.html) | Какие оси спариваются, а какие исчезают? | Broadcasting, y = Ax, матричное умножение и порядок умножения, permute и reshape, einsum | Цикл или векторизация → Победил АбаБот |
| Глава 4 | [Разложение и изменение](04_decompose_change.ru.html) | Можно ли разбить большой тензор на части и менять его понемногу? | Собственные векторы, SVD, CP-разложение (ALS), градиентный спуск, тензор градиента, метрический тензор (углублённо) | Скорость обучения → условно |
| Спецвыпуск | [Тензорный поединок Доктор против ассистента](sp_tensor_fight.ru.html) | Какой тензор используется в одном поединке файтинга? | One-hot команды (конструирование признаков), предсказание следующего приёма (глубокое обучение), комбо и баланс (оптимизация), рекомендация пустых сцен (заполнение тензора) | Финальный поединок → Доктор 2 : 1 |

## Следующая серия
- [Лаборатория нейронных реакций](https://github.com/adminmrobo/neuron_reaction) — продолжение градиентного спуска из главы 4: функции активации (ч. 1), спецвыпуск про соревнование по скорости реакции в лаборатории, обратное распространение ошибки (ч. 2, готовится). [Открыть](https://adminmrobo.github.io/neuron_reaction/)

## Что есть на странице
- **Симуляция:** все графики и вычисления (SVD, CP-ALS, градиентный спуск, softmax-регрессия, полный перебор) выполняются прямо на странице. Данные — иллюстративные модели с фиксированным seed.
- **Поединки:** в каждой главе Исследователь-дрозофила (сомневающийся) и АбаБот (уверенный) сражаются, а победителя определяют числа, которые вычисляет страница. В спецвыпуске бойцы — Доктор и ассистент, судья — Исследователь-дрозофила, табло — АбаБот.
- **Помощник в обучении:** всплывающие подсказки с терминами, 46 вопросов для проверки, индикатор прогресса.
- **Индекс знаний и пакет:** в каждой главе есть поиск по графу понятий и раздел, где можно скачать онтологию (JSON-LD, Turtle, CSV) и библиографию (CSL-JSON, BibTeX, RIS) в ZIP.
- Работает из одного файла; внешние запросы — только веб-шрифты (Google Fonts). Хранилище браузера не используется.

## Структура репозитория
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Статус обложек
| Ключ | Статус | Инструкция |
|---|---|---|
| cover_index | Используется запасная обложка | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Используется запасная обложка | docs/COVER_01~04_*.md |
| cover_SP | Используется запасная обложка | docs/COVER_sp_tensor_fight.md |

Когда картинка будет получена, вставьте её в WebP (1600×900) в место `data-img` внутри блока `<!-- lab-cover -->` каждого HTML.

## Источники и ссылки
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Открытые инфографики, на которые опирались при составлении понятий (Sciences KL, Mathematics Learning Page, @eeanimation, matharium и др.), указаны внизу каждой главы. Картинки не перенесены, нарисованы заново.
- Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Библиографические записи, требующие проверки (страницы, DOI и т. п.), перечислены в разделе «Список для проверки» пакета каждой главы.

## Цитирование
Ан Сансон (2026). Лаборатория тензоров (главы 1–4, спецвыпуск), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ru.html

## Лицензия
Будет определена автором. До тех пор разрешён только просмотр для личного обучения.

---

## Тот же репозиторий · лаборатория адресов слов (W01)

Текст · Ан Сансон (генеральный директор M-Robo)

Панель исследовательских разборов, которую ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

![Четыре персонажа у полки](assets/img/sc_w01_hero.webp)

### Страница

| Номер | Название | Файлы |
|---|---|---|
| W01 | Присваиваем адреса словам — от one-hot кодирования до векторов слов | [W01_word_embedding.html](W01_word_embedding.ru.html) |

W01 идёт по лестнице из четырёх способов превратить слова в числа.

1. **Целочисленный номер** — регистрационный номер в библиотеке. У номеров появляется порядок, которого нет по смыслу.
2. **One-hot кодирование** — у каждой книги свой чекбокс. Схожесть любой пары слов равна 0, а при росте словаря матрица разрастается до V².
3. **Вручную заданные координаты** — три оси: пол, статус, возраст. Похожие слова оказываются рядом, и через векторные операции можно делать аналогии. Новое слово добавляет лишь 3 координаты.
4. **Координаты, выученные из контекста** — счёт совместной встречаемости → PPMI → SVD. Оси задаёт сами данные.

Поединок: на 8 задачах аналогии one-hot (дрозофила) — 0.20, 3-осевой эмбеддинг (АбаБот) — 1.00.

### Папка

| Путь | Содержание |
|---|---|
| `W01_word_embedding.html` | Страницы разборов (выражения персонажей — внутри файла, картинки сцен — в `assets/img/`) |
| `index.html` | Оглавление |
| `assets/img/` | Фоны и сцены в WebP, миниатюры, предпросмотр для шаринга |
| `assets/img/src/` | Исходные полученные картинки |
| `docs/IMG_W01_word_embedding.md` | Спецификация для создания изображений |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Граф знаний, реестр серий |

Пакет онтологии и библиографии (JSON-LD, Turtle, CSV, BibTeX, RIS) можно скачать архивом ZIP в разделе «Пакет» внизу страницы.

### Источник

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Координаты, формулировки и точность на странице — примерные значения для пояснения.

### Персонаж

Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей 1.3, АбаБот v2)

### Что нужно заполнить

- Лицензия
- Публичный адрес (после включения GitHub Pages — `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="vi"></a>

# Phòng nghiên cứu tensor — đếm trục để thấy

Loạt bài hướng dẫn cho người mới, bắt đầu từ "hộp số có nhiều trục", qua các lĩnh vực ứng dụng, phép tính, phân rã và học, đến phần đặc biệt về game đối kháng — **vừa xem vừa tự chạy thử**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

- **Xem ngay (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 2026-11-07 · v1.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc banner 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Trang | Câu hỏi chính | Nội dung | Đối đầu |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | Hướng dẫn loạt bài, lộ trình học, bảng điểm đối đầu, đường tắt W01 | — |
| Chương 1 | [Tensor là gì](01_what_is_tensor.vi.html) | Thêm một trục vào con số thì sẽ chứa gì? | Vô hướng·vector·ma trận·tensor 3 chiều·4 chiều (dãy khối), shape, lát cắt, batch | Mở ra rồi gấp lại → Ruồi giấm thắng |
| Chương 2 | [Bản đồ tensor](02_tensor_map.vi.html) | Cùng số trục thì mỗi lĩnh vực chứa gì? | Bản đồ 20 ô bậc × lĩnh vực, pivot, embedding·padding, hiệp phương sai, biến đổi tọa độ | Đen trắng vs màu → AbaBot thắng |
| Chương 3 | [Phép toán tensor](03_tensor_ops.vi.html) | Trục nào được ghép cặp và trục nào biến mất? | Broadcast, y = Ax, nhân ma trận và thứ tự nhân, permute·reshape, einsum | Vòng lặp vs vector hóa → AbaBot thắng |
| Chương 4 | [Phân rã và thay đổi](04_decompose_change.vi.html) | Có thể chia nhỏ tensor lớn và thay đổi dần không? | Vector riêng, SVD, phân rã CP (ALS), hạ gradient, tensor gradient, tensor metric (nâng cao) | Tốc độ học → có điều kiện |
| Phần đặc biệt | [Tiến sĩ vs Trợ lý — trận đấu tensor](sp_tensor_fight.vi.html) | Trong một trận game đối kháng sẽ xử lý tensor nào? | Lệnh one-hot (kỹ thuật đặc trưng), dự đoán kỹ thuật tiếp theo (học sâu), combo·cân bằng (tối ưu), gợi ý cảnh trống (hoàn thiện tensor) | Trận chung kết → Tiến sĩ thắng 2–1 |

## Loạt bài tiếp theo
- [Phòng nghiên cứu phản xạ nơ-ron](https://github.com/adminmrobo/neuron_reaction) — hàm kích hoạt (tập 01) tiếp nối hạ gradient ở chương 4, phần đặc biệt thi phản xạ, lan truyền ngược (tập 02, sắp ra). [Xem ngay](https://adminmrobo.github.io/neuron_reaction/)

## Những gì có trong trang
- **Mô phỏng:** Mọi hình và phép tính (SVD, CP-ALS, hạ gradient, hồi quy softmax, vét cạn) đều được chạy ngay trên trang. Dữ liệu là mô hình minh họa với hạt giống cố định.
- **Đối đầu:** Mỗi chương, Nhà nghiên cứu Ruồi giấm (bên hoài nghi) và AbaBot (bên tự tin) đối đầu, kết quả do trang tính bằng con số. Phần đặc biệt có Tiến sĩ và Trợ lý làm tuyển thủ, Nhà nghiên cứu Ruồi giấm làm trọng tài, AbaBot làm bảng điểm.
- **Trợ giúp học:** Bong bóng giải thích thuật ngữ, 46 câu hỏi kiểm tra, thanh tiến độ.
- **Chỉ mục tri thức·gói tải:** Mỗi chương có tìm kiếm trong đồ thị khái niệm, và mục tải về ZIP gồm ontology (JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).
- Chạy bằng một tệp duy nhất, ngoài ra chỉ tải phông web (Google Fonts). Không dùng bộ nhớ trình duyệt.

## Cấu trúc kho
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Tình trạng ảnh bìa
| Khóa | Trạng thái | Hướng dẫn |
|---|---|---|
| cover_index | Đang dùng ảnh bìa thay thế | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Đang dùng ảnh bìa thay thế | docs/COVER_01~04_*.md |
| cover_SP | Đang dùng ảnh bìa thay thế | docs/COVER_sp_tensor_fight.md |

Khi có ảnh, đặt WebP (1600×900) vào ô `data-img` trong khối `<!-- lab-cover -->` của từng HTML.

## Nguồn và tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Các infographic công khai tham khảo khi xây dựng khái niệm (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, v.v.) được ghi ở chân trang từng chương. Hình không sao chép mà vẽ lại mới.
- Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Các mục thư mục cần kiểm tra (số trang, DOI, v.v.) có trong "Danh sách cần kiểm tra" ở phần gói của từng chương.

## Trích dẫn
Ahn Sangsun (2026). Phòng nghiên cứu tensor (chương 1–4, phần đặc biệt), v1.0. https://adminmrobo.github.io/what_is_tensor/index.vi.html

## Giấy phép
Tác giả sẽ quyết định. Cho đến lúc đó chỉ cho phép xem với mục đích học tập cá nhân.

---

## Cùng kho · Phòng nghiên cứu địa chỉ từ (W01)

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Bảng điều khiển giải thích của phòng nghiên cứu do Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

![Bốn nhân vật trước kệ sách](assets/img/sc_w01_hero.webp)

### Trang

| Số | Tiêu đề | Tệp |
|---|---|---|
| W01 | Gắn địa chỉ cho từ — từ one-hot đến word embedding | [W01_word_embedding.html](W01_word_embedding.vi.html) |

W01 leo qua bốn bậc để biến từ thành số.

1. **Số thứ tự** — như số đăng ký thư viện. Thứ tự không có ý nghĩa.
2. **One-hot** — mỗi sách một ô đánh dấu. Độ tương đồng mọi cặp từ bằng 0, và khi số từ tăng ma trận lớn lên V².
3. **Tọa độ đặt bằng tay** — ba trục giới tính·địa vị·tuổi. Từ gần nhau thì gần nhau, và phép toán vector cho phép suy luận. Từ mới chỉ thêm 3 tọa độ.
4. **Tọa độ học từ ngữ cảnh** — số lần đồng xuất hiện → PPMI → SVD. Trục do dữ liệu quyết định.

Đối đầu: trong 8 bài suy luận, one-hot (Ruồi giấm) 0,20, embedding 3 trục (AbaBot) 1,00.

### Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `W01_word_embedding.html` | Trang giải thích (biểu cảm nhân vật nằm trong tệp, ảnh cảnh trong `assets/img/`) |
| `index.html` | Mục lục |
| `assets/img/` | Ảnh nền·cảnh WebP, ảnh thu nhỏ, ảnh xem trước khi chia sẻ |
| `assets/img/src/` | Ảnh gốc đã nhận |
| `docs/IMG_W01_word_embedding.md` | Bản đặc tả tạo ảnh |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Đồ thị tri thức, danh mục loạt bài |

Gói bản thể học · thư mục (JSON-LD, Turtle, CSV, BibTeX, RIS) có thể tải về dưới dạng ZIP trong mục "Gói" ở cuối trang.

### Nguồn

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Tọa độ, câu chữ và độ chính xác trên trang chỉ là giá trị ví dụ minh họa.

### Nhân vật

Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật 1.3, AbaBot v2)

### Cần điền vào

- Giấy phép
- Địa chỉ công khai (khi bật GitHub Pages là `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Tensor laboratoriyasi — o‘qlarni sanasak ko‘rinadigan narsalar

Tenzorni «bir necha oʻqli raqamlar qutisi» sifatida boshlab, sohalar boʻyicha qoʻllanilishi, amallar, dekompozitsiya va oʻqitishdan oʻtib, jang oʻyini maxsus sonigacha **oʻzingiz ishga tushirib koʻrib** oʻrganadigan boshlovchilar uchun tushuntirish turkumi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradi.

- **To‘g‘ridan-to‘g‘ri ochish (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-07 · v1.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Sahifa | Asosiy savol | Nimalar ko‘rib chiqiladi | Jang |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | Seriya haqida, o‘rganish yo‘li, jang hisobi, W01 havolasi | — |
| 1-bob | [Tensor nima](01_what_is_tensor.uz.html) | Sonlarga bitta-bitta o‘q qo‘shsak nimani saqlaymiz? | Skalyar, vektor, matritsa, 3 o‘lchovli, 4 o‘lchovli (kubning qatori), shakl, kesim, partiya | Ochish va qayta yopish → Meva pashshasi g‘alaba |
| 2-bob | [Tensor xaritasi](02_tensor_map.uz.html) | Bir xil o‘q soni sohalarda nimani saqlaydi? | O‘q soni × soha 20 katakli xarita, asosiy o‘q, joylashtirish va to‘ldirish, kovariatsiya, koordinata o‘zgarishi | Qora-oq va rangli → AbaBot g‘alaba |
| 3-bob | [Tensor amallari](03_tensor_ops.uz.html) | Qaysi o‘qlar juftlashadi, qaysilari yo‘qoladi? | Broadcast, y = Ax, matritsa ko‘paytmasi va tartibi, permute va reshape, einsum | Sikl va vektorlashtirish → AbaBot g‘alaba |
| 4-bob | [Dekompozitsiya va o‘zgarish](04_decompose_change.uz.html) | Katta tensorni bo‘lakka ajratib asta-sekin o‘zgartirish mumkinmi? | Xos vektorlar, SVD, CP dekompozitsiyasi (ALS), gradient tushish, gradient tensori, metrik tensor (chuqur) | O‘rganish tezligi → shartli |
| Maxsus qism | [Doktor vs Yordamchi tensor jangi](sp_tensor_fight.uz.html) | Bitta jang o‘yinida qanday tensorlar ishlatiladi? | Buyruq one-hot (xususiyat muhandisligi), keyingi harakatni bashorat (chuqur o‘rganish), kombo va balans (optimallashtirish), bo‘sh sahna tavsiyasi (tensor to‘ldirish) | Yakuniy jang → Doktor 2 g‘alaba 1 mag‘lubiyat |

## Keyingi seriya
- [Neyron reaksiya laboratoriyasi](https://github.com/adminmrobo/neuron_reaction) — 4-bob gradient tushishidan keyin faollashtirish funksiyasi (1-qism), laboratoriya reaksiya tezligi musobaqasi (maxsus qism), orqaga tarqalish (2-qism, tayyorlanmoqda). [Ochish](https://adminmrobo.github.io/neuron_reaction/)

## Sahifada nima bor
- **Simulyatsiya:** barcha rasmlar va hisoblar (SVD, CP-ALS, gradient tushish, softmax regressiya, to‘liq qidiruv) sahifa ichida bajariladi. Ma’lumotlar urug‘i belgilangan tushuntirish modeli.
- **Jang:** har bobda Meva pashshasi tadqiqotchisi (shubhalanuvchi) va AbaBot (ishonchli) to‘qnashadi, g‘olib sahifa hisoblagan raqamlar bilan aniqlanadi. Maxsus qismda Doktor va Yordamchi o‘yinchi, Meva pashshasi tadqiqotchisi hakam, AbaBot hisob taxtasi.
- **O‘rganish yordamchisi:** atamalar uchun izohlar, 46 ta savoldan iborat tekshiruv, progress paneli.
- **Bilimlar indeksi va to‘plam:** har bobda tushunchalar grafi bo‘yicha qidiruv va ontologiya (JSON-LD·Turtle·CSV) hamda adabiyotlar (CSL-JSON·BibTeX·RIS) ZIP ko‘rinishida yuklab olinadigan bo‘lim bor.
- Bitta fayl bilan ishlaydi, tashqi so‘rovlar faqat veb shriftlar (Google Fonts). Brauzer xotirasidan foydalanmaydi.

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Muqova rasmlari holati
| Kalit | Holat | Ko‘rsatma |
|---|---|---|
| cover_index | Almashtirish muqovasi ishlatilmoqda | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Almashtirish muqovasi ishlatilmoqda | docs/COVER_01~04_*.md |
| cover_SP | Almashtirish muqovasi ishlatilmoqda | docs/COVER_sp_tensor_fight.md |

Rasm kelganda, har bir HTML dagi `<!-- lab-cover -->` bloki ichidagi `data-img` joyiga WebP (1600×900) sifatida joylang.

## Manbalar va adabiyotlar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Tushunchalar tuzilishida foydalanilgan ochiq infografikalar (Sciences KL, Mathematics Learning Page, @eeanimation, matharium va boshqalar) har bobning pastki qismida ko‘rsatilgan. Rasmlar ko‘chirilmagan, qaytadan chizilgan.
- Belgi rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Tekshirish kerak bo‘lgan adabiyot yozuvlari (sahifa, DOI va boshqalar) har bob to‘plam bo‘limidagi “Tekshirish ro‘yxati”da.

## Iqtibos
Ahn Sangsun (2026). Tensor laboratoriyasi (1–4-boblar, maxsus qism), v1.0. https://adminmrobo.github.io/what_is_tensor/index.uz.html

## Litsenziya
Muallif belgilaydi. Belgilanmaguncha faqat shaxsiy o‘rganish uchun ko‘rishga ruxsat.

---

## Bir repozitoriy · so‘z manzili laboratoriyasi (W01)

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradigan laboratoriya tushuntirish paneli.

![Kitob javonidagi to‘rt belgi](assets/img/sc_w01_hero.webp)

### Sahifa

| Raqam | Sarlavha | Fayllar |
|---|---|---|
| W01 | So‘zga manzil berish — one-hot kodlashdan so‘z embeddingigacha | [W01_word_embedding.html](W01_word_embedding.uz.html) |

W01 so‘zlarni sonlarga aylantirishning to‘rt usulini zina kabi ko‘taradi.

1. **Butun son** — kutubxona ro‘yxat raqami. Raqamning ma’nosi yo‘q tartib paydo bo‘ladi.
2. **One-hot kodlash** — har kitobga bitta katak. Barcha so‘z juftlari orasida o‘xshashlik 0, so‘zlar ko‘paysa matritsa V² bo‘lib o‘sadi.
3. **Qo‘lda belgilangan koordinatalar** — jins, maqom, yosh uchta o‘q. O‘xshash so‘zlar yaqin, vektor amallari bilan analogiya qilinadi. Yangi so‘z uchun atigi 3 ta koordinata qo‘shiladi.
4. **Kontekstdan o‘rganilgan koordinatalar** — birga uchrash soni → PPMI → SVD. O‘qlarni ma’lumot belgilaydi.

Jang: 8 ta analogiya masalasida one-hot (Meva pashshasi) 0.20, 3 o‘lchovli embedding (AbaBot) 1.00.

### Papka

| Yo‘l | Mazmun |
|---|---|
| `W01_word_embedding.html` | Tushuntirish sahifalari (belgi ifodalari fayl ichida, sahna rasmlari `assets/img/` da) |
| `index.html` | Mundarija |
| `assets/img/` | Fon va sahna WebP, kichik rasmlar, ulashish oldindan ko‘rinishi |
| `assets/img/src/` | Olingan rasm asllari |
| `docs/IMG_W01_word_embedding.md` | Tasvir ishlab chiqarish texnik topshirig‘i |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Bilim grafi, seriya ro‘yxati |

Ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, BibTeX, RIS) sahifaning eng pastidagi «Toʻplam» boʻlimidan ZIP shaklida yuklab olinishi mumkin.

### Manba

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Sahifadagi koordinatalar, gaplar va aniqlik qiymatlari tushuntirish uchun misol qiymatlar hisoblanadi.

### Belgi

Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami 1.3, AbaBot v2)

### Toʻldirilishi kerak

- Litsenziya
- Ochiq manzil (GitHub Pages yoqilganda `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="en"></a>

# Tensor Lab — what you see when you count the axes

A beginner-friendly series that starts with tensors as "number boxes with several axes" and works through uses in each field, operations, decomposition, and learning, all the way to the fighting-game special, **by running everything yourself**. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Page | Core question | What it covers | Showdown |
|---|---|---|---|---|
| Index | [index.html](index.en.html) | — | Series guide, how to study, showdown scorecard, shortcut to W01 | — |
| Ch. 1 | [What is a tensor?](01_what_is_tensor.en.html) | What do you get when you add one axis at a time to a number? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold and fold again → Fruit Fly wins |
| Ch. 2 | [Tensor map](02_tensor_map.en.html) | What does the same axis count hold in each field? | A 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs. color → AbaBot wins |
| Ch. 3 | [Tensor operations](03_tensor_ops.en.html) | Which axes get paired, and which ones disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs. vectorization → AbaBot wins |
| Ch. 4 | [Decomposition and change](04_decompose_change.en.html) | Can a large tensor be split apart and changed little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| Special episode | [Doctor vs. Assistant tensor showdown](sp_tensor_fight.en.html) | What tensors show up in a single match of a fighting game? | Command one-hot (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank scene recommendation (tensor completion) | Final showdown → Doctor wins 2–1 |

## Next series
- [Neuron Reaction Lab](https://github.com/adminmrobo/neuron_reaction) — activation functions (episode 01), which follow on from Chapter 4 gradient descent; lab reaction-speed contest (special episode); backpropagation (episode 02, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulations:** every figure and calculation (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) runs directly on the page. The data are illustrative models with fixed seeds.
- **Showdowns:** in each chapter the Fruit Fly Researcher (the skeptic) and AbaBot (the confident one) face off, and the page computes the verdict from the numbers. In the special episode the Doctor and the Assistant are the players, the Fruit Fly Researcher is the referee, and AbaBot keeps score.
- **Learning aids:** term tooltips, 46 check-your-understanding quiz questions, and a progress bar.
- **Knowledge index and bundle:** each chapter has a concept-graph search and a section to download the ontology (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It runs from a single file, and the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository layout
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When an image arrives, place it as WebP (1600×900) in the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Public infographics referenced for concept design (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed at the bottom of each chapter. Figures were not copied; they were redrawn from scratch.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items that need checking (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's bundle section.

## Citation
Ahn, S. (2026). Tensor Lab (Chapters 1–4, special episode), v1.0. https://adminmrobo.github.io/what_is_tensor/index.en.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · Word-address lab (W01)

Written by Ahn Sangsun (CEO, M-Robo Inc.)

A lab commentary dashboard hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

![Four characters in front of a bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | Files |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.en.html) |

W01 climbs a ladder of four ways to turn words into numbers.

1. **Integer ID** — a library accession number. It creates an order among IDs that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and as the vocabulary grows the matrix grows as V².
3. **Hand-set coordinates** — three axes: gender, status, age. Similar words sit close together, and analogies work with vector arithmetic. A new word only needs 3 new coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Showdown: on 8 analogy questions, one-hot (Fruit Fly) scores 0.20, the 3-axis embedding (AbaBot) scores 1.00.

### Folder

| Path | Content |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions inside the files, scene images in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received images |
| `docs/IMG_W01_word_embedding.md` | Image production specification |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

The ontology and bibliography package (JSON-LD, Turtle, CSV, BibTeX, RIS) can be downloaded as a ZIP from "Package" at the bottom of the page.

### Sources

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

The coordinates, sentences, and accuracy figures on this page are illustrative example values.

### Characters

Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack 1.3, AbaBot v2)

### Items to fill in

- License
- Public address (once GitHub Pages is enabled: `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="zh"></a>

# 张量实验室 — 数清楚轴，就能看见东西

这是一个面向初学者的系列讲解，从“带有多个轴的数字盒子”开始，经过各领域用途、运算、分解与学习，最终在格斗游戏特别篇中**亲手运行**。由博士、助手（Haru）、果蝇研究员和算盘宝主持。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/what_is_tensor/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · 2026-11-07 · v1.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 页面 | 核心问题 | 内容 | 对决 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | 系列导览、学习路径、对决成绩单、W01 快捷入口 | — |
| 第 1 章 | [什么是张量](01_what_is_tensor.zh.html) | 给数字增加一个轴，会装下什么？ | 标量·向量·矩阵·3 阶·4 阶（立方体的一条线），形状、切片、批次 | 展开后再折叠 → 果蝇胜 |
| 第 2 章 | [张量地图](02_tensor_map.zh.html) | 同样的轴数在各领域分别装载什么？ | 阶数 × 领域 20 格地图、枢轴、嵌入与填充、协方差、坐标变换 | 黑白 vs 彩色 → 算盘宝胜 |
| 第 3 章 | [张量运算](03_tensor_ops.zh.html) | 哪些轴会配对，哪些轴会消失？ | 广播、y = Ax、矩阵乘法与相乘顺序、permute·reshape、einsum | 循环 vs 向量化 → 算盘宝胜 |
| 第 4 章 | [分解与变化](04_decompose_change.zh.html) | 能否把大张量拆开，并一点点改变它？ | 特征向量、SVD、CP 分解（ALS）、梯度下降、梯度张量、度量张量（进阶） | 学习率 → 有条件 |
| 特别篇 | [博士 vs 助手 张量对决](sp_tensor_fight.zh.html) | 一场格斗游戏中会用到什么样的张量？ | 指令独热（特征工程）、下一招预测（深度学习）、连击与平衡（最优化）、空格场景推荐（张量补全） | 最终对决 → 博士 2 胜 1 负 |

## 下一系列
- [神经元反应实验室](https://github.com/adminmrobo/neuron_reaction) — 从第 4 章梯度下降延伸出的激活函数（第 01 篇）、实验室反应速度大赛（特别篇）、反向传播（第 02 篇，筹备中）。[直接查看](https://adminmrobo.github.io/neuron_reaction/)

## 页面内容
- **模拟：**所有图表与计算（SVD、CP-ALS、梯度下降、softmax 回归、穷举搜索）都在页面内直接进行。数据为固定种子的说明用模型。
- **对决：**每章由果蝇研究员（持怀疑态度的一方）与算盘宝（持确信态度的一方）对决，胜负由页面计算的数字决定。特别篇中博士与助手为选手，果蝇研究员担任裁判，算盘宝担任记分板。
- **学习辅助：**术语气泡、46 道随堂测验、进度条。
- **知识索引与资料包：**每章有概念图检索，以及可下载 ZIP 的本体（JSON-LD·Turtle·CSV）与参考文献（CSL-JSON·BibTeX·RIS）板块。
- 单个文件即可运行，除网页字体（Google Fonts）外不发出外部请求。不使用浏览器存储。

## 仓库结构
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 封面图片现状
| 键 | 状态 | 说明 |
|---|---|---|
| cover_index | 正在使用替代封面 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 正在使用替代封面 | docs/COVER_01~04_*.md |
| cover_SP | 正在使用替代封面 | docs/COVER_sp_tensor_fight.md |

收到图片后，请将其（WebP，1600×900）放入各 HTML 中 `<!-- lab-cover -->` 块内的 `data-img` 位置。

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 构思时参考的公开信息图（Sciences KL、Mathematics Learning Page、@eeanimation、matharium 等）已列在各章页脚。图片未搬用，均为重新绘制。
- 角色画作：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 需要确认的文献条目（页码、DOI 等）列在各章资料包板块的“待确认列表”中。

## 引用
安相善 (2026). 张量实验室（第 1–4 章、特别篇）, v1.0. https://adminmrobo.github.io/what_is_tensor/index.zh.html

## 许可
将由作者另行确定。确定之前，仅允许个人学习用途的阅览。

---

## 同一仓库 · 词语地址 实验室（W01）

作者 · 安相善（M-Robo 公司 CEO）

由博士、助手（Haru）、果蝇研究员和算盘宝主持的实验室讲解仪表板。

![书架前的四个角色](assets/img/sc_w01_hero.webp)

### 页面

| 编号 | 标题 | 文件 |
|---|---|---|
| W01 | 为单词赋予地址 — 从独热编码到词嵌入 | [W01_word_embedding.html](W01_word_embedding.zh.html) |

W01 以阶梯的方式介绍将单词转换为数字的四种方法。

1. **整数编号** — 如图书馆的登记号。编号中会产生没有意义的顺序。
2. **独热编码** — 每本书一个勾选框。任意两个单词的相似度都为 0，且单词增加时矩阵会以 V² 增长。
3. **人工指定坐标** — 性别、地位、年龄三个轴。相近的单词靠近，并可通过向量运算进行类比。新增单词只需增加 3 个坐标。
4. **从上下文学到的坐标** — 共现次数 → PPMI → SVD。轴由数据决定。

对决：8 道类比题中，独热（果蝇）0.20，3 轴嵌入（算盘宝）1.00。

### 文件夹

| 路径 | 内容 |
|---|---|
| `W01_word_embedding.html` | 讲解页面（角色表情在文件内，场景图片在 `assets/img/`） |
| `index.html` | 目录 |
| `assets/img/` | 背景与场景 WebP、缩略图、分享预览 |
| `assets/img/src/` | 收到的图片原件 |
| `docs/IMG_W01_word_embedding.md` | 图片制作规范 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 知识图谱、系列登记簿 |

本体·文献包（JSON-LD、Turtle、CSV、BibTeX、RIS）可在页面底部的「数据包」中以 ZIP 下载。

### 出处

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

页面中的坐标、句子和准确率均为说明用示例值。

### 角色

角色插画：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 1.3，算盘宝 v2）

### 待填写内容

- 许可
- 公开地址（开启 GitHub Pages 后为 `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="ja"></a>

# テンソル研究室 — 軸を数えると見えるもの

A beginner's guide that starts from tensors as "number boxes with several axes" and, through field applications, operations, decomposition, and learning, takes you **hands-on** all the way to the fighting-game special edition. Professor · Assistant (Hal) · Fruit-fly researcher · Abbabot are your guides.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ja.html
- Written by Ahn Sangsun (M-Robo Co., Ltd. CEO) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. If you arrive at a translated URL, it opens as is.
- Append something like `?lang=en` to the URL to open directly in that language.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| 言語 | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | Page | Core question | What it covers | Match |
|---|---|---|---|---|
| Index | [index.html](index.ja.html) | — | Series guide, learning path, match scorecard, W01 link | — |
| 1章 | [What is a tensor](01_what_is_tensor.ja.html) | What do you hold when you add one axis to a number at a time? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold then refold → Fruit fly wins |
| 2章 | [Tensor map](02_tensor_map.ja.html) | What does the same axis count hold in different fields? | 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs color → Abbabot wins |
| 3章 | [Tensor operations](03_tensor_ops.ja.html) | Which axes are paired, and which disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs vectorization → Abbabot wins |
| 4章 | [Decomposition and change](04_decompose_change.ja.html) | Can you split a big tensor and change it little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| 特別編 | [Professor vs Assistant tensor battle](sp_tensor_fight.ja.html) | What tensors show up in one fighting-game match? | One-hot command (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank-scene recommendation (tensor completion) | Final battle → Professor wins 2–1 |

## 次のシリーズ
- [Neuron reaction lab](https://github.com/adminmrobo/neuron_reaction) — continues from Chapter 4's gradient descent with activation functions (Part 1), the lab reaction-speed contest (special edition), and backpropagation (Part 2, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulation:** all figures and computations (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) run directly on the page. Data are illustrative models with fixed seeds.
- **Battles:** each chapter pits the fruit-fly researcher (the skeptic) against Abbabot (the confident one), and the winner is decided by numbers the page computes. The special edition has the professor and assistant as the fighters, with the fruit-fly researcher as referee and Abbabot as scorekeeper.
- **Learning aids:** term tooltips, 46 check-yourself quiz questions, and a progress bar.
- **Knowledge index and kits:** each chapter has a concept-graph search, and a section to download ontologies (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It works from a single file; the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository structure
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When a picture arrives, put it as WebP (1600×900) into the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- The public infographics referenced for the concept outlines (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed in each chapter's footer. The figures were redrawn rather than reproduced.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items needing verification (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's kit section.

## Citation
Ahn Sangsun (2026). Tensor Lab (Ch. 1–4, special edition), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ja.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · word-address lab (W01)

Written by Ahn Sangsun (M-Robo Co., Ltd. CEO)

A lab commentary dashboard hosted by the Professor, Assistant (Hal), the Fruit-fly researcher, and Abbabot.

![Four characters in front of the bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | ファイル |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.ja.html) |

W01 climbs four rungs of a ladder for turning words into numbers.

1. **Integer IDs** — like library accession numbers. The numbering introduces an order that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and the matrix grows as V² as vocabulary grows.
3. **Hand-chosen coordinates** — three axes: gender, status, age. Similar words sit close, and analogies work via vector arithmetic. A new word needs only 3 more coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Battle: on 8 analogy problems, one-hot (fruit fly) scores 0.20, the 3-axis embedding (Abbabot) scores 1.00.

### Folder

| Path | 内容 |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions are in the file, scene pictures in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received pictures |
| `docs/IMG_W01_word_embedding.md` | Image production spec |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

オントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・BibTeX・RIS）は、ページ最下部の「パッケージ」からZIPでダウンロードできます。

### 出典

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

ページ内の座標・文・正解率は説明用の例示値です。

### キャラクター

キャラクター画像: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック1.3、アバボットv2）

### 記入欄

- License
- 公開URL（GitHub Pagesを有効にすると `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="uz"></a>

# Tensor laboratoriyasi — o‘qlarni sanasak ko‘rinadigan narsalar

Tenzorni «bir necha oʻqli raqamlar qutisi» sifatida boshlab, sohalar boʻyicha qoʻllanilishi, amallar, dekompozitsiya va oʻqitishdan oʻtib, jang oʻyini maxsus sonigacha **oʻzingiz ishga tushirib koʻrib** oʻrganadigan boshlovchilar uchun tushuntirish turkumi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradi.

- **To‘g‘ridan-to‘g‘ri ochish (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-07 · v1.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Sahifa | Asosiy savol | Nimalar ko‘rib chiqiladi | Jang |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | Seriya haqida, o‘rganish yo‘li, jang hisobi, W01 havolasi | — |
| 1-bob | [Tensor nima](01_what_is_tensor.uz.html) | Sonlarga bitta-bitta o‘q qo‘shsak nimani saqlaymiz? | Skalyar, vektor, matritsa, 3 o‘lchovli, 4 o‘lchovli (kubning qatori), shakl, kesim, partiya | Ochish va qayta yopish → Meva pashshasi g‘alaba |
| 2-bob | [Tensor xaritasi](02_tensor_map.uz.html) | Bir xil o‘q soni sohalarda nimani saqlaydi? | O‘q soni × soha 20 katakli xarita, asosiy o‘q, joylashtirish va to‘ldirish, kovariatsiya, koordinata o‘zgarishi | Qora-oq va rangli → AbaBot g‘alaba |
| 3-bob | [Tensor amallari](03_tensor_ops.uz.html) | Qaysi o‘qlar juftlashadi, qaysilari yo‘qoladi? | Broadcast, y = Ax, matritsa ko‘paytmasi va tartibi, permute va reshape, einsum | Sikl va vektorlashtirish → AbaBot g‘alaba |
| 4-bob | [Dekompozitsiya va o‘zgarish](04_decompose_change.uz.html) | Katta tensorni bo‘lakka ajratib asta-sekin o‘zgartirish mumkinmi? | Xos vektorlar, SVD, CP dekompozitsiyasi (ALS), gradient tushish, gradient tensori, metrik tensor (chuqur) | O‘rganish tezligi → shartli |
| Maxsus qism | [Doktor vs Yordamchi tensor jangi](sp_tensor_fight.uz.html) | Bitta jang o‘yinida qanday tensorlar ishlatiladi? | Buyruq one-hot (xususiyat muhandisligi), keyingi harakatni bashorat (chuqur o‘rganish), kombo va balans (optimallashtirish), bo‘sh sahna tavsiyasi (tensor to‘ldirish) | Yakuniy jang → Doktor 2 g‘alaba 1 mag‘lubiyat |

## Keyingi seriya
- [Neyron reaksiya laboratoriyasi](https://github.com/adminmrobo/neuron_reaction) — 4-bob gradient tushishidan keyin faollashtirish funksiyasi (1-qism), laboratoriya reaksiya tezligi musobaqasi (maxsus qism), orqaga tarqalish (2-qism, tayyorlanmoqda). [Ochish](https://adminmrobo.github.io/neuron_reaction/)

## Sahifada nima bor
- **Simulyatsiya:** barcha rasmlar va hisoblar (SVD, CP-ALS, gradient tushish, softmax regressiya, to‘liq qidiruv) sahifa ichida bajariladi. Ma’lumotlar urug‘i belgilangan tushuntirish modeli.
- **Jang:** har bobda Meva pashshasi tadqiqotchisi (shubhalanuvchi) va AbaBot (ishonchli) to‘qnashadi, g‘olib sahifa hisoblagan raqamlar bilan aniqlanadi. Maxsus qismda Doktor va Yordamchi o‘yinchi, Meva pashshasi tadqiqotchisi hakam, AbaBot hisob taxtasi.
- **O‘rganish yordamchisi:** atamalar uchun izohlar, 46 ta savoldan iborat tekshiruv, progress paneli.
- **Bilimlar indeksi va to‘plam:** har bobda tushunchalar grafi bo‘yicha qidiruv va ontologiya (JSON-LD·Turtle·CSV) hamda adabiyotlar (CSL-JSON·BibTeX·RIS) ZIP ko‘rinishida yuklab olinadigan bo‘lim bor.
- Bitta fayl bilan ishlaydi, tashqi so‘rovlar faqat veb shriftlar (Google Fonts). Brauzer xotirasidan foydalanmaydi.

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Muqova rasmlari holati
| Kalit | Holat | Ko‘rsatma |
|---|---|---|
| cover_index | Almashtirish muqovasi ishlatilmoqda | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Almashtirish muqovasi ishlatilmoqda | docs/COVER_01~04_*.md |
| cover_SP | Almashtirish muqovasi ishlatilmoqda | docs/COVER_sp_tensor_fight.md |

Rasm kelganda, har bir HTML dagi `<!-- lab-cover -->` bloki ichidagi `data-img` joyiga WebP (1600×900) sifatida joylang.

## Manbalar va adabiyotlar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Tushunchalar tuzilishida foydalanilgan ochiq infografikalar (Sciences KL, Mathematics Learning Page, @eeanimation, matharium va boshqalar) har bobning pastki qismida ko‘rsatilgan. Rasmlar ko‘chirilmagan, qaytadan chizilgan.
- Belgi rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Tekshirish kerak bo‘lgan adabiyot yozuvlari (sahifa, DOI va boshqalar) har bob to‘plam bo‘limidagi “Tekshirish ro‘yxati”da.

## Iqtibos
Ahn Sangsun (2026). Tensor laboratoriyasi (1–4-boblar, maxsus qism), v1.0. https://adminmrobo.github.io/what_is_tensor/index.uz.html

## Litsenziya
Muallif belgilaydi. Belgilanmaguncha faqat shaxsiy o‘rganish uchun ko‘rishga ruxsat.

---

## Bir repozitoriy · so‘z manzili laboratoriyasi (W01)

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradigan laboratoriya tushuntirish paneli.

![Kitob javonidagi to‘rt belgi](assets/img/sc_w01_hero.webp)

### Sahifa

| Raqam | Sarlavha | Fayllar |
|---|---|---|
| W01 | So‘zga manzil berish — one-hot kodlashdan so‘z embeddingigacha | [W01_word_embedding.html](W01_word_embedding.uz.html) |

W01 so‘zlarni sonlarga aylantirishning to‘rt usulini zina kabi ko‘taradi.

1. **Butun son** — kutubxona ro‘yxat raqami. Raqamning ma’nosi yo‘q tartib paydo bo‘ladi.
2. **One-hot kodlash** — har kitobga bitta katak. Barcha so‘z juftlari orasida o‘xshashlik 0, so‘zlar ko‘paysa matritsa V² bo‘lib o‘sadi.
3. **Qo‘lda belgilangan koordinatalar** — jins, maqom, yosh uchta o‘q. O‘xshash so‘zlar yaqin, vektor amallari bilan analogiya qilinadi. Yangi so‘z uchun atigi 3 ta koordinata qo‘shiladi.
4. **Kontekstdan o‘rganilgan koordinatalar** — birga uchrash soni → PPMI → SVD. O‘qlarni ma’lumot belgilaydi.

Jang: 8 ta analogiya masalasida one-hot (Meva pashshasi) 0.20, 3 o‘lchovli embedding (AbaBot) 1.00.

### Papka

| Yo‘l | Mazmun |
|---|---|
| `W01_word_embedding.html` | Tushuntirish sahifalari (belgi ifodalari fayl ichida, sahna rasmlari `assets/img/` da) |
| `index.html` | Mundarija |
| `assets/img/` | Fon va sahna WebP, kichik rasmlar, ulashish oldindan ko‘rinishi |
| `assets/img/src/` | Olingan rasm asllari |
| `docs/IMG_W01_word_embedding.md` | Tasvir ishlab chiqarish texnik topshirig‘i |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Bilim grafi, seriya ro‘yxati |

Ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, BibTeX, RIS) sahifaning eng pastidagi «Toʻplam» boʻlimidan ZIP shaklida yuklab olinishi mumkin.

### Manba

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Sahifadagi koordinatalar, gaplar va aniqlik qiymatlari tushuntirish uchun misol qiymatlar hisoblanadi.

### Belgi

Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami 1.3, AbaBot v2)

### Toʻldirilishi kerak

- Litsenziya
- Ochiq manzil (GitHub Pages yoqilganda `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ru"></a>

# Лаборатория тензоров — что видно, когда считаешь оси

Вводная серия для начинающих о тензорах: начинаем с «ящика с числами, у которого несколько осей», идём через применения в разных областях, операции, разложение и обучение и доходим до спецвыпуска про файтинг — **с живыми расчётами**. Ведущие: Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · 2026-11-07 · v1.0 · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в оригинале на корейском и в 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроет перевод на этом языке. Если вы зашли по адресу перевода, он откроется без перенаправления.
- Добавьте в конце адреса, например, `?lang=en`, чтобы сразу открыть на этом языке.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание

| Глава | Страница | Ключевой вопрос | Что рассматривается | Поединок |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | Введение в серию, путь обучения, таблица поединков, ссылка на W01 | — |
| Глава 1 | [Что такое тензор](01_what_is_tensor.ru.html) | Что будет, если добавить к числу ещё одну ось? | Скаляр, вектор, матрица, тензор 3-го и 4-го порядка (строка кубика), форма, срезы, батчи | Раскрыть и свернуть обратно → Победа дрозофилы |
| Глава 2 | [Карта тензоров](02_tensor_map.ru.html) | Что означает одна и та же ось в разных областях? | Карта 20 клеток: порядок × область, опорные точки, эмбеддинги и паддинг, ковариация, преобразование координат | Чёрно-белое или цветное → Победил АбаБот |
| Глава 3 | [Операции с тензорами](03_tensor_ops.ru.html) | Какие оси спариваются, а какие исчезают? | Broadcasting, y = Ax, матричное умножение и порядок умножения, permute и reshape, einsum | Цикл или векторизация → Победил АбаБот |
| Глава 4 | [Разложение и изменение](04_decompose_change.ru.html) | Можно ли разбить большой тензор на части и менять его понемногу? | Собственные векторы, SVD, CP-разложение (ALS), градиентный спуск, тензор градиента, метрический тензор (углублённо) | Скорость обучения → условно |
| Спецвыпуск | [Тензорный поединок Доктор против ассистента](sp_tensor_fight.ru.html) | Какой тензор используется в одном поединке файтинга? | One-hot команды (конструирование признаков), предсказание следующего приёма (глубокое обучение), комбо и баланс (оптимизация), рекомендация пустых сцен (заполнение тензора) | Финальный поединок → Доктор 2 : 1 |

## Следующая серия
- [Лаборатория нейронных реакций](https://github.com/adminmrobo/neuron_reaction) — продолжение градиентного спуска из главы 4: функции активации (ч. 1), спецвыпуск про соревнование по скорости реакции в лаборатории, обратное распространение ошибки (ч. 2, готовится). [Открыть](https://adminmrobo.github.io/neuron_reaction/)

## Что есть на странице
- **Симуляция:** все графики и вычисления (SVD, CP-ALS, градиентный спуск, softmax-регрессия, полный перебор) выполняются прямо на странице. Данные — иллюстративные модели с фиксированным seed.
- **Поединки:** в каждой главе Исследователь-дрозофила (сомневающийся) и АбаБот (уверенный) сражаются, а победителя определяют числа, которые вычисляет страница. В спецвыпуске бойцы — Доктор и ассистент, судья — Исследователь-дрозофила, табло — АбаБот.
- **Помощник в обучении:** всплывающие подсказки с терминами, 46 вопросов для проверки, индикатор прогресса.
- **Индекс знаний и пакет:** в каждой главе есть поиск по графу понятий и раздел, где можно скачать онтологию (JSON-LD, Turtle, CSV) и библиографию (CSL-JSON, BibTeX, RIS) в ZIP.
- Работает из одного файла; внешние запросы — только веб-шрифты (Google Fonts). Хранилище браузера не используется.

## Структура репозитория
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Статус обложек
| Ключ | Статус | Инструкция |
|---|---|---|
| cover_index | Используется запасная обложка | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Используется запасная обложка | docs/COVER_01~04_*.md |
| cover_SP | Используется запасная обложка | docs/COVER_sp_tensor_fight.md |

Когда картинка будет получена, вставьте её в WebP (1600×900) в место `data-img` внутри блока `<!-- lab-cover -->` каждого HTML.

## Источники и ссылки
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Открытые инфографики, на которые опирались при составлении понятий (Sciences KL, Mathematics Learning Page, @eeanimation, matharium и др.), указаны внизу каждой главы. Картинки не перенесены, нарисованы заново.
- Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Библиографические записи, требующие проверки (страницы, DOI и т. п.), перечислены в разделе «Список для проверки» пакета каждой главы.

## Цитирование
Ан Сансон (2026). Лаборатория тензоров (главы 1–4, спецвыпуск), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ru.html

## Лицензия
Будет определена автором. До тех пор разрешён только просмотр для личного обучения.

---

## Тот же репозиторий · лаборатория адресов слов (W01)

Текст · Ан Сансон (генеральный директор M-Robo)

Панель исследовательских разборов, которую ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

![Четыре персонажа у полки](assets/img/sc_w01_hero.webp)

### Страница

| Номер | Название | Файлы |
|---|---|---|
| W01 | Присваиваем адреса словам — от one-hot кодирования до векторов слов | [W01_word_embedding.html](W01_word_embedding.ru.html) |

W01 идёт по лестнице из четырёх способов превратить слова в числа.

1. **Целочисленный номер** — регистрационный номер в библиотеке. У номеров появляется порядок, которого нет по смыслу.
2. **One-hot кодирование** — у каждой книги свой чекбокс. Схожесть любой пары слов равна 0, а при росте словаря матрица разрастается до V².
3. **Вручную заданные координаты** — три оси: пол, статус, возраст. Похожие слова оказываются рядом, и через векторные операции можно делать аналогии. Новое слово добавляет лишь 3 координаты.
4. **Координаты, выученные из контекста** — счёт совместной встречаемости → PPMI → SVD. Оси задаёт сами данные.

Поединок: на 8 задачах аналогии one-hot (дрозофила) — 0.20, 3-осевой эмбеддинг (АбаБот) — 1.00.

### Папка

| Путь | Содержание |
|---|---|
| `W01_word_embedding.html` | Страницы разборов (выражения персонажей — внутри файла, картинки сцен — в `assets/img/`) |
| `index.html` | Оглавление |
| `assets/img/` | Фоны и сцены в WebP, миниатюры, предпросмотр для шаринга |
| `assets/img/src/` | Исходные полученные картинки |
| `docs/IMG_W01_word_embedding.md` | Спецификация для создания изображений |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Граф знаний, реестр серий |

Пакет онтологии и библиографии (JSON-LD, Turtle, CSV, BibTeX, RIS) можно скачать архивом ZIP в разделе «Пакет» внизу страницы.

### Источник

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Координаты, формулировки и точность на странице — примерные значения для пояснения.

### Персонаж

Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей 1.3, АбаБот v2)

### Что нужно заполнить

- Лицензия
- Публичный адрес (после включения GitHub Pages — `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="vi"></a>

# Phòng nghiên cứu tensor — đếm trục để thấy

Loạt bài hướng dẫn cho người mới, bắt đầu từ "hộp số có nhiều trục", qua các lĩnh vực ứng dụng, phép tính, phân rã và học, đến phần đặc biệt về game đối kháng — **vừa xem vừa tự chạy thử**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

- **Xem ngay (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 2026-11-07 · v1.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc banner 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Trang | Câu hỏi chính | Nội dung | Đối đầu |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | Hướng dẫn loạt bài, lộ trình học, bảng điểm đối đầu, đường tắt W01 | — |
| Chương 1 | [Tensor là gì](01_what_is_tensor.vi.html) | Thêm một trục vào con số thì sẽ chứa gì? | Vô hướng·vector·ma trận·tensor 3 chiều·4 chiều (dãy khối), shape, lát cắt, batch | Mở ra rồi gấp lại → Ruồi giấm thắng |
| Chương 2 | [Bản đồ tensor](02_tensor_map.vi.html) | Cùng số trục thì mỗi lĩnh vực chứa gì? | Bản đồ 20 ô bậc × lĩnh vực, pivot, embedding·padding, hiệp phương sai, biến đổi tọa độ | Đen trắng vs màu → AbaBot thắng |
| Chương 3 | [Phép toán tensor](03_tensor_ops.vi.html) | Trục nào được ghép cặp và trục nào biến mất? | Broadcast, y = Ax, nhân ma trận và thứ tự nhân, permute·reshape, einsum | Vòng lặp vs vector hóa → AbaBot thắng |
| Chương 4 | [Phân rã và thay đổi](04_decompose_change.vi.html) | Có thể chia nhỏ tensor lớn và thay đổi dần không? | Vector riêng, SVD, phân rã CP (ALS), hạ gradient, tensor gradient, tensor metric (nâng cao) | Tốc độ học → có điều kiện |
| Phần đặc biệt | [Tiến sĩ vs Trợ lý — trận đấu tensor](sp_tensor_fight.vi.html) | Trong một trận game đối kháng sẽ xử lý tensor nào? | Lệnh one-hot (kỹ thuật đặc trưng), dự đoán kỹ thuật tiếp theo (học sâu), combo·cân bằng (tối ưu), gợi ý cảnh trống (hoàn thiện tensor) | Trận chung kết → Tiến sĩ thắng 2–1 |

## Loạt bài tiếp theo
- [Phòng nghiên cứu phản xạ nơ-ron](https://github.com/adminmrobo/neuron_reaction) — hàm kích hoạt (tập 01) tiếp nối hạ gradient ở chương 4, phần đặc biệt thi phản xạ, lan truyền ngược (tập 02, sắp ra). [Xem ngay](https://adminmrobo.github.io/neuron_reaction/)

## Những gì có trong trang
- **Mô phỏng:** Mọi hình và phép tính (SVD, CP-ALS, hạ gradient, hồi quy softmax, vét cạn) đều được chạy ngay trên trang. Dữ liệu là mô hình minh họa với hạt giống cố định.
- **Đối đầu:** Mỗi chương, Nhà nghiên cứu Ruồi giấm (bên hoài nghi) và AbaBot (bên tự tin) đối đầu, kết quả do trang tính bằng con số. Phần đặc biệt có Tiến sĩ và Trợ lý làm tuyển thủ, Nhà nghiên cứu Ruồi giấm làm trọng tài, AbaBot làm bảng điểm.
- **Trợ giúp học:** Bong bóng giải thích thuật ngữ, 46 câu hỏi kiểm tra, thanh tiến độ.
- **Chỉ mục tri thức·gói tải:** Mỗi chương có tìm kiếm trong đồ thị khái niệm, và mục tải về ZIP gồm ontology (JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).
- Chạy bằng một tệp duy nhất, ngoài ra chỉ tải phông web (Google Fonts). Không dùng bộ nhớ trình duyệt.

## Cấu trúc kho
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Tình trạng ảnh bìa
| Khóa | Trạng thái | Hướng dẫn |
|---|---|---|
| cover_index | Đang dùng ảnh bìa thay thế | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Đang dùng ảnh bìa thay thế | docs/COVER_01~04_*.md |
| cover_SP | Đang dùng ảnh bìa thay thế | docs/COVER_sp_tensor_fight.md |

Khi có ảnh, đặt WebP (1600×900) vào ô `data-img` trong khối `<!-- lab-cover -->` của từng HTML.

## Nguồn và tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Các infographic công khai tham khảo khi xây dựng khái niệm (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, v.v.) được ghi ở chân trang từng chương. Hình không sao chép mà vẽ lại mới.
- Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Các mục thư mục cần kiểm tra (số trang, DOI, v.v.) có trong "Danh sách cần kiểm tra" ở phần gói của từng chương.

## Trích dẫn
Ahn Sangsun (2026). Phòng nghiên cứu tensor (chương 1–4, phần đặc biệt), v1.0. https://adminmrobo.github.io/what_is_tensor/index.vi.html

## Giấy phép
Tác giả sẽ quyết định. Cho đến lúc đó chỉ cho phép xem với mục đích học tập cá nhân.

---

## Cùng kho · Phòng nghiên cứu địa chỉ từ (W01)

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Bảng điều khiển giải thích của phòng nghiên cứu do Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

![Bốn nhân vật trước kệ sách](assets/img/sc_w01_hero.webp)

### Trang

| Số | Tiêu đề | Tệp |
|---|---|---|
| W01 | Gắn địa chỉ cho từ — từ one-hot đến word embedding | [W01_word_embedding.html](W01_word_embedding.vi.html) |

W01 leo qua bốn bậc để biến từ thành số.

1. **Số thứ tự** — như số đăng ký thư viện. Thứ tự không có ý nghĩa.
2. **One-hot** — mỗi sách một ô đánh dấu. Độ tương đồng mọi cặp từ bằng 0, và khi số từ tăng ma trận lớn lên V².
3. **Tọa độ đặt bằng tay** — ba trục giới tính·địa vị·tuổi. Từ gần nhau thì gần nhau, và phép toán vector cho phép suy luận. Từ mới chỉ thêm 3 tọa độ.
4. **Tọa độ học từ ngữ cảnh** — số lần đồng xuất hiện → PPMI → SVD. Trục do dữ liệu quyết định.

Đối đầu: trong 8 bài suy luận, one-hot (Ruồi giấm) 0,20, embedding 3 trục (AbaBot) 1,00.

### Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `W01_word_embedding.html` | Trang giải thích (biểu cảm nhân vật nằm trong tệp, ảnh cảnh trong `assets/img/`) |
| `index.html` | Mục lục |
| `assets/img/` | Ảnh nền·cảnh WebP, ảnh thu nhỏ, ảnh xem trước khi chia sẻ |
| `assets/img/src/` | Ảnh gốc đã nhận |
| `docs/IMG_W01_word_embedding.md` | Bản đặc tả tạo ảnh |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Đồ thị tri thức, danh mục loạt bài |

Gói bản thể học · thư mục (JSON-LD, Turtle, CSV, BibTeX, RIS) có thể tải về dưới dạng ZIP trong mục "Gói" ở cuối trang.

### Nguồn

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Tọa độ, câu chữ và độ chính xác trên trang chỉ là giá trị ví dụ minh họa.

### Nhân vật

Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật 1.3, AbaBot v2)

### Cần điền vào

- Giấy phép
- Địa chỉ công khai (khi bật GitHub Pages là `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория тензоров — что видно, когда считаешь оси

Вводная серия для начинающих о тензорах: начинаем с «ящика с числами, у которого несколько осей», идём через применения в разных областях, операции, разложение и обучение и доходим до спецвыпуска про файтинг — **с живыми расчётами**. Ведущие: Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · 2026-11-07 · v1.0 · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в оригинале на корейском и в 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроет перевод на этом языке. Если вы зашли по адресу перевода, он откроется без перенаправления.
- Добавьте в конце адреса, например, `?lang=en`, чтобы сразу открыть на этом языке.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание

| Глава | Страница | Ключевой вопрос | Что рассматривается | Поединок |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | Введение в серию, путь обучения, таблица поединков, ссылка на W01 | — |
| Глава 1 | [Что такое тензор](01_what_is_tensor.ru.html) | Что будет, если добавить к числу ещё одну ось? | Скаляр, вектор, матрица, тензор 3-го и 4-го порядка (строка кубика), форма, срезы, батчи | Раскрыть и свернуть обратно → Победа дрозофилы |
| Глава 2 | [Карта тензоров](02_tensor_map.ru.html) | Что означает одна и та же ось в разных областях? | Карта 20 клеток: порядок × область, опорные точки, эмбеддинги и паддинг, ковариация, преобразование координат | Чёрно-белое или цветное → Победил АбаБот |
| Глава 3 | [Операции с тензорами](03_tensor_ops.ru.html) | Какие оси спариваются, а какие исчезают? | Broadcasting, y = Ax, матричное умножение и порядок умножения, permute и reshape, einsum | Цикл или векторизация → Победил АбаБот |
| Глава 4 | [Разложение и изменение](04_decompose_change.ru.html) | Можно ли разбить большой тензор на части и менять его понемногу? | Собственные векторы, SVD, CP-разложение (ALS), градиентный спуск, тензор градиента, метрический тензор (углублённо) | Скорость обучения → условно |
| Спецвыпуск | [Тензорный поединок Доктор против ассистента](sp_tensor_fight.ru.html) | Какой тензор используется в одном поединке файтинга? | One-hot команды (конструирование признаков), предсказание следующего приёма (глубокое обучение), комбо и баланс (оптимизация), рекомендация пустых сцен (заполнение тензора) | Финальный поединок → Доктор 2 : 1 |

## Следующая серия
- [Лаборатория нейронных реакций](https://github.com/adminmrobo/neuron_reaction) — продолжение градиентного спуска из главы 4: функции активации (ч. 1), спецвыпуск про соревнование по скорости реакции в лаборатории, обратное распространение ошибки (ч. 2, готовится). [Открыть](https://adminmrobo.github.io/neuron_reaction/)

## Что есть на странице
- **Симуляция:** все графики и вычисления (SVD, CP-ALS, градиентный спуск, softmax-регрессия, полный перебор) выполняются прямо на странице. Данные — иллюстративные модели с фиксированным seed.
- **Поединки:** в каждой главе Исследователь-дрозофила (сомневающийся) и АбаБот (уверенный) сражаются, а победителя определяют числа, которые вычисляет страница. В спецвыпуске бойцы — Доктор и ассистент, судья — Исследователь-дрозофила, табло — АбаБот.
- **Помощник в обучении:** всплывающие подсказки с терминами, 46 вопросов для проверки, индикатор прогресса.
- **Индекс знаний и пакет:** в каждой главе есть поиск по графу понятий и раздел, где можно скачать онтологию (JSON-LD, Turtle, CSV) и библиографию (CSL-JSON, BibTeX, RIS) в ZIP.
- Работает из одного файла; внешние запросы — только веб-шрифты (Google Fonts). Хранилище браузера не используется.

## Структура репозитория
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Статус обложек
| Ключ | Статус | Инструкция |
|---|---|---|
| cover_index | Используется запасная обложка | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Используется запасная обложка | docs/COVER_01~04_*.md |
| cover_SP | Используется запасная обложка | docs/COVER_sp_tensor_fight.md |

Когда картинка будет получена, вставьте её в WebP (1600×900) в место `data-img` внутри блока `<!-- lab-cover -->` каждого HTML.

## Источники и ссылки
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Открытые инфографики, на которые опирались при составлении понятий (Sciences KL, Mathematics Learning Page, @eeanimation, matharium и др.), указаны внизу каждой главы. Картинки не перенесены, нарисованы заново.
- Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Библиографические записи, требующие проверки (страницы, DOI и т. п.), перечислены в разделе «Список для проверки» пакета каждой главы.

## Цитирование
Ан Сансон (2026). Лаборатория тензоров (главы 1–4, спецвыпуск), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ru.html

## Лицензия
Будет определена автором. До тех пор разрешён только просмотр для личного обучения.

---

## Тот же репозиторий · лаборатория адресов слов (W01)

Текст · Ан Сансон (генеральный директор M-Robo)

Панель исследовательских разборов, которую ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

![Четыре персонажа у полки](assets/img/sc_w01_hero.webp)

### Страница

| Номер | Название | Файлы |
|---|---|---|
| W01 | Присваиваем адреса словам — от one-hot кодирования до векторов слов | [W01_word_embedding.html](W01_word_embedding.ru.html) |

W01 идёт по лестнице из четырёх способов превратить слова в числа.

1. **Целочисленный номер** — регистрационный номер в библиотеке. У номеров появляется порядок, которого нет по смыслу.
2. **One-hot кодирование** — у каждой книги свой чекбокс. Схожесть любой пары слов равна 0, а при росте словаря матрица разрастается до V².
3. **Вручную заданные координаты** — три оси: пол, статус, возраст. Похожие слова оказываются рядом, и через векторные операции можно делать аналогии. Новое слово добавляет лишь 3 координаты.
4. **Координаты, выученные из контекста** — счёт совместной встречаемости → PPMI → SVD. Оси задаёт сами данные.

Поединок: на 8 задачах аналогии one-hot (дрозофила) — 0.20, 3-осевой эмбеддинг (АбаБот) — 1.00.

### Папка

| Путь | Содержание |
|---|---|
| `W01_word_embedding.html` | Страницы разборов (выражения персонажей — внутри файла, картинки сцен — в `assets/img/`) |
| `index.html` | Оглавление |
| `assets/img/` | Фоны и сцены в WebP, миниатюры, предпросмотр для шаринга |
| `assets/img/src/` | Исходные полученные картинки |
| `docs/IMG_W01_word_embedding.md` | Спецификация для создания изображений |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Граф знаний, реестр серий |

Пакет онтологии и библиографии (JSON-LD, Turtle, CSV, BibTeX, RIS) можно скачать архивом ZIP в разделе «Пакет» внизу страницы.

### Источник

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Координаты, формулировки и точность на странице — примерные значения для пояснения.

### Персонаж

Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей 1.3, АбаБот v2)

### Что нужно заполнить

- Лицензия
- Публичный адрес (после включения GitHub Pages — `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="en"></a>

# Tensor Lab — what you see when you count the axes

A beginner-friendly series that starts with tensors as "number boxes with several axes" and works through uses in each field, operations, decomposition, and learning, all the way to the fighting-game special, **by running everything yourself**. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Page | Core question | What it covers | Showdown |
|---|---|---|---|---|
| Index | [index.html](index.en.html) | — | Series guide, how to study, showdown scorecard, shortcut to W01 | — |
| Ch. 1 | [What is a tensor?](01_what_is_tensor.en.html) | What do you get when you add one axis at a time to a number? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold and fold again → Fruit Fly wins |
| Ch. 2 | [Tensor map](02_tensor_map.en.html) | What does the same axis count hold in each field? | A 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs. color → AbaBot wins |
| Ch. 3 | [Tensor operations](03_tensor_ops.en.html) | Which axes get paired, and which ones disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs. vectorization → AbaBot wins |
| Ch. 4 | [Decomposition and change](04_decompose_change.en.html) | Can a large tensor be split apart and changed little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| Special episode | [Doctor vs. Assistant tensor showdown](sp_tensor_fight.en.html) | What tensors show up in a single match of a fighting game? | Command one-hot (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank scene recommendation (tensor completion) | Final showdown → Doctor wins 2–1 |

## Next series
- [Neuron Reaction Lab](https://github.com/adminmrobo/neuron_reaction) — activation functions (episode 01), which follow on from Chapter 4 gradient descent; lab reaction-speed contest (special episode); backpropagation (episode 02, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulations:** every figure and calculation (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) runs directly on the page. The data are illustrative models with fixed seeds.
- **Showdowns:** in each chapter the Fruit Fly Researcher (the skeptic) and AbaBot (the confident one) face off, and the page computes the verdict from the numbers. In the special episode the Doctor and the Assistant are the players, the Fruit Fly Researcher is the referee, and AbaBot keeps score.
- **Learning aids:** term tooltips, 46 check-your-understanding quiz questions, and a progress bar.
- **Knowledge index and bundle:** each chapter has a concept-graph search and a section to download the ontology (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It runs from a single file, and the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository layout
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When an image arrives, place it as WebP (1600×900) in the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Public infographics referenced for concept design (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed at the bottom of each chapter. Figures were not copied; they were redrawn from scratch.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items that need checking (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's bundle section.

## Citation
Ahn, S. (2026). Tensor Lab (Chapters 1–4, special episode), v1.0. https://adminmrobo.github.io/what_is_tensor/index.en.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · Word-address lab (W01)

Written by Ahn Sangsun (CEO, M-Robo Inc.)

A lab commentary dashboard hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

![Four characters in front of a bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | Files |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.en.html) |

W01 climbs a ladder of four ways to turn words into numbers.

1. **Integer ID** — a library accession number. It creates an order among IDs that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and as the vocabulary grows the matrix grows as V².
3. **Hand-set coordinates** — three axes: gender, status, age. Similar words sit close together, and analogies work with vector arithmetic. A new word only needs 3 new coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Showdown: on 8 analogy questions, one-hot (Fruit Fly) scores 0.20, the 3-axis embedding (AbaBot) scores 1.00.

### Folder

| Path | Content |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions inside the files, scene images in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received images |
| `docs/IMG_W01_word_embedding.md` | Image production specification |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

The ontology and bibliography package (JSON-LD, Turtle, CSV, BibTeX, RIS) can be downloaded as a ZIP from "Package" at the bottom of the page.

### Sources

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

The coordinates, sentences, and accuracy figures on this page are illustrative example values.

### Characters

Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack 1.3, AbaBot v2)

### Items to fill in

- License
- Public address (once GitHub Pages is enabled: `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="zh"></a>

# 张量实验室 — 数清楚轴，就能看见东西

这是一个面向初学者的系列讲解，从“带有多个轴的数字盒子”开始，经过各领域用途、运算、分解与学习，最终在格斗游戏特别篇中**亲手运行**。由博士、助手（Haru）、果蝇研究员和算盘宝主持。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/what_is_tensor/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · 2026-11-07 · v1.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 页面 | 核心问题 | 内容 | 对决 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | 系列导览、学习路径、对决成绩单、W01 快捷入口 | — |
| 第 1 章 | [什么是张量](01_what_is_tensor.zh.html) | 给数字增加一个轴，会装下什么？ | 标量·向量·矩阵·3 阶·4 阶（立方体的一条线），形状、切片、批次 | 展开后再折叠 → 果蝇胜 |
| 第 2 章 | [张量地图](02_tensor_map.zh.html) | 同样的轴数在各领域分别装载什么？ | 阶数 × 领域 20 格地图、枢轴、嵌入与填充、协方差、坐标变换 | 黑白 vs 彩色 → 算盘宝胜 |
| 第 3 章 | [张量运算](03_tensor_ops.zh.html) | 哪些轴会配对，哪些轴会消失？ | 广播、y = Ax、矩阵乘法与相乘顺序、permute·reshape、einsum | 循环 vs 向量化 → 算盘宝胜 |
| 第 4 章 | [分解与变化](04_decompose_change.zh.html) | 能否把大张量拆开，并一点点改变它？ | 特征向量、SVD、CP 分解（ALS）、梯度下降、梯度张量、度量张量（进阶） | 学习率 → 有条件 |
| 特别篇 | [博士 vs 助手 张量对决](sp_tensor_fight.zh.html) | 一场格斗游戏中会用到什么样的张量？ | 指令独热（特征工程）、下一招预测（深度学习）、连击与平衡（最优化）、空格场景推荐（张量补全） | 最终对决 → 博士 2 胜 1 负 |

## 下一系列
- [神经元反应实验室](https://github.com/adminmrobo/neuron_reaction) — 从第 4 章梯度下降延伸出的激活函数（第 01 篇）、实验室反应速度大赛（特别篇）、反向传播（第 02 篇，筹备中）。[直接查看](https://adminmrobo.github.io/neuron_reaction/)

## 页面内容
- **模拟：**所有图表与计算（SVD、CP-ALS、梯度下降、softmax 回归、穷举搜索）都在页面内直接进行。数据为固定种子的说明用模型。
- **对决：**每章由果蝇研究员（持怀疑态度的一方）与算盘宝（持确信态度的一方）对决，胜负由页面计算的数字决定。特别篇中博士与助手为选手，果蝇研究员担任裁判，算盘宝担任记分板。
- **学习辅助：**术语气泡、46 道随堂测验、进度条。
- **知识索引与资料包：**每章有概念图检索，以及可下载 ZIP 的本体（JSON-LD·Turtle·CSV）与参考文献（CSL-JSON·BibTeX·RIS）板块。
- 单个文件即可运行，除网页字体（Google Fonts）外不发出外部请求。不使用浏览器存储。

## 仓库结构
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 封面图片现状
| 键 | 状态 | 说明 |
|---|---|---|
| cover_index | 正在使用替代封面 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 正在使用替代封面 | docs/COVER_01~04_*.md |
| cover_SP | 正在使用替代封面 | docs/COVER_sp_tensor_fight.md |

收到图片后，请将其（WebP，1600×900）放入各 HTML 中 `<!-- lab-cover -->` 块内的 `data-img` 位置。

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 构思时参考的公开信息图（Sciences KL、Mathematics Learning Page、@eeanimation、matharium 等）已列在各章页脚。图片未搬用，均为重新绘制。
- 角色画作：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 需要确认的文献条目（页码、DOI 等）列在各章资料包板块的“待确认列表”中。

## 引用
安相善 (2026). 张量实验室（第 1–4 章、特别篇）, v1.0. https://adminmrobo.github.io/what_is_tensor/index.zh.html

## 许可
将由作者另行确定。确定之前，仅允许个人学习用途的阅览。

---

## 同一仓库 · 词语地址 实验室（W01）

作者 · 安相善（M-Robo 公司 CEO）

由博士、助手（Haru）、果蝇研究员和算盘宝主持的实验室讲解仪表板。

![书架前的四个角色](assets/img/sc_w01_hero.webp)

### 页面

| 编号 | 标题 | 文件 |
|---|---|---|
| W01 | 为单词赋予地址 — 从独热编码到词嵌入 | [W01_word_embedding.html](W01_word_embedding.zh.html) |

W01 以阶梯的方式介绍将单词转换为数字的四种方法。

1. **整数编号** — 如图书馆的登记号。编号中会产生没有意义的顺序。
2. **独热编码** — 每本书一个勾选框。任意两个单词的相似度都为 0，且单词增加时矩阵会以 V² 增长。
3. **人工指定坐标** — 性别、地位、年龄三个轴。相近的单词靠近，并可通过向量运算进行类比。新增单词只需增加 3 个坐标。
4. **从上下文学到的坐标** — 共现次数 → PPMI → SVD。轴由数据决定。

对决：8 道类比题中，独热（果蝇）0.20，3 轴嵌入（算盘宝）1.00。

### 文件夹

| 路径 | 内容 |
|---|---|
| `W01_word_embedding.html` | 讲解页面（角色表情在文件内，场景图片在 `assets/img/`） |
| `index.html` | 目录 |
| `assets/img/` | 背景与场景 WebP、缩略图、分享预览 |
| `assets/img/src/` | 收到的图片原件 |
| `docs/IMG_W01_word_embedding.md` | 图片制作规范 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 知识图谱、系列登记簿 |

本体·文献包（JSON-LD、Turtle、CSV、BibTeX、RIS）可在页面底部的「数据包」中以 ZIP 下载。

### 出处

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

页面中的坐标、句子和准确率均为说明用示例值。

### 角色

角色插画：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 1.3，算盘宝 v2）

### 待填写内容

- 许可
- 公开地址（开启 GitHub Pages 后为 `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="ja"></a>

# テンソル研究室 — 軸を数えると見えるもの

A beginner's guide that starts from tensors as "number boxes with several axes" and, through field applications, operations, decomposition, and learning, takes you **hands-on** all the way to the fighting-game special edition. Professor · Assistant (Hal) · Fruit-fly researcher · Abbabot are your guides.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ja.html
- Written by Ahn Sangsun (M-Robo Co., Ltd. CEO) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. If you arrive at a translated URL, it opens as is.
- Append something like `?lang=en` to the URL to open directly in that language.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| 言語 | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | Page | Core question | What it covers | Match |
|---|---|---|---|---|
| Index | [index.html](index.ja.html) | — | Series guide, learning path, match scorecard, W01 link | — |
| 1章 | [What is a tensor](01_what_is_tensor.ja.html) | What do you hold when you add one axis to a number at a time? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold then refold → Fruit fly wins |
| 2章 | [Tensor map](02_tensor_map.ja.html) | What does the same axis count hold in different fields? | 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs color → Abbabot wins |
| 3章 | [Tensor operations](03_tensor_ops.ja.html) | Which axes are paired, and which disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs vectorization → Abbabot wins |
| 4章 | [Decomposition and change](04_decompose_change.ja.html) | Can you split a big tensor and change it little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| 特別編 | [Professor vs Assistant tensor battle](sp_tensor_fight.ja.html) | What tensors show up in one fighting-game match? | One-hot command (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank-scene recommendation (tensor completion) | Final battle → Professor wins 2–1 |

## 次のシリーズ
- [Neuron reaction lab](https://github.com/adminmrobo/neuron_reaction) — continues from Chapter 4's gradient descent with activation functions (Part 1), the lab reaction-speed contest (special edition), and backpropagation (Part 2, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulation:** all figures and computations (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) run directly on the page. Data are illustrative models with fixed seeds.
- **Battles:** each chapter pits the fruit-fly researcher (the skeptic) against Abbabot (the confident one), and the winner is decided by numbers the page computes. The special edition has the professor and assistant as the fighters, with the fruit-fly researcher as referee and Abbabot as scorekeeper.
- **Learning aids:** term tooltips, 46 check-yourself quiz questions, and a progress bar.
- **Knowledge index and kits:** each chapter has a concept-graph search, and a section to download ontologies (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It works from a single file; the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository structure
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When a picture arrives, put it as WebP (1600×900) into the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- The public infographics referenced for the concept outlines (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed in each chapter's footer. The figures were redrawn rather than reproduced.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items needing verification (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's kit section.

## Citation
Ahn Sangsun (2026). Tensor Lab (Ch. 1–4, special edition), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ja.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · word-address lab (W01)

Written by Ahn Sangsun (M-Robo Co., Ltd. CEO)

A lab commentary dashboard hosted by the Professor, Assistant (Hal), the Fruit-fly researcher, and Abbabot.

![Four characters in front of the bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | ファイル |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.ja.html) |

W01 climbs four rungs of a ladder for turning words into numbers.

1. **Integer IDs** — like library accession numbers. The numbering introduces an order that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and the matrix grows as V² as vocabulary grows.
3. **Hand-chosen coordinates** — three axes: gender, status, age. Similar words sit close, and analogies work via vector arithmetic. A new word needs only 3 more coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Battle: on 8 analogy problems, one-hot (fruit fly) scores 0.20, the 3-axis embedding (Abbabot) scores 1.00.

### Folder

| Path | 内容 |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions are in the file, scene pictures in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received pictures |
| `docs/IMG_W01_word_embedding.md` | Image production spec |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

オントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・BibTeX・RIS）は、ページ最下部の「パッケージ」からZIPでダウンロードできます。

### 出典

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

ページ内の座標・文・正解率は説明用の例示値です。

### キャラクター

キャラクター画像: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック1.3、アバボットv2）

### 記入欄

- License
- 公開URL（GitHub Pagesを有効にすると `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="uz"></a>

# Tensor laboratoriyasi — o‘qlarni sanasak ko‘rinadigan narsalar

Tenzorni «bir necha oʻqli raqamlar qutisi» sifatida boshlab, sohalar boʻyicha qoʻllanilishi, amallar, dekompozitsiya va oʻqitishdan oʻtib, jang oʻyini maxsus sonigacha **oʻzingiz ishga tushirib koʻrib** oʻrganadigan boshlovchilar uchun tushuntirish turkumi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradi.

- **To‘g‘ridan-to‘g‘ri ochish (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-07 · v1.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Sahifa | Asosiy savol | Nimalar ko‘rib chiqiladi | Jang |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | Seriya haqida, o‘rganish yo‘li, jang hisobi, W01 havolasi | — |
| 1-bob | [Tensor nima](01_what_is_tensor.uz.html) | Sonlarga bitta-bitta o‘q qo‘shsak nimani saqlaymiz? | Skalyar, vektor, matritsa, 3 o‘lchovli, 4 o‘lchovli (kubning qatori), shakl, kesim, partiya | Ochish va qayta yopish → Meva pashshasi g‘alaba |
| 2-bob | [Tensor xaritasi](02_tensor_map.uz.html) | Bir xil o‘q soni sohalarda nimani saqlaydi? | O‘q soni × soha 20 katakli xarita, asosiy o‘q, joylashtirish va to‘ldirish, kovariatsiya, koordinata o‘zgarishi | Qora-oq va rangli → AbaBot g‘alaba |
| 3-bob | [Tensor amallari](03_tensor_ops.uz.html) | Qaysi o‘qlar juftlashadi, qaysilari yo‘qoladi? | Broadcast, y = Ax, matritsa ko‘paytmasi va tartibi, permute va reshape, einsum | Sikl va vektorlashtirish → AbaBot g‘alaba |
| 4-bob | [Dekompozitsiya va o‘zgarish](04_decompose_change.uz.html) | Katta tensorni bo‘lakka ajratib asta-sekin o‘zgartirish mumkinmi? | Xos vektorlar, SVD, CP dekompozitsiyasi (ALS), gradient tushish, gradient tensori, metrik tensor (chuqur) | O‘rganish tezligi → shartli |
| Maxsus qism | [Doktor vs Yordamchi tensor jangi](sp_tensor_fight.uz.html) | Bitta jang o‘yinida qanday tensorlar ishlatiladi? | Buyruq one-hot (xususiyat muhandisligi), keyingi harakatni bashorat (chuqur o‘rganish), kombo va balans (optimallashtirish), bo‘sh sahna tavsiyasi (tensor to‘ldirish) | Yakuniy jang → Doktor 2 g‘alaba 1 mag‘lubiyat |

## Keyingi seriya
- [Neyron reaksiya laboratoriyasi](https://github.com/adminmrobo/neuron_reaction) — 4-bob gradient tushishidan keyin faollashtirish funksiyasi (1-qism), laboratoriya reaksiya tezligi musobaqasi (maxsus qism), orqaga tarqalish (2-qism, tayyorlanmoqda). [Ochish](https://adminmrobo.github.io/neuron_reaction/)

## Sahifada nima bor
- **Simulyatsiya:** barcha rasmlar va hisoblar (SVD, CP-ALS, gradient tushish, softmax regressiya, to‘liq qidiruv) sahifa ichida bajariladi. Ma’lumotlar urug‘i belgilangan tushuntirish modeli.
- **Jang:** har bobda Meva pashshasi tadqiqotchisi (shubhalanuvchi) va AbaBot (ishonchli) to‘qnashadi, g‘olib sahifa hisoblagan raqamlar bilan aniqlanadi. Maxsus qismda Doktor va Yordamchi o‘yinchi, Meva pashshasi tadqiqotchisi hakam, AbaBot hisob taxtasi.
- **O‘rganish yordamchisi:** atamalar uchun izohlar, 46 ta savoldan iborat tekshiruv, progress paneli.
- **Bilimlar indeksi va to‘plam:** har bobda tushunchalar grafi bo‘yicha qidiruv va ontologiya (JSON-LD·Turtle·CSV) hamda adabiyotlar (CSL-JSON·BibTeX·RIS) ZIP ko‘rinishida yuklab olinadigan bo‘lim bor.
- Bitta fayl bilan ishlaydi, tashqi so‘rovlar faqat veb shriftlar (Google Fonts). Brauzer xotirasidan foydalanmaydi.

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Muqova rasmlari holati
| Kalit | Holat | Ko‘rsatma |
|---|---|---|
| cover_index | Almashtirish muqovasi ishlatilmoqda | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Almashtirish muqovasi ishlatilmoqda | docs/COVER_01~04_*.md |
| cover_SP | Almashtirish muqovasi ishlatilmoqda | docs/COVER_sp_tensor_fight.md |

Rasm kelganda, har bir HTML dagi `<!-- lab-cover -->` bloki ichidagi `data-img` joyiga WebP (1600×900) sifatida joylang.

## Manbalar va adabiyotlar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Tushunchalar tuzilishida foydalanilgan ochiq infografikalar (Sciences KL, Mathematics Learning Page, @eeanimation, matharium va boshqalar) har bobning pastki qismida ko‘rsatilgan. Rasmlar ko‘chirilmagan, qaytadan chizilgan.
- Belgi rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Tekshirish kerak bo‘lgan adabiyot yozuvlari (sahifa, DOI va boshqalar) har bob to‘plam bo‘limidagi “Tekshirish ro‘yxati”da.

## Iqtibos
Ahn Sangsun (2026). Tensor laboratoriyasi (1–4-boblar, maxsus qism), v1.0. https://adminmrobo.github.io/what_is_tensor/index.uz.html

## Litsenziya
Muallif belgilaydi. Belgilanmaguncha faqat shaxsiy o‘rganish uchun ko‘rishga ruxsat.

---

## Bir repozitoriy · so‘z manzili laboratoriyasi (W01)

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradigan laboratoriya tushuntirish paneli.

![Kitob javonidagi to‘rt belgi](assets/img/sc_w01_hero.webp)

### Sahifa

| Raqam | Sarlavha | Fayllar |
|---|---|---|
| W01 | So‘zga manzil berish — one-hot kodlashdan so‘z embeddingigacha | [W01_word_embedding.html](W01_word_embedding.uz.html) |

W01 so‘zlarni sonlarga aylantirishning to‘rt usulini zina kabi ko‘taradi.

1. **Butun son** — kutubxona ro‘yxat raqami. Raqamning ma’nosi yo‘q tartib paydo bo‘ladi.
2. **One-hot kodlash** — har kitobga bitta katak. Barcha so‘z juftlari orasida o‘xshashlik 0, so‘zlar ko‘paysa matritsa V² bo‘lib o‘sadi.
3. **Qo‘lda belgilangan koordinatalar** — jins, maqom, yosh uchta o‘q. O‘xshash so‘zlar yaqin, vektor amallari bilan analogiya qilinadi. Yangi so‘z uchun atigi 3 ta koordinata qo‘shiladi.
4. **Kontekstdan o‘rganilgan koordinatalar** — birga uchrash soni → PPMI → SVD. O‘qlarni ma’lumot belgilaydi.

Jang: 8 ta analogiya masalasida one-hot (Meva pashshasi) 0.20, 3 o‘lchovli embedding (AbaBot) 1.00.

### Papka

| Yo‘l | Mazmun |
|---|---|
| `W01_word_embedding.html` | Tushuntirish sahifalari (belgi ifodalari fayl ichida, sahna rasmlari `assets/img/` da) |
| `index.html` | Mundarija |
| `assets/img/` | Fon va sahna WebP, kichik rasmlar, ulashish oldindan ko‘rinishi |
| `assets/img/src/` | Olingan rasm asllari |
| `docs/IMG_W01_word_embedding.md` | Tasvir ishlab chiqarish texnik topshirig‘i |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Bilim grafi, seriya ro‘yxati |

Ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, BibTeX, RIS) sahifaning eng pastidagi «Toʻplam» boʻlimidan ZIP shaklida yuklab olinishi mumkin.

### Manba

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Sahifadagi koordinatalar, gaplar va aniqlik qiymatlari tushuntirish uchun misol qiymatlar hisoblanadi.

### Belgi

Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami 1.3, AbaBot v2)

### Toʻldirilishi kerak

- Litsenziya
- Ochiq manzil (GitHub Pages yoqilganda `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ru"></a>

# Лаборатория тензоров — что видно, когда считаешь оси

Вводная серия для начинающих о тензорах: начинаем с «ящика с числами, у которого несколько осей», идём через применения в разных областях, операции, разложение и обучение и доходим до спецвыпуска про файтинг — **с живыми расчётами**. Ведущие: Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · 2026-11-07 · v1.0 · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в оригинале на корейском и в 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроет перевод на этом языке. Если вы зашли по адресу перевода, он откроется без перенаправления.
- Добавьте в конце адреса, например, `?lang=en`, чтобы сразу открыть на этом языке.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание

| Глава | Страница | Ключевой вопрос | Что рассматривается | Поединок |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | Введение в серию, путь обучения, таблица поединков, ссылка на W01 | — |
| Глава 1 | [Что такое тензор](01_what_is_tensor.ru.html) | Что будет, если добавить к числу ещё одну ось? | Скаляр, вектор, матрица, тензор 3-го и 4-го порядка (строка кубика), форма, срезы, батчи | Раскрыть и свернуть обратно → Победа дрозофилы |
| Глава 2 | [Карта тензоров](02_tensor_map.ru.html) | Что означает одна и та же ось в разных областях? | Карта 20 клеток: порядок × область, опорные точки, эмбеддинги и паддинг, ковариация, преобразование координат | Чёрно-белое или цветное → Победил АбаБот |
| Глава 3 | [Операции с тензорами](03_tensor_ops.ru.html) | Какие оси спариваются, а какие исчезают? | Broadcasting, y = Ax, матричное умножение и порядок умножения, permute и reshape, einsum | Цикл или векторизация → Победил АбаБот |
| Глава 4 | [Разложение и изменение](04_decompose_change.ru.html) | Можно ли разбить большой тензор на части и менять его понемногу? | Собственные векторы, SVD, CP-разложение (ALS), градиентный спуск, тензор градиента, метрический тензор (углублённо) | Скорость обучения → условно |
| Спецвыпуск | [Тензорный поединок Доктор против ассистента](sp_tensor_fight.ru.html) | Какой тензор используется в одном поединке файтинга? | One-hot команды (конструирование признаков), предсказание следующего приёма (глубокое обучение), комбо и баланс (оптимизация), рекомендация пустых сцен (заполнение тензора) | Финальный поединок → Доктор 2 : 1 |

## Следующая серия
- [Лаборатория нейронных реакций](https://github.com/adminmrobo/neuron_reaction) — продолжение градиентного спуска из главы 4: функции активации (ч. 1), спецвыпуск про соревнование по скорости реакции в лаборатории, обратное распространение ошибки (ч. 2, готовится). [Открыть](https://adminmrobo.github.io/neuron_reaction/)

## Что есть на странице
- **Симуляция:** все графики и вычисления (SVD, CP-ALS, градиентный спуск, softmax-регрессия, полный перебор) выполняются прямо на странице. Данные — иллюстративные модели с фиксированным seed.
- **Поединки:** в каждой главе Исследователь-дрозофила (сомневающийся) и АбаБот (уверенный) сражаются, а победителя определяют числа, которые вычисляет страница. В спецвыпуске бойцы — Доктор и ассистент, судья — Исследователь-дрозофила, табло — АбаБот.
- **Помощник в обучении:** всплывающие подсказки с терминами, 46 вопросов для проверки, индикатор прогресса.
- **Индекс знаний и пакет:** в каждой главе есть поиск по графу понятий и раздел, где можно скачать онтологию (JSON-LD, Turtle, CSV) и библиографию (CSL-JSON, BibTeX, RIS) в ZIP.
- Работает из одного файла; внешние запросы — только веб-шрифты (Google Fonts). Хранилище браузера не используется.

## Структура репозитория
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Статус обложек
| Ключ | Статус | Инструкция |
|---|---|---|
| cover_index | Используется запасная обложка | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Используется запасная обложка | docs/COVER_01~04_*.md |
| cover_SP | Используется запасная обложка | docs/COVER_sp_tensor_fight.md |

Когда картинка будет получена, вставьте её в WebP (1600×900) в место `data-img` внутри блока `<!-- lab-cover -->` каждого HTML.

## Источники и ссылки
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Открытые инфографики, на которые опирались при составлении понятий (Sciences KL, Mathematics Learning Page, @eeanimation, matharium и др.), указаны внизу каждой главы. Картинки не перенесены, нарисованы заново.
- Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Библиографические записи, требующие проверки (страницы, DOI и т. п.), перечислены в разделе «Список для проверки» пакета каждой главы.

## Цитирование
Ан Сансон (2026). Лаборатория тензоров (главы 1–4, спецвыпуск), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ru.html

## Лицензия
Будет определена автором. До тех пор разрешён только просмотр для личного обучения.

---

## Тот же репозиторий · лаборатория адресов слов (W01)

Текст · Ан Сансон (генеральный директор M-Robo)

Панель исследовательских разборов, которую ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

![Четыре персонажа у полки](assets/img/sc_w01_hero.webp)

### Страница

| Номер | Название | Файлы |
|---|---|---|
| W01 | Присваиваем адреса словам — от one-hot кодирования до векторов слов | [W01_word_embedding.html](W01_word_embedding.ru.html) |

W01 идёт по лестнице из четырёх способов превратить слова в числа.

1. **Целочисленный номер** — регистрационный номер в библиотеке. У номеров появляется порядок, которого нет по смыслу.
2. **One-hot кодирование** — у каждой книги свой чекбокс. Схожесть любой пары слов равна 0, а при росте словаря матрица разрастается до V².
3. **Вручную заданные координаты** — три оси: пол, статус, возраст. Похожие слова оказываются рядом, и через векторные операции можно делать аналогии. Новое слово добавляет лишь 3 координаты.
4. **Координаты, выученные из контекста** — счёт совместной встречаемости → PPMI → SVD. Оси задаёт сами данные.

Поединок: на 8 задачах аналогии one-hot (дрозофила) — 0.20, 3-осевой эмбеддинг (АбаБот) — 1.00.

### Папка

| Путь | Содержание |
|---|---|
| `W01_word_embedding.html` | Страницы разборов (выражения персонажей — внутри файла, картинки сцен — в `assets/img/`) |
| `index.html` | Оглавление |
| `assets/img/` | Фоны и сцены в WebP, миниатюры, предпросмотр для шаринга |
| `assets/img/src/` | Исходные полученные картинки |
| `docs/IMG_W01_word_embedding.md` | Спецификация для создания изображений |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Граф знаний, реестр серий |

Пакет онтологии и библиографии (JSON-LD, Turtle, CSV, BibTeX, RIS) можно скачать архивом ZIP в разделе «Пакет» внизу страницы.

### Источник

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Координаты, формулировки и точность на странице — примерные значения для пояснения.

### Персонаж

Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей 1.3, АбаБот v2)

### Что нужно заполнить

- Лицензия
- Публичный адрес (после включения GitHub Pages — `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="vi"></a>

# Phòng nghiên cứu tensor — đếm trục để thấy

Loạt bài hướng dẫn cho người mới, bắt đầu từ "hộp số có nhiều trục", qua các lĩnh vực ứng dụng, phép tính, phân rã và học, đến phần đặc biệt về game đối kháng — **vừa xem vừa tự chạy thử**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

- **Xem ngay (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 2026-11-07 · v1.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc banner 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Trang | Câu hỏi chính | Nội dung | Đối đầu |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | Hướng dẫn loạt bài, lộ trình học, bảng điểm đối đầu, đường tắt W01 | — |
| Chương 1 | [Tensor là gì](01_what_is_tensor.vi.html) | Thêm một trục vào con số thì sẽ chứa gì? | Vô hướng·vector·ma trận·tensor 3 chiều·4 chiều (dãy khối), shape, lát cắt, batch | Mở ra rồi gấp lại → Ruồi giấm thắng |
| Chương 2 | [Bản đồ tensor](02_tensor_map.vi.html) | Cùng số trục thì mỗi lĩnh vực chứa gì? | Bản đồ 20 ô bậc × lĩnh vực, pivot, embedding·padding, hiệp phương sai, biến đổi tọa độ | Đen trắng vs màu → AbaBot thắng |
| Chương 3 | [Phép toán tensor](03_tensor_ops.vi.html) | Trục nào được ghép cặp và trục nào biến mất? | Broadcast, y = Ax, nhân ma trận và thứ tự nhân, permute·reshape, einsum | Vòng lặp vs vector hóa → AbaBot thắng |
| Chương 4 | [Phân rã và thay đổi](04_decompose_change.vi.html) | Có thể chia nhỏ tensor lớn và thay đổi dần không? | Vector riêng, SVD, phân rã CP (ALS), hạ gradient, tensor gradient, tensor metric (nâng cao) | Tốc độ học → có điều kiện |
| Phần đặc biệt | [Tiến sĩ vs Trợ lý — trận đấu tensor](sp_tensor_fight.vi.html) | Trong một trận game đối kháng sẽ xử lý tensor nào? | Lệnh one-hot (kỹ thuật đặc trưng), dự đoán kỹ thuật tiếp theo (học sâu), combo·cân bằng (tối ưu), gợi ý cảnh trống (hoàn thiện tensor) | Trận chung kết → Tiến sĩ thắng 2–1 |

## Loạt bài tiếp theo
- [Phòng nghiên cứu phản xạ nơ-ron](https://github.com/adminmrobo/neuron_reaction) — hàm kích hoạt (tập 01) tiếp nối hạ gradient ở chương 4, phần đặc biệt thi phản xạ, lan truyền ngược (tập 02, sắp ra). [Xem ngay](https://adminmrobo.github.io/neuron_reaction/)

## Những gì có trong trang
- **Mô phỏng:** Mọi hình và phép tính (SVD, CP-ALS, hạ gradient, hồi quy softmax, vét cạn) đều được chạy ngay trên trang. Dữ liệu là mô hình minh họa với hạt giống cố định.
- **Đối đầu:** Mỗi chương, Nhà nghiên cứu Ruồi giấm (bên hoài nghi) và AbaBot (bên tự tin) đối đầu, kết quả do trang tính bằng con số. Phần đặc biệt có Tiến sĩ và Trợ lý làm tuyển thủ, Nhà nghiên cứu Ruồi giấm làm trọng tài, AbaBot làm bảng điểm.
- **Trợ giúp học:** Bong bóng giải thích thuật ngữ, 46 câu hỏi kiểm tra, thanh tiến độ.
- **Chỉ mục tri thức·gói tải:** Mỗi chương có tìm kiếm trong đồ thị khái niệm, và mục tải về ZIP gồm ontology (JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).
- Chạy bằng một tệp duy nhất, ngoài ra chỉ tải phông web (Google Fonts). Không dùng bộ nhớ trình duyệt.

## Cấu trúc kho
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Tình trạng ảnh bìa
| Khóa | Trạng thái | Hướng dẫn |
|---|---|---|
| cover_index | Đang dùng ảnh bìa thay thế | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Đang dùng ảnh bìa thay thế | docs/COVER_01~04_*.md |
| cover_SP | Đang dùng ảnh bìa thay thế | docs/COVER_sp_tensor_fight.md |

Khi có ảnh, đặt WebP (1600×900) vào ô `data-img` trong khối `<!-- lab-cover -->` của từng HTML.

## Nguồn và tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Các infographic công khai tham khảo khi xây dựng khái niệm (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, v.v.) được ghi ở chân trang từng chương. Hình không sao chép mà vẽ lại mới.
- Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Các mục thư mục cần kiểm tra (số trang, DOI, v.v.) có trong "Danh sách cần kiểm tra" ở phần gói của từng chương.

## Trích dẫn
Ahn Sangsun (2026). Phòng nghiên cứu tensor (chương 1–4, phần đặc biệt), v1.0. https://adminmrobo.github.io/what_is_tensor/index.vi.html

## Giấy phép
Tác giả sẽ quyết định. Cho đến lúc đó chỉ cho phép xem với mục đích học tập cá nhân.

---

## Cùng kho · Phòng nghiên cứu địa chỉ từ (W01)

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Bảng điều khiển giải thích của phòng nghiên cứu do Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

![Bốn nhân vật trước kệ sách](assets/img/sc_w01_hero.webp)

### Trang

| Số | Tiêu đề | Tệp |
|---|---|---|
| W01 | Gắn địa chỉ cho từ — từ one-hot đến word embedding | [W01_word_embedding.html](W01_word_embedding.vi.html) |

W01 leo qua bốn bậc để biến từ thành số.

1. **Số thứ tự** — như số đăng ký thư viện. Thứ tự không có ý nghĩa.
2. **One-hot** — mỗi sách một ô đánh dấu. Độ tương đồng mọi cặp từ bằng 0, và khi số từ tăng ma trận lớn lên V².
3. **Tọa độ đặt bằng tay** — ba trục giới tính·địa vị·tuổi. Từ gần nhau thì gần nhau, và phép toán vector cho phép suy luận. Từ mới chỉ thêm 3 tọa độ.
4. **Tọa độ học từ ngữ cảnh** — số lần đồng xuất hiện → PPMI → SVD. Trục do dữ liệu quyết định.

Đối đầu: trong 8 bài suy luận, one-hot (Ruồi giấm) 0,20, embedding 3 trục (AbaBot) 1,00.

### Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `W01_word_embedding.html` | Trang giải thích (biểu cảm nhân vật nằm trong tệp, ảnh cảnh trong `assets/img/`) |
| `index.html` | Mục lục |
| `assets/img/` | Ảnh nền·cảnh WebP, ảnh thu nhỏ, ảnh xem trước khi chia sẻ |
| `assets/img/src/` | Ảnh gốc đã nhận |
| `docs/IMG_W01_word_embedding.md` | Bản đặc tả tạo ảnh |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Đồ thị tri thức, danh mục loạt bài |

Gói bản thể học · thư mục (JSON-LD, Turtle, CSV, BibTeX, RIS) có thể tải về dưới dạng ZIP trong mục "Gói" ở cuối trang.

### Nguồn

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Tọa độ, câu chữ và độ chính xác trên trang chỉ là giá trị ví dụ minh họa.

### Nhân vật

Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật 1.3, AbaBot v2)

### Cần điền vào

- Giấy phép
- Địa chỉ công khai (khi bật GitHub Pages là `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng nghiên cứu tensor — đếm trục để thấy

Loạt bài hướng dẫn cho người mới, bắt đầu từ "hộp số có nhiều trục", qua các lĩnh vực ứng dụng, phép tính, phân rã và học, đến phần đặc biệt về game đối kháng — **vừa xem vừa tự chạy thử**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

- **Xem ngay (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 2026-11-07 · v1.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc banner 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Trang | Câu hỏi chính | Nội dung | Đối đầu |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | Hướng dẫn loạt bài, lộ trình học, bảng điểm đối đầu, đường tắt W01 | — |
| Chương 1 | [Tensor là gì](01_what_is_tensor.vi.html) | Thêm một trục vào con số thì sẽ chứa gì? | Vô hướng·vector·ma trận·tensor 3 chiều·4 chiều (dãy khối), shape, lát cắt, batch | Mở ra rồi gấp lại → Ruồi giấm thắng |
| Chương 2 | [Bản đồ tensor](02_tensor_map.vi.html) | Cùng số trục thì mỗi lĩnh vực chứa gì? | Bản đồ 20 ô bậc × lĩnh vực, pivot, embedding·padding, hiệp phương sai, biến đổi tọa độ | Đen trắng vs màu → AbaBot thắng |
| Chương 3 | [Phép toán tensor](03_tensor_ops.vi.html) | Trục nào được ghép cặp và trục nào biến mất? | Broadcast, y = Ax, nhân ma trận và thứ tự nhân, permute·reshape, einsum | Vòng lặp vs vector hóa → AbaBot thắng |
| Chương 4 | [Phân rã và thay đổi](04_decompose_change.vi.html) | Có thể chia nhỏ tensor lớn và thay đổi dần không? | Vector riêng, SVD, phân rã CP (ALS), hạ gradient, tensor gradient, tensor metric (nâng cao) | Tốc độ học → có điều kiện |
| Phần đặc biệt | [Tiến sĩ vs Trợ lý — trận đấu tensor](sp_tensor_fight.vi.html) | Trong một trận game đối kháng sẽ xử lý tensor nào? | Lệnh one-hot (kỹ thuật đặc trưng), dự đoán kỹ thuật tiếp theo (học sâu), combo·cân bằng (tối ưu), gợi ý cảnh trống (hoàn thiện tensor) | Trận chung kết → Tiến sĩ thắng 2–1 |

## Loạt bài tiếp theo
- [Phòng nghiên cứu phản xạ nơ-ron](https://github.com/adminmrobo/neuron_reaction) — hàm kích hoạt (tập 01) tiếp nối hạ gradient ở chương 4, phần đặc biệt thi phản xạ, lan truyền ngược (tập 02, sắp ra). [Xem ngay](https://adminmrobo.github.io/neuron_reaction/)

## Những gì có trong trang
- **Mô phỏng:** Mọi hình và phép tính (SVD, CP-ALS, hạ gradient, hồi quy softmax, vét cạn) đều được chạy ngay trên trang. Dữ liệu là mô hình minh họa với hạt giống cố định.
- **Đối đầu:** Mỗi chương, Nhà nghiên cứu Ruồi giấm (bên hoài nghi) và AbaBot (bên tự tin) đối đầu, kết quả do trang tính bằng con số. Phần đặc biệt có Tiến sĩ và Trợ lý làm tuyển thủ, Nhà nghiên cứu Ruồi giấm làm trọng tài, AbaBot làm bảng điểm.
- **Trợ giúp học:** Bong bóng giải thích thuật ngữ, 46 câu hỏi kiểm tra, thanh tiến độ.
- **Chỉ mục tri thức·gói tải:** Mỗi chương có tìm kiếm trong đồ thị khái niệm, và mục tải về ZIP gồm ontology (JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).
- Chạy bằng một tệp duy nhất, ngoài ra chỉ tải phông web (Google Fonts). Không dùng bộ nhớ trình duyệt.

## Cấu trúc kho
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Tình trạng ảnh bìa
| Khóa | Trạng thái | Hướng dẫn |
|---|---|---|
| cover_index | Đang dùng ảnh bìa thay thế | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Đang dùng ảnh bìa thay thế | docs/COVER_01~04_*.md |
| cover_SP | Đang dùng ảnh bìa thay thế | docs/COVER_sp_tensor_fight.md |

Khi có ảnh, đặt WebP (1600×900) vào ô `data-img` trong khối `<!-- lab-cover -->` của từng HTML.

## Nguồn và tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Các infographic công khai tham khảo khi xây dựng khái niệm (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, v.v.) được ghi ở chân trang từng chương. Hình không sao chép mà vẽ lại mới.
- Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Các mục thư mục cần kiểm tra (số trang, DOI, v.v.) có trong "Danh sách cần kiểm tra" ở phần gói của từng chương.

## Trích dẫn
Ahn Sangsun (2026). Phòng nghiên cứu tensor (chương 1–4, phần đặc biệt), v1.0. https://adminmrobo.github.io/what_is_tensor/index.vi.html

## Giấy phép
Tác giả sẽ quyết định. Cho đến lúc đó chỉ cho phép xem với mục đích học tập cá nhân.

---

## Cùng kho · Phòng nghiên cứu địa chỉ từ (W01)

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Bảng điều khiển giải thích của phòng nghiên cứu do Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

![Bốn nhân vật trước kệ sách](assets/img/sc_w01_hero.webp)

### Trang

| Số | Tiêu đề | Tệp |
|---|---|---|
| W01 | Gắn địa chỉ cho từ — từ one-hot đến word embedding | [W01_word_embedding.html](W01_word_embedding.vi.html) |

W01 leo qua bốn bậc để biến từ thành số.

1. **Số thứ tự** — như số đăng ký thư viện. Thứ tự không có ý nghĩa.
2. **One-hot** — mỗi sách một ô đánh dấu. Độ tương đồng mọi cặp từ bằng 0, và khi số từ tăng ma trận lớn lên V².
3. **Tọa độ đặt bằng tay** — ba trục giới tính·địa vị·tuổi. Từ gần nhau thì gần nhau, và phép toán vector cho phép suy luận. Từ mới chỉ thêm 3 tọa độ.
4. **Tọa độ học từ ngữ cảnh** — số lần đồng xuất hiện → PPMI → SVD. Trục do dữ liệu quyết định.

Đối đầu: trong 8 bài suy luận, one-hot (Ruồi giấm) 0,20, embedding 3 trục (AbaBot) 1,00.

### Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `W01_word_embedding.html` | Trang giải thích (biểu cảm nhân vật nằm trong tệp, ảnh cảnh trong `assets/img/`) |
| `index.html` | Mục lục |
| `assets/img/` | Ảnh nền·cảnh WebP, ảnh thu nhỏ, ảnh xem trước khi chia sẻ |
| `assets/img/src/` | Ảnh gốc đã nhận |
| `docs/IMG_W01_word_embedding.md` | Bản đặc tả tạo ảnh |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Đồ thị tri thức, danh mục loạt bài |

Gói bản thể học · thư mục (JSON-LD, Turtle, CSV, BibTeX, RIS) có thể tải về dưới dạng ZIP trong mục "Gói" ở cuối trang.

### Nguồn

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Tọa độ, câu chữ và độ chính xác trên trang chỉ là giá trị ví dụ minh họa.

### Nhân vật

Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật 1.3, AbaBot v2)

### Cần điền vào

- Giấy phép
- Địa chỉ công khai (khi bật GitHub Pages là `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="en"></a>

# Tensor Lab — what you see when you count the axes

A beginner-friendly series that starts with tensors as "number boxes with several axes" and works through uses in each field, operations, decomposition, and learning, all the way to the fighting-game special, **by running everything yourself**. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Page | Core question | What it covers | Showdown |
|---|---|---|---|---|
| Index | [index.html](index.en.html) | — | Series guide, how to study, showdown scorecard, shortcut to W01 | — |
| Ch. 1 | [What is a tensor?](01_what_is_tensor.en.html) | What do you get when you add one axis at a time to a number? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold and fold again → Fruit Fly wins |
| Ch. 2 | [Tensor map](02_tensor_map.en.html) | What does the same axis count hold in each field? | A 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs. color → AbaBot wins |
| Ch. 3 | [Tensor operations](03_tensor_ops.en.html) | Which axes get paired, and which ones disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs. vectorization → AbaBot wins |
| Ch. 4 | [Decomposition and change](04_decompose_change.en.html) | Can a large tensor be split apart and changed little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| Special episode | [Doctor vs. Assistant tensor showdown](sp_tensor_fight.en.html) | What tensors show up in a single match of a fighting game? | Command one-hot (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank scene recommendation (tensor completion) | Final showdown → Doctor wins 2–1 |

## Next series
- [Neuron Reaction Lab](https://github.com/adminmrobo/neuron_reaction) — activation functions (episode 01), which follow on from Chapter 4 gradient descent; lab reaction-speed contest (special episode); backpropagation (episode 02, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulations:** every figure and calculation (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) runs directly on the page. The data are illustrative models with fixed seeds.
- **Showdowns:** in each chapter the Fruit Fly Researcher (the skeptic) and AbaBot (the confident one) face off, and the page computes the verdict from the numbers. In the special episode the Doctor and the Assistant are the players, the Fruit Fly Researcher is the referee, and AbaBot keeps score.
- **Learning aids:** term tooltips, 46 check-your-understanding quiz questions, and a progress bar.
- **Knowledge index and bundle:** each chapter has a concept-graph search and a section to download the ontology (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It runs from a single file, and the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository layout
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When an image arrives, place it as WebP (1600×900) in the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Public infographics referenced for concept design (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed at the bottom of each chapter. Figures were not copied; they were redrawn from scratch.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items that need checking (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's bundle section.

## Citation
Ahn, S. (2026). Tensor Lab (Chapters 1–4, special episode), v1.0. https://adminmrobo.github.io/what_is_tensor/index.en.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · Word-address lab (W01)

Written by Ahn Sangsun (CEO, M-Robo Inc.)

A lab commentary dashboard hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

![Four characters in front of a bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | Files |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.en.html) |

W01 climbs a ladder of four ways to turn words into numbers.

1. **Integer ID** — a library accession number. It creates an order among IDs that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and as the vocabulary grows the matrix grows as V².
3. **Hand-set coordinates** — three axes: gender, status, age. Similar words sit close together, and analogies work with vector arithmetic. A new word only needs 3 new coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Showdown: on 8 analogy questions, one-hot (Fruit Fly) scores 0.20, the 3-axis embedding (AbaBot) scores 1.00.

### Folder

| Path | Content |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions inside the files, scene images in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received images |
| `docs/IMG_W01_word_embedding.md` | Image production specification |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

The ontology and bibliography package (JSON-LD, Turtle, CSV, BibTeX, RIS) can be downloaded as a ZIP from "Package" at the bottom of the page.

### Sources

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

The coordinates, sentences, and accuracy figures on this page are illustrative example values.

### Characters

Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack 1.3, AbaBot v2)

### Items to fill in

- License
- Public address (once GitHub Pages is enabled: `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="zh"></a>

# 张量实验室 — 数清楚轴，就能看见东西

这是一个面向初学者的系列讲解，从“带有多个轴的数字盒子”开始，经过各领域用途、运算、分解与学习，最终在格斗游戏特别篇中**亲手运行**。由博士、助手（Haru）、果蝇研究员和算盘宝主持。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/what_is_tensor/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · 2026-11-07 · v1.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 页面 | 核心问题 | 内容 | 对决 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | 系列导览、学习路径、对决成绩单、W01 快捷入口 | — |
| 第 1 章 | [什么是张量](01_what_is_tensor.zh.html) | 给数字增加一个轴，会装下什么？ | 标量·向量·矩阵·3 阶·4 阶（立方体的一条线），形状、切片、批次 | 展开后再折叠 → 果蝇胜 |
| 第 2 章 | [张量地图](02_tensor_map.zh.html) | 同样的轴数在各领域分别装载什么？ | 阶数 × 领域 20 格地图、枢轴、嵌入与填充、协方差、坐标变换 | 黑白 vs 彩色 → 算盘宝胜 |
| 第 3 章 | [张量运算](03_tensor_ops.zh.html) | 哪些轴会配对，哪些轴会消失？ | 广播、y = Ax、矩阵乘法与相乘顺序、permute·reshape、einsum | 循环 vs 向量化 → 算盘宝胜 |
| 第 4 章 | [分解与变化](04_decompose_change.zh.html) | 能否把大张量拆开，并一点点改变它？ | 特征向量、SVD、CP 分解（ALS）、梯度下降、梯度张量、度量张量（进阶） | 学习率 → 有条件 |
| 特别篇 | [博士 vs 助手 张量对决](sp_tensor_fight.zh.html) | 一场格斗游戏中会用到什么样的张量？ | 指令独热（特征工程）、下一招预测（深度学习）、连击与平衡（最优化）、空格场景推荐（张量补全） | 最终对决 → 博士 2 胜 1 负 |

## 下一系列
- [神经元反应实验室](https://github.com/adminmrobo/neuron_reaction) — 从第 4 章梯度下降延伸出的激活函数（第 01 篇）、实验室反应速度大赛（特别篇）、反向传播（第 02 篇，筹备中）。[直接查看](https://adminmrobo.github.io/neuron_reaction/)

## 页面内容
- **模拟：**所有图表与计算（SVD、CP-ALS、梯度下降、softmax 回归、穷举搜索）都在页面内直接进行。数据为固定种子的说明用模型。
- **对决：**每章由果蝇研究员（持怀疑态度的一方）与算盘宝（持确信态度的一方）对决，胜负由页面计算的数字决定。特别篇中博士与助手为选手，果蝇研究员担任裁判，算盘宝担任记分板。
- **学习辅助：**术语气泡、46 道随堂测验、进度条。
- **知识索引与资料包：**每章有概念图检索，以及可下载 ZIP 的本体（JSON-LD·Turtle·CSV）与参考文献（CSL-JSON·BibTeX·RIS）板块。
- 单个文件即可运行，除网页字体（Google Fonts）外不发出外部请求。不使用浏览器存储。

## 仓库结构
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## 封面图片现状
| 键 | 状态 | 说明 |
|---|---|---|
| cover_index | 正在使用替代封面 | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | 正在使用替代封面 | docs/COVER_01~04_*.md |
| cover_SP | 正在使用替代封面 | docs/COVER_sp_tensor_fight.md |

收到图片后，请将其（WebP，1600×900）放入各 HTML 中 `<!-- lab-cover -->` 块内的 `data-img` 位置。

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- 构思时参考的公开信息图（Sciences KL、Mathematics Learning Page、@eeanimation、matharium 等）已列在各章页脚。图片未搬用，均为重新绘制。
- 角色画作：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 需要确认的文献条目（页码、DOI 等）列在各章资料包板块的“待确认列表”中。

## 引用
安相善 (2026). 张量实验室（第 1–4 章、特别篇）, v1.0. https://adminmrobo.github.io/what_is_tensor/index.zh.html

## 许可
将由作者另行确定。确定之前，仅允许个人学习用途的阅览。

---

## 同一仓库 · 词语地址 实验室（W01）

作者 · 安相善（M-Robo 公司 CEO）

由博士、助手（Haru）、果蝇研究员和算盘宝主持的实验室讲解仪表板。

![书架前的四个角色](assets/img/sc_w01_hero.webp)

### 页面

| 编号 | 标题 | 文件 |
|---|---|---|
| W01 | 为单词赋予地址 — 从独热编码到词嵌入 | [W01_word_embedding.html](W01_word_embedding.zh.html) |

W01 以阶梯的方式介绍将单词转换为数字的四种方法。

1. **整数编号** — 如图书馆的登记号。编号中会产生没有意义的顺序。
2. **独热编码** — 每本书一个勾选框。任意两个单词的相似度都为 0，且单词增加时矩阵会以 V² 增长。
3. **人工指定坐标** — 性别、地位、年龄三个轴。相近的单词靠近，并可通过向量运算进行类比。新增单词只需增加 3 个坐标。
4. **从上下文学到的坐标** — 共现次数 → PPMI → SVD。轴由数据决定。

对决：8 道类比题中，独热（果蝇）0.20，3 轴嵌入（算盘宝）1.00。

### 文件夹

| 路径 | 内容 |
|---|---|
| `W01_word_embedding.html` | 讲解页面（角色表情在文件内，场景图片在 `assets/img/`） |
| `index.html` | 目录 |
| `assets/img/` | 背景与场景 WebP、缩略图、分享预览 |
| `assets/img/src/` | 收到的图片原件 |
| `docs/IMG_W01_word_embedding.md` | 图片制作规范 |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | 知识图谱、系列登记簿 |

本体·文献包（JSON-LD、Turtle、CSV、BibTeX、RIS）可在页面底部的「数据包」中以 ZIP 下载。

### 出处

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

页面中的坐标、句子和准确率均为说明用示例值。

### 角色

角色插画：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 1.3，算盘宝 v2）

### 待填写内容

- 许可
- 公开地址（开启 GitHub Pages 后为 `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="ja"></a>

# テンソル研究室 — 軸を数えると見えるもの

A beginner's guide that starts from tensors as "number boxes with several axes" and, through field applications, operations, decomposition, and learning, takes you **hands-on** all the way to the fighting-game special edition. Professor · Assistant (Hal) · Fruit-fly researcher · Abbabot are your guides.

- **View now (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ja.html
- Written by Ahn Sangsun (M-Robo Co., Ltd. CEO) · 2026-11-07 · v1.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. If you arrive at a translated URL, it opens as is.
- Append something like `?lang=en` to the URL to open directly in that language.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| 言語 | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | Page | Core question | What it covers | Match |
|---|---|---|---|---|
| Index | [index.html](index.ja.html) | — | Series guide, learning path, match scorecard, W01 link | — |
| 1章 | [What is a tensor](01_what_is_tensor.ja.html) | What do you hold when you add one axis to a number at a time? | Scalars, vectors, matrices, 3rd and 4th order (a row of the cube), shape, slicing, batches | Unfold then refold → Fruit fly wins |
| 2章 | [Tensor map](02_tensor_map.ja.html) | What does the same axis count hold in different fields? | 20-cell map of order × field, pivots, embedding and padding, covariance, coordinate transforms | Black-and-white vs color → Abbabot wins |
| 3章 | [Tensor operations](03_tensor_ops.ja.html) | Which axes are paired, and which disappear? | Broadcasting, y = Ax, matrix multiplication and the order of multiplication, permute and reshape, einsum | Loops vs vectorization → Abbabot wins |
| 4章 | [Decomposition and change](04_decompose_change.ja.html) | Can you split a big tensor and change it little by little? | Eigenvectors, SVD, CP decomposition (ALS), gradient descent, gradient tensor, metric tensor (advanced) | Learning rate → conditional |
| 特別編 | [Professor vs Assistant tensor battle](sp_tensor_fight.ja.html) | What tensors show up in one fighting-game match? | One-hot command (feature engineering), next-move prediction (deep learning), combo and balance (optimization), blank-scene recommendation (tensor completion) | Final battle → Professor wins 2–1 |

## 次のシリーズ
- [Neuron reaction lab](https://github.com/adminmrobo/neuron_reaction) — continues from Chapter 4's gradient descent with activation functions (Part 1), the lab reaction-speed contest (special edition), and backpropagation (Part 2, in preparation). [View now](https://adminmrobo.github.io/neuron_reaction/)

## What's on the page
- **Simulation:** all figures and computations (SVD, CP-ALS, gradient descent, softmax regression, full enumeration) run directly on the page. Data are illustrative models with fixed seeds.
- **Battles:** each chapter pits the fruit-fly researcher (the skeptic) against Abbabot (the confident one), and the winner is decided by numbers the page computes. The special edition has the professor and assistant as the fighters, with the fruit-fly researcher as referee and Abbabot as scorekeeper.
- **Learning aids:** term tooltips, 46 check-yourself quiz questions, and a progress bar.
- **Knowledge index and kits:** each chapter has a concept-graph search, and a section to download ontologies (JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.
- It works from a single file; the only external request is for web fonts (Google Fonts). It does not use browser storage.

## Repository structure
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Cover image status
| Key | Status | Instructions |
|---|---|---|
| cover_index | Using placeholder cover | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Using placeholder cover | docs/COVER_01~04_*.md |
| cover_SP | Using placeholder cover | docs/COVER_sp_tensor_fight.md |

When a picture arrives, put it as WebP (1600×900) into the `data-img` slot inside the `<!-- lab-cover -->` block of each HTML file.

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- The public infographics referenced for the concept outlines (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, etc.) are listed in each chapter's footer. The figures were redrawn rather than reproduced.
- Character drawings: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Bibliographic items needing verification (page numbers, DOIs, etc.) are in the "Items to verify" list in each chapter's kit section.

## Citation
Ahn Sangsun (2026). Tensor Lab (Ch. 1–4, special edition), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ja.html

## License
To be decided by the author. Until then, viewing is permitted for personal study only.

---

## Same repository · word-address lab (W01)

Written by Ahn Sangsun (M-Robo Co., Ltd. CEO)

A lab commentary dashboard hosted by the Professor, Assistant (Hal), the Fruit-fly researcher, and Abbabot.

![Four characters in front of the bookshelf](assets/img/sc_w01_hero.webp)

### Page

| No. | Title | ファイル |
|---|---|---|
| W01 | Giving words an address — from one-hot encoding to word embeddings | [W01_word_embedding.html](W01_word_embedding.ja.html) |

W01 climbs four rungs of a ladder for turning words into numbers.

1. **Integer IDs** — like library accession numbers. The numbering introduces an order that means nothing.
2. **One-hot encoding** — one checkbox per book. Every pair of words has similarity 0, and the matrix grows as V² as vocabulary grows.
3. **Hand-chosen coordinates** — three axes: gender, status, age. Similar words sit close, and analogies work via vector arithmetic. A new word needs only 3 more coordinates.
4. **Coordinates learned from context** — co-occurrence counts → PPMI → SVD. The data decides the axes.

Battle: on 8 analogy problems, one-hot (fruit fly) scores 0.20, the 3-axis embedding (Abbabot) scores 1.00.

### Folder

| Path | 内容 |
|---|---|
| `W01_word_embedding.html` | Commentary pages (character expressions are in the file, scene pictures in `assets/img/`) |
| `index.html` | Index |
| `assets/img/` | Background and scene WebP, thumbnails, share previews |
| `assets/img/src/` | Original received pictures |
| `docs/IMG_W01_word_embedding.md` | Image production spec |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Knowledge graph, series registry |

オントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・BibTeX・RIS）は、ページ最下部の「パッケージ」からZIPでダウンロードできます。

### 出典

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

ページ内の座標・文・正解率は説明用の例示値です。

### キャラクター

キャラクター画像: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック1.3、アバボットv2）

### 記入欄

- License
- 公開URL（GitHub Pagesを有効にすると `https://adminmrobo.github.io/what_is_tensor/`）

---

<a id="uz"></a>

# Tensor laboratoriyasi — o‘qlarni sanasak ko‘rinadigan narsalar

Tenzorni «bir necha oʻqli raqamlar qutisi» sifatida boshlab, sohalar boʻyicha qoʻllanilishi, amallar, dekompozitsiya va oʻqitishdan oʻtib, jang oʻyini maxsus sonigacha **oʻzingiz ishga tushirib koʻrib** oʻrganadigan boshlovchilar uchun tushuntirish turkumi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradi.

- **To‘g‘ridan-to‘g‘ri ochish (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-07 · v1.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Sahifa | Asosiy savol | Nimalar ko‘rib chiqiladi | Jang |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | Seriya haqida, o‘rganish yo‘li, jang hisobi, W01 havolasi | — |
| 1-bob | [Tensor nima](01_what_is_tensor.uz.html) | Sonlarga bitta-bitta o‘q qo‘shsak nimani saqlaymiz? | Skalyar, vektor, matritsa, 3 o‘lchovli, 4 o‘lchovli (kubning qatori), shakl, kesim, partiya | Ochish va qayta yopish → Meva pashshasi g‘alaba |
| 2-bob | [Tensor xaritasi](02_tensor_map.uz.html) | Bir xil o‘q soni sohalarda nimani saqlaydi? | O‘q soni × soha 20 katakli xarita, asosiy o‘q, joylashtirish va to‘ldirish, kovariatsiya, koordinata o‘zgarishi | Qora-oq va rangli → AbaBot g‘alaba |
| 3-bob | [Tensor amallari](03_tensor_ops.uz.html) | Qaysi o‘qlar juftlashadi, qaysilari yo‘qoladi? | Broadcast, y = Ax, matritsa ko‘paytmasi va tartibi, permute va reshape, einsum | Sikl va vektorlashtirish → AbaBot g‘alaba |
| 4-bob | [Dekompozitsiya va o‘zgarish](04_decompose_change.uz.html) | Katta tensorni bo‘lakka ajratib asta-sekin o‘zgartirish mumkinmi? | Xos vektorlar, SVD, CP dekompozitsiyasi (ALS), gradient tushish, gradient tensori, metrik tensor (chuqur) | O‘rganish tezligi → shartli |
| Maxsus qism | [Doktor vs Yordamchi tensor jangi](sp_tensor_fight.uz.html) | Bitta jang o‘yinida qanday tensorlar ishlatiladi? | Buyruq one-hot (xususiyat muhandisligi), keyingi harakatni bashorat (chuqur o‘rganish), kombo va balans (optimallashtirish), bo‘sh sahna tavsiyasi (tensor to‘ldirish) | Yakuniy jang → Doktor 2 g‘alaba 1 mag‘lubiyat |

## Keyingi seriya
- [Neyron reaksiya laboratoriyasi](https://github.com/adminmrobo/neuron_reaction) — 4-bob gradient tushishidan keyin faollashtirish funksiyasi (1-qism), laboratoriya reaksiya tezligi musobaqasi (maxsus qism), orqaga tarqalish (2-qism, tayyorlanmoqda). [Ochish](https://adminmrobo.github.io/neuron_reaction/)

## Sahifada nima bor
- **Simulyatsiya:** barcha rasmlar va hisoblar (SVD, CP-ALS, gradient tushish, softmax regressiya, to‘liq qidiruv) sahifa ichida bajariladi. Ma’lumotlar urug‘i belgilangan tushuntirish modeli.
- **Jang:** har bobda Meva pashshasi tadqiqotchisi (shubhalanuvchi) va AbaBot (ishonchli) to‘qnashadi, g‘olib sahifa hisoblagan raqamlar bilan aniqlanadi. Maxsus qismda Doktor va Yordamchi o‘yinchi, Meva pashshasi tadqiqotchisi hakam, AbaBot hisob taxtasi.
- **O‘rganish yordamchisi:** atamalar uchun izohlar, 46 ta savoldan iborat tekshiruv, progress paneli.
- **Bilimlar indeksi va to‘plam:** har bobda tushunchalar grafi bo‘yicha qidiruv va ontologiya (JSON-LD·Turtle·CSV) hamda adabiyotlar (CSL-JSON·BibTeX·RIS) ZIP ko‘rinishida yuklab olinadigan bo‘lim bor.
- Bitta fayl bilan ishlaydi, tashqi so‘rovlar faqat veb shriftlar (Google Fonts). Brauzer xotirasidan foydalanmaydi.

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Muqova rasmlari holati
| Kalit | Holat | Ko‘rsatma |
|---|---|---|
| cover_index | Almashtirish muqovasi ishlatilmoqda | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Almashtirish muqovasi ishlatilmoqda | docs/COVER_01~04_*.md |
| cover_SP | Almashtirish muqovasi ishlatilmoqda | docs/COVER_sp_tensor_fight.md |

Rasm kelganda, har bir HTML dagi `<!-- lab-cover -->` bloki ichidagi `data-img` joyiga WebP (1600×900) sifatida joylang.

## Manbalar va adabiyotlar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Tushunchalar tuzilishida foydalanilgan ochiq infografikalar (Sciences KL, Mathematics Learning Page, @eeanimation, matharium va boshqalar) har bobning pastki qismida ko‘rsatilgan. Rasmlar ko‘chirilmagan, qaytadan chizilgan.
- Belgi rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Tekshirish kerak bo‘lgan adabiyot yozuvlari (sahifa, DOI va boshqalar) har bob to‘plam bo‘limidagi “Tekshirish ro‘yxati”da.

## Iqtibos
Ahn Sangsun (2026). Tensor laboratoriyasi (1–4-boblar, maxsus qism), v1.0. https://adminmrobo.github.io/what_is_tensor/index.uz.html

## Litsenziya
Muallif belgilaydi. Belgilanmaguncha faqat shaxsiy o‘rganish uchun ko‘rishga ruxsat.

---

## Bir repozitoriy · so‘z manzili laboratoriyasi (W01)

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot olib boradigan laboratoriya tushuntirish paneli.

![Kitob javonidagi to‘rt belgi](assets/img/sc_w01_hero.webp)

### Sahifa

| Raqam | Sarlavha | Fayllar |
|---|---|---|
| W01 | So‘zga manzil berish — one-hot kodlashdan so‘z embeddingigacha | [W01_word_embedding.html](W01_word_embedding.uz.html) |

W01 so‘zlarni sonlarga aylantirishning to‘rt usulini zina kabi ko‘taradi.

1. **Butun son** — kutubxona ro‘yxat raqami. Raqamning ma’nosi yo‘q tartib paydo bo‘ladi.
2. **One-hot kodlash** — har kitobga bitta katak. Barcha so‘z juftlari orasida o‘xshashlik 0, so‘zlar ko‘paysa matritsa V² bo‘lib o‘sadi.
3. **Qo‘lda belgilangan koordinatalar** — jins, maqom, yosh uchta o‘q. O‘xshash so‘zlar yaqin, vektor amallari bilan analogiya qilinadi. Yangi so‘z uchun atigi 3 ta koordinata qo‘shiladi.
4. **Kontekstdan o‘rganilgan koordinatalar** — birga uchrash soni → PPMI → SVD. O‘qlarni ma’lumot belgilaydi.

Jang: 8 ta analogiya masalasida one-hot (Meva pashshasi) 0.20, 3 o‘lchovli embedding (AbaBot) 1.00.

### Papka

| Yo‘l | Mazmun |
|---|---|
| `W01_word_embedding.html` | Tushuntirish sahifalari (belgi ifodalari fayl ichida, sahna rasmlari `assets/img/` da) |
| `index.html` | Mundarija |
| `assets/img/` | Fon va sahna WebP, kichik rasmlar, ulashish oldindan ko‘rinishi |
| `assets/img/src/` | Olingan rasm asllari |
| `docs/IMG_W01_word_embedding.md` | Tasvir ishlab chiqarish texnik topshirig‘i |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Bilim grafi, seriya ro‘yxati |

Ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, BibTeX, RIS) sahifaning eng pastidagi «Toʻplam» boʻlimidan ZIP shaklida yuklab olinishi mumkin.

### Manba

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Sahifadagi koordinatalar, gaplar va aniqlik qiymatlari tushuntirish uchun misol qiymatlar hisoblanadi.

### Belgi

Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami 1.3, AbaBot v2)

### Toʻldirilishi kerak

- Litsenziya
- Ochiq manzil (GitHub Pages yoqilganda `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="ru"></a>

# Лаборатория тензоров — что видно, когда считаешь оси

Вводная серия для начинающих о тензорах: начинаем с «ящика с числами, у которого несколько осей», идём через применения в разных областях, операции, разложение и обучение и доходим до спецвыпуска про файтинг — **с живыми расчётами**. Ведущие: Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · 2026-11-07 · v1.0 · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в оригинале на корейском и в 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроет перевод на этом языке. Если вы зашли по адресу перевода, он откроется без перенаправления.
- Добавьте в конце адреса, например, `?lang=en`, чтобы сразу открыть на этом языке.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание

| Глава | Страница | Ключевой вопрос | Что рассматривается | Поединок |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | Введение в серию, путь обучения, таблица поединков, ссылка на W01 | — |
| Глава 1 | [Что такое тензор](01_what_is_tensor.ru.html) | Что будет, если добавить к числу ещё одну ось? | Скаляр, вектор, матрица, тензор 3-го и 4-го порядка (строка кубика), форма, срезы, батчи | Раскрыть и свернуть обратно → Победа дрозофилы |
| Глава 2 | [Карта тензоров](02_tensor_map.ru.html) | Что означает одна и та же ось в разных областях? | Карта 20 клеток: порядок × область, опорные точки, эмбеддинги и паддинг, ковариация, преобразование координат | Чёрно-белое или цветное → Победил АбаБот |
| Глава 3 | [Операции с тензорами](03_tensor_ops.ru.html) | Какие оси спариваются, а какие исчезают? | Broadcasting, y = Ax, матричное умножение и порядок умножения, permute и reshape, einsum | Цикл или векторизация → Победил АбаБот |
| Глава 4 | [Разложение и изменение](04_decompose_change.ru.html) | Можно ли разбить большой тензор на части и менять его понемногу? | Собственные векторы, SVD, CP-разложение (ALS), градиентный спуск, тензор градиента, метрический тензор (углублённо) | Скорость обучения → условно |
| Спецвыпуск | [Тензорный поединок Доктор против ассистента](sp_tensor_fight.ru.html) | Какой тензор используется в одном поединке файтинга? | One-hot команды (конструирование признаков), предсказание следующего приёма (глубокое обучение), комбо и баланс (оптимизация), рекомендация пустых сцен (заполнение тензора) | Финальный поединок → Доктор 2 : 1 |

## Следующая серия
- [Лаборатория нейронных реакций](https://github.com/adminmrobo/neuron_reaction) — продолжение градиентного спуска из главы 4: функции активации (ч. 1), спецвыпуск про соревнование по скорости реакции в лаборатории, обратное распространение ошибки (ч. 2, готовится). [Открыть](https://adminmrobo.github.io/neuron_reaction/)

## Что есть на странице
- **Симуляция:** все графики и вычисления (SVD, CP-ALS, градиентный спуск, softmax-регрессия, полный перебор) выполняются прямо на странице. Данные — иллюстративные модели с фиксированным seed.
- **Поединки:** в каждой главе Исследователь-дрозофила (сомневающийся) и АбаБот (уверенный) сражаются, а победителя определяют числа, которые вычисляет страница. В спецвыпуске бойцы — Доктор и ассистент, судья — Исследователь-дрозофила, табло — АбаБот.
- **Помощник в обучении:** всплывающие подсказки с терминами, 46 вопросов для проверки, индикатор прогресса.
- **Индекс знаний и пакет:** в каждой главе есть поиск по графу понятий и раздел, где можно скачать онтологию (JSON-LD, Turtle, CSV) и библиографию (CSL-JSON, BibTeX, RIS) в ZIP.
- Работает из одного файла; внешние запросы — только веб-шрифты (Google Fonts). Хранилище браузера не используется.

## Структура репозитория
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Статус обложек
| Ключ | Статус | Инструкция |
|---|---|---|
| cover_index | Используется запасная обложка | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Используется запасная обложка | docs/COVER_01~04_*.md |
| cover_SP | Используется запасная обложка | docs/COVER_sp_tensor_fight.md |

Когда картинка будет получена, вставьте её в WebP (1600×900) в место `data-img` внутри блока `<!-- lab-cover -->` каждого HTML.

## Источники и ссылки
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Открытые инфографики, на которые опирались при составлении понятий (Sciences KL, Mathematics Learning Page, @eeanimation, matharium и др.), указаны внизу каждой главы. Картинки не перенесены, нарисованы заново.
- Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Библиографические записи, требующие проверки (страницы, DOI и т. п.), перечислены в разделе «Список для проверки» пакета каждой главы.

## Цитирование
Ан Сансон (2026). Лаборатория тензоров (главы 1–4, спецвыпуск), v1.0. https://adminmrobo.github.io/what_is_tensor/index.ru.html

## Лицензия
Будет определена автором. До тех пор разрешён только просмотр для личного обучения.

---

## Тот же репозиторий · лаборатория адресов слов (W01)

Текст · Ан Сансон (генеральный директор M-Robo)

Панель исследовательских разборов, которую ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот.

![Четыре персонажа у полки](assets/img/sc_w01_hero.webp)

### Страница

| Номер | Название | Файлы |
|---|---|---|
| W01 | Присваиваем адреса словам — от one-hot кодирования до векторов слов | [W01_word_embedding.html](W01_word_embedding.ru.html) |

W01 идёт по лестнице из четырёх способов превратить слова в числа.

1. **Целочисленный номер** — регистрационный номер в библиотеке. У номеров появляется порядок, которого нет по смыслу.
2. **One-hot кодирование** — у каждой книги свой чекбокс. Схожесть любой пары слов равна 0, а при росте словаря матрица разрастается до V².
3. **Вручную заданные координаты** — три оси: пол, статус, возраст. Похожие слова оказываются рядом, и через векторные операции можно делать аналогии. Новое слово добавляет лишь 3 координаты.
4. **Координаты, выученные из контекста** — счёт совместной встречаемости → PPMI → SVD. Оси задаёт сами данные.

Поединок: на 8 задачах аналогии one-hot (дрозофила) — 0.20, 3-осевой эмбеддинг (АбаБот) — 1.00.

### Папка

| Путь | Содержание |
|---|---|
| `W01_word_embedding.html` | Страницы разборов (выражения персонажей — внутри файла, картинки сцен — в `assets/img/`) |
| `index.html` | Оглавление |
| `assets/img/` | Фоны и сцены в WebP, миниатюры, предпросмотр для шаринга |
| `assets/img/src/` | Исходные полученные картинки |
| `docs/IMG_W01_word_embedding.md` | Спецификация для создания изображений |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Граф знаний, реестр серий |

Пакет онтологии и библиографии (JSON-LD, Turtle, CSV, BibTeX, RIS) можно скачать архивом ZIP в разделе «Пакет» внизу страницы.

### Источник

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Координаты, формулировки и точность на странице — примерные значения для пояснения.

### Персонаж

Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей 1.3, АбаБот v2)

### Что нужно заполнить

- Лицензия
- Публичный адрес (после включения GitHub Pages — `https://adminmrobo.github.io/what_is_tensor/`)

---

<a id="vi"></a>

# Phòng nghiên cứu tensor — đếm trục để thấy

Loạt bài hướng dẫn cho người mới, bắt đầu từ "hộp số có nhiều trục", qua các lĩnh vực ứng dụng, phép tính, phân rã và học, đến phần đặc biệt về game đối kháng — **vừa xem vừa tự chạy thử**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

- **Xem ngay (GitHub Pages):** https://adminmrobo.github.io/what_is_tensor/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 2026-11-07 · v1.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc banner 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/what_is_tensor/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Trang | Câu hỏi chính | Nội dung | Đối đầu |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | Hướng dẫn loạt bài, lộ trình học, bảng điểm đối đầu, đường tắt W01 | — |
| Chương 1 | [Tensor là gì](01_what_is_tensor.vi.html) | Thêm một trục vào con số thì sẽ chứa gì? | Vô hướng·vector·ma trận·tensor 3 chiều·4 chiều (dãy khối), shape, lát cắt, batch | Mở ra rồi gấp lại → Ruồi giấm thắng |
| Chương 2 | [Bản đồ tensor](02_tensor_map.vi.html) | Cùng số trục thì mỗi lĩnh vực chứa gì? | Bản đồ 20 ô bậc × lĩnh vực, pivot, embedding·padding, hiệp phương sai, biến đổi tọa độ | Đen trắng vs màu → AbaBot thắng |
| Chương 3 | [Phép toán tensor](03_tensor_ops.vi.html) | Trục nào được ghép cặp và trục nào biến mất? | Broadcast, y = Ax, nhân ma trận và thứ tự nhân, permute·reshape, einsum | Vòng lặp vs vector hóa → AbaBot thắng |
| Chương 4 | [Phân rã và thay đổi](04_decompose_change.vi.html) | Có thể chia nhỏ tensor lớn và thay đổi dần không? | Vector riêng, SVD, phân rã CP (ALS), hạ gradient, tensor gradient, tensor metric (nâng cao) | Tốc độ học → có điều kiện |
| Phần đặc biệt | [Tiến sĩ vs Trợ lý — trận đấu tensor](sp_tensor_fight.vi.html) | Trong một trận game đối kháng sẽ xử lý tensor nào? | Lệnh one-hot (kỹ thuật đặc trưng), dự đoán kỹ thuật tiếp theo (học sâu), combo·cân bằng (tối ưu), gợi ý cảnh trống (hoàn thiện tensor) | Trận chung kết → Tiến sĩ thắng 2–1 |

## Loạt bài tiếp theo
- [Phòng nghiên cứu phản xạ nơ-ron](https://github.com/adminmrobo/neuron_reaction) — hàm kích hoạt (tập 01) tiếp nối hạ gradient ở chương 4, phần đặc biệt thi phản xạ, lan truyền ngược (tập 02, sắp ra). [Xem ngay](https://adminmrobo.github.io/neuron_reaction/)

## Những gì có trong trang
- **Mô phỏng:** Mọi hình và phép tính (SVD, CP-ALS, hạ gradient, hồi quy softmax, vét cạn) đều được chạy ngay trên trang. Dữ liệu là mô hình minh họa với hạt giống cố định.
- **Đối đầu:** Mỗi chương, Nhà nghiên cứu Ruồi giấm (bên hoài nghi) và AbaBot (bên tự tin) đối đầu, kết quả do trang tính bằng con số. Phần đặc biệt có Tiến sĩ và Trợ lý làm tuyển thủ, Nhà nghiên cứu Ruồi giấm làm trọng tài, AbaBot làm bảng điểm.
- **Trợ giúp học:** Bong bóng giải thích thuật ngữ, 46 câu hỏi kiểm tra, thanh tiến độ.
- **Chỉ mục tri thức·gói tải:** Mỗi chương có tìm kiếm trong đồ thị khái niệm, và mục tải về ZIP gồm ontology (JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).
- Chạy bằng một tệp duy nhất, ngoài ra chỉ tải phông web (Google Fonts). Không dùng bộ nhớ trình duyệt.

## Cấu trúc kho
```
index.html                    시리즈 목차
01_what_is_tensor.html        1장
02_tensor_map.html            2장
03_tensor_ops.html            3장
04_decompose_change.html      4장
sp_tensor_fight.html          특별편
docs/COVER_*.md               장별 글 표지 지시문 (Genspark 등에 붙여 넣는 한국어 지시 + 영어 프롬프트)
docs/IMG_*.md                 장별 이미지 제작 명세서와 매니페스트
docs/REVIEW.md                페르소나 감사 결과 (6 페르소나, 기계 점검, 보완 과제)
docs/review_log.json          검수 기록
data/kg_*.json                장별 지식 그래프·참고문헌·페이지 서지 (꾸러미 원본)
data/KG_00_registry_additions_tensor.json   시리즈 등록부 추가분
W01_word_embedding.html, assets/, docs/IMG_W01_*, docs/kg_W01.json, docs/KG_00_registry.json   W01 (아래 절)
```

## Tình trạng ảnh bìa
| Khóa | Trạng thái | Hướng dẫn |
|---|---|---|
| cover_index | Đang dùng ảnh bìa thay thế | docs/COVER_00_index.md |
| cover_01 ~ cover_04 | Đang dùng ảnh bìa thay thế | docs/COVER_01~04_*.md |
| cover_SP | Đang dùng ảnh bìa thay thế | docs/COVER_sp_tensor_fight.md |

Khi có ảnh, đặt WebP (1600×900) vào ô `data-img` trong khối `<!-- lab-cover -->` của từng HTML.

## Nguồn và tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Kolda, T. G., Bader, B. W. (2009). Tensor Decompositions and Applications. *SIAM Review*, 51(3).
- Các infographic công khai tham khảo khi xây dựng khái niệm (Sciences KL, Mathematics Learning Page, @eeanimation, matharium, v.v.) được ghi ở chân trang từng chương. Hình không sao chép mà vẽ lại mới.
- Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Các mục thư mục cần kiểm tra (số trang, DOI, v.v.) có trong "Danh sách cần kiểm tra" ở phần gói của từng chương.

## Trích dẫn
Ahn Sangsun (2026). Phòng nghiên cứu tensor (chương 1–4, phần đặc biệt), v1.0. https://adminmrobo.github.io/what_is_tensor/index.vi.html

## Giấy phép
Tác giả sẽ quyết định. Cho đến lúc đó chỉ cho phép xem với mục đích học tập cá nhân.

---

## Cùng kho · Phòng nghiên cứu địa chỉ từ (W01)

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Bảng điều khiển giải thích của phòng nghiên cứu do Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt.

![Bốn nhân vật trước kệ sách](assets/img/sc_w01_hero.webp)

### Trang

| Số | Tiêu đề | Tệp |
|---|---|---|
| W01 | Gắn địa chỉ cho từ — từ one-hot đến word embedding | [W01_word_embedding.html](W01_word_embedding.vi.html) |

W01 leo qua bốn bậc để biến từ thành số.

1. **Số thứ tự** — như số đăng ký thư viện. Thứ tự không có ý nghĩa.
2. **One-hot** — mỗi sách một ô đánh dấu. Độ tương đồng mọi cặp từ bằng 0, và khi số từ tăng ma trận lớn lên V².
3. **Tọa độ đặt bằng tay** — ba trục giới tính·địa vị·tuổi. Từ gần nhau thì gần nhau, và phép toán vector cho phép suy luận. Từ mới chỉ thêm 3 tọa độ.
4. **Tọa độ học từ ngữ cảnh** — số lần đồng xuất hiện → PPMI → SVD. Trục do dữ liệu quyết định.

Đối đầu: trong 8 bài suy luận, one-hot (Ruồi giấm) 0,20, embedding 3 trục (AbaBot) 1,00.

### Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `W01_word_embedding.html` | Trang giải thích (biểu cảm nhân vật nằm trong tệp, ảnh cảnh trong `assets/img/`) |
| `index.html` | Mục lục |
| `assets/img/` | Ảnh nền·cảnh WebP, ảnh thu nhỏ, ảnh xem trước khi chia sẻ |
| `assets/img/src/` | Ảnh gốc đã nhận |
| `docs/IMG_W01_word_embedding.md` | Bản đặc tả tạo ảnh |
| `docs/kg_W01.json`, `docs/KG_00_registry.json` | Đồ thị tri thức, danh mục loạt bài |

Gói bản thể học · thư mục (JSON-LD, Turtle, CSV, BibTeX, RIS) có thể tải về dưới dạng ZIP trong mục "Gói" ở cuối trang.

### Nguồn

1. Harris, Z. S. (1954). Distributional Structure. *Word*, 10(2–3), 146–162. doi:10.1080/00437956.1954.11659520
2. Mikolov, T., Yih, W., & Zweig, G. (2013). Linguistic Regularities in Continuous Space Word Representations. *NAACL-HLT 2013*, 746–751.
3. Mikolov, T., et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
4. Levy, O., & Goldberg, Y. (2014). Neural Word Embedding as Implicit Matrix Factorization. *NeurIPS 2014*, 2177–2185.
5. Bolukbasi, T., et al. (2016). Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings. *NeurIPS 2016*.
6. Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair Is Better than Sensational. *Computational Linguistics*, 46(2), 487–497. doi:10.1162/coli_a_00379

Tọa độ, câu chữ và độ chính xác trên trang chỉ là giá trị ví dụ minh họa.

### Nhân vật

Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật 1.3, AbaBot v2)

### Cần điền vào

- Giấy phép
- Địa chỉ công khai (khi bật GitHub Pages là `https://adminmrobo.github.io/what_is_tensor/`)
