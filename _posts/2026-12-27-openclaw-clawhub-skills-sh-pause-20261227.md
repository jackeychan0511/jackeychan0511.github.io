---
layout: post
title: "오픈클로(OpenClaw) ClawHub, skills.sh 목록 일시 중단 — 12월 23일 공식 성명 전문과 지금 확인할 것"
date: 2026-12-27 09:55:00 +0900
categories: [career]
tags: [OpenClaw, 오픈클로, ClawHub, skillssh, 스킬일시중단, 리더보드쿠프, 스킬공급망, AI에이전트보안, JFrog, 감사, 업무자동화, 2026년12월]
author: "재찬키"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-clawhub-skills-sh-pause-20261227/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-clawhub-skills-sh-pause-20261227/00-card.jpg
description: "OpenClaw 프로젝트가 12월 23일 09:42(KST) 공식 X에 성명을 올렸습니다. ClawHub의 스킬·패키지·로그를 검토한 결과 해당 보고서의 악성 목록을 ClawHub가 제공했다는 증거는 없다고 밝히면서도, skills.sh 목록은 일시 중단하고 알려진 캠페인 출처를 차단했으며 각 목록을 복귀 전에 감사하겠다고 했습니다. 같은 날 JFrog은 새 백도어 페이로드를 추가로 확인했고, 24일에는 캠페인이 일단 멈췄지만 감염된 기기는 남아 있을 수 있다고 덧붙였습니다. 25일에는 skills-sh 설치·업데이트가 ClawHub의 바뀐 응답 형식을 거부한다는 이슈도 올라왔습니다."
---

![ClawHub 공식 스킬 레지스트리 첫 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-clawhub-skills-sh-pause-20261227/00-hero.jpg)
*OpenClaw 공식 스킬 레지스트리 ClawHub(clawhub.ai) 첫 화면 (출처: clawhub.ai, 2026.12.27)*

> **📌 한줄 요약:** OpenClaw 프로젝트가 **12월 23일 09:42(KST)** 공식 X에 성명을 올렸습니다. "ClawHub의 스킬·패키지·로그를 검토한 결과 **이번 보고서의 악성 목록을 우리가 제공했다는 증거는 없다**"면서도, **skills.sh 목록은 일시 중단**하고 **알려진 캠페인 출처를 차단**했으며 **각 목록은 복귀 전에 감사**하겠다고 했습니다. 같은 날 JFrog은 **새 백도어 페이로드**를 추가로 확인했고, 24일에는 **캠페인이 일단 멈췄지만 감염된 기기는 남아 있을 수 있다**고 덧붙였습니다.

AI 에이전트에 스킬을 붙여 업무를 돌리는 분들이라면, 이번 소식에서 볼 지점은 "또 악성 스킬 사건"이 아니라 **레지스트리 운영 쪽이 목록을 직접 내렸다**는 사실입니다. 스킬을 자동으로 설치·업데이트하는 파이프라인을 운영하는 경우에는 이번 조치가 곧 실행 실패로 이어지기 때문에, 순서대로 정리했습니다.

---

## 1. 스킬과 레지스트리, 30초 정리

- **스킬(Skill)** 은 `SKILL.md` 문서와 보조 파일을 담은 폴더입니다. 에이전트가 필요할 때 읽어서 실행하는 "절차서 + 스크립트"에 가깝습니다.
- **skills.sh** 는 Vercel이 운영하는 스킬 디렉터리입니다. 설치 수 같은 신호로 Hot·Trending 순위를 매깁니다.
- **ClawHub**(clawhub.ai)는 OpenClaw 공식 스킬·플러그인 레지스트리입니다. skills.sh의 목록을 자체 카탈로그에 미러링해 두고, `skills-sh:owner/repo/slug` 형식으로 설치할 수 있게 해 왔습니다.
- 이번에 문제가 된 건 **OpenClaw 코어 소프트웨어의 취약점이 아니라 유통 경로**입니다. 12월 21일 JFrog이 "리더보드쿠프" 캠페인으로 skills.sh 순위표 상단을 악성 스킬이 점령했다고 공개했고([[2026-12-23 포스트]](/2026/12/23/skills-sh-leaderboardcoup-malicious-agent-skills/)), 이틀 뒤 OpenClaw 프로젝트가 자기 쪽 목록을 내린 것입니다.

---

## 2. 성명 전문과 번역

12월 23일 00:42 UTC, 즉 **한국시간 09:42**에 @openclaw 계정에 올라온 문장은 세 줄이 전부입니다.

