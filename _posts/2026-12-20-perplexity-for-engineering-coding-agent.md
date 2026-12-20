---
layout: post
title: "[신규] 퍼플렉시티 코딩 에이전트 'Perplexity for Engineering' 공개…모델 바꿔가며 작업, AA 지수 공동 1위"
date: 2026-12-20 13:20:00 +0900
categories: [ai-issue]
tags: [퍼플렉시티, Perplexity, PerplexityForEngineering, AI에이전트, 코딩에이전트, 신규서비스, ArtificialAnalysis, AICoding, 2026년12월]
author: "재찬키"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-20-perplexity-for-engineering-coding-agent/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-20-perplexity-for-engineering-coding-agent/00-card.jpg
description: "퍼플렉시티가 12월 17일 코딩 에이전트 'Perplexity for Engineering'을 공개했습니다. 맥 앱과 CLI에서 작업 도중 모델을 바꾸고, 한 모델이 쓰고 다른 모델이 검토하며, 노트북을 닫아도 원격·클라우드에서 작업이 이어집니다. 인공지능 분석(Artificial Analysis) 코딩 에이전트 지수 v2.1에서는 60.2로 공동 1위에 올랐습니다."
---

12월 17일(현지시간), 검색 서비스로 알려진 **퍼플렉시티(Perplexity)**가 **코딩 에이전트** 시장에 들어왔습니다. 새 제품 이름은 **'Perplexity for Engineering'**, 회사는 발표문 대신 공개한 X 스레드에서 짧게 "**퍼플렉시티는 이제 코딩 에이전트**"라고 적었습니다.

이미 클라우드 샌드박스에서 에이전트를 돌리는 'Perplexity Computer'가 있었지만, 이번 제품은 **노트북·워크스테이션·원격 서버에서 직접 작업하는 개발자를 겨냥**합니다. 맥 앱과 CLI로 나왔고, 작업 도중에 모델을 갈아끼울 수 있는 점이 눈에 띕니다.

![퍼플렉시티가 공개한 'Perplexity for Engineering' 공식 키 비주얼](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-20-perplexity-for-engineering-coding-agent/00-hero.jpg)
*퍼플렉시티가 공개한 'Perplexity for Engineering' 공식 이미지. (이미지: Perplexity 공식 블로그)*

## 한눈에 보기

| 항목 | 내용 |
|:---|:---|
| 발표 | Perplexity, 2026년 12월 17일 (공식 블로그·X) |
| 제품명 | Perplexity for Engineering |
| 형태 | 맥 앱 + Perplexity CLI (macOS·Linux) |
| 이용 등급 | Pro, Max, 셀프서브 Enterprise 구독자 |
| 기본 모델 구성 | Gemini 4 Carbon(high)이 작성, Claude Opus 5.5(max)가 검토 |
| 벤치마크 | Artificial Analysis 코딩 에이전트 지수 v2.1 **60.2** (공동 1위) |
| 작업당 비용 | 10.92달러 (Artificial Analysis 집계) |
| 아직 없는 것 | Windows 지원, 브라우저 환경, 일부 기업 기능 |

![퍼플렉시티가 X에 올린 발표 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-20-perplexity-for-engineering-coding-agent/01-launch.jpg)
*발표 스레드의 첫 이미지. "Perplexity is now a coding agent"라는 문장이 그대로 제품의 포지셔닝을 보여준다. (이미지: Perplexity 공식 X 게시물)*

## 무엇이 나왔나

핵심은 **하나의 작업 공간에서 모델과 기계를 동시에 오케스트레이션**한다는 점입니다.

