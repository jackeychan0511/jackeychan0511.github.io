---
layout: post
title: "OpenAI GPT 최신 소식 — 2심 법원, '학습데이터 메타데이터 삭제' DMCA 소송을 되살렸다 (2026.12.7)"
date: 2026-12-07 14:58:00 +0900
categories: [career]
tags: [OpenAI, GPT, 저작권소송, DMCA, 1202조, 학습데이터, RawStory, AlterNet, 제2순회항소법원, AI규제, 저작권관리정보, CMI, 업무자동화, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openai-second-circuit-dmca-revival-20261207/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openai-second-circuit-dmca-revival-20261207/00-card.jpg
description: "2026년 12월 4일(현지시간) 미국 제2순회 항소법원이 Raw Story·AlterNet의 OpenAI 상대 DMCA 1202(b) 소송 각하를 파기하고 1심에 수정 소송 허가를 명령했습니다. 쟁점은 학습데이터 정제 과정에서 기사 본문만 뽑아내며 바이라인·저작권 표시(CMI)를 지운 행위가 헌법상 '구체적 손해'인지였습니다. 2심은 텍스트 추출 과정의 무단 복제를 근거로 원고 손을 들어줬고, 이 판단은 AI 학습 파이프라인 전반의 법적 리스크 지형을 바꿉니다. 사건 경과, 판결문 쟁점, 개발자·기업이 지금 점검할 항목을 정리했습니다."
---

> **📌 한줄 요약:** 2026년 **12월 4일(현지시간)**, 미국 **제2순회 항소법원**이 **Raw Story Media·AlterNet Media**가 OpenAI를 상대로 낸 **DMCA(디지털밀레니엄저작권법) 1202(b) 소송**의 각하 결정을 **파기하고 1심 법원에 수정 소송을 허가하라고 명령**했습니다. 핵심은 "학습데이터를 정제하면서 **바이라인·저작권 표시 같은 저작권관리정보(CMI)를 지운 행위**가 연방법원 문턱을 넘을 만한 **구체적 손해**인가"였습니다. 2심 다수 의견은 **텍스트 추출 과정에서 발생한 무단 복제**를 손해의 근거로 인정했습니다. **학습 자체의 공정이용(fair use) 판단과는 별개 트랙**이라는 점이 중요합니다.

![제2순회 항소법원이 있는 뉴욕 퍼울리 스퀘어의 서굿 마셜 미국 연방법원 청사](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openai-second-circuit-dmca-revival-20261207/00-hero.jpg)
*사진: Thurgood Marshall United States Courthouse, New York — aismallard, Wikimedia Commons, CC BY-SA 3.0*

AI 모델을 사내 업무에 붙여 쓰거나, 크롤링한 문서로 사내 검색·요약 파이프라인을 돌리는 경우라면 이번 판결은 남의 집 담장 이야기가 아닙니다. 지금까지 AI 학습데이터 소송의 주된 싸움터는 "**학습은 공정이용인가**"였습니다. 그런데 이번 2심은 그 질문을 우회합니다. "**애초에 데이터를 긁어와 본문만 남기고 출처 표시를 지운 행위 자체**"가 소송 사유가 될 수 있다고 본 것이죠. 학습이 공정이용으로 인정되더라도, **전처리 단계의 메타데이터 삭제**는 별도로 문제 될 수 있다는 구조입니다.

---

## 1. 사건 경과 — 2년 10개월 만의 반전

| 시점 | 내용 |
|---|---|
| 2024.02.28 | Raw Story·AlterNet, 뉴욕남부지법(S.D.N.Y.)에 OpenAI 제소. **저작권 침해 청구 없이 DMCA §1202(b)만** 제기(기사 저작권 미등록) |
| 2024.11.07 | Colleen McMahon 판사, **Article III(연방 소송 요건)상 구체적 손해 없음**으로 각하 |
| 2025.02.20 | 같은 날 제소된 **The Intercept 사건**에서 Jed Rakoff 판사는 **정반대 결론** — §1202(b)(1) 청구 유지 |
| 2025.04 | McMahon 판사, 수정 소송 허가 신청을 "무의미(futile)"라며 불허 |
| 2025.07.16 | 원고 측 항소 통지 |
| 2026.03.18 | 제2순회 항소법원 구두변론 |
| 2026.12.04 | **2심, 각하 파기·환송. 1심에 수정 소송 허가 명령** |

같은 법원, 거의 같은 사실관계, 같은 날 제소된 두 사건에서 판사 두 명이 정반대로 판단한 상태였습니다. 이번 2심은 그 간극을 정리하는 첫 항소심 판단이라는 점에서 의미가 있습니다.

---

## 2. 2심이 인정한 것 — "추출 과정의 복제"

원고 측 주장의 골격은 이렇습니다. OpenAI가 **'Dragnet'과 'Newspaper'라는 프로그램**으로 기사들을 내려받아 **본문만 추출해 별도 사본을 만들었고**, 그 사본에는 **제목·저자·저작권자·이용조건 같은 CMI가 빠져 있었으며**, 이 사본이 ChatGPT 학습 데이터셋에 들어갔다.

1심은 "CMI가 지워진 사본이 **외부에 배포된 적이 없으니** 손해가 구체적이지 않다"고 봤습니다. 2심 다수 의견은 이 지점을 뒤집습니다.

- **복제 자체가 침해**: 저작권자의 **복제권(reproduction right)** 을 건드리는 행위는 **세상에 공개되지 않아도** 침해가 성립한다. 배포(dissemination)는 침해의 필수 요소가 아니다.
- **인과관계 인정**: CMI 삭제 과정 자체가 **무단 사본을 만들어냈기 때문에**, "다른 방법으로도 복제할 수 있었을 것"이라는 항변으로 인과관계가 끊기지 않는다.
- **단계적 판단**: 소장 단계에서는 원고 주장을 사실로 전제하고 판단하면 충분하다.

즉 2심은 "**CMI 삭제만으로 항상 소송 요건이 충족된다**"는 원고의 확장 이론에는 **답하지 않았습니다**. 대신 "**추출 과정에서 복제가 있었던 이 사건**"에 한정해 소송 진행을 허용했습니다. 판결문이 남긴 여지는 분명히 있습니다.

## 3. 반대의견 — Jacobs 판사의 문제 제기

Dennis Jacobs 판사는 각하를 유지해야 한다는 반대의견을 냈습니다. 요지는 간단합니다.

- 원고가 입는 **복제 피해는 CMI가 있든 없든 동일**하다. 정보 삭제는 손해의 **원인이 아니라 부수적 상황**이다.
- 원고들은 **일반 저작권 침해 소송**을 얼마든지 낼 수 있었는데, 굳이 **등록이 필요 없는 DMCA 조항**만 골라 소송 요건 논쟁을 만들었다.

이 반대의견은 항소심 재판부 구성이 바뀌거나, 향후 다른 순회법원이 같은 쟁점을 다룰 때 **대립 축의 기준점**이 됩니다. 연방대법원 상고 가능성도 배제할 수 없습니다.

---

## 4. 왜 이 판결이 '이슈급'인가

![OpenAI 로고](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openai-second-circuit-dmca-revival-20261207/01-openai-logo.jpg)
*이미지: OpenAI 로고 — Wikimedia Commons, 퍼블릭 도메인(텍스트로고)*

DMCA §1202(b)는 원래 **DRM 우회나 워터마크 제거**를 겨냥한 조항입니다. 그런데 AI 학습데이터 맥락에서는 **가장 진입장벽이 낮은 소송 수단**이 됩니다.

| 구분 | 일반 저작권 침해 소송 | DMCA §1202(b) CMI 소송 |
|---|---|---|
| 저작권 등록 | 원칙적으로 필요 | **불필요** |
| 입증 대상 | 실질적 유사성·공정이용 등 | **CMI 삭제의 고의성** |
| 피해 규모 | 침해 범위 산정 필요 | **건별 법정손해 배상** 가능 |
| 이번 판결 효과 | 원래 트랙 | **소송 요건 문턱 통과** |

실무 영향은 세 갈래입니다.

**① 데이터 파이프라인 설계.** 크롤러가 HTML에서 본문만 뽑아 저장하면서 `<meta name="author">`, 저작권 고지, 라이선스 표기를 버리는 구성은 흔합니다. 이번 판결로 그 **전처리 단계 자체가 소송 대상**이 될 수 있다는 경로가 열렸습니다.

**② 벤더·API 계약.** 외부 데이터셋이나 모델을 사다 쓰는 쪽은 **공급자의 데이터 수집 방식**까지 리스크로 떠안습니다. 계약서에 CMI 처리·출처 보존 조항을 넣고, ** indemnity(손해배상 보증) 범위**를 확인할 필요가 커졌습니다.

**③ 소송 비용 구조.** 등록 없이도 문턱을 넘을 수 있게 되면, **소규모 매체·개인 창작자도 집단적으로 청구**에 나설 유인이 생깁니다.

---

## 5. 지금 점검할 것 — 개발·운영 체크리스트

1. **수집 로그 남기기**: 어떤 URL에서 언제 어떤 필드를 추출했는지 기록. "본문만 저장했다"는 사실이 곧 리스크가 될 수 있으므로 **원본 스냅샷 보존 정책**을 정한다.
2. **CMI 보존 기본값**: 메타데이터를 지우는 대신 **별도 컬럼으로 보존**한다. 토큰 절약이 목적이라면 학습 입력에서만 제외하고, 원장에는 남긴다.
3. **약관·robots 준수 확인**: 수집 대상 사이트의 이용약관과 robots 정책을 **주기적으로 재확인**하고, 변경 이력을 남긴다.
4. **벤더 계약 조항**: 데이터 출처 보증, CMI 처리 방식, 침해 주장 발생 시 **통지·협력·배상** 조항을 확인한다.
5. **공정이용 논리와 분리해서 대응**: "학습은 공정이용"이라는 방어선과 "전처리는 별개"라는 이번 판단은 **충돌하지 않는다**. 두 트랙을 각각 준비해야 한다.

---

## 6. 전망 — 남은 싸움은 본안

환송 후 원고는 **실제 추출 과정과 고의성**을 입증해야 합니다. 소송 요건 통과와 승소는 전혀 다른 문제입니다. 다만 이번 판단으로 **CMI 삭제 이론이 연방 항소심에서 처음으로 실질적 검토대에 올랐다**는 사실은 남습니다.

- **The Intercept 사건**은 이미 같은 논리로 진행 중이고, 뉴욕타임스 등이 묶인 **OpenAI 저작권 MDL**도 별도로 돌아가고 있습니다.
- 2심이 "CMI 삭제만으로 손해"라는 확장 이론을 **명시적으로 부정하지 않은 채 남겨둔 것**은, 다음 사건에서 이 쟁점이 다시 소환될 여지를 남깁니다.
- OpenAI 입장에서는 **본안에서 고의성과 실제 손해를 다투는 국면**으로 넘어갑니다. 학습데이터 라이선스 계약(AP·뉴스코프 등)을 확대해 온 흐름이 더 빨라질 가능성도 있습니다.

AI 기능을 제품에 넣고 운영하는 입장에서 이번 뉴스의 교훈은 단순합니다. **모델 성능이나 요금표보다 먼저, 데이터가 어디서 어떻게 들어왔는지 설명할 수 있어야 한다**는 것입니다. 그 설명이 준비된 팀은 규제 변화에도 흔들리지 않습니다.

---

**참고 자료**
- Unite.AI, "Second Circuit Clears Amended DMCA Claim Against OpenAI to Proceed" (2026년 12월 4일) — https://www.unite.ai/second-circuit-clears-amended-dmca-claim-against-openai-to-proceed/
- fiund, "Raw Story & AlterNet v. OpenAI — AI training-data lawsuit" (사건 경과 정리) — https://fiund.com/lawsuits/raw-story-v-openai
- The Verge, "The Intercept, Raw Story, and AlterNet sue OpenAI and Microsoft" (2024년 2월 28일) — https://www.theverge.com/2024/2/28/24085973/intercept-raw-story-alternet-openai-lawsuit-copyright
- Bloomberg Law, "Raw Story, AlterNet Push Back on OpenAI Opposition to Amend Suit" — https://news.bloomberglaw.com/ip-law/raw-story-alternet-push-back-on-openai-opposition-to-amend-suit
- AIToolsRecap, "AI News, 7 December 2026: Courts, Payouts, Agents" — https://aitoolsrecap.com/Month/December
- 이미지: Thurgood Marshall United States Courthouse — aismallard, Wikimedia Commons, CC BY-SA 3.0 / OpenAI 로고 — Wikimedia Commons, 퍼블릭 도메인