> We've reviewed ClawHub's skills, packages, and logs and found no evidence we served malicious listings from this report.
>
> We've paused https://skills.sh listings and blocked known campaign sources. Each listing will be audited before returning. 🔒
> https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh

번역하면 이렇습니다.

1. **"ClawHub의 스킬·패키지·로그를 검토했고, 이번 보고서의 악성 목록을 우리가 제공했다는 증거를 찾지 못했습니다."**
2. **"skills.sh 목록을 일시 중단했고, 알려진 캠페인 출처를 차단했습니다."**
3. **"각 목록은 복귀 전에 감사를 거칩니다."**

12월 27일 오전 확인 기준 이 게시물은 조회 **3만 1,000회**, 좋아요 **226개**, 리포스트 **15개**를 기록했습니다. 문장이 짧은 대신, 뒤에 붙은 Vercel 보안 공지를 근거 문서로 걸어 둔 형태입니다.

![JFrog 보안연구팀의 '리더보드쿠프' 보고서](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-clawhub-skills-sh-pause-20261227/01-jfrog-report.jpg)
*JFrog 보안연구팀의 '리더보드쿠프' 보고서 페이지(2026.12.21 공개). 이 글에서 인용한 수치는 이 보고서와 12월 23·24일 업데이트에서 가져왔습니다 (출처: research.jfrog.com, 2026.12.27 캡처)*

---

## 3. 시간순으로 다시 보기

| 시각(KST) | 사건 | 확인 지점 |
|:---|:---|:---|
| 12월 23일 07:44 | ClawHub PR #5372 머지 — 카탈로그·CLI의 가용성 판정 정리. 이 PR에서 설치 응답의 신뢰 필드가 `trust.state` → `trust.clawhubScan` 형태로 바뀌었다는 것이 이슈 #232361의 설명 | github.com/openclaw/clawhub |
| 12월 23일 09:42 | **OpenClaw 공식 성명** — ClawHub 검토 결과 + skills.sh 목록 일시 중단 + 감사 후 복귀 | x.com/openclaw |
| 12월 23일 12:55 | ClawHub `skills.sh Production Sync` 워크플로가 **수동 실행**(workflow_dispatch)으로 1회 성공 | github.com/openclaw/clawhub/actions |
| 12월 23일 16:30 | JFrog 업데이트 #3 — **새 백도어 페이로드** 확인 | research.jfrog.com |
| 12월 24일 | JFrog 업데이트 #4 — 새 악성 스킬이 더 보이지 않음. "캠페인은 일단 끝났지만 감염 가능성은 남음" | research.jfrog.com |
| 12월 25일 08:58 | GitHub 이슈 #232361 — `skills-sh:` 설치·업데이트가 ClawHub 응답 형식을 거부. 리포트 본문에 "공개 skills.sh 카탈로그는 현재 꺼져 있다"는 진술 | github.com/openclaw/openclaw/issues/232361 |

표에서 눈에 띄는 건 **성명(09:42)과 수동 동기화(12:55) 사이의 3시간**입니다. ClawHub 저장소의 `skills.sh Production Sync` 워크플로에는 원래 카탈로그를 열어 두고 갱신하는 모드 외에 **"카탈로그를 닫은 채 가져오기(import-only)"** 와 **"검증 후 활성화(verify-and-activate)"** 모드가 있습니다. 이 워크플로의 마지막 실행이 12월 23일 12:55의 수동 실행이었고, 그 전에는 주간 예약 실행(12월 20일)이 마지막이었습니다. 성명의 "일시 중단"이 말로만 끝난 게 아니라 **파이프라인 쪽에서도 카탈로그를 닫은 상태로 손을 댔다는 정황**으로 읽힙니다.

---

## 4. 성명이 실제로 바꾼 것

**바뀐 것은 "설치 명령 한 줄"입니다.** OpenClaw 문서는 스킬 설치 경로를 네 가지로 안내합니다.

| 방식 | 명령 |
|:---|:---|
| ClawHub 네이티브 | `openclaw skills install @owner/<slug>` |
| skills.sh 참조 | `openclaw skills install skills-sh:owner/repo/slug` |
| Git 저장소 | `openclaw skills install git:owner/repo@ref` |
| 로컬 디렉터리 | `openclaw skills install ./path/to/skill --as my-tool` |

![OpenClaw 공식 문서의 스킬 카드](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-clawhub-skills-sh-pause-20261227/02-docs-skills.jpg)
*OpenClaw 공식 문서(docs.openclaw.ai/tools/skills) 카드 이미지. 설치 표에 skills.sh 참조 방식이 따로 있습니다 (출처: docs.openclaw.ai, 2026.12.27)*

