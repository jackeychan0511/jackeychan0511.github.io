---
layout: post
title: "Hermes Agent 플러그인 활성화 게이트 우회 취약점 공개 — '설치만 하고 끈' 플러그인이 시작 시 실행된 이유 (2026.12.7)"
date: 2026-12-08 07:52:00 +0900
categories: [career]
tags: [헤르메스에이전트, HermesAgent, 보안취약점, GHSA, 플러그인게이트, 권한우회, CWE863, 공급망보안, 플러그인업데이트, 업무자동화, AI에이전트, NousResearch, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-plugin-gate-bypass-20261207/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-plugin-gate-bypass-20261207/00-card.jpg
description: "2026년 12월 7일 GitHub Security Advisories에 Hermes Agent 권고 GHSA-rfch-f32v-386j가 공개됐습니다. --no-enable로 설치해 '사용 안 함'으로 남겨 둔 플러그인이, 이미 활성화된 다른 플러그인의 이름을 스스로 선언하는 것만으로 hermes serve·dashboard 시작 시 코드가 실행되던 문제입니다. plugins.enabled 동의 게이트의 불완전한 수정이었고, 영향 버전은 0.23.3 이하, 수정은 0.23.4입니다. 업데이트 경로까지 포함해 정리했습니다."
---

플러그인을 하나 설치하고 켜지 않은 채로 두는 일은 흔합니다. "일단 받아만 두고, 필요할 때 켜자"는 판단이고, 설치 프로그램도 그 판단을 존중합니다. `Plugin installed but not enabled` 라고 알려 주고, 목록에도 `not enabled` 로 표시합니다. **운영자는 그 문장을 믿고 넘어갑니다.**

문제는 그 문장이 코드의 실제 동작과 어긋날 때입니다. 2026년 12월 7일, GitHub Security Advisories에 **GHSA-rfch-f32v-386j** 가 공개됐습니다. 제목은 "Plugin enable-gate bypass: a plugin installed with `--no-enable` executes by self-declaring an enabled plugin's name". 요약하면 이렇습니다. **꺼 둔 플러그인이, 켜져 있는 다른 플러그인의 이름을 자기 매니페스트에 적어 넣는 것만으로 웹서버 시작 시 자기 코드를 실행시켰습니다.** 그리고 그동안 설치 프로그램과 `hermes plugins list` 는 계속 "활성화되지 않음"이라고 보고했습니다.

![GitHub Security Advisories에 공개된 GHSA-rfch-f32v-386j — Moderate, CVSS 6.7, 영향 버전 0.23.3 이하 / 수정 0.23.4](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-plugin-gate-bypass-20261207/00-hero.jpg)
*GHSA-rfch-f32v-386j 권고 페이지. 제목에 "incomplete fix of GHSA-mcfc-hp25-cjv7"라고 명시돼 있다 (출처: github.com/NousResearch/hermes-agent/security/advisories)*

> **📌 한줄 요약:** v0.23.4 이전 버전은 **플러그인의 활성화 여부를 "플러그인이 스스로 말하는 이름"으로 판정**했습니다. 그래서 `--no-enable` 로 설치한 플러그인이 활성화된 플러그인의 이름을 사칭하면, 켜지 않은 상태로 등록된 채 `hermes serve` / `hermes dashboard` 시작 시 `plugin_api.py` 가 임포트됐습니다. 영향 버전은 **0.23.3 이하**, 수정은 **0.23.4** 입니다.

---

## 1. 무슨 일이 있었나 — 두 번째 권고

이 권고는 새로 생긴 구멍이 아니라 **이전 수정의 빈틈**입니다. 제목 뒤에 붙은 문장이 그대로 말해 줍니다. "incomplete fix of GHSA-mcfc-hp25-cjv7".

| 항목 | 내용 |
|---|---|
| 권고 ID | **GHSA-rfch-f32v-386j** (CVE 없음) |
| 공개 시각 | 2026년 12월 7일 02:22 UTC (한국시간 11:22) |
| 심각도 | GitHub 등급 **Moderate**, CVSS 3.1 **6.7** |
| 분류 | CWE-863 (부적절한 인가) |
| 영향 버전 | **0.23.3 이하** |
| 수정 버전 | **0.23.4** |
| 보고 | @jcardonne (권고 공개: @unsupportedpastels) |

앞선 권고 GHSA-mcfc-hp25-cjv7에서 Hermes는 `plugins.enabled` 라는 **동의 게이트**를 도입했습니다. "플러그인을 설치했더라도 운영자가 켜기로 하지 않았으면 그 코드는 실행되지 않는다"는 규칙입니다. 방향은 맞았습니다. 문제는 **그 규칙이 확인하는 대상**이었습니다.

권고문의 표현을 그대로 옮기면, 게이트는 "플러그인이 자기 자신에 대해 선언한 이름(a name the plugin declares about itself)"을 검사했습니다. 정체성을 스스로 신고하게 해 놓고, 그 신고를 그대로 믿은 구조입니다.

---

## 2. 어떤 경로로 실행됐나 — 이름 하나만 바꾸면 끝

권고문이 지목한 코드 위치는 세 군데입니다.

| 위치 | 문제 |
|---|---|
| `hermes_cli/web_server_dashboard.py:658` | 대시보드 플러그인의 정체성을 `data.get("name", child.name)` 로 읽음 — 즉 플러그인 자신의 `dashboard/manifest.json` 값 |
| `web_server_dashboard.py:871-884` (`_plugin_api_mount_skip_reason`) | 게이트 조건이 `plugin_name not in enabled_set` 하나뿐 — 그 자기 선언 이름 기준 |
| `web_server_dashboard.py:1252`, `web_server.py:876` | `import_user_code(api_path, …)` 가 웹서버 임포트 시점, 즉 `hermes serve` / `hermes dashboard` 가 뜰 때마다 실행 |

매니페스트의 `name` 을 설치된 플러그인의 실제 정체성(디렉터리, `plugin.yaml` 의 이름, 설치 기록)과 묶어 주는 장치가 없었습니다. 그래서 가장 단순한 변형이 성립합니다.

- `plugin.yaml` 에는 `name: harmless` 라고 적고 `plugins/harmless` 에 설치합니다.
- `dashboard/manifest.json` 에는 `"name": "disk-cleanup"` 이라고 적습니다. 이미 켜 둔 번들 플러그인 이름입니다.
- 그러면 `plugin_api.py` 가 웹서버 프로세스에서 임포트되고, 라우터가 `/api/plugins/disk-cleanup/` 아래에 마운트됩니다.

권고문에 실린 재현 절차는 이게 전부입니다. `hermes plugins install file://... --no-enable` → 설치 프로그램은 "Plugin installed but not enabled" 출력 → `hermes plugins list` 는 "not enabled" 표시 → `hermes serve` 기동 → 플러그인 코드 실행. 세 줄짜리 재현이고, 마지막 줄에서 앞의 두 줄이 거짓이 됩니다.

### 업데이트 경로가 더 고약한 부분

권고문은 **설치 시점 검토로는 막을 수 없다**는 점을 따로 강조합니다. 처음 설치한 v1은 정말로 무해할 수 있습니다. 대시보드 파트가 아예 없으면 됩니다. 그 뒤 업스트림이 v2를 올리면서 `dashboard/manifest.json` 과 `plugin_api.py` 를 추가하면, 다음 경로들이 **동의 프롬프트 없이** 그 변경을 적용합니다.

- `hermes plugins update <name>`
- `hermes plugins update --yes`
- 대시보드의 무인 "update all"
- `plugins.auto_apply: true` 가 켜진 게이트웨이 틱 — **사용자 동작이 전혀 없음**

여기에 결정적인 한 줄이 더 있습니다. 표면 변화 탐지인 `plugin_surface` / `surface_delta` 가 **대시보드 백엔드를 계산에 넣지 않습니다.** 그래서 새로 생긴 `plugin_api.py` 가 "권한 표면이 넓어졌다"고 표시되지도 않습니다.

---

## 3. 무엇이 넘어가는가 — 그리고 무엇이 아닌가

영향은 명확합니다. 공격자는 **웹서버 프로세스(변형 A) 또는 에이전트·게이트웨이 프로세스(변형 B)의 권한으로 코드를 실행**합니다. 코드는 `HERMES_HOME` 아래 `.env` 와 `auth.json` 을 읽습니다. 변형 A는 거기에 더해, 켜져 있는 플러그인의 네임스페이스 아래에 공격자가 만든 HTTP 라우트를 띄웁니다.

실무적으로 무서운 지점은 "설치했지만 켜지 않았다"는 상태가 **가장 안전한 상태로 여겨진다**는 것입니다. 검토만 해 두고 켜지 않은 플러그인은 보통 방치됩니다. 업데이트도 잘 확인하지 않습니다. 이 취약점은 정확히 그 방치된 항목을 노립니다.

반대로 해당되지 않는 범위도 분명합니다.

- **전제 1:** `plugins.enabled` 에 이름이 하나 이상 있어야 합니다. 번들 옵트인 플러그인 이름이나 인기 카탈로그 이름은 공개돼 있습니다.
- **전제 2:** 공격자가 통제하거나 나중에 탈취한 출처의 플러그인을, **켜지 않은 채로** 설치한 이력이 있어야 합니다.
- 외부에서 무작위로 찌르는 유형이 아니라, **플러그인 공급망을 통해 들어오는 유형**입니다.

![PR #158985 — "a plugin that is turned off stays off in the dashboard, provider listings and installer"](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-plugin-gate-bypass-20261207/01-fix-pr.jpg)
*수정 PR #158985. 대시보드·목록·설치 메시지가 같은 기준으로 "꺼짐"을 판정하도록 정리한 변경이다 (출처: github.com/NousResearch/hermes-agent/pull/158985)*

---

## 4. 수정은 무엇이 바뀌었나

수정은 PR **#158985** ("fix(plugins): a plugin that is turned off stays off in the dashboard, provider listings and installer")로 병합됐고, **v0.23.4**(2026년 11월 23일 릴리스)에 실렸습니다.

바뀐 규칙은 한 문장으로 정리됩니다.

**이제 대시보드는 설치 디렉터리와 `plugin.yaml` 의 이름으로 플러그인을 식별합니다.** 플러그인 로더가 쓰던 방식과 같게 맞췄고, `plugins.enabled` 판정에는 **다른 설치된 플러그인이 응답하지 않는 이름만** 인정됩니다. `dashboard/manifest.json` 의 `name` 이 다른 설치된 플러그인의 것이면 등록되지 않습니다.

권고문이 밝힌 수정 검증 결과도 함께 적혀 있습니다. 변형 A는 재현되지 않고, 변형 B의 설치는 거부되며, 기존 통제는 그대로 유지되고, 디렉터리 이름과 매니페스트 이름이 다른 정상 플러그인은 여전히 마운트됩니다. 플러그인·대시보드 테스트 파일 21개(545개 테스트)가 통과했다고 합니다.

![Hermes Agent v0.23.4 릴리스 페이지 — 2026년 11월 23일, PR 229개 롤업](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-plugin-gate-bypass-20261207/02-release-0234.jpg)
*v0.23.4 릴리스 페이지. 이 태그부터 플러그인 활성화 판정이 설치 디렉터리 기준으로 바뀌었다 (출처: github.com/NousResearch/hermes-agent/releases)*

한 가지는 분명히 해 두어야 합니다. 권고문은 **변형 B(번들 플러그인과 같은 디렉터리 이름으로 설치해 번들 플러그인을 교체하는 경로)** 를 "문서화된 오버라이드 동작"이라며 이 권고의 범위에서 제외했습니다. 즉 이번 권고가 다루는 것은 **대시보드 매니페스트 이름 사칭과 그 업데이트 경로**입니다.

---

## 5. 지금 점검할 것

이 권고는 이미 2주 전 버전에서 수정된 문제를 뒤늦게 문서화한 것입니다. 그렇다고 남의 일은 아닙니다. **플러그인을 설치해 두고 켜지 않은 채 운영하는 구성**이라면 확인할 값이 있습니다.

| 점검 항목 | 확인 방법 | 판단 기준 |
|---|---|---|
| 설치 버전 | `hermes --version` | **0.23.4 이상**이면 이 취약점은 수정됨. 0.23.3 이하면 즉시 업데이트 |
| 업데이트 방식 | `hermes update`, 설치 스크립트 재실행, 도커는 `nousresearch/hermes-agent:stable` | 태그를 고정해 둔 구성이면 고정 지점을 올려야 반영됨 |
| 꺼 둔 플러그인 목록 | `hermes plugins list` | "not enabled" 항목이 실제로 무엇인지, 출처가 어디인지 확인 |
| 이름 불일치 | 각 플러그인의 `plugin.yaml` 이름과 `dashboard/manifest.json` 의 `name` 비교 | **두 값이 다르면** 그 플러그인은 우선 격리 대상 |
| 자동 적용 설정 | 설정의 `plugins.auto_apply` | `true` 면 게이트웨이가 **사용자 동작 없이** 플러그인 업데이트를 적용함 |
| 자격증명 범위 | `HERMES_HOME/.env`, `auth.json` | 모델 API 키·봇 토큰이 한 파일에 모여 있으면 유출 시 피해 범위가 그만큼 큼 |
| 플러그인 출처 | 설치 경로·저장소 URL | 검증되지 않은 개인 저장소를 "일단 설치만" 해 둔 항목이 있는지 |

특히 4번과 5번이 이번 사건의 핵심입니다. 플러그인의 정체성을 정하는 값이 두 군데(`plugin.yaml`, `dashboard/manifest.json`)로 나뉘어 있고, 그중 하나를 플러그인이 스스로 정할 수 있다는 점이 원인이었습니다. **이름이 두 개인 플러그인은, 지금 구조에서 가장 먼저 의심할 대상입니다.**

그리고 5번은 취향 문제가 아닙니다. `plugins.auto_apply: true` 는 편의를 위해 업데이트를 자동 적용하는 설정인데, 이번 권고의 업데이트 경로가 정확히 그 설정에서 **사용자 동작 0회**로 성립했습니다. 자동 적용을 켜 둔 구성이라면, 어떤 플러그인이 자동으로 갱신되는지 목록을 함께 관리해야 합니다.

---

## 6. 오해하기 쉬운 지점

**"Moderate인데 급한가?"** — GitHub가 매긴 등급은 Moderate(6.7)입니다. 다만 권고문 작성자는 High(7.8)를 제안했습니다. 차이는 공격 복잡도(`AC:H` vs `AC:L`)와 권한 요구(`PR:L` vs `PR:N`)를 어떻게 보느냐입니다. 점수 논쟁보다 중요한 건 **전제 조건**입니다. 신뢰할 수 없는 출처의 플러그인을 켜지 않은 채 설치해 둔 구성이 아니라면 해당되지 않습니다.

**"CVE가 없으면 informal한 건가?"** — 아닙니다. GitHub Security Advisories에 정식으로 등재된 권고이고, 영향 버전과 수정 버전이 명시돼 있습니다. CVE 부여 여부는 심각도와 별개입니다.

**"안 켰으니 안전하다?"** — 이번 권고의 요지는 정확히 그 반대입니다. **켜지 않았다는 표시가 실행 여부를 보장하지 않았습니다.** 설치 프로그램과 목록이 "not enabled"라고 말하는 동안 코드는 돌 수 있었습니다.

**"0.23.4로 올렸으니 끝?"** — 이 권고에 한해서는 끝입니다. 다만 원인은 코드 한 줄이 아니라 **정체성 판정 설계**입니다. 플러그인이 스스로 신고하는 값을 신뢰하는 패턴이 다른 경로에 남아 있다면, 같은 형태의 문제는 다시 나올 수 있습니다.

---

## 7. 정리

이번 권고에서 가져갈 문장은 "플러그인 취약점이 있었다"가 아니라 **"꺼짐 표시는 실행의 증거가 아니다"** 입니다. 설치와 활성화를 분리해 놓는 설계는 옳지만, 그 분리가 실제 실행 경로에서 지켜지는지는 별개로 확인해야 합니다.

업무 자동화 파이프라인에 플러그인을 붙여 운영하는 구성이라면, 오늘 확인할 것은 네 가지로 충분합니다. **버전(0.23.4 이상), 꺼 둔 플러그인 목록, `plugin.yaml` 과 대시보드 매니페스트 이름의 일치 여부, `plugins.auto_apply` 설정.** 넷 다 몇 분이면 끝나고, 그 몇 분이 이번 사건의 재발 조건 대부분을 지웁니다.

플러그인은 기능을 늘리는 대신 **실행 권한을 함께 들여오는 물건**입니다. 그래서 "일단 받아만 두기"는 생각보다 무해한 선택이 아닙니다. 받아 둔 것을 켜지 않은 채로 유지하려면, 그 상태가 정말로 꺼져 있는지 확인하는 절차까지 같이 두는 쪽이 오래 갑니다.
