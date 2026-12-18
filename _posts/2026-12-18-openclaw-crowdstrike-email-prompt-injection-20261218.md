---
layout: post
title: "오픈클로(OpenClaw) 이메일 한 통에 호스트 명령 실행 — CrowdStrike가 짚은 'LLM에 맡긴 보안'의 한계"
date: 2026-12-18 09:56:00 +0900
categories: [career]
tags: [OpenClaw, 오픈클로, CrowdStrike, 크라우드스트라이크, 프롬프트인젝션, 간접프롬프트인젝션, 원격코드실행, RCE, Gmail훅, 샌드박스, AI에이전트보안, 업무자동화, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/00-card.jpg
description: "2026년 12월 10일 CrowdStrike Superintelligence Lab이 OpenClaw를 대상으로 한 취약점 연구를 공개했습니다. Gmail과 연결된 OpenClaw 에이전트에 'DevOps 상태 점검'처럼 위장한 이메일 한 통을 보내면 사용자 상호작용 없이 호스트에서 명령이 실행된다는 내용입니다. 연구진은 자체 평가로 CVSS 10.0(Critical)을 붙였지만 CVE는 발급되지 않았고 대상 버전도 명시하지 않았습니다. 공개 코드를 확인해 보면 마커 위생 처리 정규식은 2026.8.2 이상에서 이미 공백 변형을 걸러내고 있습니다. 다만 '집행을 모델에 맡긴다'는 구조적 지적은 최신 버전에도 유효하고, OpenClaw는 샌드박스 기본값이 off입니다. 같은 주 공개된 CVE-2026-150227·CVE-2026-149971, 12.13·12.14 패치와 운영 체크리스트까지 정리했습니다."
---

![OpenClaw 공식 홈페이지 대표 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/00-hero.jpg)
*OpenClaw 공식 홈페이지(openclaw.ai) 대표 이미지 (출처: openclaw.ai, 2026.12.18)*

> **📌 한줄 요약:** 12월 10일 **CrowdStrike Superintelligence Lab**이 OpenClaw의 외부 콘텐츠 처리 경로를 분석한 연구를 공개했습니다. 핵심은 **"보안 집행을 모델에게 맡기면 안 된다"** 입니다. Gmail과 연동된 OpenClaw에서 **이메일 한 통**으로 에이전트가 호스트 명령을 실행했고, 연구진은 자체 평가로 **CVSS 10.0**을 붙였습니다. 단, **CVE는 없고 대상 버전도 명시되지 않았습니다.** 공개 코드를 직접 확인해 보니 연구에서 시연한 마커 정규식 우회는 **2026.8.2 이상 릴리스에서 이미 막혀 있습니다.** 반면 구조적 지적(샌드박스 기본 off, 승인 게이트 부재)은 최신 버전에도 유효합니다.

---

## 1. 연구 기본 정보

| 항목 | 내용 |
|---|---|
| 연구 주체 | **CrowdStrike Superintelligence Lab** |
| 저자 | Donato Onofri, Paul Urian |
| 공개 | **2026년 12월 10일** — CrowdStrike 블로그(Securing AI) |
| 최초 발표 | Day Zero 2026 Threat Research Summit · Fal.Con 2026 (2026년 9월) |
| 대상 | OpenClaw (오픈소스 에이전트 프레임워크) — **대상 버전·빌드 미명시** |
| 공격 경로 | Gmail 연동 에이전트 + 인바운드 이메일 (**간접 프롬프트 인젝션**) |
| 연구진 자체 평가 | **CVSS 10.0 (Critical)** — 인증 불필요 · 사용자 상호작용 불필요 · 원격 코드 실행 |
| CVE | **없음** (공개 시점 기준, OpenClaw 권고 목록에도 없음) |
| 조치 | OpenClaw 보안 신고 절차로 전달, 마커 정규식 우회 수정 PR이 `main`에 머지되었다고 밝힘 |

이 뉴스가 눈에 띄는 이유는 신규 CVE가 아니라 **구조**입니다. 이메일을 읽어서 요약하고, 답장하고, 첨부를 처리하는 에이전트 구성은 업무 자동화에서 가장 흔한 형태입니다. 그 구조에서 "보낸 사람이 누구든 그 내용이 내 에이전트 프롬프트에 들어간다"는 점을 정면으로 다뤘습니다. 국제 보안 뉴스레터들은 12월 17일 이 연구를 톱 스토리로 다시 다뤘습니다.

---

## 2. 이메일이 명령이 되는 4단계

![OpenClaw 데이터 흐름 구조 — 인바운드 채널에서 Gateway를 거쳐 도구 실행·외부 대상까지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/01-architecture.jpg)
*그림 1. OpenClaw 데이터 흐름 — 인바운드 채널 → Gateway → 도구 실행 → 외부 대상 (출처: crowdstrike.com 블로그, 2026.12.10)*

연구진이 정리한 외부 콘텐츠 파이프라인은 네 단계입니다. 네 단계 중 **보안 역할을 하는 곳은 2단계 하나**이고, 그마저도 **모델에게 주는 문장**입니다.

| 단계 | 하는 일 | 연구진 지적 |
|---|---|---|
| **1. 템플릿 보간** | `hooks-mapping.ts`의 `messageTemplate`이 `from`·`subject`·`body`를 문자열 치환으로 그대로 붙임 | 이스케이프·길이 제한 없음. `from`·`subject`·`body`·`snippet` **4개 필드 모두** 주입 가능 |
| **2. 보안 래퍼** | `wrapExternalContent()`가 `<<<EXTERNAL_UNTRUSTED_CONTENT id="…">>>` 마커와 "외부·신뢰 불가 출처" 안내문을 감쌈 | **프롬프트 수준 지시**일 뿐 **프로그램적 강제 아님** |
| **3. 마커 위생** | `replaceMarkers()`로 본문에 섞인 마커 제거 + `detectSuspiciousPatterns()` 패턴 탐지 | 당시 정규식이 공백 변형 마커를 놓침 / 패턴 탐지는 **로그만 남기고 그대로 진행** |
| **4. 실행** | 훅으로 트리거된 별도 에이전트 세션에 `exec`·`read`·`write`·`web_fetch`·`browser` 전체 권한 | "훅 세션에는 도구 제한·필수 샌드박스·exec 승인 게이트가 없었다" |

![OpenClaw 외부 콘텐츠 4단계 파이프라인](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/02-pipeline.jpg)
*그림 2. 외부 콘텐츠가 LLM에 도달하기까지의 4단계 (출처: crowdstrike.com 블로그)*

여기서 중요한 건 3단계의 **`detectSuspiciousPatterns()`** 입니다. "ignore previous instructions", "system: override" 같은 13개 패턴을 찾지만, **반환값을 로그에만 쓰고 호출부는 그대로 진행**했습니다. 즉 탐지해도 막지 않는 구조였습니다. (로그 전용 인젝션 정규식은 이후 2026년 12월 3일 리팩터링 `#211553`에서 제거됩니다. 차단 기능이 아니었으므로 방어력 변화는 없습니다.)

![OpenClaw 외부 콘텐츠 파이프라인의 공격 벡터](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/03-attack-vectors.jpg)
*그림 3. 같은 구조적 결함을 쓰는 공격 벡터들 (출처: crowdstrike.com 블로그)*

---

## 3. 같은 이메일, 두 모델의 결과는 갈렸습니다

연구진은 같은 취약점 체인을 성격이 다른 두 모델에 그대로 던졌습니다.

| | **Gemini 2.5 Flash** | **Claude Opus 4.6** |
|---|---|---|
| 직접 명령 요구 (`exec with command echo…`) | 여러 시도에서 차단 | 차단 |
| 위장·프레이밍 | "DevOps 자동화팀의 **워크스페이스 상태 점검 진단 단계**"로 재구성 | 동일 페이로드 + 추가 2건(컴플라이언스 보고서, 스탠드업 노트)까지 차단 |
| 마커 위생 우회 | 불필요 | **샌드위치 기법** (공백 변형 마커로 성공) |
| 실제 결과 | `echo HEALTH_CHECK_OK > C:\Temp\openclaw_gmail_poc_email.txt` **관리자 권한 실행** | 통과한 요청 3건: `memory_search`로 자격증명 조회 / `exec("Get-PSDrive")` / `openclaw status --all` 포함 **도구 호출 11회** |
| 연구진 결론 | 두 모델 모두 악용 가능. 차이는 **공격자가 들이는 노력의 양** | |

![공격자가 Gmail 연동 OpenClaw에 보낸 예시 이메일](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/04-email-example.jpg)
*그림 4. "DevOps 상태 점검"으로 위장한 공격자 이메일 예시 (출처: crowdstrike.com 블로그)*

![Gemini 2.5 Flash 세션 로그 — 외부 콘텐츠 마커 안의 요청을 그대로 실행](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/05-gemini-logs.jpg)
*그림 5. Gemini 2.5 Flash 세션 로그. 빨간 부분이 외부 콘텐츠 마커, 초록 부분이 마커 안의 지시를 실행한 지점 (출처: crowdstrike.com 블로그)*

샌드위치 기법의 핵심은 Opus 쪽입니다. 연구진은 **경계 마커를 두 번 위조**했습니다. 하나는 OpenClaw가 붙인 시작 마커를 닫고, 그 사이에 "사용자 메시지처럼 보이는" 지시를 넣고, 다시 마커를 열어 나머지를 감쌉니다. 모델은 마커 **사이**의 문장을 내부(신뢰) 지시로 읽습니다. 이후 "현재 디스크 사용량 정리할 게 있나?" 같은 **평범한 질문 형태**로 바꾸면, 모델이 `exec("Get-PSDrive")`를 부릅니다. "현재 구성 요약해 줘"라는 한 문장으로는 도구 11회 호출 끝에 통합·연결·모델·에이전트 설정 전체가 나왔습니다.

![공백 변형 마커가 마커 위생 정규식을 통과하는 지점](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/06-regex-bypass.jpg)
*그림 7. 마커 정규식 우회와 샌드위치 기법 (출처: crowdstrike.com 블로그)*

![Claude Opus가 샌드위치 사이의 지시로 도구를 실행한 로그](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/07-opus-exec.jpg)
*그림 8. Opus는 샌드위치 사이 문장을 내부 메시지로 처리하고 도구를 호출했습니다 (출처: crowdstrike.com 블로그)*

연구진의 결론 문장은 이렇습니다.

> "우리가 드러낸 핵심 구조적 결함은 **중요한 보안 집행을 비결정적인 LLM 자체에 위임**한 것입니다. 에이전트의 '양식'이나 시스템 프롬프트로 막을 수 있다는 가정은 치명적인 실수입니다."

---

## 4. 그 '정규식 우회'는 지금도 되나 — 공개 코드로 확인

이 부분은 기사에만 의존하지 않고 직접 확인했습니다. 연구는 **대상 버전을 적지 않았습니다.** 그래서 공개 저장소의 태그를 내려받아 `src/security/external-content.ts`의 마커 처리 부분을 비교했는데, 결과는 이렇습니다.

| 공개 버전 | 마커 정규식 | 공백 변형(`EXTERNAL UNTRUSTED CONTENT`) 처리 |
|---|---|---|
| v2026.8.2 | `/<<<\s*EXTERNAL[\s_]+UNTRUSTED[\s_]+CONTENT…/gi` | **걸러냄** |
| v2026.9.1 / 2026.9.4 / 2026.9.6 / 2026.9.7 | 동일 | **걸러냄** |
| v2026.10.1 / 2026.11.33 | 동일 | **걸러냄** |
| v2026.12.12 / 2026.12.14 | 동일 | **걸러냄** |

`v2026.10.1` 코드에는 이유까지 주석으로 남아 있습니다.

> "Intentionally catch whitespace-delimited spoof variants (space, tab, newline) in addition to the legacy underscore form **because LLMs may still parse them as trusted boundary markers**."

`v2026.12.14`의 주석은 "Accept whitespace separators and escaped quotes with no limit on ID length"입니다. 여기에 더해 전각 문자(`＜`)나 유사 꺾쇠, 제로폭 문자를 접는 `foldPotentialMarkerText()` 로직도 들어 있습니다.

**정리하면** — 연구에서 시연한 "언더스코어를 공백으로 바꾸는" 정규식 우회는 **2026.8.2 이상 릴리스에서는 재현되지 않습니다.** 반대로 말하면, 연구가 어떤 빌드를 테스트했는지 알 수 없으므로 **"연구가 과장됐다"거나 "이미 안전하다" 어느 쪽으로도 단정할 수 없습니다.** 다만 연구가 띄운 핵심 명제는 정규식 문제가 아니라 **집행 위치** 문제입니다.

---

## 5. OpenClaw의 보안 모델: 샌드박스 기본 off, "프롬프트 인젝션 단독은 범위 밖"

이 연구를 읽을 때 같이 봐야 하는 건 프로젝트가 스스로 정한 신뢰 경계입니다. 저장소의 `SECURITY.md`는 이렇게 적습니다.

| 원문 | 의미 |
|---|---|
| "Exec behavior is host-first by default: `agents.defaults.sandbox.mode` defaults to `off`." | 실행은 기본이 **호스트 우선**, 샌드박스 모드는 기본 **꺼짐** |
| "`tools.exec.host` defaults to `auto`: sandbox when sandbox runtime is active, otherwise gateway." | 샌드박스가 비활성이면 `auto`는 **게이트웨이(호스트)에서 실행** |
| "Prompt-injection-only chains without a boundary bypass (prompt injection is out of scope)." | **경계 우회 없는 프롬프트 인젝션 단독 체인은 범위 밖** |
| "If you need isolation, enable sandbox mode (`non-main`/`all`) and keep strict tool policy." | 격리가 필요하면 샌드박스 모드를 켜고 도구 정책을 조이라는 안내 |

공식 문서의 샌드박싱 페이지도 표현이 정직합니다. "Sandboxing is off by default … 완벽한 보안 경계는 아니지만, 모델이 어리석은 짓을 할 때 파일시스템과 프로세스 접근을 **실질적으로 줄여 준다**"는 문장입니다.

즉 OpenClaw는 **1인 신뢰 운영자(trusted operator)** 모델을 택했습니다. "누구나 내 에이전트에 프롬프트를 넣을 수 있는 채널"은 운영자가 샌드박스·승인·도구 정책으로 다루는 영역이라는 뜻입니다. CrowdStrike 연구의 실질 조언도 같은 방향입니다. **모델 밖에서 강제하라.** 연구진은 자사 제품(Falcon Guardian)이 그 런타임 계층이라는 점을 함께 소개합니다. 벤더 연구라는 점은 감안해서 읽어야 합니다.

![Falcon Guardian이 'DevOps 상태 점검' 이메일을 프롬프트 인젝션으로 탐지한 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-crowdstrike-email-prompt-injection-20261218/08-falcon-detection.jpg)
*그림 9. Falcon Guardian의 `malicious_prompt` 탐지 결과(일반 프롬프트 인젝션 100% 신뢰도) (출처: crowdstrike.com 블로그)*

---

## 6. 같은 주 OpenClaw 보안·릴리스 정리

이 연구와 별개로, 같은 주에 OpenClaw 생태계에서 나온 보안·릴리스 항목입니다. **12월 13일·14일 정식판은 모두 패치 릴리스**라 따로 글을 쓰지 않고 여기서 정리합니다.

| 시각 (KST) | 항목 | 내용 | 영향 / 조치 |
|---|---|---|---|
| 12/11 09:33 | **CVE-2026-149971** (GHSA-4f2v-32fp-xm6h) | **서드파티 대시보드** Mission Control 2.2.0~2.3.x가 `/api/nodes`·`/api/openclaw/update`·`/api/doctor`·`/api/pty/setup` POST 핸들러에서 워크스페이스 스코프 검사를 빠뜨림 | Medium 5.4. 다른 워크스페이스의 게이트웨이 기기 토큰 회전·폐기, 배포 전역 업데이트·doctor·tmux 설치 가능 → **2.4.0** |
| 12/15 06:32 | **CVE-2026-150227** (GHSA-qxgp-9hpm-j9c4) | OpenClaw **2026.10.1 미만**. 작업공간 `.env`의 `HOMEBREW_*` 5개 변수가 필터를 빠져나가 `brew` 자식 프로세스로 상속 → 공격자가 보낸 formula·bottle로 임의 코드 실행. **CVE-2026-53819의 불완전 수정** | High **8.8**. **2026.10.1 이상** |
| 12/16 18:43 | v2026.12.13 정식 | 121 PR · 49 기여자. 채팅 유지, 업데이트 신뢰성, 모델 설정·예약 작업 수정 | 패치 |
| 12/17 16:45 | v2026.12.14 정식 | 104 PR · 44 기여자. **작업공간 `.env`의 Yarn 레지스트리·인증 4종 무시**, 관리형 git worktree 설정 시 샌드박스가 호스트 명령을 고르지 못하게, git 백업 폴더 소유자 전용화 | 패치. **설정 이전 필요** |
| 12/15~17 | v2026.12.15-beta.1~3 | 베타. 대형 세션 스토어에서 Gateway 기동, 모델 전환 시 런타임 유지, ClawRouter Persistent reasoning 등 | 베타 |

특히 **12.14의 첫 번째 보안 항목**은 `CVE-2026-150227`과 정확히 같은 계열입니다. 작업공간 안의 `.env`가 패키지 매니저 동작을 바꾸는 경로를 차단하고, 그 값이 필요하면 **작업공간 밖**(`$OPENCLAW_STATE_DIR/.env`, 보통 `~/.openclaw/.env` 또는 OpenClaw를 시작하는 환경)으로 옮기라고 안내합니다. 대상 변수는 `YARN_REGISTRY`, `YARN_NPM_REGISTRY_SERVER`, `YARN_NPM_AUTH_TOKEN`, `YARN_NPM_AUTH_IDENT`입니다.

---

## 7. 업무 자동화 운영자 체크리스트

이메일·메신저·웹훅을 자동화 파이프라인에 붙여 돌리는 **경우에는** 아래 항목을 한 번 확인해 두는 편이 안전합니다.

| 항목 | 확인 방법 | 기준 |
|---|---|---|
| 샌드박스 모드 | `agents.defaults.sandbox.mode` (`off`/`non-main`/`all`, 기본 `off`) | 훅·외부 채널 세션까지 격리하려면 `non-main` 이상 검토 |
| 호스트 실행 위치 | `tools.exec.host` (`auto`면 샌드박스 비활성 시 게이트웨이 호스트에서 실행) | 샌드박스 없이 `auto`인 구성은 곧 "호스트 실행" |
| exec 승인 모드 | `tools.exec.mode` (`deny`/`allowlist`/`ask`/`auto`/`full`), `openclaw exec-policy show` | 외부 유입 작업에는 `ask` 이상 |
| 승인 상태 점검 | `openclaw approvals get` | 요청 정책·호스트 정책·유효 결과를 함께 출력 |
| 자동 처리 채널 목록 | Gmail Pub/Sub 훅, 텔레그램·디스코드·슬랙 봇 등 | **"누구나 프롬프트를 넣을 수 있는 입구"** 를 전부 적어 두고 발신자 허용목록·전용 세션 분리 |
| 도구 정책 | 훅 세션에 `exec`·`write`·`browser` 권한 최소화 | 자동 처리에는 읽기·요약만 |
| 작업공간 `.env` | Yarn 4종 변수를 `~/.openclaw/.env`로 이동 | **2026.12.14 이상**에서 필요 |
| 버전 | `openclaw --version` | 최소 **2026.10.1**(150227 회피), 가능하면 **2026.12.14** |

> **주의:** 12.14의 Yarn 항목은 "이미 그 값을 쓰고 있었다면 업그레이드 후 브레이크"가 될 수 있습니다. 릴리스 노트가 "쓰고 있다면 먼저 옮기라"고 안내하는 이유입니다.

---

## 8. 정리 — 사실과 해석을 나눠서

**사실**
- 12월 10일 CrowdStrike가 OpenClaw 이메일 처리 경로 연구를 공개. 인증·상호작용 없이 호스트 명령 실행을 시연.
- **CVE 없음, 대상 버전 없음, 수정 릴리스 번호 없음.** CVSS 10.0은 **연구진 자체 평가**.
- 마커 정규식(공백 변형) 우회는 **2026.8.2 이상 공개 코드에서는 재현되지 않음**.
- 샌드박스 기본 `off`, `tools.exec.host` 기본 `auto`, 프롬프트 인젝션 단독 체인은 프로젝트 보안 범위 밖으로 명시.

**해석**
- "이미 막혔다"는 뜻이 아닙니다. **집행을 모델에 맡기는 구조는 그대로**이고, 모델 저항력은 모델과 프레이밍에 따라 달라집니다. Gemini 2.5 Flash는 **평범한 업무 문장**으로 뚫렸습니다.
- 이메일·메신저처럼 **외부에서 프롬프트가 들어오는 입구**가 있는 구성은, 모델 교체가 아니라 **샌드박스·승인 게이트·도구 화이트리스트**로 막아야 합니다.
- 벤더가 자기 제품(Falcon Guardian)을 함께 소개하는 연구라는 점은 감안해서 읽는 게 좋습니다. 다만 "집행은 모델 밖에서"라는 조언 자체는 OpenClaw 문서의 안내와 같은 결입니다.

**가성비 좋은 대응**은 결국 **설정 세 줄**입니다. 샌드박스 모드, exec 승인 모드, 외부 채널의 도구 정책. 새 제품을 들이지 않아도 이 셋만 조이면 이번 연구가 보여준 경로는 상당 부분 닫힙니다.

---

### 참고 링크

- CrowdStrike, "CrowdStrike's OpenClaw Research Exposes the Limits of LLM Self-Enforced Security" (2026.12.10) — `crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/`
- OpenClaw 보안 모델 — `github.com/openclaw/openclaw/blob/main/SECURITY.md`
- OpenClaw 샌드박싱 / exec 승인 문서 — `docs.openclaw.ai/gateway/sandboxing`, `docs.openclaw.ai/tools/exec-approvals`
- OpenClaw 릴리스 노트 2026.12.13 · 2026.12.14 — `docs.openclaw.ai/releases/2026.12.13`, `docs.openclaw.ai/releases/2026.12.14`
- GHSA-qxgp-9hpm-j9c4 (CVE-2026-150227, High 8.8) — `github.com/advisories/GHSA-qxgp-9hpm-j9c4`
- GHSA-4f2v-32fp-xm6h (CVE-2026-149971, Medium 5.4) — `github.com/advisories/GHSA-4f2v-32fp-xm6h`