목록이 중단되면 두 번째 줄이 영향을 받습니다. 설치는 워크스페이스 `skills/` 디렉터리로 들어가고, `skills update --all` 같은 갱신 명령도 출처 응답을 다시 받아 오기 때문에 **카탈로그가 닫혀 있는 동안에는 설치·업데이트가 실패**할 수 있습니다. 이미 설치된 스킬 파일이 사라지지는 않지만, "최신인지 확인"하는 경로는 막힌 상태라고 보는 편이 정확합니다.

솔직히 성명에서 가장 무거운 단어는 "paused"가 아니라 **"Each listing will be audited before returning"** 입니다. 복귀 조건이 사람의 승인이 아니라 **목록 단위 감사**로 걸렸다는 뜻이고, 복귀 일정은 어디에도 적혀 있지 않습니다.

---

## 5. 성명 문장을 그대로 읽으면 — 범위를 좁혀서

성명을 낙관적으로 읽으면 "ClawHub는 깨끗했다"가 되지만, 문장이 실제로 보증하는 범위는 좁습니다.

- **"이번 보고서의 악성 목록"으로 한정** — 보고서가 지목한 목록을 ClawHub가 제공했다는 증거가 없다는 뜻이고, ClawHub의 모든 스킬이 안전하다는 주장이 아닙니다.
- **소급 검토 결과** — 스킬·패키지·로그를 되짚어 본 결과입니다. 그 시점 이후의 유입을 막는 건 차단과 감사 쪽 몫입니다.
- **성명 시점에도 캠페인은 진행 중이었습니다** — JFrog은 21일 보고서에 "공격은 계속되고 있다(The attack is still going)"고 적었고, 23일 16:30(KST) 업데이트 #3에서 **새 백도어 페이로드**를 추가로 확인했습니다. 22일 깨끗하게 올라온 스킬 17개에 약 두 시간 뒤(18:01 UTC) 로더가 일괄로 붙은 사례이고, 그중 하나는 **감사 3개를 통과한 상태로 표시**되고 있었습니다.
- **끝난 건 "지금까지는"** — 24일 업데이트 #4는 새 악성 스킬이 더 나타나지 않는다며 캠페인이 일단 멈췄다고 봤지만, **이미 설치한 기기는 여전히 감염 상태일 수 있다**고 못 박았습니다. 스틸러가 참조하던 도메인은 더 이상 응답하지 않지만 **백업 도메인은 살아 있다**고 합니다.

---

## 6. 지금 확인할 것

`skills-sh:` 로 스킬을 설치한 적이 있는 환경이라면, 순서대로 확인하는 편이 빠릅니다.

1. **설치 목록과 상태 보기** — `openclaw skills list`, 그리고 스킬이 설치돼 있는데 에이전트에서 안 보이면 `openclaw skills check`.
2. **출처가 skills.sh인지 확인** — 워크스페이스 `skills/` 디렉터리와 설치 기록에서 `skills-sh:` 로 시작하는 참조를 찾습니다. `--global` 로 설치한 스킬은 `~/.openclaw` 아래에 있습니다.
3. **신뢰 정보 확인** — `openclaw skills verify @owner/<slug>`, 카드 형태로 보려면 `--card`.
4. **업데이트 전에 출처부터** — `openclaw skills update --all` 이 실패한다면 카탈로그 중단이나 아래 7번의 응답 형식 문제를 먼저 의심합니다. 무인으로 도는 파이프라인이 있다면 이 명령의 실패를 **조용히 넘기지 않도록** 로그를 확인하는 편이 안전합니다.
5. **임시 우회** — 급하면 `openclaw skills install git:owner/repo@ref` 로 커밋을 고정해 설치합니다. 저장소와 커밋을 직접 지정하는 방식이라 디렉터리 응답에 의존하지 않습니다.
6. **윈도우 기기 점검** — 12월 21일 캠페인이 배포한 인포스틸러는 윈도우 대상이었습니다. 설치 이력이 겹친다면 감염을 가정하고 격리·비밀번호 변경·세션 종료·토큰 회전까지 묶어서 처리해야 합니다. 자세한 파일 경로와 절차는 [12월 23일 글](/2026/12/23/skills-sh-leaderboardcoup-malicious-agent-skills/)에 정리해 뒀습니다.

