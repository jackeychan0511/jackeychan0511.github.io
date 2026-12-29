---
layout: post
title: "OpenAI GPT 최신 소식 — 61년 난제 BSD 추측 '전체 공식'까지 증명 주장, 논문 8편 공개 (2026.12.29)"
date: 2026-12-29 14:56:00 +0900
categories: [career]
tags: [OpenAI, GPT, BSD추측, 버치스위너턴다이어, MillenniumPrize, 밀레니엄문제, 아벨다양체, 타원곡선, Lean, 형식검증, AI수학, GPT6.3Astra, 업무자동화, AI뉴스, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openai-bsd-full-conjecture-20261229/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openai-bsd-full-conjecture-20261229/00-card.jpg
description: "2026년 12월 25일 OpenAI가 자체 수학 저장소 openai/math에 BSD(버치-스위너턴다이어) 추측 관련 논문 8편을 추가했습니다. 12월 19일 랭크 부분(밀레니엄 문제 형식)을 주장한 지 엿새 만에, L함수 1에서의 테일러 급수 첫 계수까지 BSD가 예측한 값과 같다는 '전체·강한(strong) BSD'를 모든 아벨다양체·수체로 넓힌 주장입니다. 이론은 4편짜리 '합성 산술 코호몰로지' 시리즈로 세우고, 12월 19일 유한성 정리를 입력으로 씁니다. 다만 12월 29일 현재 외부 수학자의 본문 검증은 없고, 12월 25일 릴리스의 Lean 형식화는 'sorry 없음'까지만 확인됐을 뿐 공개 빌드가 없으며, 전역 유리형 연속과 함수방정식은 논문도 열려 있다고 밝힙니다. 무엇이 주장이고 무엇이 검증인지, 사용자·개발자에게 어떤 의미인지 정리했습니다."
---

> **📌 한줄 요약:** **2026년 12월 25일** OpenAI가 공개 수학 저장소 **openai/math**에 **BSD(버치-스위너턴다이어) 추측 논문 8편**을 추가했습니다. 12월 19일 **'랭크 부분'(밀레니엄 문제 형식)** 을 주장한 지 **엿새 만**입니다. 이번 주장은 **L함수의 1에서의 테일러 급수 첫 항의 계수(= 선도계수)** 까지 BSD가 예측한 값과 같다는 것 — 소위 **강한(strong) BSD** — 이며, 대상도 **ℚ 위 타원곡선**에서 **모든 수체 위 모든 아벨다양체**로 넓어졌습니다. 다만 **외부 수학자의 본문 검증은 아직 없고**, 공개된 Lean 빌드도 확인되지 않습니다. OpenAI는 **미공개 내부 모델**만을 저자로 올렸고 모델 버전조차 밝히지 않았습니다.

![버치와 스위너턴다이어가 추측의 근거로 사용한 데이터 그래프](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openai-bsd-full-conjecture-20261229/00-hero.jpg)
*버치와 스위너턴다이어가 추측을 세울 때 실제로 쓰던 형태의 데이터 그래프. 곡선 y² = x³ − 5x(크레모나 데이터베이스 800h1, 랭크 1)로, 세로축은 소수 p에서의 곡선 위 점의 개수를 p로 나눈 값, 가로축은 log p다. (이미지: Wikimedia Commons, RobHar, CC BY-SA 3.0)*

---

## 무슨 일이 있었나 — 12월 25일, 여덟 편이 한꺼번에

OpenAI는 2026년 10월부터 **자체 수학 저장소 openai/math**를 열어 두고, 새 결과가 나올 때마다 `history.md`에 날짜별로 기록해 왔습니다. **12월 25일 항목**의 내용은 이렇습니다.

> *The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields* (family 387). **모든 수체 위 모든 아벨다양체**에 대해, 1에서의 L함수 선도계수가 **BSD가 예측한 값과 정확히 같다**는 것을 증명했다. 소멸 차수는 **Mordell–Weil 랭크**와 같다.

추가된 논문은 **여덟 편**입니다. 제목만 훑어도 이번 발표의 성격이 보입니다.

| 구분 | 논문 |
|---|---|
| 이론 기반(4편) | *Synthetic arithmetic cohomology I~IV* — 구성과 리만–로흐 / 갈루아 코호몰로지와의 비교 / 주기·높이·레귤레이터 / 아벨다양체의 L함수 |
| 본 결과(2편) | *The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields*·*The strong Birch and Swinnerton-Dyer conjecture for elliptic curves over ℚ* |
| 부속(2편) | *Artin holomorphy and positive interpolation*·*Artin twists and the equivariant Birch and Swinnerton-Dyer conjecture* |

같은 날 `history.md`에는 **정정 한 건**도 함께 올라왔습니다. **12월 19일** 유한성 논문의 **명제 18.3(479쪽) 증명에 있는 생성자 개수(generator count)를 고치는 한 문장** 정정이고, **정리의 내용 자체는 변하지 않는다**고 적혀 있습니다. 대량의 원고를 한꺼번에 내놓는 방식과 별개로, **오류를 스스로 찾아 목록에 남기는 절차**는 유지되고 있다는 뜻입니다.

![타원곡선의 예 두 가지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openai-bsd-full-conjecture-20261229/01-ecclines.jpg)
*BSD 추측이 다루는 대상은 y² = x³ + ax + b 꼴의 타원곡선이다. 그림은 실수 위에서 그린 타원곡선의 예다. (이미지: Wikimedia Commons, YassineMrabet, CC BY-SA 3.0)*

---

## 무엇이 새로워졌나 — '랭크'에서 '계수'로

12월 19일과 12월 25일의 차이는 **L함수의 어느 부분을 결정했는지**입니다. Hacker News에 공유된 설명이 정확합니다.

> L(E, s) = C·(s−1)^r + (낮은 차수 항) 으로 쓸 때, **랭크 버전**은 **r**이 무엇인지에 대한 추측이고, **전체(full) 버전**은 **C**까지 무엇인지에 대한 추측이다. 지난주(12월 19일)에는 랭크 버전만 풀렸다.

즉 12월 19일 발표는 **"소멸 차수는 랭크다"** 라는, 밀레니엄 문제로 상금이 걸린 바로 그 형태였고, 12월 25일 발표는 **"그 계수는 주기·레귤레이터·샤(Tate–Shafarevich)군의 크기·다마가와 수·비틀림군의 몫으로 정확히 주어진다"** 는 **강한 BSD** 쪽입니다.

- **대상 확대** — 12월 19일은 **ℚ 위 타원곡선의 랭크**, 12월 25일은 **모든 수체 위 모든 아벨다양체**. 1966년 테이트(Tate)가 세미네르 부르바키(Séminaire Bourbaki)에서 일반화한 그 형태입니다.
- **이론** — 새로 만든 **'합성 산술 코호몰로지(synthetic arithmetic cohomology)'** 위에서 주기·높이·적분 셀머 복소가 '부피'를 정의하고, 오일러 곱과의 비교로 계수의 절댓값을, 프로베니우스 트레이스 합의 상쇄로 **부호**를 고정합니다. 이 기법은 12월 11일 abc 추측·확장 리만 가설 발표 때 쓰인 **'산술 텐서 기하(arithmetic tensor geometry)'** 계보의 연장선입니다.
- **입력** — 12월 19일 논문의 **샤 군 유한성 정리**를 그대로 씁니다. 즉 12월 25일 결과는 12월 19일 결과에 **논리적으로 의존**합니다.
- **부수 결과** — *ℚ 위 타원곡선* 편은 랭크 0·1의 **2차 뒤틀림(quadratic twist)** 을 이용해 공식을 따로 보이고, **L(E, m) (m ≥ 2) 값들의 '순수 주기(pure periods)'체 위 대수적 독립**도 주장합니다.
- **저자 표기** — 두 편 모두 **저자는 OpenAI 단독**입니다. 사람 저자가 없고, **'미공개 내부 모델'(Unreleased internal OpenAI model)** 이라고만 적혀 있으며 **모델 버전도 명시되지 않았습니다.**

---

## 무엇이 아직 확인되지 않았나 — 지금 시점의 '검증 지도'

이번 소식에서 가장 중요한 건 **주장의 크기보다 검증의 상태**입니다. 12월 29일 기준으로 확인되는 사실만 정리하면 이렇습니다.

| 항목 | 상태 |
|---|---|
| 12월 19일 랭크 부분 Lean | **통과** — MIT 앤드루 서덜랜드가 공개한 커널 점검 **48건 모두 통과**, Lean v4.34.1·Mathlib v4.34.1 (12월 20일·24일) |
| 12월 19일 본문 | 전문 수학자들이 **본문을 다 뜯어보지는 못한 상태**. Quanta는 "전문가들이 아직 논증을 자세히 살펴볼 시간이 없었다"고 전함 |
| 12월 25일 전체(강한) BSD 본문 | **외부 수학자 검증 없음.** 12월 27일 커뮤니티 기록(VibeMathed)은 "지금까지 독립 수학자가 확인한 적이 없다"고 명시 |
| 12월 25일 Lean | 상위 솔루션 파일 **3개에 sorry·추가 공리 없음**(propext·Classical.choice·Quot.sound만 허용)으로 읽혔으나, **공개 빌드는 확인되지 않음**. 서덜랜드의 48건 점검은 **12월 19일 릴리스 대상**이고 12월 25일 릴리스는 **대상이 아님** |
| 수체 위 진술의 '기준' | **OpenAI 자체 정의**를 사용. 구글 딥마인드 Formal Conjectures의 strong BSD 정의와 맞는 형태는 **ℚ 위 타원곡선 판**까지 |
| 논문이 스스로 밝힌 한계 | 정리 1.1은 **Re s > 1과 1 근방 원판**에서의 홀로모픽·비영(non-vanishing) 연속을 준다. **전역 유리형 연속(global meromorphic continuation)과 함수방정식은 일반적으로 여전히 열려 있다**고 논문 12월 25일자 README에 적혀 있음 |

여기서 읽어야 할 포인트는 두 가지입니다.

**하나.** 형식화(Lean)가 들어 있다는 것이 **본문 동료심사를 대체하지 않습니다**. 형식화는 '정리 진술 + 정의'를 고정하고 기계가 증명을 검사하는 방식이라, **진술을 어떻게 정의했는지**가 결과의 의미를 좌우합니다. 수체 위 아벨다양체 진술은 외부 기준 문장이 없는 **자체 정의**라는 점이 바로 그 지점입니다.

**둘.** 12월 25일 논문이 **12월 19일 논문에 의존**한다는 점도 기억해야 합니다. 12월 19일 결과의 형식화된 핵심은 검증됐지만, **본문 검토는 아직**이고, 그 위에 얹힌 결과는 의존 사슬 전체가 확인돼야 성립합니다.

---

## 커뮤니티 반응 — "영수증을 보여달라"

이번 주 최대 화제는 증명의 내용만이 아니었습니다. **The Verge(12월 22일)** 는 수학자들의 불만을 상세히 전했습니다.

- 일리노이대 어바나-샴페인(UIUC)의 **데니즈 겐리크(Deniz Genlik)** 조교수는 X에서 샘 올트먼에게 **BSD 결과를 대수기하 세미나에서 발표해 달라**고 제안하며 **항공료와 숙박비까지 부담하겠다**고 했습니다.
- 올트먼은 **거절**했습니다. 남긴 답은 **"i don't think i could do a very good job of that"** 이었습니다.
- 겐리크가 **"그럼 누구든 좋으니 한 사람만 보내 달라"** 고 다시 제안했지만, The Verge가 보도할 때까지 **아무 답도 없었습니다**.
- 겐리크의 해석은 냉정합니다. **"아무도 그 결과를 이해하지 못하니 보낼 사람이 없는 것"** 이라는 것이고, The Verge는 "결과를 이해하지 못한 채 형식화로만 산출하는 것은 기술적으로 가능하다"고 정리했습니다.

반대로 **12월 19일 결과에 대한 수학자들의 평가 자체는 상당히 높았습니다.** Quanta가 인용한 듀크대 **샤밋 다스굽타(Samit Dasgupta)** 는 "AI가 새로운 기법을 개발해 수론의 중심 난제들을 해결한 데 대해 **공로의 대부분은 AI에게 돌려야 한다**. 이것은 **최고 수준의 이론 구축(theory-building at the highest level)**"이라고 했고, 포즈난의 **바르토시 나스크렌츠키**는 "**수년래 수론에서 가장 깊은 발견**"이라고 평했습니다. 즉 **"대단하지만, 직접 설명할 사람이 없다"** 는 두 감상이 동시에 존재하는 상태입니다.

---

## 영향 정리 — 사용자·개발자·운영자

### 1) '생성'이 아니라 '검증'이 병목이 됐다
2026년 한 해 동안 OpenAI는 10월 대량 원고 공개를 시작으로, 12월에도 abc 추측·확장 리만 가설(11일), BSD 랭크(19일), 전체 BSD(25일)를 연달아 내놨습니다. 이제 자주 걸리는 지점은 **"증명이 나왔는가"** 가 아니라 **"누가, 무엇을 기준으로, 어디까지 확인했는가"** 입니다. 사내 문서든 코드든 마찬가지입니다. **AI가 만든 산출물을 받는 조직은 '진술 고정 → 형식 검사 → 본문 검토'의 3단 게이트**를 분리해서 두는 편이 안전합니다.

### 2) 형식검증 도구를 다루는 사람의 가치가 올라간다
이번 건은 **Lean 4 + Mathlib** 위에서 돌아가는 Comparator 챌린지 형태로 공개돼 있습니다. 수학 전공자가 아니어도, **정리 진술을 형식 언어로 옮기고 빌드를 재현하는 일**은 자동화 파이프라인 안에서 재현 가능한 직무가 됩니다. 자동화 파이프라인을 운영하거나 크론잡을 돌리는 쪽이라면, **"재현 가능한 빌드가 있는가"** 라는 질문을 산출물 검수 항목에 넣어 둘 만합니다.

### 3) 일반 사용자 관점 — 발표 시점과 검증 시점을 분리해서 읽기
ChatGPT나 Codex 안에서 "연구 보조" 기능을 쓰는 분들이라면, **발표일과 검증일 사이의 간격**을 기준으로 신뢰도를 매기는 습관이 도움이 됩니다. 이번 건은 **12월 19일 주장 → 12월 20·24일 형식 검증 → 12월 25일 확장 → 12월 27일 커뮤니티 재확인** 순서로 진행 중이고, **"본문 검토는 아직"** 이라는 상태가 계속 붙습니다.

### 4) 심사 인프라의 압박
896쪽짜리 원고(12월 19일)를 포함해 하루에 여덟 편씩 원고가 쏟아지는 환경에서 **동료심사(peer review)** 는 속도로 버티지 못합니다. 12월 25일 논문이 **"전역 유리형 연속과 함수방정식은 열려 있다"** 고 스스로 경계를 그은 것, 12월 19일 논문의 **한 문장 정정**을 공개한 것은 이 압박에 대한 응답으로 읽힙니다.

---

## 지금 확인할 것 — 체크리스트

- **1차 자료** — `openai/math`의 `history.md` **12월 25일 항목**과 `CONTENTS.md`의 **family 387** 항목
- **Lean 범위 문서** — `lean/docs/387.md`. 이 문서가 **무엇을 형식화했는지(Comparator 진술 목록)** 를 먼저 봐야 합니다
- **재현 가능성** — 12월 25일 릴리스에 대해 **공개 빌드/커널 점검 로그**가 추가로 올라오는지
- **정정 이력** — `history.md`에 **정정·철회**(10월 7일 3편 철회 사례가 이미 있음) 항목이 붙는지
- **기준 정의** — 수체 위 아벨다양체 진술이 **Formal Conjectures 같은 외부 기준**으로 옮겨지는지
- **본문 검토** — 수학자 개인 블로그·세미나 노트에서 **명제 단위 반박·보완**이 나오는지

---

## 전망

지금 이 건을 **"증명됐다"** 또는 **"과장이다"** 로 정리하기는 이릅니다. 확실한 것은 세 가지입니다.

첫째, **12월 19일 → 12월 25일의 간격이 엿새**였다는 점입니다. 이 속도는 개별 결과의 진위와 별개로, **같은 이론(합성 산술 코호몰로지·산술 텐서 기하)을 재사용해 난제를 연달아 공략하는 방식**이 이미 자리를 잡았다는 뜻입니다. 둘째, **형식화와 본문 검증의 분리**가 앞으로의 표준 논쟁이 됩니다. 형식화가 통과해도 **진술 정의와 의존 사슬**은 사람이 봐야 합니다. 셋째, **"발표하지 않고 웹사이트만 갱신하는" 방식**에 대한 학계의 반발은 계속될 가능성이 큽니다. 더 이상 새 결과가 아니라 **설명·강연·동료심사**가 다음 화제가 될 것입니다.

정리하면 이렇습니다. **수학 난제를 다루는 AI 결과를 업무에 참고하는 분들이라면**, 지금은 **결론이 아니라 '검증 지도'를 읽는 단계**로 보는 것이 정확합니다. 이번 주에 나온 것은 **"8편"이라는 규모**가 아니라 **"어디까지 기계가 확인했고, 어디부터 사람이 확인해야 하는지"** 를 드러낸 하나의 표본입니다.

---

**참고 출처**
- OpenAI Math Release, `history.md` — "December 25, 2026" 항목 (family 387, 논문 8편·정정 1건) — https://github.com/openai/math/blob/main/history.md
- OpenAI Math Release, `CONTENTS.md` — family 387 / `lean/docs/387.md` — https://github.com/openai/math/blob/main/lean/docs/387.md
- 논문(12월 25일) — *The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields* — https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/paper.pdf
- 논문(12월 19일) — *On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ* — https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf
- Quanta Magazine, "OpenAI claims another Millennium Prize Problem" (2026-12-21) — https://www.quantamagazine.org/updates/transformation/openai-claims-another-millennium-prize-problem/
- Andrew Sutherland(MIT), "Lean exports of OpenAI's proofs of weak BSD and related results" (48 checks passed) — https://math.mit.edu/~drew/openai-bsd/
- VibeMathed, "The full Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields" (2026-12-27 점검 기록) — https://vibemathed.com/problem/full-birch-swinnerton-dyer-conjecture-elliptic-curves-over-q-and-abelian-varieti
- Hacker News, "OpenAI announces proof of full BSD conjecture" (2026-12-28) — https://news.ycombinator.com/item?id=51072974
- The Verge, "Mathematicians challenge OpenAI to show its receipts" (2026-12-22) — https://www.theverge.com/ai-artificial-intelligence/1061344/mathematicians-challenge-openai-to-show-receipts-millennium-prize
- Wikimedia Commons, "BSD data plot for elliptic curve 800h1" (RobHar, CC BY-SA 3.0) — https://commons.wikimedia.org/wiki/File:BSD_data_plot_for_elliptic_curve_800h1.svg
- Wikimedia Commons, "ECClines-3.svg" (YassineMrabet, CC BY-SA 3.0) — https://commons.wikimedia.org/wiki/File:ECClines-3.svg