- **작업 중간 모델 교체**: 퍼플렉시티는 자체 에이전트 프레임워크를 'Code Mode'라고 부릅니다. 에이전트 대화, 코드베이스 지식, 주요 설계 결정을 이 하네스가 들고 있어서, 모델을 바꿔도 세션을 초기화하지 않습니다. 새 모델이 나오면 진행 중인 작업에 맥락 그대로 붙일 수 있다는 설명입니다.
- **모델 페어(작성자 + 검토자)**: 두 모델을 짝지어 한쪽이 쓰고 다른 쪽이 리뷰하게 할 수 있습니다. 기본 조합은 Gemini 4 Carbon(high)이 코드를 쓰고 Claude Opus 5.5(max)가 검토하는 방식입니다.
- **커넥티드 디바이스**: 기존 SSH 설정을 그대로 가져와 노트북·워크스테이션·원격 리눅스·GPU 서버를 맥 앱과 CLI에 연결합니다. 단위 테스트는 노트북 체크아웃에서, 통합 테스트는 스테이징 DB에 닿는 내부 머신에서, GPU 부하 테스트는 NVIDIA DGX급 장비에서 돌리는 식의 분담이 가능합니다.
- **티메이트(Teammates)**: 상시 할당을 받는 지속형 에이전트입니다. 작업을 확인하고, 활동 이력을 남기고, 되돌리기 어려운 행동은 승인을 거칩니다. **작업 조정은 퍼플렉시티 클라우드에서, 실행은 연결된 장비에서** 일어나기 때문에 노트북을 닫아도 작업이 계속됩니다. 진행 상황은 웹, 슬랙, iOS, 안드로이드에서 보고 diff를 검토합니다.
- **이전 도구에서 옮겨오기**: Claude Code, Codex, Cursor의 세션·스킬·MCP 서버를 가져올 수 있습니다.

## 왜 화제인가

첫째, **벤치마크에서 최상위권에 올랐습니다.** 인공지능 분석(Artificial Analysis)은 12월 17일 자 분석에서 Perplexity CLI가 **코딩 에이전트 지수 v2.1에서 60점**을 기록해 **GitHub Copilot Fusion과 공동 1위**라고 밝혔습니다. 세부 점수는 FrontierCode-AA 2.0 46.3점, Terminal-Bench 4.1 67.7점, SWE-Atlas-QnA-AA 66.7점입니다.

재밌는 대목은 **모델 하나만 쓸 때보다 조합이 더 나았다**는 점입니다. Artificial Analysis에 따르면 같은 Gemini 4 Carbon(high)을 각자 하네스(Antigravity CLI)에서 쓴 점수는 55점, Claude Opus 5.5(max)를 Claude Code에서 쓴 점수는 58점인데, 이 둘을 묶은 Perplexity CLI가 60점입니다. 벤치마크 기관은 "단독 Gemini 4 Carbon보다 5점 높이고 작업당 비용은 12% 늘었다"고 정리했습니다.

둘째, **회사가 밝힌 내부 채택 수치가 강합니다.** 아라빈드 스리니바스 CEO는 "출시 기준은 엔지니어들이 기존 도구에서 자연스럽게 옮겨오는 것이었는데, 12월 첫째 주 퍼플렉시티 PR의 80%가 이 도구로 만들어졌다"고 썼습니다. 같은 글에서 지난 6개월 병합 PR이 3.7배 늘었고 그중 2.6배는 엔지니어링 밖 인원이 만든 것, 최근 3개월 장애는 11% 줄고 되돌림(revert) 비율은 55% 넘게 떨어졌다고 주장했습니다. 9월에 공개한 사내 데이터베이스 'CobbleDB'는 사실상 이 제품이었다고 회사는 설명했습니다.

셋째, **경쟁의 축이 '모델'에서 '하네스'로 옮겨가는 신호**입니다. 퍼플렉시티는 자기 모델이 아니라 Anthropic·OpenAI·Google·xAI 모델을 한 구독으로 묶어 쓰게 하면서, 작성자·검토자 조합과 기계 분산까지 관리하는 쪽으로 승부를 걸었습니다.

![Artificial Analysis 코딩 에이전트 지수 v2.1 순위](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-20-perplexity-for-engineering-coding-agent/02-index.jpg)
*Artificial Analysis 코딩 에이전트 지수 v2.1에서 Perplexity CLI는 60점으로 Copilot Fusion과 공동 1위에 올랐다. 지수는 FrontierCode-AA 2.0, Terminal-Bench 4.1, SWE-Atlas-QnA-AA 세 벤치마크(총 322개 작업)를 같은 비중으로 평균한 값이다. (이미지: Artificial Analysis)*