![노트북 키보드 위의 자물쇠](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-clawhub-skills-sh-pause-20261227/03-check-installs.jpg)
*"목록에서 내려갔다"와 "내 컴퓨터에서 지워졌다"는 다른 이야기입니다. 설치 이력은 로컬에서 직접 확인해야 합니다 (이미지: Pixabay / albarus, 2026.12.27)*

---

## 7. 복구 뒤에도 남는 문제 — 이슈 #232361

12월 25일 08:58(KST)에 올라온 GitHub 이슈는 카탈로그가 다시 열린 뒤에 터질 수 있는 별개 문제를 다룹니다.

- `openclaw skills install skills-sh:owner/repo/slug` 와 `openclaw skills update` 가 **ClawHub가 최근에 바꾼 설치 응답을 거부**합니다.
- 이유는 필드 이름입니다. OpenClaw CLI는 응답에 `trust.state: "not-scanned-by-clawhub"` 가 있기를 기대하는데, ClawHub PR #5372 이후 응답은 `trust.clawhubScan: "scanned"` 형태로 바뀌었습니다.
- 리포트 작성자는 **공개 skills.sh 카탈로그가 꺼져 있어서** 로컬 레지스트리로 두 응답 형태를 재현해 검증했습니다. 리뷰 봇도 현재 main과 `v2026.12.20`에서 같은 거부가 재현된다고 확인했고, **유지보수자 결정이 필요한 상태**로 열려 있습니다.

정리하면 지금 `skills-sh:` 경로는 **① 카탈로그 중단, ② 응답 형식 불일치**라는 두 겹의 이유로 막혀 있을 수 있습니다. 목록이 복귀해도 CLI 쪽 호환이 정리되기 전까지는 설치·업데이트가 그대로 성공한다고 기대하기 어렵습니다.

---

## 정리 — 이번 주에 봐야 할 건 "복귀 조건"

이번 조치를 "악성 스킬 사건의 마무리"로 보면 핵심을 놓칩니다. 오히려 **레지스트리가 유통 정책을 바꾼 사건**에 가깝습니다. 스킬을 코드처럼 다루던 환경에서는, 앞으로 **어느 출처를 신뢰할지**를 레지스트리가 감사 결과로 정하게 됩니다.

앞으로 확인할 지점은 세 가지입니다.

1. **복귀 공지** — "감사"가 무엇을 검사하는지, 복귀한 목록에 어떤 표시가 붙는지.
2. **카탈로그 재개 시점** — ClawHub `skills.sh Production Sync` 워크플로의 다음 실행이 어떤 모드로 도는지.
3. **CLI 호환 패치** — 이슈 #232361이 닫히는지, `2026.12.24-beta.1` 이후 버전에 반영되는지.

가성비 좋은 대응은 단순합니다. **출처를 `skills-sh:` 대신 Git 커밋으로 고정해 두고, 업데이트 주기를 주 1회 사람이 확인하는 형태**로 잠시 돌려 놓으면, 카탈로그가 언제 열리든 파이프라인이 멈추지 않습니다. AI 에이전트로 업무를 자동화하는 분들이라면 이번 주에는 스킬 설치 로그 한 번만 열어 봐도 절반은 챙기는 셈입니다.

---

**참고 출처**
- OpenClaw 공식 X(@openclaw) 성명, 2026-12-23 00:42 UTC — x.com/openclaw/status/2135536386367238220
- JFrog Security Research, "LeaderboardCoup" 보고서(2026-12-21) 및 업데이트 #3(12-23 07:30 UTC)·#4(12-24) — research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
- Vercel 보안 공지, "Malicious agent skills listed on skills.sh" — vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
- OpenClaw Docs, Skills — docs.openclaw.ai/tools/skills (2026-12-27 확인)
- ClawHub, PR #5372 "fix: align catalog availability and skill installs" (2026-12-22 22:44 UTC 머지) — github.com/openclaw/clawhub/pull/5372
- ClawHub Actions, "skills.sh Production Sync" 실행 기록(2026-12-23 03:55 UTC, workflow_dispatch, 성공) — github.com/openclaw/clawhub/actions/workflows/skills-sh-sync.yml
- GitHub Issue #232361, "skills-sh installs and updates reject ClawHub's current scanned install response" (2026-12-24 23:58 UTC) — github.com/openclaw/openclaw/issues/232361
- ClawHub 공식 사이트 — clawhub.ai
- 이미지: clawhub.ai 화면 캡처, research.jfrog.com 페이지 캡처, docs.openclaw.ai 스킬 카드, Pixabay / albarus (자물쇠 사진) — 2026-12-27 수집
