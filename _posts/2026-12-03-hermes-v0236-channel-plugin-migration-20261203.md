---
layout: post
title: "Hermes Agent v0.23.6 정리 — 메신저 4종 플러그인 전환·메모리 제공자 2종 제거, 업데이트 전 확인할 것 (2026.12.2)"
date: 2026-12-03 07:56:00 +0900
categories: [career]
tags: [헤르메스에이전트, HermesAgent, v0236, 플러그인마이그레이션, 페이수플러그인, 딩톡, 위챗, QQ봇, 메모리플러그인, 크론인박스, 업무자동화, AI에이전트, NousResearch, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v0236-channel-plugin-migration-20261203/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v0236-channel-plugin-migration-20261203/00-card.jpg
description: "2026년 12월 1일 배포된 Hermes Agent v0.23.6은 '패치 릴리스'라고 적혀 있지만 내용은 구조 변경입니다. Feishu/Lark·QQ Bot·DingTalk·Weixin이 코어에서 빠져 플러그인으로 전환되고, ByteRover·RetainDB 메모리 제공자는 코어에서 제거됩니다. 데스크톱·웹의 크론 인박스, /loop --forever 같은 자동화 관련 변경과 업데이트 전 점검 항목까지 정리했습니다."
---

에이전트를 상시로 돌리는 구성에서 가장 조용한 사고는 **업데이트 한 번으로 기존 설정이 다른 의미가 되는 경우**입니다. 오류가 나면 바로 보이지만, 채널 하나가 조용히 비활성화되거나 메모리 백엔드가 사라지는 건 며칠 뒤에 "왜 그때 그 대화를 기억 못 하지?"로 발견됩니다.

그래서 릴리스 노트를 볼 때는 새 기능 목록보다 **"기존에 깔아 둔 것이 그대로 동작하는가"** 를 먼저 봅니다. 2026년 12월 1일 자로 배포된 **Hermes Agent v0.23.6** 은 제목만 보면 패치 릴리스인데, 실제 내용은 그 질문에 정면으로 걸리는 변경을 담고 있습니다.

![Hermes Agent 공식 홈페이지 — 데스크톱 앱과 터미널 설치 안내](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v0236-channel-plugin-migration-20261203/00-hero.jpg)
*Hermes Agent 공식 홈페이지 화면 (출처: hermes-agent.nousresearch.com)*

> **📌 한줄 요약:** v0.23.6은 **Feishu/Lark·QQ Bot·DingTalk·Weixin을 코어에서 떼어내 플러그인으로 옮기고, ByteRover·RetainDB 메모리 제공자를 코어에서 제거**한 안정화 릴리스입니다. 릴리스 노트에는 "패치"라고 적혀 있지만, 해당 채널이나 메모리 백엔드를 쓰던 환경에는 **사실상 마이그레이션 이슈**입니다.

---

## 1. 무슨 일이 있었나 — 태그는 패치, 내용은 구조 변경

먼저 숫자부터 정리하면 이렇습니다. v0.23.6은 v0.23.5 이후 병합된 PR을 모아 안정 태그로 찍은 릴리스입니다.

| 항목 | 내용 |
|---|---|
| 버전 | Hermes Agent **v0.23.6** (stable) |
| 릴리스 날짜 | 2026년 12월 1일 (태그 공개 12월 2일 05:35 UTC) |
| 누적 규모 | 비병합 커밋 **2,533개**, 변경 파일 **4,998개** (+165,466 / −103,936) |
| 병합 PR | **586개** |
| 닫힌 이슈 | **974개** |
| 배포 채널 | GitHub 릴리스(CLI·설치 스크립트), Microsoft Store 앱, Docker, Hermes Cloud |

패치 릴리스 하나에 PR 586개가 들어 있다는 건, 그 사이 canary로 흘러가던 변경이 한꺼번에 안정 채널로 내려왔다는 뜻입니다. 릴리스 노트도 이 점을 명시합니다. **v0.23.0 이후 전체를 다루는 큐레이션 노트는 v0.24.0에 함께 배포**되고, 이번 태그에는 "일부 환경에서 달라지는 것"만 요약해 두겠다는 방식입니다.

![GitHub Hermes Agent v0.23.6 릴리스 페이지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v0236-channel-plugin-migration-20261203/01-release-notes.jpg)
*GitHub Releases의 v0.23.6 릴리스 노트 (출처: github.com/NousResearch/hermes-agent)*

이 "일부 환경에서 달라지는 것" 두 줄이 이번 소식의 핵심입니다.

> **What this patch changes for some setups:**
> - Feishu / Lark, QQ Bot, DingTalk and Weixin now run as plugins instead of in core.
> - The ByteRover and RetainDB memory providers are removed.

---

## 2. 메신저 4종이 코어에서 빠졌다 — 플러그인으로 이동

첫 번째 변경은 **Feishu/Lark, QQ Bot, DingTalk, Weixin 네 채널이 코어 코드에서 빠져 플러그인으로 전환**된 것입니다. 릴리스 노트에 적힌 동작 방식은 이렇습니다.

- 기존에 이 채널들을 쓰던 홈(설치 환경)은 **플러그인이 자동으로 설치**됩니다. 즉 사용자가 직접 뭔가를 깔아야 하는 건 아닙니다.
- **Feishu는 기본 설치 대상**이고, 설정을 넣기 전까지는 **대기(idle) 상태**로 남습니다.

이게 왜 이슈냐면, 코어에 있던 기능이 플러그인으로 나가면 **업데이트 경로와 고장 지점이 달라지기** 때문입니다. 코어에 있을 때는 `hermes update` 한 번이면 같이 갱신됐지만, 플러그인은 버전과 활성화 상태를 따로 갖습니다. 그리고 이런 채널은 대부분 **업무용 메신저**입니다. 사내 DingTalk나 Weixin으로 리포트를 받아 보는 구성이라면, 채널이 조용히 빠졌을 때 알람이 안 오는 방식으로 문제가 드러납니다.

![Hermes 마켓플레이스의 Feishu 플러그인 페이지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v0236-channel-plugin-migration-20261203/02-marketplace-feishu.jpg)
*마켓플레이스에 플러그인으로 등록된 Feishu 항목 (출처: hermes-agent.nousresearch.com/marketplace)*

마켓플레이스에는 Feishu 외에 DingTalk, Weixin, QQ 계열 항목도 함께 올라와 있습니다. **코어 내장 채널이 "설치 가능한 부품"으로 바뀌는 흐름**은 이번이 처음은 아니지만, 중국·중화권 업무용 메신저 4종이 한 번에 넘어간 건 규모가 다릅니다.

> **✅ 해당되는 경우**
> Feishu/Lark·DingTalk·Weixin·QQ Bot으로 알림이나 리포트를 받고 있다면, 업데이트 후 **채널이 실제로 살아 있는지 한 번 확인**하는 게 좋습니다. 자동 설치되더라도 토큰·웹훅 같은 설정이 새 플러그인 쪽으로 온전히 넘어갔는지는 별개 문제입니다.

---

## 3. 메모리 제공자 2종 코어 제거 — "기억"이 갑자기 비는 경우

두 번째는 **ByteRover와 RetainDB 메모리 제공자가 코어에서 제거**된 것입니다.

메모리 제공자는 에이전트가 대화·프로젝트 맥락을 어디에 저장하고 어떻게 꺼내오는지를 결정하는 백엔드입니다. 코어에서 빠지면 이런 일이 생깁니다.

- 설정 파일에 해당 제공자 이름이 남아 있어도 **코어가 그 이름을 해석하지 못합니다.**
- 최악의 경우 에이전트는 정상 동작하는 것처럼 보이지만, **맥락 없이 대답하는 모드로 조용히 내려갑니다.** 오류 화면이 뜨지 않으니 알아채기 어렵습니다.

![Hermes 마켓플레이스 메모리 카테고리 — 외부 메모리 플러그인 목록](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v0236-channel-plugin-migration-20261203/03-marketplace-memory.jpg)
*마켓플레이스 메모리 카테고리. Mem0·Honcho·Hindsight·Cognee 등 외부 메모리 플러그인이 나열돼 있습니다 (출처: hermes-agent.nousresearch.com/marketplace)*

여기서 한 가지 짚어둘 부분이 있습니다. 마켓플레이스 메모리 카테고리에는 **ByteRover와 RetainDB 항목이 여전히 보입니다.** "코어에서 제거"가 곧 "프로젝트에서 삭제"를 의미하는지는 릴리스 노트만으로 단정하기 어렵습니다. 코어 내장 목록에서 빠지고 **외부 플러그인으로 옮겨간 형태**일 가능성이 크지만, 확정된 정리는 v0.24.0 큐레이션 노트에서 확인하는 게 안전합니다.

정리하면 이렇게 판단하면 됩니다.

| 상황 | 해석 |
|---|---|
| 두 제공자를 쓴 적이 없다 | 영향 없음. 기본 메모리 구성은 그대로 |
| 설정에 이름만 남아 있고 실제로는 미사용 | 업데이트 후 설정 정리 권장 |
| 실제로 이 백엔드에 대화 이력을 쌓아 왔다 | **업데이트 전에 백업·이전 계획을 먼저** 세울 것 |

---

## 4. 업무 자동화 관점에서 눈에 띄는 변경들

이번 창(window)에는 릴리스 노트가 "일부러 문서화하지 않았다"고 밝힌 항목들이 있습니다. 그중 자동화 운영에 직접 닿는 것만 골라 보면 이렇습니다.

**① 크론 인박스 — 예약 작업 결과를 이어서 다룰 수 있게**

Desktop과 Web에 **예약 작업 결과를 모아 보는 인박스**가 생겼고, 결과를 **그 자리에서 이어서 대화**할 수 있습니다. 지금까지 크론 결과는 메신저로 흩어지거나 파일로만 남는 경우가 많았는데, "결과를 받는 곳"과 "이어서 시키는 곳"이 붙는 건 운영 부담을 꽤 줄이는 변화입니다.

![Hermes 문서의 예약 작업(Cron) 가이드](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v0236-channel-plugin-migration-20261203/04-docs-cron.jpg)
*Hermes 문서의 Scheduled Tasks(Cron) 페이지 (출처: hermes-agent.nousresearch.com/docs)*

**② `/loop --forever`와 `--later`**

반복 실행을 명령 한 줄로 거는 옵션이 추가됐습니다. 주기 작업을 크론 표현식으로 따로 등록하지 않고 대화 흐름에서 바로 돌리는 용도입니다.

**③ `/mute` — 채팅 단위 음소거**

채팅별 토글로 알림을 끕니다. 자동 리포트가 쏟아지는 채널에서 사람이 개입할 대화만 남기는 용도로 쓰입니다.

**④ 프롬프트 캐시 상태 표시**

상태 바와 `/usage`에 **프롬프트 캐시가 살아 있는지(live), 식었는지(cold)와 남은 시간**이 표시됩니다. 상시 운영에서 비용의 상당 부분이 캐시 적중률에서 갈리기 때문에, 이건 "보이지 않던 지표가 보이게 된" 쪽에 가깝습니다.

**⑤ 그 외**

Nous Portal 로그인 만료 전 홈 채널 경고, 게이트웨이가 꺼져 있던 동안의 메시지를 따라잡는 **Matrix 캐치업(옵트인)**, 프로필별로 여러 로그인을 묶는 **agent-CLI 프로바이더 풀링**, 윈도우 플랜 모델 선택기의 비용 배수 표시, `config.yaml`에 고정되는 WhatsApp Web 빌드, 슬래시 명령 정리(`/verbose`로 상세도 통일) 등이 함께 들어갔습니다.

이 목록에서 실무적으로 가장 체감이 큰 건 ①과 ④입니다. 하나는 **자동화 결과의 착지점**이 생긴 것이고, 다른 하나는 **비용 원인을 눈으로 확인할 수 있게** 된 것입니다.

---

## 5. 업데이트 전 체크리스트

배포 경로별로 달라지는 점은 이렇습니다.

| 설치 형태 | 업데이트 방법 |
|---|---|
| Microsoft Store 앱 | Store를 통해 자동 업데이트 |
| 설치 스크립트로 설치한 Desktop (.exe / .dmg) | **이번 릴리스에서는 변화 없음.** 다음 번들 릴리스에서 함께 갱신 |
| CLI | `hermes update` 또는 설치 원라이너 재실행 |
| Docker / Hermes Cloud | `nousresearch/hermes-agent:stable` (또는 `:latest`) |

업데이트를 누르기 전에 확인할 항목은 다섯 개로 정리됩니다.

1. **메신저 채널 4종 사용 여부** — Feishu/Lark, DingTalk, Weixin, QQ Bot 중 쓰는 게 있는지 확인. 있으면 업데이트 후 실제 메시지 수신 테스트까지.
2. **메모리 제공자 설정** — `ByteRover`·`RetainDB` 문자열이 설정에 남아 있는지 검색. 실제 사용 중이라면 이력 백업이 먼저.
3. **크론잡 결과 수신 경로** — 메신저로만 받고 있었다면, 인박스로 옮길지 결정. 채널이 플러그인으로 바뀐 김에 수신 경로를 한 번 정리할 타이밍입니다.
4. **Desktop 설치본 여부** — 설치 스크립트로 깐 Desktop은 이번에 자동 갱신되지 않습니다. CLI만 올리고 Desktop은 그대로 두는 상태가 한동안 유지될 수 있습니다.
5. **슬래시 명령 의존 스킬** — `/verbose` 중심으로 명령이 정리됐습니다. 스킬이나 문서에 옛 명령을 적어 뒀다면 함께 손봐야 합니다.

---

## 6. 정리 — "패치"라는 라벨보다 중요한 것

이번 릴리스에서 눈여겨볼 지점은 세 가지입니다.

- **코어가 얇아지고 있다.** 메신저 채널도 메모리도 코어 밖으로 나갑니다. 이 방향은 업데이트 주기와 고장 지점이 플러그인 단위로 쪼개진다는 뜻이고, 운영자는 "무엇이 코어이고 무엇이 부품인지"를 계속 추적해야 합니다.
- **자동화 결과물의 착지점이 생겼다.** 크론 인박스는 사소해 보이지만, 예약 작업을 여러 개 굴릴수록 체감 차이가 커지는 종류의 변화입니다.
- **큐레이션 노트는 아직 안 나왔다.** v0.23.0 이후 전체를 정리한 문서는 v0.24.0에 함께 배포됩니다. 지금 단계에서 v0.23.6의 모든 변경을 이해하려고 애쓰기보다, **영향받는 두 줄(채널·메모리)만 확인하고 나머지는 v0.24.0 노트로 미루는 편**이 효율적입니다.

솔직히 이번 릴리스는 "새 기능이 와서 신난다"보다 **"내 구성이 조용히 바뀌지 않았는지 확인해야 하는"** 성격이 강합니다. 상시 에이전트를 업무에 붙여 쓰는 쪽이라면, 업데이트 직후 채널 수신 테스트와 메모리 동작 확인 두 가지만 해 두면 대부분의 사고는 막을 수 있습니다.

가성비 좋은 운영은 결국 **업데이트는 미루지 않되, 확인은 생략하지 않는** 쪽입니다.

> **💡 참고**
> - Hermes Agent v0.23.6 릴리스 노트: [github.com/NousResearch/hermes-agent/releases/tag/v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)
> - 전체 변경 비교: [v0.23.5...v0.23.6](https://github.com/NousResearch/hermes-agent/compare/v0.23.5...v0.23.6)
> - 마켓플레이스(플러그인 목록): [hermes-agent.nousresearch.com/marketplace](https://hermes-agent.nousresearch.com/marketplace)
> - 예약 작업 문서: [Scheduled Tasks (Cron)](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron)
> - 공식 사이트: [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com/)