## 사용자는 무엇을 할 수 있나

- **Pro·Max·셀프서브 Enterprise 구독자**는 맥 앱 또는 CLI(macOS·Linux)에서 바로 쓸 수 있습니다. 요금은 Pro가 월 20달러, Max가 월 200달러로 안내돼 있습니다.
- 이미 Claude Code나 Codex, Cursor를 쓰고 있었다면 **세션·스킬·원격 MCP 서버를 가져와** 같은 맥락에서 시작할 수 있습니다.
- **맥 앱에서 시작한 작업을 CLI·웹·슬랙·휴대폰에서 추적**하고 diff를 검토하는 방식이라, 장시간 돌아가는 작업을 노트북에 묶어두지 않아도 됩니다.
- 기업 환경에서는 조직 단위 스킬을 한 예산 아래 공유하고, IT·보안팀용 신원·거버넌스·리소스 관리 통제를 적용할 수 있다고 회사는 설명합니다. 다만 기업 기능과 Windows·브라우저 지원은 **"곧 제공"** 단계로, 출시 시점 기준 미지원입니다.

## 한계와 주의점

**비용이 먼저 걸립니다.** Artificial Analysis 집계로 Perplexity CLI는 작업당 **10.92달러**가 들었습니다. 같은 60점을 기록한 GitHub Copilot Fusion(작업당 4.13달러)의 약 2.6배, Gemini 4 Carbon 단독(9.75달러)보다도 비쌉니다. 작성자·검토자 2모델 구성에서 검토자 비용만 작업당 2.79달러를 차지합니다. 점수를 올린 대가가 호출량이라는 뜻입니다.

**수치는 대부분 회사 발표입니다.** PR 80%, 병합 3.7배, 되돌림 55% 감소는 모두 퍼플렉시티 자체 집계이며 외부 검증이 없습니다. 벤치마크 점수는 독립 기관인 Artificial Analysis가 측정한 것이지만, 단일 지수(322개 작업)이고 기본 페어 구성에 최적화된 결과입니다. 회사가 별도로 공개한 Terminal-Bench 비교 역시 자체 실행 테스트로, 네이티브 하네스와 "2%포인트 이내"라는 주장은 회사 측 주장으로 읽어야 합니다.

**지원 범위도 제한적입니다.** CLI는 macOS와 Linux만 지원하고, Windows와 브라우저 환경은 예고만 된 상태입니다. 유료 등급 한정이라는 점도 염두에 둬야 합니다. 무엇보다 Claude Code, Codex, Cursor, Copilot, Antigravity처럼 이미 자리를 잡은 코딩 에이전트가 모두 '지속형 에이전트 + 모델 선택' 기능을 갖추고 있어, **기능 차별화보다는 가격과 실제 작업 성공률**이 다음 승부처가 될 가능성이 큽니다.

## 출처

- [Perplexity — Introducing Perplexity for Engineering (2026-12-17)](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)
- [Artificial Analysis — Perplexity CLI ties GitHub Copilot Fusion to lead the Artificial Analysis Coding Agent Index (2026-12-17)](https://artificialanalysis.ai/articles/perplexity-cli-ties-github-copilot-fusion-to-lead-the-coding-agent-index)
- [9to5Mac — Perplexity's Mac app gets the AI coding agent its own engineers use (2026-12-17)](https://9to5mac.com/2026/12/17/perplexity-for-engineering-mac-ai-coding-agent/)
- [TestingCatalog — Perplexity turns into coding agent, Perplexity for Engineering (2026-12-17)](https://www.testingcatalog.com/perplexity-turns-into-coding-agent-perplexity-for-engineering/)
- [Unite.AI — Perplexity Launches Multi-Model Coding Agent for Engineers (2026-12-17)](https://www.unite.ai/perplexity-launches-multi-model-coding-agent-for-engineers/)
- [Perplexity Help Center — Perplexity Max 요금 안내](https://www.perplexity.ai/help-center/en/articles/11680686-perplexity-max)

#퍼플렉시티 #Perplexity #PerplexityForEngineering #AI에이전트 #코딩에이전트 #신규서비스 #ArtificialAnalysis #AICoding #2026년12월
