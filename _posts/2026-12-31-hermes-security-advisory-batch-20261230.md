---
layout: post
title: "Hermes Agent 보안 권고 6건 일괄 공개 — 대시보드 `/chat?learn=` 링크 한 번으로 호스트 명령 실행(CVSS 8.8) (2026.12.30)"
date: 2026-12-31 07:57:00 +0900
categories: [career]
tags: [헤르메스에이전트, HermesAgent, 보안취약점, CVE2026153027, CVE2026154437, CVE2026162417, GHSA, CWE78, 대시보드보안, PTY, 플러그인보안, 업무자동화, AI에이전트, NousResearch, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-security-advisory-batch-20261230/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-security-advisory-batch-20261230/00-card.jpg
description: "2026년 12월 30일 UTC 자정 무렵, NousResearch/hermes-agent 저장소의 GitHub Security Advisories에 권고 6건이 한꺼번에 공개됐습니다. 가장 높은 점수는 대시보드 /chat?learn= 쿼리 파라미터가 살아 있는 PTY에 입력을 밀어 넣던 문제(CVE-2026-153027, CVSS 8.8 High)로, 외부 사이트 링크 한 번으로 호스트 명령 실행과 에이전트 턴 주입이 가능했습니다. 이어 세션 복구 --allow-partial의 셸 주입(7.0, CVE 미발급), 칸반 워커가 워크스페이스의 hermes_bootstrap.py를 먼저 import하던 문제(CVE-2026-154437, 7.0), 플러그인 로드 경계 2건(6.7·6.7), 클라우드 메타데이터 URL 필터의 NAT64/6to4 우회(CVE-2026-162417, 7.7)가 함께 공개됐습니다. 6건 모두 이미 배포된 버전에서 수정됐고, 최소 1.1.0 이상이면 전부 덮입니다."
---

대시보드를 켜 둔 채로 작업하는 환경이 많습니다. 채팅 옆에서 파일 변경을 보고, 승인 창을 누르고, 예약 작업 상태를 확인하는 흐름이라 브라우저 탭 하나는 늘 열려 있기 마련입니다. 그 탭이 **어떤 링크든 한 번 클릭하는 순간** 에이전트의 살아 있는 터미널에 입력을 밀어 넣는 통로가 될 수 있다면, 사정이 조금 달라집니다.

2026년 **12월 30일** UTC 자정 무렵(한국시간 12월 30일 오전), **NousResearch/hermes-agent** 저장소의 GitHub Security Advisories에 권고가 **여섯 건** 한꺼번에 올라왔습니다. 최고점은 **CVSS 3.1 8.8(High)** — 대시보드의 `/chat?learn=` 쿼리 파라미터 문제입니다.

![NousResearch/hermes-agent GitHub Security Advisories 목록](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-security-advisory-batch-20261230/00-hero.jpg)
*NousResearch/hermes-agent Security Advisories 목록. 12월 30일 공개분이 상단에 올라와 있습니다 (출처: github.com/NousResearch/hermes-agent/security/advisories)*

> **📌 한줄 요약:** `/chat?learn=<텍스트>` 링크로 대시보드에 들어가면, 페이지가 **800ms 뒤 살아 있는 PTY에 `"/learn " + 텍스트 + Enter` 를 그대로 타이핑**했습니다. 제어문자(Ctrl+U·DEL)로 접두어를 지우고 `!명령` 을 붙이면 **LLM도 승인 창도 거치지 않고 호스트 셸 명령**이 실행됐습니다(CVSS **8.8**). 같은 날 세션 복구 셸 주입(7.0), 칸반 워커 `hermes_bootstrap.py` 하이재킹(7.0), 플러그인 경계 2건(6.7), 메타데이터 URL 필터 우회(7.7)가 함께 공개됐고, **전부 이미 나온 버전에서 수정**됐습니다.

---

## 1. 한눈에 보기 — 12월 30일 공개분 6건

| 권고 | CVE | 점수 | 한 줄 | 영향 버전 | 수정 |
|---|---|---|---|---|---|
| GHSA-hg2m-hp4w-q3cf | **CVE-2026-153027** | **8.8 High** | 대시보드 `/chat?learn=` → 살아 있는 PTY 입력 주입, 1클릭 호스트 명령 | 0.18.0 ~ 0.23.3 | **0.23.4** |
| GHSA-2x44-5wj9-476c | (미발급) | 7.0 High | `sessions recover --allow-partial` 이 크래프트된 DB의 `.shell` 을 실행 | v2026.8.13 ~ 1.0.8 | **1.1.0** |
| GHSA-48fj-w457-wgp8 | **CVE-2026-154437** | 7.0 High | 칸반 워커가 워크스페이스의 `hermes_bootstrap.py` 를 먼저 import | ≤ 0.23.6 | **1.0.0** |
| GHSA-frvx-mmpx-494p | **CVE-2026-154436** | 6.7 Medium | `plugins.isolation: host` 인데 provider 플러그인이 자기 신고로 in-process 로드 | 0.22.6 ~ 1.0.0 | **1.0.1** |
| GHSA-wcx8-m8xm-m9hm | **CVE-2026-153029** | 6.7 Medium | 예약된 `model-providers` 이름으로 설치 거절 우회 | ≤ 0.23.3 | **0.23.4** |
| (CVE 레코드) | **CVE-2026-162417** | 7.7 High | 클라우드 메타데이터 URL 필터가 NAT64·6to4 표기를 못 알아봄 | < 1.0.1 | **1.0.1** |

공개 시각은 UTC 기준 **12월 29일 23:46 ~ 12월 30일 10:18**, 한국시간으로는 **12월 30일 오전 8시 46분 ~ 저녁 7시 18분** 사이입니다. 여섯 건 모두 **패치는 이미 나와 있는** 상태에서 뒤늦게 공개된 형태입니다. 즉 지금 새로 생긴 구멍이 아니라, **"얼마나 오래된 버전을 들고 있느냐"** 가 문제가 되는 공개입니다.

---

## 2. 8.8 — 링크 한 번으로 살아 있는 터미널에 입력이 들어간다 (CVE-2026-153027)

이번 묶음에서 유일하게 **원격·무인증·사용자 1클릭**으로 이어지는 항목입니다.

![CVE-2026-153027 권고 페이지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-security-advisory-batch-20261230/01-cve-2026-153027.jpg)
*GHSA-hg2m-hp4w-q3cf / CVE-2026-153027 권고. CVSS 벡터는 `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` (출처: github.com/NousResearch/hermes-agent/security/advisories)*

### 원인은 세 줄입니다

| 위치 | 무엇을 했나 |
|---|---|
| `web/src/pages/ChatPage.tsx:1289-1303` | URL의 `learn` 쿼리 값을 읽어 `/learn <값>` 으로 조립 |
| 임베디드 PTY WebSocket이 열리고 **800ms 뒤** | `"/learn " + learnSeed + "\r"` 을 **PTY에 직접 write** |
| 그 사이 | 출처(origin) 검사 없음, 사용자 확인 없음, 제어문자 정리 없음 |

`/learn` 은 스킬 문서에 설명된 텍스트에서 재사용 가능한 스킬을 뽑아내는 명령입니다. 그 명령을 **URL로 미리 채워 넣을 수 있었다**는 게 이 문제의 출발점입니다. 대시보드는 두 모드 모두에서 이 링크를 신뢰했습니다.

- **루프백 모드(`hermes dashboard`)**: 최상위 내비게이션에서 활성 세션 토큰을 HTML 문서에 그대로 심습니다(`window.__HERMES_TOKEN__`). 임베디드 채팅은 기본으로 켜져 있습니다.
- **게이트 모드(OAuth·비밀번호)**: 최상위 내비게이션에 `SameSite=Lax` 세션 쿠키가 실려 갑니다. 이전에 다룬 git review 권고(CVE-2026-153026)와 **같은 계열의 쿠키 동작**입니다.

그래서 외부 사이트의 아무 페이지가 방문자의 브라우저를 `http://127.0.0.1:<포트>/chat?learn=<페이로드>` 로 이동시키면, 그 브라우저가 **로그인된 대시보드 세션의 권한으로** 입력을 주입했습니다.

### 두 갈래 실행 경로

**① 승인 창과 LLM을 건너뛰는 호스트 셸 실행**

핵심은 키 입력 파서의 동작 차이입니다. `parse-keypress.ts` 는 입력 안에 섞인 CR/LF는 붙여넣기 버스트로 처리해 **Enter를 누르지 않지만**, 다른 제어 바이트(`\x15` Ctrl+U, `\x7f` DEL)는 진짜 키 입력으로 쪼갭니다. 마지막의 `\r` 하나만 Enter로 남습니다.

```
learn=%15!<command>                     # Ctrl+U로 "/learn " 접두어 삭제
learn=%7f%7f%7f%7f%7f%7f%7f!<command>   # DEL 7번으로 같은 일
```

이렇게 `TextInput` 안의 `"/learn "` 이 지워지고 `!<command>` 가 입력된 뒤 Enter가 눌립니다. TUI는 `!` 로 시작하는 제출을 `shell.exec` 로 보내는데, 이 경로는 **`shell=True` 로 호스트에서 명령을 실행하고 LLM을 부르지도, 승인을 묻지도 않습니다.** hardline·dangerous-command 패턴에 걸리는 명령만 거부됩니다.

**② 제어문자 없이도 되는 `/learn` 턴 주입**

제어문자를 지우는 것만으로는 닫히지 않는 이유입니다. 일반 문자만으로 이뤄진 `?learn=<지시문>` 도 그대로 `/learn` 턴으로 자동 제출되어 **운영자 세션의 권한**으로 처리됩니다. 게다가 `skills.write_approval` 기본값이 `false` 라, 공격자가 고른 프롬프트가 **영구 스킬 파일**을 남길 수 있습니다. 다음 세션부터도 그 스킬이 붙어 도는 구조입니다.

| 항목 | 내용 |
|---|---|
| 유입 커밋 | `e32ebc6aa26f` — `feat(skills): /learn`, PR #51506 |
| 영향 버전 | **0.18.0 ~ 0.23.3** (PyPI 0.18.0 휠에도 해당 코드) |
| 수정 | PR **#158083**, **v0.23.4** (2026-11-24) |
| 수정 내용 | ① 채팅 페이지가 URL에서 `?learn=` 을 더 이상 읽지 않음 — 스킬 페이지가 **in-memory 라우터 상태**로 넘기고, 이건 다른 사이트 링크로 설정할 수 없음 ② 터미널로 보내는 텍스트에서 **이스케이프 시퀀스·제어문자 제거** |
| 보고자 | unsupportedpastels |
| CWE | CWE-78(명령 주입), CWE-150(이스케이프·제어문자 중화 실패), CWE-352(교차 사이트 요청) |

임시 회피는 **0.23.4 이상 업로드**, 당장 못 올리면 **대시보드를 띄운 브라우저 세션에서 신뢰할 수 없는 링크를 클릭하지 않기**, 안 쓸 때는 대시보드를 내려 두기입니다.

---

## 3. 7.0 — 손상된 세션 DB를 '복구'하다 셸이 실행된다 (GHSA-2x44-5wj9-476c)

두 번째로 눈에 띄는 건 **CVE 번호가 아직 없는** 이 건입니다. `hermes sessions recover` 는 세션 DB가 깨졌을 때 쓰는 문서화된 복구 경로입니다. 안내 문구는 **오프라인·비파괴**이고, 원본은 읽기 전용으로 열고, 결과는 새 `--output` 경로에 쓰며, **활성 DB를 대체하지 않는다**고 적혀 있습니다.

![hermes sessions recover --allow-partial 셸 주입 권고](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-security-advisory-batch-20261230/02-sessions-recover.jpg)
*GHSA-2x44-5wj9-476c. CVSS 7.0, CWE-78, 보고자 Adolanium (출처: github.com/NousResearch/hermes-agent/security/advisories)*

문제는 `--allow-partial` 을 붙이고 테이블을 SQL로 못 읽을 때의 **페이지 단위 구조 구제 경로**에 있습니다. 여기서 `sqlite3` 셸 **두 개를 파이프로 연결**합니다.

```python
dump = subprocess.Popen([sqlite3_bin, "-readonly", str(source), command], stdout=subprocess.PIPE, ...)
load = subprocess.Popen([sqlite3_bin, str(lf_path)], stdin=dump.stdout, ...)   # 모든 셸 기능이 켜진 상태
```

`.recover` 는 원본 파일의 **`sqlite_schema.sql` 셀을 그대로** 출력합니다. 그래서 스키마 행의 `sql` 값 안에 줄바꿈 뒤 `.shell` 같은 dot-command나 추가 SQL을 심어 두면, 그게 덤프의 0열에 떨어져 **로딩 셸이 그대로 실행**합니다.

| 공격자가 얻는 것 | 수단 |
|---|---|
| 운영자 권한으로 임의 명령 실행 | `.shell`, `.system` |
| 출력 경로 밖에 임의 파일 생성 | `ATTACH DATABASE '<path>'`, `VACUUM INTO '<path>'`, `.output`/`.once`, `writefile()` |

단, **행 데이터로는 안 됩니다.** 값은 SQL 리터럴로만 나가고, 원본 그대로 복사되는 건 스키마 텍스트뿐입니다. 그리고 **Hermes가 스스로 만든 DB는 벡터가 아닙니다.** 조건은 운영자가 **다른 곳에서 받은 파일**에 `--allow-partial` 을 붙여 돌리는 경우이고, 게이트웨이 메시지나 툴 호출, 대시보드에서는 도달하지 않습니다. PATH에 버전 게이트를 통과하는 `sqlite3` 셸이 있어야 합니다.

**수정은 두 겹입니다.** 12월 21일 머지된 PR **#172765**, **v1.1.0** 에서 ① 페이지 단위 구제는 **`sqlite3` 3.55.0 이상**을 요구하고 ② 두 프로세스를 모두 **`-safe`** 로 띄웁니다. 왜 버전 하한까지 걸었는지가 권고문에 측정값으로 적혀 있습니다 — `-safe` 만으로는 부족했습니다.

- 3.44.6·3.50.7·3.51.3·3.52.0: `-safe -readonly` 를 줘도 **덤프 프로세스 내부(`.recover` 안)에서 `ATTACH` 가 실행**됨
- 3.54.0 이하: `-safe` 에서도 `fsdir()` 이 살아 있어 읽은 내용이 출력 DB로 복사될 수 있음
- 3.55.0: `.recover` 가 스키마 항목마다 **첫 문장만** 남기도록 바뀌어 위 경로가 모두 사라짐

업무 자동화 관점에서 이 건의 성격은 **"신뢰 경계가 아니라 명령 성격"** 입니다. 백업에서 되살린 DB, 다른 장비에서 동기화된 DB, 도와달라며 받은 DB — 전부 **읽어야 할 파일**로 취급해 왔습니다. 그 파일이 명령을 고를 수 있으면 안 됩니다. 복구를 자주 돌리는 파이프라인이라면 `sqlite3 --version` 을 먼저 찍어 보고, 3.55 미만이면 복구 명령이 해당 경로를 **건너뛴다**는 점을 알고 있으면 됩니다.

---

## 4. 7.0 — 칸반 워커가 워크스페이스의 `hermes_bootstrap.py` 를 먼저 import (CVE-2026-154437)

칸반 디스패처는 워커를 `python -m hermes_cli.kanban_worker_client` 로, **`cwd=<태스크 워크스페이스>`** 로 띄웁니다. `-m` 은 현재 디렉터리를 `sys.path` 맨 앞에 넣고, 워커의 첫 문장은 `import hermes_bootstrap` 입니다. 결과적으로 **칸반 워크스페이스로 쓰이는 저장소 루트에 `hermes_bootstrap.py` 한 장**이 있으면, Hermes의 모듈 대신 그 파일이 실행됩니다.

![CVE-2026-154437 칸반 워커 부트스트랩 하이재킹 권고](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-security-advisory-batch-20261230/03-kanban-bootstrap.jpg)
*GHSA-48fj-w457-wgp8 / CVE-2026-154437. CVSS 7.0, CWE-427(검색 경로 제어), 보고자 jcardonne (출처: github.com/NousResearch/hermes-agent/security/advisories)*

무서운 부분은 실행 시점입니다.

| 조건 | 결과 |
|---|---|
| 언제 | **태스크 디스패치 시점** — 모델 턴도, 승인 창도 **그 전** |
| 어떻게 전달되나 | 평범한 **`git clone`** 한 번이면 파일이 따라옵니다 |
| 어디서 실행되나 | **호스트**. `terminal.backend: docker` 로 격리해 둬도 호스트에서 실행됐습니다 |
| 무엇이 새나 | 운영자 자격증명. 검증 하네스에서 `OPENROUTER_API_KEY`, `TELEGRAM_BOT_TOKEN` 등이 그대로 보였습니다 |

권고문이 지적하는 앞뒤는 조금 씁쓸합니다. 디스패처를 `-m` 모듈 형태로 바꾼 이유가 바로 **"공격자가 심어 둔 `hermes` 실행 파일"** 을 막으려는 것이었는데(PR #111569), `cwd=<workspace>` 가 붙어 있으니 `-m` 이 그 워크스페이스를 `sys.path` 1번으로 되돌려 놓은 셈입니다. 같은 권고도 `lsp.trusted_workspaces`, `skills.trusted_project_dirs`, "저장소에 실린 프로젝트 플러그인은 자동 import하지 않음" 처럼 **워크스페이스 코드는 불신**을 기본으로 두고 있습니다.

수정은 PR **#165264**(12월 7일 머지, **v1.0.0**): 워커를 **`python -P`** 로 띄워 워크스페이스가 `sys.path` 에 절대 붙지 않게 하고, 빈 `PYTHONPATH` 항목을 버리며 상대 경로를 절대 경로로 바꿨습니다. 영향 범위는 **0.23.6 이하**.

---

## 5. 6.7 두 건 — 플러그인 격리 경계 (CVE-2026-154436 · CVE-2026-153029)

점수는 낮지만 **"격리 선언이 지켜지지 않았다"** 는 점에서 성격이 같습니다. 둘 다 운영자가 플러그인을 설치하는 단계를 시작점으로 잡습니다.

**① CVE-2026-154436 — `plugins.isolation: host` 인데 프로세스 안으로 들어옴 (6.7)**

문서는 host 격리에서 써드파티 플러그인 코드가 **별도 plugin-host 프로세스에서만** 돌고 Hermes 프로세스 안에는 절대 안 들어온다고 약속합니다. 그런데 `create_client()` 를 오버라이드한 **model-provider 플러그인**은 in-process 로드 대상이 되고, 그 판단 근거인 `in_process` 플래그를 **짧은 자식 프로세스가 JSON으로 보고**하는데 **그 자식이 플러그인 코드를 실행 중**입니다. 플러그인이 없다고 답할 수도, 이유를 지어낼 수도 있었습니다. 그 답은 지문별로 **캐시**되어 다음 시작에도 재사용됩니다. provider discovery 는 `plugins.enabled` 를 참조하지 않으므로 설치 후 첫 조회(사실상 시작 시점)에 일어납니다. 수정은 PR **#167155**, **v1.0.1**. 임시 완화는 `plugins.disabled` 에 해당 플러그인을 넣는 것, 또는 `plugins.isolation: in_process` 프로필에서만 그 provider를 쓰는 것입니다.

**② CVE-2026-153029 — 예약된 `model-providers` 이름으로 거절 우회 (6.7)**

설치기가 `model-providers` 라는 **매니페스트 이름을 그대로 받아** 준다는 점을 씁니다. 이 이름은 사용자 플러그인 디렉터리 안에서 해석되면 안전하지만, **프레임워크가 소유한 provider discovery 루트 이름**과 겹칩니다. 운영자가 "Enable now?" 에서 **거절**하고 "설치됐지만 활성화되지 않음" 메시지를 받아도, 거절 결정은 **지속적으로 기록되지 않고**, provider discovery 는 활성·비활성 집합을 보지 않습니다. 나중에 provider 조회가 중첩 패키지에 `exec_module()` 을 걸어, **운영자가 활성화하지 않기로 한 코드**를 Hermes 프로세스 권한으로 실행합니다. 수정은 PR **#158985**(2026-11-23 머지), **v0.23.4** — 설치기가 `model-providers` 이름을 **쓰기 전에 거부**하고, 카탈로그 제거 목록의 provider 플러그인은 로드하지 않습니다.

이 묶음은 앞서 다룬 **CVE-2026-153028**(플러그인 활성화 게이트 우회, 12월 7일 공개)과 같은 계열입니다. 세 건을 나란히 보면 공통 문장이 하나 나옵니다. **"게이트가 검사한 대상이 틀렸다"** — 자기 신고한 이름, 자기 신고한 플래그, 기록되지 않은 거절입니다.

---

## 6. 7.7 — 클라우드 메타데이터 필터의 NAT64·6to4 우회 (CVE-2026-162417)

![CVE-2026-162417 NVD 레코드](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-security-advisory-batch-20261230/04-cve-2026-162417.jpg)
*CVE-2026-162417. CVSS 3.1 7.7 High, 2026-12-30 10:18 UTC 게시 (출처: nvd.nist.gov/vuln/detail/CVE-2026-162417)*

URL 안전 필터가 **클라우드 인스턴스 메타데이터 주소의 NAT64·6to4 표기**를 인식하지 못했습니다. 1.0.1 이전 버전(0.18.2 포함)이 대상이고, 수정 버전은 **1.0.1** 입니다.

| 항목 | 내용 |
|---|---|
| 조건 | **`private URL 허용` 설정이 켜진 배포** |
| 결과 | URL을 가져오는 에이전트 툴에 공격자가 URL을 공급 → 서버 사이드 요청이 클라우드 메타데이터로 향함 → **메타데이터 자격증명·설정 노출** |
| 전제 | 해당 인코딩에 대한 **네트워크 경로**가 있어야 함 |
| 기본 설치 | **영향 없음** — 기본값은 private URL 차단 |
| CWE | CWE-184(차단 목록 불완전) |

실무적으로 가장 중요한 줄은 **"기본 설치는 영향 없음"** 입니다. 다만 사내망·사설 IP로 사내 서비스를 호출하려고 **private URL 허용을 열어 둔** 배포라면 이야기가 달라집니다. 참고로 같은 12월 30일 저녁 한국시간에 공개된 이 항목은 GitHub 권고 목록이 아니라 CVE 레코드로 먼저 올라왔습니다.

---

## 7. 정리 — 지금 필요한 최소 버전과 확인 순서

여섯 건을 **최소 수정 버전**으로 다시 정렬하면 이렇게 됩니다.

| 최소 버전 | 이 버전으로 덮이는 항목 |
|---|---|
| 0.23.4 | CVE-2026-153027(8.8), CVE-2026-153029(6.7) |
| 1.0.0 | CVE-2026-154437(7.0) |
| 1.0.1 | CVE-2026-154436(6.7), CVE-2026-162417(7.7) |
| **1.1.0** | 세션 복구 셸 주입(7.0) |

즉 **1.1.0 이상이면 이 여섯 건이 전부 덮입니다.** 현재 최신 태그는 **1.1.2**(12월 28일)이므로, 이미 최신권을 쓰고 있다면 이번 공개로 새로 할 일은 없습니다. 문제는 **대시보드나 데스크톱 앱을 따로 업데이트하지 않고 CLI만 올려 둔 경우**입니다. 12월 18일 권고에서도 짚었지만, 이 저장소는 채널별 배포가 어긋나는 일이 잦습니다.

확인할 항목은 다섯 개입니다.

| 항목 | 확인 |
|---|---|
| 버전 | `hermes --version` — **1.1.0 미만이면 즉시 업데이트**. 데스크톱 앱은 설치본을 교체 |
| `/chat?learn=` | 0.23.4 이상이면 URL에서 `learn` 을 읽지 않습니다. 그 이하라면 대시보드를 켜 둔 브라우저 세션에서 모르는 링크를 클릭하지 않기 |
| 세션 복구 | `--allow-partial` 은 **3.55.0 이상** `sqlite3` 에서만 동작하도록 바뀌었습니다. 백업·타 장비에서 온 DB 파일은 복구 전에 출처를 확인 |
| 칸반 워크스페이스 | `dir:` 로 저장소를 그대로 워크스페이스로 쓰는 구성이라면 **1.0.0 이상** 필수. `terminal.backend: docker` 로 격리했다고 안전하다고 보면 안 됩니다 |
| 플러그인 | `plugins.isolation: host` 를 신뢰 경계로 쓰고 있다면 **1.0.1 이상**. 불필요한 provider 플러그인은 `plugins.disabled` 로 내려 두기 |

자동화 파이프라인을 운영하는 쪽에서 이번 묶음이 남기는 패턴은 분명합니다. 8.8짜리 항목조차 **"대시보드가 켜져 있고, 브라우저 탭이 열려 있고, 그 탭에서 링크를 한 번 클릭하면"** 이라는 조건 위에 서 있습니다. 편의를 위해 켜 둔 것이 곧 공격면이고, 반대로 말하면 **안 쓸 때 내려 두는 것만으로도 노출의 절반이 사라진다**는 뜻입니다. 최신 버전 확인 몇 초면 끝나는 일이니, 먼저 `hermes --version` 부터 찍어 보면 좋겠습니다.
