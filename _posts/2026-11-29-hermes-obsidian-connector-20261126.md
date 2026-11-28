---
layout: post
title: "Hermes Agent × Obsidian 공식 커넥터 출시 후기 — 노트 보관함을 AI 업무 자동화 지식베이스로 쓰는 방법 (2026.11.26)"
date: 2026-11-29 07:57:00 +0900
categories: [career]
tags: [헤르메스에이전트, HermesAgent, 옵시디언커넥터, Obsidian, 옵시디언CLI, ObsidianBases, JSONCanvas, ObsidianHeadless, Defuddle, NousResearch, 지식베이스, 업무자동화, AI에이전트, 2026년11월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-obsidian-connector-20261126/01-connectors-cover.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-obsidian-connector-20261126/00-card.jpg
description: "2026년 11월 26일, Obsidian이 AI 에이전트용 공식 커넥터(Connectors)를 공개했습니다. Claude·ChatGPT·Cursor·Grok Bot과 함께 Hermes Agent도 정식 지원 목록에 들어갔고, 설치는 'hermes plugins install obsidian' 한 줄입니다. obsidian-cli·Bases·Canvas·Headless·Defuddle·Knap까지 7개 스킬이 뭘 할 수 있는지, 실제로 붙일 때 걸리는 요구사항(데스크톱 앱 실행, Node 버전, Sync/Publish 구독)과 프라이버시 주의점을 정리했습니다."
---

업무 자동화 파이프라인을 운영하다 보면 결국 같은 벽에 부딪힙니다. **"자료는 노트 앱에 쌓여 있는데, 에이전트는 그걸 모른다."** 회의록, 리서치 메모, 고객사 히스토리, 체크리스트가 전부 마크다운 파일로 굴러가고 있는데, 정작 AI 에이전트에게 일을 시키려면 매번 파일을 복사해서 붙여넣어야 하죠. 노트 앱과 에이전트 사이에 공식 통로가 없다는 게 늘 아쉬운 지점이었습니다.

그 통로가 공식로 뚫렸습니다. **2026년 11월 26일, Obsidian이 AI 에이전트용 공식 커넥터(Connectors)를 공개**했고, 그 지원 목록에 **Hermes Agent**가 이름을 올렸습니다. Claude, ChatGPT, Cursor, Grok Bot, GitHub Copilot, Kiro 등과 나란히 들어간 겁니다.

![Obsidian 공식 커넥터 커버 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-obsidian-connector-20261126/01-connectors-cover.jpg)
*Obsidian 공식 도움말 'Connectors' 페이지 커버 (출처: obsidian.md/help/connectors)*

> **📌 한줄 요약:** Hermes Agent에서 `hermes plugins install obsidian` 한 줄로 공식 옵시디언 스킬 7종이 설치됩니다. **단순히 노트 파일을 읽는 수준이 아니라, Bases·Canvas 같은 옵시디언 고유 포맷을 다루고, 실행 중인 앱을 CLI로 조작하고, 앱 없이 동기화·퍼블리시까지** 합니다. 대신 **읽은 노트는 그대로 AI 모델 대화에 들어가고**, CLI 스킬은 **데스크톱 앱이 켜져 있어야** 동작합니다.

---

## 1. 무슨 일이 있었나 — '커넥터'라는 이름의 공식 통로

Obsidian 도움말의 커넥터 페이지는 이렇게 시작합니다. *"Connectors let you easily give agents access to Obsidian, while keeping total ownership of your data."* (에이전트에게 옵시디언 접근권을 쉽게 주되, 데이터 소유권은 온전히 사용자에게 남긴다.)

핵심은 **에이전트 앱의 마켓플레이스에서 검색해 설치하는 방식**이라는 점입니다. 별도 서버를 세우거나 API 키를 발급받는 구조가 아니라, 각 에이전트가 이미 가진 플러그인/스킬 시스템에 옵시디언이 공식 패키지로 들어갑니다.

Hermes Agent 쪽 설치 경로는 두 가지입니다.

```shell
# 1) CLI에서 한 줄
hermes plugins install obsidian

# 2) Hermes Marketplace에서 설치
# https://hermes-agent.nousresearch.com/marketplace/obsidian
```

![Hermes Marketplace의 obsidian 플러그인 페이지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-obsidian-connector-20261126/03-hermes-marketplace.jpg)
*Hermes Marketplace 'obsidian' 공식 플러그인 페이지 (출처: hermes-agent.nousresearch.com)*

마켓플레이스 페이지에 적힌 패키지 성격도 눈여겨볼 만합니다. **Agent Plugins v1 패키지(plugin.json + skills/), 즉 "지시문만" 들어 있고 코드·MCP 서버·훅·백그라운드 프로세스는 없다**고 명시돼 있습니다. 에이전트한테 몰래 도는 무언가를 심는 구조가 아니라는 뜻이라, 사내에서 검토받을 때 설명하기가 한결 수월합니다.

---

## 2. 뭐가 달라지나 — '파일 읽기'에서 '옵시디언 이해'로

사실 Hermes Agent에는 예전부터 노트 폴더를 파일 도구로 읽고 쓰는 번들 스킬이 있었습니다. 볼트 경로를 잡아 주고, 노트를 검색하고, 새 노트를 만드는 수준이죠. 이번 커넥터가 다른 지점은 **옵시디언 생태계의 고유 포맷과 실행 계층까지 손대는** 데 있습니다.

공식 문서에 정리된 7개 스킬은 이렇습니다.

| 스킬 | 하는 일 | 업무 자동화에서의 쓰임 |
|---|---|---|
| `obsidian-markdown` | 위키링크·임베드·콜아웃·속성(properties)을 포함한 Obsidian Flavored Markdown 작성·편집 | 회의록·리서치 노트를 기존 볼트 규칙에 맞춰 생성 |
| `obsidian-bases` | Bases 파일의 뷰·필터·수식·요약 생성·편집 | 노트를 DB처럼 조회하는 대시보드 자동 갱신 |
| `json-canvas` | JSON Canvas 포맷으로 Canvas 노드·엣지·그룹 생성 | 프로젝트 맵·플로우차트 자동 배치 |
| `obsidian-cli` | 실행 중인 앱을 `obsidian` 명령으로 조작 (검색·읽기·생성·이동·삭제) | 앱을 켜 둔 상태에서 실시간 노트 관리 |
| `obsidian-headless` | 앱 없이 `ob` 명령으로 볼트 동기화·퍼블리시 | 서버·배치 환경에서 볼트 배포 |
| `defuddle` | 웹페이지에서 읽기 좋은 마크다운 추출 | 리서치 링크를 노트로 정리(클리핑) |
| `knap` | JSON·CSV 데이터로 마크다운 템플릿 렌더링 | 보고서·주간 요약을 데이터로 자동 생성 |

![Obsidian 데스크톱 앱 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-obsidian-connector-20261126/02-obsidian-app.jpg)
*Obsidian 공식 사이트의 데스크톱 앱 스크린샷 (출처: obsidian.md)*

여기서 실무적으로 체감이 큰 건 두 가지입니다. 첫째, **Bases와 Canvas**입니다. 그동안 에이전트에게 "노트 표 만들어 줘"라고 하면 마크다운 표를 뱉는 데서 끝났는데, 이제는 옵시디언이 실제로 렌더링하는 Bases 문법과 Canvas JSON을 직접 만들 수 있습니다. 둘째, **Headless**입니다. 데스크톱 앱을 띄우지 않고도 동기화·퍼블리시가 되니, 상시 돌아가는 자동화 파이프라인 쪽에서 볼트를 건드릴 여지가 생깁니다.

---

## 3. 붙이기 전에 알아야 할 조건 — 여기서 대부분 걸립니다

설치 자체는 한 줄이지만, **스킬마다 요구사항이 다릅니다.** 이걸 모르고 "설치했는데 왜 안 되지"가 되는 경우가 많습니다.

| 스킬군 | 요구사항 |
|---|---|
| `obsidian-markdown`, `obsidian-bases`, `json-canvas` | 파일 포맷 설명만 담고 있어서 **아무 에이전트에서나 동작** (볼트 파일 읽기·쓰기만 가능하면 됨) |
| `obsidian-cli` | **Obsidian 데스크톱 앱이 실행 중**이고 **Obsidian CLI가 켜져 있어야** 함. 로컬 명령을 실행할 수 있는 호스트(데스크톱 세션 등) 필요 |
| `obsidian-headless` | **Node.js 22 이상** + **Sync 또는 Publish 구독** 필요. 앱 없이 동작 |
| `knap` | **Node.js 20 이상** |
| `defuddle` | 웹페이지 추출용 별도 도구 (번들 아님) |

그리고 Defuddle·Knap·Headless는 **스킬에 포함돼 있지 않고, 없으면 npm에서 설치할지 먼저 물어봅니다.** 자동으로 깔아버리지 않는 설계라는 점은 좋지만, 폐쇄망·에어갭 환경에서는 미리 오프라인 설치를 준비해 둬야 합니다.

여기서 놓치기 쉬운 함정이 하나 더 있습니다. **원격 서버나 VPS의 Hermes 게이트웨이에서 돌리는 경우**, 볼트는 그 서버의 파일시스템에 있어야 합니다. 노트북에 있는 볼트를 자동으로 땡겨오지 않습니다. 동기화가 필요하면 Headless(Sync 구독)나 별도 동기화 수단을 먼저 정리해야 하죠. 데스크톱 세션이면 이 고민이 사라지지만, 상시 자동화는 대개 서버에서 돌아가니 이 경계를 처음에 정해 두는 게 좋습니다.

---

## 4. 솔직한 장점

- **설치 장벽이 낮습니다.** 명령 한 줄, 혹은 마켓플레이스에서 클릭. API 키 발급이나 프록시 서버 구성이 없습니다.
- **포맷을 진짜로 이해합니다.** 마크다운 문법 흉내가 아니라 Bases·Canvas·콜아웃·속성까지 옵시디언 규칙대로 만듭니다. 나중에 사람이 열어 봐도 깨지지 않는다는 게 큽니다.
- **지시문만 있는 패키지라 검토가 쉽습니다.** 코드·MCP·백그라운드 프로세스 없음이 명시돼 있어, 보안 검토 문서에 한 줄로 설명됩니다.
- **오픈소스입니다.** `obsidianmd/obsidian-skills` 저장소는 MIT 라이선스이고, 스킬 정의를 직접 읽고 고칠 수 있습니다. 실제로 어떤 지시가 들어가는지 눈으로 확인한 뒤 쓰면 됩니다.
- **에이전트를 갈아타도 자산이 남습니다.** 같은 스킬 세트가 Claude·ChatGPT·Cursor·Grok Bot·Copilot·Kiro 등에도 들어가 있어서, 노트 자동화 규칙을 한 곳에 정리해 두면 이식이 쉽습니다.

---

## 5. 솔직한 단점과 주의점

- **프라이버시는 '커넥터'가 아니라 '모델'에서 갈립니다.** 공식 문서는 "커넥터 자체는 아무것도 전송하지 않는다"고 못 박지만, 바로 뒤에 **"에이전트가 읽은 노트는 대화의 일부가 되어 사용하는 AI 모델에서 처리된다"**고 적습니다. 즉 볼트에 민감한 내용이 있으면, 모델 제공자와의 데이터 처리 조건을 먼저 확인해야 합니다. 이건 옵시디언이 AI 기능을 앱에 넣지 않은 대신 생기는 구조적 트레이드오프입니다.
- **CLI 스킬의 권한이 넓습니다.** 마켓플레이스 고지에도 나오듯 `obsidian-cli`는 **노트를 읽고, 쓰고, 옮기고, 삭제**할 수 있습니다. 자동화에 맡길 범위를 정하고, 중요한 볼트는 git이나 백업으로 먼저 보호해 두는 편이 안전합니다.
- **데스크톱 의존이 남습니다.** `obsidian-cli`는 앱이 켜져 있어야 하므로, 헤드리스 서버에서는 사실상 반쪽짜리입니다. 서버 자동화는 Headless + 유료 구독 조합을 전제로 계산해야 합니다.
- **Node 버전 요구가 갈립니다.** Knap은 20 이상, Headless는 22 이상입니다. 여러 자동화를 한 서버에서 돌린다면 Node 버전 충돌부터 정리해야 합니다.
- **'공식'이라도 만능은 아닙니다.** 스킬은 지시문이지 애플리케이션이라, 복잡한 볼트 규칙(플러그인 데이터, 템플릿 변수 등)은 여전히 사람이 한 번 검수해야 합니다.

---

## 6. 도입 체크리스트 — 이 순서로 하면 덜 헤맵니다

1. **볼트 백업부터.** git 커밋 또는 볼트 복사본을 먼저 만들어 둡니다. 쓰기 권한을 가진 에이전트를 붙이는 작업이니까요.
2. **테스트용 볼트를 따로 만듭니다.** 실제 업무 볼트에 바로 붙이지 말고, 노트 5~10개짜리 연습 볼트에서 먼저 검증합니다.
3. **`hermes plugins install obsidian` 실행 후 스킬 목록 확인.** 어떤 스킬이 실제로 설치됐는지 먼저 봅니다.
4. **가장 안전한 스킬부터 검증.** `obsidian-markdown`으로 노트 하나 생성 → 위키링크와 속성이 제대로 붙는지 확인.
5. **CLI는 그다음.** Obsidian 데스크톱 앱을 켜고 CLI를 활성화한 뒤, 검색·읽기만 시켜 봅니다. 삭제·이동은 마지막에.
6. **서버 자동화라면 Headless 경로를 별도로 설계.** Sync/Publish 구독, Node 22, 볼트 위치를 먼저 정합니다.
7. **프라이버시 검토.** 어떤 모델로 돌릴지, 그 제공자의 데이터 정책이 사내 기준에 맞는지 확인합니다.

---

## 7. 정리 — 노트 앱이 '컨텍스트 저장소'가 되는 순간

에이전트 자동화에서 늘 병목이었던 건 모델 성능이 아니라 **맥락**이었습니다. 회사 규칙, 과거 결정, 고객 히스토리 같은 것들이 정리된 곳이 대개 노트 앱이고, 그 노트 앱과 에이전트 사이에 공식 통로가 없었던 거죠.

이번 커넥터는 그 통로를 **표준 스킬 패키지 형태로** 열었습니다. Hermes Agent 입장에서는 이미 잘 돌아가던 볼트 기반 워크플로에 **Bases·Canvas·CLI·Headless**라는 네 가지 날개가 붙은 셈이고, 여러 에이전트를 섞어 쓰는 환경에서는 **같은 스킬 세트를 재사용할 수 있다**는 점이 더 오래 갑니다.

정리하면 이렇습니다. **이미 옵시디언에 업무 맥락이 쌓여 있고, 그걸 자동화에 쓰고 싶었던 분들이라면 지금이 붙여 볼 타이밍**입니다. 반대로 노트가 정리돼 있지 않거나, 민감 정보가 섞인 볼트를 쓰고 있다면 커넥터보다 **볼트 정리와 권한 분리가 먼저**입니다. 도구는 통로를 열어 줄 뿐, 무엇을 흘려보낼지는 여전히 사람이 정하는 부분이니까요.

한 줄 설치로 끝나는 만큼, 일단 연습 볼트에서 가볍게 붙여 보고 판단하시길 권합니다.

---

**참고 출처**
- Obsidian 공식 도움말: "Connectors" (obsidian.md/help/connectors, 2026.11)
- Nous Research 공식 발표 (X, 2026.11.26) — Hermes Agent의 Obsidian 공식 커넥터 지원
- Hermes Marketplace: `obsidian` 플러그인 페이지 (v1.2.3, Agent Plugins v1, 지시문 전용 고지)
- Hermes Agent 공식 문서: 번들 스킬 `note-taking-obsidian`, Obsidian CLI 요구사항
- obsidianmd/obsidian-skills 저장소 (MIT, 2026.11.26 업데이트)
