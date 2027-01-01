---
layout: post
title: "오픈클로(OpenClaw) v2026.12.25 안정판·11.36 확장 안정판(LTS) 연달아 배포 — 189커밋에 자동화 편집 권한 축소, 1월 첫 안정판에서 지워질 SDK 동기 API 51건"
date: 2027-01-01 09:55:00 +0900
categories: [career]
tags: [OpenClaw, 오픈클로, v2026.12.25, v2026.11.36, 확장안정판, LTS, SDK마이그레이션, removeAfter, 자동화권한, 스케줄러, 크론잡, 게이트웨이, 업무자동화, AI에이전트, 2027년1월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-20261225-sdk-compat-expires-20270101/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-20261225-sdk-compat-expires-20270101/00-card.jpg
description: "OpenClaw가 12월 31일(UTC) v2026.12.25 안정판과 v2026.11.36 확장 안정판(LTS)을 잇달아 냈습니다. 12.25는 v2026.12.24 이후 189커밋·하이라이트 7·변경 5·수정 60건이고, 자동화 편집 권한을 소유자·관리자로 제한(#232117)하며 스케줄 실행이 소유자의 현재 도구·앱 한도를 따르게 했습니다. 같은 노트의 'Upcoming deprecations' 52건 중 51건은 최종 호환일이 12월 31일로 끝났고, 문서는 1월 첫 안정판에서 SDK 메이저 없이 동기 API가 제거된다고 적습니다. 어제 공개된 CVE-2026-161555·161554 수정은 12.25와 11.36에도 아직 없습니다."
---

![GitHub Releases — openclaw v2026.12.25](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-20261225-sdk-compat-expires-20270101/00-hero.jpg)
*GitHub Releases의 `openclaw 2026.12.25`. 2026년 12월 31일 12:40 UTC(21:40 KST) 게시. 첫 하이라이트가 "Completed answers survive a Gateway restart during delivery"입니다 (출처: github.com/openclaw/openclaw, 2027.01.01 캡처)*

> **📌 한줄 요약:** OpenClaw가 **12월 31일(UTC)** `v2026.12.25` 안정판을, **1월 1일 07:33 KST**에 `v2026.11.36` 확장 안정판(LTS 라인)을 냈습니다. 12.25는 **189커밋·하이라이트 7·변경 5·수정 60건**이고, 핵심은 **자동화 편집 권한을 소유자·관리자로 좁힌 것**(#232117), **스케줄 실행이 소유자의 현재 도구·앱 한도를 따르게 한 것**(#234966), **샌드박스 변경이 호스트의 최신 저장을 덮어쓰지 않게 한 것**(#230812)입니다. 그리고 이 노트의 **`Upcoming deprecations` 52건 중 51건이 12월 31일로 최종 호환일이 끝났습니다.** 문서는 **1월 첫 안정판에서 SDK 메이저 없이** 그 동기 API들을 제거한다고 명시합니다.

연말에 릴리스가 몰리면 대개 "핫픽스 몇 개"로 끝납니다. 이번은 다릅니다. **안정판과 LTS 라인이 같은 날 갱신됐고, 그 사이에 SDK 호환면이 잘려 나가는 시점이 끼어 있습니다.** 에이전트에게 크론잡과 스케줄 작업을 맡겨 굴리는 분들이라면, 1월 첫 안정판으로 올리는 순간이 그대로 "플러그인이 깨질 수 있는 지점"이 됩니다.

---

## 1. 숫자로 먼저 보기

| 항목 | 값 |
|:---|:---|
| **v2026.12.25** 안정판 | 2026-12-31 **21:40 KST** (12:40 UTC) GitHub 게시 |
| 커밋 규모 | `v2026.12.24` 이후 **189커밋** (compare API, 300개 파일 변경 목록) |
| 노트 구성 | 하이라이트 **7** · 변경 **5** · 수정 **60** |
| 기여 기록 | **170건**, 노트에 이름이 오른 핸들 **60명** (고유값 집계) |
| 릴리스 SHA | `9de52b02b32bec5dba7fe025f22f37df2cfce903` |
| **v2026.11.36** 확장 안정판 | 2027-01-01 **07:33 KST** (12-31 22:33 UTC), **gateway-only** |
| npm dist-tags | `latest` **2026.12.25** · `extended-stable` **2026.11.36** · `beta` 2026.12.24-beta.3 |
| npm 주간 다운로드 | **1,196,131회** (2026-12-24 ~ 12-30) |

![GitHub Compare — v2026.12.24...v2026.12.25](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-20261225-sdk-compat-expires-20270101/01-compare.jpg)
*v2026.12.24와 v2026.12.25 비교 화면. 189커밋이 쌓였습니다 (출처: github.com/openclaw/openclaw, 2027.01.01 캡처)*

---

## 2. v2026.12.25 — 방향은 "권한"과 "내구성"

하이라이트 7개를 한 줄씩 옮기면 이렇습니다.

| # | 하이라이트 | PR |
|:---|:---|:---|
| 1 | 전달 중 Gateway가 재시작되거나 CLI 요약이 실패해도 **완료된 답변이 살아남는다** | #235422, #235367 |
| 2 | Codex가 진행 중인 요약을 **기다리고**, 중단 전에 저장한 메시지를 다시 보내지 않는다 | #235945, #235463 |
| 3 | **샌드박스 변경이 호스트의 최신 저장을 덮어쓰지 않고**, 디렉터리 삭제 패치는 앞선 파일을 보존한다 | #230812, #235788 |
| 4 | **예약 실행이 소유자의 현재 도구·앱 한도를 따른다** (CLI 모델로 서브에이전트를 띄울 때도) | #234966, #235245, #235546 |
| 5 | 예약 작업이 **컴퓨터가 깨어난 뒤 재시도**하고, 반복 작업이 재시작 후 웹훅을 다시 쏘지 않는다 | #234725, #235441 |
| 6 | 모델을 바꾸거나 요약이 타임아웃돼도 **서브에이전트 결과가 채팅에 남는다** | #235394, #235483 |
| 7 | Telegram이 진행/부분 답변을 **한 미리보기**로 유지하고, 이모지·악센트를 깨지 않고 긴 메시지를 분할 | #235957, #235743 |

변경(Changes) 5건 중 실무적으로 눈에 띄는 건 두 가지입니다.

- **수집기(collector)와 포크된 세션이, 자동 검토가 승인한 명령에 한해 페어링된 기기에서 실행 가능** (#235064). 사람이 필요한 명령은 그대로 막힙니다.
- **업데이트 후 설정이 잘못된 포그라운드 Gateway는 종료 코드 `78`로 종료** (#235391). 런처가 "설정 오류"와 "크래시"를 구분할 수 있게 됐습니다. systemd·launchd 유닛에서 재시작 정책을 걸어 둔 구성이라면 이 코드가 곧 분기점입니다.

---

## 3. 자동화 쪽에서 실제로 달라지는 것 (이번 릴리스의 핵심)

크론잡과 스케줄 작업을 운영하는 입장에서 체감되는 항목만 따로 뽑았습니다.

### (1) 자동화는 이제 소유자·관리자만 편집한다

> "Only the owner and administrators can change an automation. Saving a declaration can't silently replace someone else's job..." (#232117, #235573, #235911)

여러 사람이 같은 게이트웨이를 쓰거나, 에이전트가 여러 개 붙은 구성에서 **"선언 저장"이 남의 잡을 조용히 갈아치우는 경로**가 닫혔습니다. 반대로 말하면, **지금까지 일반 멤버 권한으로 자동화를 고치던 워크플로가 있다면 그 경로는 막힙니다.** 권한을 올려 주거나 소유자 계정으로 옮겨야 합니다.

### (2) 예약 실행이 소유자의 한도를 상속한다

> "Scheduled runs respect their owner's current tool and app limits, including when they launch subagents on command-line models." (#234966, #235245, #235546)

스케줄 작업이 "만든 사람의 권한 밖"까지 밀고 나가는 구조가 정리됐습니다. 자동화가 왜 특정 도구를 못 쓰는지 헷갈리던 상황이 줄어드는 대신, **소유자 계정의 도구 권한이 곧 자동화의 상한**이 됩니다.

### (3) 재시작·슬립 이후의 중복과 유실

- 컴퓨터가 잠들었다 깬 뒤 예약 작업이 **재시도**되고, 반복 작업은 재시작 후 **웹훅을 다시 쏘지 않습니다** (#234725, #235441).
- **타임아웃된 자동화는 백그라운드 명령을 멈추고**, 부모를 중지하면 자식 세션의 대기 중 할당이 취소됩니다 (#235789, #227180).

하루 한 번 도는 크론잡에서 "어제는 두 번 돌았고 오늘은 안 돌았다"가 나왔다면, 이 항목들이 원인이었을 가능성이 큽니다.

![OpenClaw Docs — Removal timeline](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-20261225-sdk-compat-expires-20270101/02-docs.jpg)
*OpenClaw 문서의 `Removal timeline`. `2026-12-31`이 "동기 SQLite 기반 API의 최종 호환일", "First January 2027 stable release"가 "SDK 메이저 없이 제거"로 적혀 있습니다 (출처: docs.openclaw.ai, 2027.01.01 캡처)*

---

## 4. 12월 31일로 끝난 호환 마감 — 1월 첫 안정판에서 SDK 동기 API 51건 제거

이번 릴리스 노트에서 실제로 가장 무거운 부분은 하이라이트가 아니라 맨 아래 **`Upcoming deprecations`** 섹션입니다. 직접 세어 보면 이렇습니다.

| 구분 | 건수 |
|:---|:---|
| `Upcoming deprecations` 전체 항목 | **52건** |
| `removeAfter: 2026-12-31` (최종 호환일 종료) | **51건** |
| `removeAfter: 2027-01-02` | 1건 (`agent-list-runtime-projection`) |

문서의 표현은 이렇습니다.

> **2026-12-31** — "동기 SQLite 기반 API의 최종 호환일: 세션과 트랜스크립트, 플러그인 상태, 바인딩, 인증·프로바이더, 채널과 승인, 워크스페이스, 프록시 캡처, 스킬 디스커버리, 런타임 설정, TTS 준비. **이 날짜를 넘겨 업그레이드하기 전에 마이그레이션하라.**"
>
> **First January 2027 stable release** — "그 동기 API들이 **SDK 메이저 버전 없이** 제거된다."

노트에는 이런 단서도 붙어 있습니다.

> "These dates are review points, not removals in this release." — 즉 **12.25 자체는 제거 릴리스가 아니고**, 잘라내기는 **1월 첫 안정판**에서 이뤄집니다.

### 업무 자동화에 바로 닿는 항목 하나 — 크론 저장소 경로

52건 중 크론잡과 직접 연결되는 항목이 있습니다.

> `cron-store-sync-path` (`removeAfter: 2026-12-31`) — `resolveCronStorePath(storePath)`의 **동기 반환값은 2026-12-31까지 유지**되고, 제거는 1월 첫 안정판에서 이뤄집니다. 대체는 `openclaw/plugin-sdk/cron-store-runtime`의 **`resolveCronStorePathAsync(storePath)`**.

같은 결의 항목이 줄줄이 있습니다 — 플러그인 상태 키드 스토어(`plugin-state-sync-keyed-store`), 세션 매니저 동기 읽기·쓰기(`session-manager-sync-context-read`, `session-manager-sync-persistence`), 런타임 설정 동기 로드(`runtime-config-sync-load`), 승인 이벤트 발행(`approval-event-sync-publication`), 노드 워크스페이스 획득(`node-workspace-sync-acquisition`) 등입니다. 공통 패턴은 하나입니다. **`...Async` 접미사가 붙은 짝으로 옮기고 `await`을 붙인다.**

### 어떻게 확인하나

- 체크아웃이 있다면 문서가 안내하는 명령이 **날짜와 막는 항목(blocker)까지** 뽑아 줍니다: `pnpm plugins:boundary-report`
- 커스텀 플러그인·스크립트가 있다면 `openclaw/plugin-sdk/`에서 동기 심볼을 직접 검색합니다. 예: `grep -rn "resolveCronStorePath(" plugins/`
- 번들 플러그인만 쓰고 있다면 이미 내부적으로 비동기 경로를 쓰고 있으므로, **직접 작성한 플러그인·스크립트가 있는지**가 판단 기준입니다.

---

## 5. v2026.11.36 — 확장 안정판(LTS) 라인도 같은 날 갱신

![GitHub Releases — openclaw v2026.11.36](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-20261225-sdk-compat-expires-20270101/03-1136.jpg)
*`openclaw 2026.11.36`. 릴리스 노트 첫 줄이 "This is a gateway-only `extended-stable` release, which is our current equivalent to LTS"입니다 (출처: github.com/openclaw/openclaw, 2027.01.01 캡처)*

- 성격: **gateway-only `extended-stable`** — 현재 LTS에 해당하는 채널입니다.
- 기준: **2026년 11월 말 코드** + 치명적 보안 업데이트 + 신뢰성·성능 수정 + 새 모델 지원. 게시 시점의 최신 안정판은 `2026.12.25`라고 노트가 직접 밝힙니다.
- 릴리스 SHA: `e90590a62a9844aa31c61d4c8d821f4d7256743a`
- **ClawHub는 확장 안정판 릴리스에서는 발행되지 않습니다** — 노트에 "ClawHub: not published for extended-stable releases"라고 명시됩니다. 스킬 배포 채널을 LTS에 맞춰 기대하고 있었다면 이 부분이 다릅니다.
- 자동화 관련 수정: Run Now 중복 보고 방지, **중단된 슬립 이후 자동화 복구**, 예약 작업이 Gateway-only 명령을 존중 (#231738, #234725, #230686).

LTS 라인을 핀(pin)해서 쓰는 구성이라면 **12.25의 SDK 제거 사정권에서 한 발 비켜서는 선택지**가 이 11.36입니다. 다만 11.36도 11월 말 기준 코드이므로, 12월에 들어온 기능·수정은 들어 있지 않습니다.

---

## 6. 어제 공개된 CVE 수정은 12.25에도, 11.36에도 없다

12월 31일 글에서 다룬 **CVE-2026-161555(OpenShell 파일 브리지의 미러 제외 우회)** 와 **CVE-2026-161554(Codex `fs/copy` 심링크)** 수정이 이번 릴리스에 들어갔는지 직접 확인했습니다. 결과는 **미포함**입니다.

| 기준 | `extensions/openshell/src/fs-bridge.ts` 크기 | 호스트 전용 검사 심볼 | 릴리스 노트의 openshell 항목 |
|:---|:---|:---|:---|
| `v2026.12.24` | 12월 31일 시점 미포함 확인 | 없음 | 없음 |
| **`v2026.12.25`** | **15,962바이트** | 없음 | 없음 |
| **`v2026.11.36`** | **16,568바이트** | 없음 | 없음 |
| `main` | **65,620바이트** | `containsMirrorHostOnlyPath` · `inspectMirrorHostOnlyPath` · `isMirrorHostOnlyChild` | — |

즉 **12월 31일 밤에 나온 두 릴리스 어디에도 이 두 CVE의 수정은 들어 있지 않습니다.** 참고로 `v2026.12.25` 태그와 `main`을 compare API로 비교하면 **`diverged`**(main이 3,334커밋 앞서고, 태그 쪽이 951커밋 main에 없음) 상태입니다. **릴리스 태그 계보와 main이 갈라져 있어, main에 병합된 수정이 릴리스로 자동 반영되지 않는다**는 점이 이번에도 그대로 확인됐습니다.

[12월 31일 글](/2026/12/31/openclaw-cve-2026-161555-openshell-sandbox-escape-20261231/)의 대응 세 줄(미러에 `.git`·자격증명을 두지 않기, 호스트 자동 Git 단계의 훅 경로 분리, 커스텀 샌드박스 백엔드의 경계 위임 규약 확인)은 **여전히 유효**합니다.

---

## 7. 지금 확인할 것

1. **내 버전과 채널** — `openclaw --version`, `npm view openclaw dist-tags`로 `latest`(2026.12.25)와 `extended-stable`(2026.11.36)을 구분합니다.
2. **직접 작성한 플러그인·스크립트의 동기 SDK 사용** — `openclaw/plugin-sdk/cron-store-runtime`의 `resolveCronStorePath`처럼 `...Async` 짝이 있는 심볼을 찾습니다. 제거는 **1월 첫 안정판**입니다.
3. **자동화 편집 권한** — 12.25부터 **소유자·관리자만** 자동화를 고칩니다(#232117). 일반 멤버가 자동화를 손대던 워크플로가 있다면 권한을 조정합니다.
4. **스케줄 실행의 도구 권한** — 예약 실행이 소유자의 현재 도구·앱 한도를 따릅니다(#234966). 자동화가 갑자기 도구를 못 쓰면 소유자 권한을 먼저 봅니다.
5. **슬립·재시작 이후의 중복 실행** — 반복 작업이 재시작 후 웹훅을 다시 쏘지 않는지(#235441) 로그로 확인합니다.
6. **샌드박스 경계** — CVE 수정은 아직 릴리스에 없습니다. 미러 대상에 `.git`·토큰·SSH 키를 두지 않습니다.
7. **게이트웨이 종료 코드** — 설정 오류로 멈춘 경우 **종료 코드 78**(#235391). 자동 재시작 정책이 이 코드를 어떻게 다루는지 확인합니다.

```bash
openclaw --version
npm view openclaw dist-tags
# 체크아웃 기준: 마이그레이션 막는 항목 확인
pnpm plugins:boundary-report
```

---

## 8. 타임라인 (KST)

| 시각 | 사건 |
|:---|:---|
| 12월 31일 13:12 | `v2026.12.24` GitHub 게시 (04:12 UTC) |
| 12월 31일 21:31 | npm `openclaw@2026.12.25` 배포 (12:31 UTC) |
| **12월 31일 21:40** | **GitHub `v2026.12.25` 안정판 게시 (12:40 UTC)** |
| **12월 31일 24:00** | **동기 SDK API 최종 호환일 종료** (문서 기준) |
| **1월 1일 07:33** | **`v2026.11.36` 확장 안정판(LTS, gateway-only) 게시 (12-31 22:33 UTC)** |
| 1월 1일 10:00 | `npm view openclaw dist-tags` → `latest 2026.12.25`, `extended-stable 2026.11.36` 확인 |

---

## 9. 정리 — 1월 첫 안정판을 "올리기 전에" 볼 것

이번 두 릴리스는 화려한 기능보다 **권한과 내구성**을 다듬은 편입니다. 다만 그 조용한 변경 중에 **자동화 편집 권한 축소**와 **SDK 동기 API 제거 예고**가 들어 있고, 후자는 **1월 첫 안정판**에서 실제로 실행됩니다.

세 줄로 줄이면 이렇습니다.

1. **직접 만든 플러그인·스크립트가 동기 SDK를 쓰는지**를 먼저 셉니다. 크론 저장소 경로처럼 `...Async`가 짝으로 있는 심볼이 표적입니다.
2. 12.25로 올리면 **자동화 편집 권한(소유자·관리자)** 과 **스케줄 실행의 도구 한도 상속**을 전제로 워크플로를 다시 봅니다.
3. **CVE-2026-161555·161554 수정은 아직 릴리스에 없습니다.** 1월 안정판을 기다리는 동안 미러에 자격증명을 두지 않는 상태를 유지합니다.

급하지 않다면 **LTS 라인(11.36)** 에 머무르며 1월 첫 안정판의 노트에서 `Upcoming deprecations`가 실제로 제거로 바뀌는지 확인하는 순서가 가장 값싼 대응입니다. 기능을 빨리 쓰는 쪽이 좋다면, 올리기 전에 `pnpm plugins:boundary-report` 한 번만 돌려 보면 됩니다.

---

**참고 출처**
- GitHub Releases, openclaw `v2026.12.25` (2026-12-31 12:40 UTC 게시) — 노트 구성: 하이라이트 7 / 변경 5 / 수정 60 / `Upcoming deprecations` 52 / 기여 기록 170
- GitHub Compare API, `v2026.12.24...v2026.12.25` — 189커밋
- GitHub Releases, openclaw `v2026.11.36` (2026-12-31 22:33 UTC 게시, gateway-only `extended-stable`), 릴리스 SHA `e90590a62a9844aa31c61d4c8d821f4d7256743a`
- `CHANGELOG/2026.12.25.md` — `removeAfter: 2026-12-31` 51건, `removeAfter: 2027-01-02` 1건(`agent-list-runtime-projection`)
- OpenClaw 문서, Plugin SDK migration — Removal timeline (docs.openclaw.ai/plugins/sdk-migration/removal-timeline): `2026-12-31` 최종 호환일 / First January 2027 stable release 제거, "without an SDK major version"
- npm 레지스트리 — `latest 2026.12.25`, `extended-stable 2026.11.36`, `beta 2026.12.24-beta.3`, 주간 다운로드 1,196,131회(2026-12-24~12-30)
- `extensions/openshell/src/fs-bridge.ts` — 태그 `v2026.12.25` 15,962바이트 / `v2026.11.36` 16,568바이트 / `main` 65,620바이트(`containsMirrorHostOnlyPath`·`inspectMirrorHostOnlyPath`·`isMirrorHostOnlyChild` 포함)
- GitHub Compare API, `v2026.12.25...main` — `diverged`, main 3,334커밋 앞 / 태그 951커밋 뒤
- 이미지: GitHub Releases·Compare, docs.openclaw.ai 화면 캡처 — 2027-01-01 수집
