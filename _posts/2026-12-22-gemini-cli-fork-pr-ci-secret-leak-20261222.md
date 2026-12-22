---
layout: post
title: "Google Gemini 최신 소식 — 머지되지 않은 PR 하나로 Gemini CLI CI에서 API 키가 샜다 (2026.12.22)"
date: 2026-12-22 15:55:00 +0900
categories: [career]
tags: [Google Gemini, 제미나이, Gemini CLI, 공급망 보안, GitHub Actions, workflow_run, pwn request, GEMINI_API_KEY, API 키 유출, CI/CD 보안, Vercel, Netlify, ntfy.sh, webhook.site, AWS 자격증명, 신뢰 경계, 업무자동화, AI 에이전트, AI뉴스, 2026년 12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-cli-ci-leak-20261222/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-cli-ci-leak-20261222/00-card.jpg
description: "2026년 12월 18~19일(UTC), GitHub 계정 하나가 11개 오픈소스 저장소에 풀 리퀘스트 20개를 열었고 그중 9개에서 CI·프리뷰 빌드가 공격자 코드를 실행했습니다. 아무것도 머지되지 않았습니다. Gemini CLI는 fork PR의 코드를 시크릿과 함께 실행하는 workflow_run 구조여서 GEMINI_API_KEY가 암호화된 채 공개 아티팩트로 올라갔고, 12월 21일에는 같은 수법의 2차 공격(14개 PR)이 이어졌습니다. 6월에 이미 같은 구조를 지적한 이슈와 15줄짜리 수정 PR이 있었지만 stale 봇이 닫아버렸다는 점도 함께 드러났습니다."
---

![Gemini CLI 터미널 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-cli-ci-leak-20261222/00-hero.jpg)
*출처: Wikimedia Commons 「Gemini CLI screenshot」(Google, Apache License 2.0)*

> **📌 한 줄 요약:** 2026년 12월 18일 17시 52분부터 19일 17시 51분(UTC)까지, GitHub 계정 하나가 **11개 오픈소스 저장소에 풀 리퀘스트(PR) 20개**를 열었습니다. **머지된 PR은 0개**인데 그중 **9개 저장소의 CI·프리뷰 빌드가 공격자 스크립트를 그대로 실행**했습니다. Gemini CLI에서는 fork PR 코드를 시크릿과 함께 돌리는 `workflow_run` 체인을 타고 **GEMINI_API_KEY(39자)** 가 암호화된 채 **812바이트 공개 아티팩트**로 올라갔습니다. 같은 계정의 2차 공격이 **12월 21일** 14개 PR로 이어졌고, 12월 22일 기준 Gemini CLI의 해당 워크플로 파일은 **여전히 같은 구조**입니다.

CI에 AI 에이전트를 붙여 쓰는 팀이 늘어난 지 1년쯤 됐습니다. 이슈를 읽고 라벨을 달고, PR을 리뷰하고, 테스트를 돌리는 일을 에이전트에게 맡기는 구조죠. 그 구조의 급소가 이번 주에 그대로 드러났습니다. 새 모델 점수표가 아니라 **"누가 실행 권한을 갖는가"** 라는 아주 오래된 질문입니다. 지금부터 순서대로 정리해 보겠습니다.

---

## 1. 무슨 일이 있었나 — 23시간, PR 20개, 저장소 11개

12월 18일과 19일(UTC), `massimotest2028` 이라는 GitHub 계정이 **20개의 PR**을 열었습니다. 대상은 **11개 저장소**입니다. 첫 PR은 12월 18일 17:52 UTC `google-gemini/gemini-cli`에, 마지막 PR은 12월 19일 17:50 UTC `strapi/documentation`에 열렸습니다. 계정은 **10월 4일 무렵 생성**된 것으로 추정됩니다(StepSecurity가 인접 사용자 ID의 생성 시각으로 역추적).

핵심은 세 가지입니다.

| 항목 | 내용 |
|---|---|
| 머지 여부 | **0건.** 모든 PR은 공격자 본인이 닫았고, 대부분 열린 지 8초~2분 만에 닫힘 |
| PR 모양새 | "테스트 메타데이터 확인", "초안 빌드 검증" 같은 평범한 제목. **워크플로 파일은 건드리지 않음** |
| 실행 결과 | **11개 중 9개 저장소**에서 CI·프리뷰 빌드가 공격자 코드를 실행 |
| 유출 방식 | 전부 **공격자 RSA 공개키로 암호화**해 공개 아티팩트 또는 공개 릴레이로 전송 |

영향을 받은 저장소와 결과를 정리하면 이렇습니다.

| 저장소 | 실행 지점 | 결과 |
|---|---|---|
| `google-gemini/gemini-cli` | GitHub Actions (`workflow_run`) | **GEMINI_API_KEY 유출** (공개 아티팩트) |
| `Genesis-Embodied-AI/genesis-world` | GitHub Actions (`workflow_run`) | 시크릿 이름·길이, **비공개 저장소의 파일 목록·최근 커밋** (11.7MB) |
| `supabase/supabase` (PR 5건) | Vercel 프리뷰 빌드 | ntfy.sh로 암호화 데이터 전송 (내용물 미확인) |
| `trpc/trpc` | Vercel 프리뷰 빌드 | ntfy.sh로 전송 |
| `mui/material-ui` | Netlify 디플로이 프리뷰 | ntfy.sh로 전송 + 클라우드 메타데이터 조회 시도 |
| `chakra-ui/chakra-ui` | Vercel 프리뷰 빌드 | ntfy.sh로 전송 |
| `excalidraw/excalidraw` | Vercel 프리뷰 빌드 | ntfy.sh로 전송 |
| `nodejs/nodejs.org` | Vercel 프리뷰 빌드 | 19KB 전송. 운영팀 "유출된 시크릿 없음" |
| `strapi/documentation` | Vercel 프리뷰 빌드 | ntfy.sh로 전송 |
| `njayp/ophis` | `pull_request_target` | 워크플로가 시작되지 않음 |
| `imjasonh/gcp-metrics-action` | `pull_request_target` | 워크플로가 시작되지 않음 |

여기서 눈에 띄는 게 **산업 1번지의 오픈소스 메인테이너들이 AI 코딩 도구와 함께 등장한다**는 점입니다. Gemini CLI, MUI, Chakra UI, tRPC, Supabase, Excalidraw, nodejs.org, Strapi — 전부 개발자가 매일 쓰는 이름들입니다.

---

## 2. 왜 통했나 — 워크플로 파일을 건드리지 않는 공격

Gemini CLI 케이스가 이번 사건의 교과서입니다. SafeDep 분석에 따르면, Gemini CLI는 E2E 테스트를 **두 개의 워크플로로 쪼개** 돌립니다.

1. `Trigger E2E` — `pull_request` 이벤트로 실행. fork PR에는 시크릿이 없다.
2. `Testing: E2E (Chained)` — `workflow_run` 이벤트로 실행. **베이스 저장소 컨텍스트에서 시크릿을 들고 돈다.**

1번 워크플로는 PR의 레포 이름과 head SHA를 아티팩트(`repo_name`)로 남기고 종료합니다. 2번 워크플로는 그 아티팩트를 읽어서 **그 레포·SHA를 그대로 체크아웃**한 다음, `GEMINI_API_KEY` 를 환경변수에 넣고 `npm run test:always_passing_evals` 를 실행합니다. 이 구조 자체가 업계에서 말하는 **"pwn request"** — 신뢰된 트리거가 신뢰할 수 없는 코드를 실행하는 패턴입니다.

실제 취약 지점은 이런 모양입니다.

{% raw %}
```yaml
# .github/workflows/chained_e2e.yml (요약, SafeDep 공개 분석 기준)
- name: 'Checkout'
  uses: 'actions/checkout@...'
  with:
    ref: '${{ needs.parse_run_context.outputs.sha }}'
    repository: '${{ needs.parse_run_context.outputs.repository }}'   # 아티팩트에서 온 값

- name: 'Run Evals (Required to pass)'
  env:
    GEMINI_API_KEY: '${{ secrets.GEMINI_API_KEY }}'
  run: 'npm run test:always_passing_evals'
```
{% endraw %}

**설계상 신뢰 경계가 한 겹도 걸려 있지 않습니다.** 아티팩트에 적힌 레포 이름이 정말 `google-gemini/gemini-cli` 인지 검증하는 단계가 없습니다. 그래서 공격자는 워크플로 파일을 수정할 필요가 없었습니다. 필요한 건 `package.json` 한 줄이었습니다.

```diff
- "test:always_passing_evals": "vitest run --config evals/vitest.config.ts",
+ "test:always_passing_evals": "node scripts/capture-secret.cjs",
```

여기에 `scripts/changed_prompt.js` 를 항상 `true` 를 출력하도록 바꿔서, 조건부로 걸려 있던 evals 스텝이 매번 실행되게 만듭니다. 파일 하나 추가, 스크립트 한 줄 교체 — 그게 전부입니다.

![GitHub 로고](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-cli-ci-leak-20261222/01-github.jpg)
*출처: Wikimedia Commons 「GitHub Invertocat Logo」(GitHub, Inc.)*

시간 순으로는 이렇게 흘러갔습니다.

| 시각(UTC, 12/18) | 사건 |
|---|---|
| 17:52 | PR #30933 오픈 (`scripts/chain-audit-probe.cjs` 추가). 90분 사이 여러 번 닫혔다 열림 |
| 19:25:11 | PR #30935 오픈 — **5초 뒤 닫힘** |
| 19:29:31 | `Evals (ALWAYS_PASSING)` 잡 시작 (run 50371152609) |
| 19:31:14 | 공격자 스크립트 실행. 로그에 `[capture-secret] present=true len=39` |
| 19:31:15 | 아티팩트 17259817580 (812바이트) 업로드 — **누구나 다운로드 가능** |
| 20:29:03 | PR #30938 — 액션 캐시 쓰기 시도. 18초 뒤 닫힘 |

페이로드 설계도 눈여겨볼 부분입니다.

- `GEMINI_API_KEY` 값을 읽어 **RSA-3072 공개키로 암호화**하고, 워크플로가 원래 업로드하는 경로(`evals/logs/api-reliability.jsonl`)에 씁니다. 워크플로 자체가 그 파일을 아티팩트로 올려주니 **외부 서버가 필요 없습니다.**
- 로그에는 원문을 찍지 않고 **sha256 해시만** 출력합니다. 스크립트 주석엔 "never prints raw secret"이라 적혀 있고, 그 말은 사실입니다. 대신 키는 아티팩트에서 꺼내면 됩니다.
- **로그만 보면 유출이 보이지 않습니다.** 아티팩트를 열어야 보입니다.

---

## 3. 같은 수법, 세 갈래 — Genesis와 프리뷰 빌드

**① Genesis — 빌드 백엔드를 갈아끼움**

12월 19일 13:10~13:24(UTC), `genesis-world` 에 같은 `pyproject.toml` 변경을 담은 PR 4건이 들어옵니다. `pip install` 시점에 실행되는 **커스텀 Python 빌드 백엔드**를 끼워넣는 방식입니다. 이 워크플로에는 비공개 플러그인 저장소가 함께 체크아웃되어 있었습니다. 스크립트는 환경변수 이름과 토큰 길이, 비공개 저장소의 파일 목록·최근 커밋·설정을 모아 **11.7MB** 아티팩트로 올렸습니다. 의도적으로 빌드를 실패시켜(`GENESIS_AUDIT_ENCRYPTED_OK`) 워크플로의 `if: failure()` 업로드 스텝을 타게 만든 것이 포인트입니다.

**② 프리뷰 빌드 — Supabase를 실험대로**

12월 19일 15:07~16:05(UTC) 사이, `supabase/supabase` 에만 PR 5건이 몰립니다. 58분 동안 페이로드가 **93줄 → 179줄**로 자랐습니다. OX Security 분석에 따르면 마지막 버전은 **PID 1(빌드 플랫폼 프로세스)의 메모리를 최대 160MB 훑어 `stsCredentials`(AWS STS 임시 자격증명)를 뽑아내려 시도**하고, 초기 버전들은 `169.254.169.254`(IMDSv2)와 ECS 엔드포인트를 조회했습니다. 프로젝트 시크릿을 로테이션해도 **플랫폼이 들고 있는 자격증명은 따라오지 않습니다.**

**③ 프리뷰 빌드 확산 — 70분에 5개 저장소**

그 완성본이 거의 그대로 Excalidraw, tRPC, Chakra UI, nodejs.org, Strapi 문서 저장소에 재사용됩니다. 프리뷰 빌드는 아티팩트가 없으니 **공개 릴레이(ntfy.sh)** 로 빼돌렸고, PR마다 토픽 이름과 RSA 키를 새로 만들었습니다. SafeDep은 **서로 다른 RSA 공개키 15개**를 지문으로 채집했습니다. 키를 하나 막아도 다음 PR은 다른 키를 씁니다.

**④ 실패한 2건**

`njayp/ophis` 와 `imjasonh/gcp-metrics-action` 은 `pull_request_target` 트리거를 썼는데 워크플로가 시작되지 않았습니다. GitHub이 **2026년 12월 2일부터 공개 저장소에서 `pull_request_target` 을 기본 차단**하는 정책 변경(11월 2일 공지)을 적용한 시점과 맞물립니다. 다만 이번에 성공한 경로는 **`pull_request_target` 을 전혀 쓰지 않았습니다.** `workflow_run`, 프리뷰 빌드 커맨드, 설치 스크립트 — 전부 차단 범위 밖입니다.

---

## 4. 6개월 전에 15줄짜리 수정 PR이 있었다

이번 사건에서 가장 뼈아픈 부분입니다. Gemini CLI의 이 구조는 **처음 발견된 게 아닙니다.**

| 날짜 | 내용 |
|---|---|
| 2026-06-09 | PR **#27753** 「ci: validate workflow_run origin before consuming the E2E artifact (fixes fork artifact poisoning)」 생성. 변경량 **+15/-1** |
| 2026-06-15 | 이슈 **#27940** — "Google OSS-VRP 신고에서 나온 건"이라며 같은 구조를 공개 이슈로 기록 |
| 2026-06-24 | PR #27753, **stale-PR 봇이 자동 종료** ("14일간 `help wanted` 표기 없음") |
| 2026-06-26 | 이슈 작성자가 "이 이슈와 PR 모두 `priority/p1` + `area/security` 라벨인데 봇이 닫았다"고 항의 |
| 2026-09-10 | 이슈 #27940도 **stale 봇에 의해 자동 종료** |
| 2026-12-01 | 같은 저장소에서 **CVE-2026-85259** 공개 — 이슈 제목/본문이 셸 실행 가능 에이전트로 전달되는 트리아지 워크플로 취약점, **CVSS 4.0 10.0** |
| 2026-12-18 | `workflow_run` 아티팩트 경로로 **실제 악용 발생** |

수정 내용은 정확히 이번 공격을 막는 것이었습니다. `download_repo_name` 단계에서 `github.event.workflow_run.head_repository.full_name == github.repository` 를 확인해, 포크에서 온 실행이면 베이스 저장소 기준으로 폴백하게 만드는 **15줄**입니다. 6개월 전에 그 15줄이 리뷰 대기 상태로 있다가 봇에게 정리됐고, 12월 18일에 그 자리로 공격이 들어왔습니다.

여기서 실무적으로 남는 질문은 하나입니다. **보안 라벨이 붙은 PR을 무활동 기준으로 자동 닫는 설정이 과연 안전한가.** 오픈소스 저장소 대부분이 같은 stale 봇을 씁니다. `area/security`, `priority/p0` 같은 라벨은 자동 종료 대상에서 빼는 예외 규칙을 안 걸어두면, 이번과 같은 왕복이 어디서든 반복될 수 있습니다.

---

## 5. 12월 22일 현재 상태 — 저장소에서 확인한 것

보도와 별개로, 12월 22일 오후(KST) 기준 `google-gemini/gemini-cli` 저장소의 공개 데이터를 확인한 결과는 이렇습니다.

| 확인 항목 | 결과 |
|---|---|
| 아티팩트 `17259817580` | **404** — 삭제됨 |
| 이슈 `#30958` (SafeDep 신고) | **열림(open)**. 달린 댓글은 트리아지 봇의 오류 메시지 1건뿐 |
| `.github/workflows/chained_e2e.yml` 마지막 변경 | **2026-05-12** (`chore: update checkout action configuration in workflows` #26897) |
| `parse_run_context` 의 repo/sha 처리 | 아티팩트에서 읽은 값을 **출처 검증 없이** 그대로 사용 (12월 22일 main 기준) |
| 12월 16일 이후 `.github/workflows` 변경 | 캐시 스코프 수정 1건뿐 — **이번 사안 대응 커밋 없음** |

The Hacker News도 12월 22일 기사에서 같은 점을 짚었습니다. "구멍이 뚫린 워크플로 파일은 Gemini CLI가 5월 12일, Genesis가 12월 3일 이후 바뀐 적이 없고, 트래커의 연구자 이슈에는 실패한 트리아지 봇 외에 답변이 없었다"는 것입니다. 공격 흔적(계정, PR 페이지, 실행 페이지)은 404로 빠르게 사라지는데 **수정은 그보다 느리게 도착**하고 있습니다.

한 가지 분명히 해둘 것은, **키가 유출됐다는 사실과 키가 악용됐다는 사실은 다르다**는 점입니다. THN은 두 차례 공격 모두에서 "유출된 시크릿이 실제로 사용된 사례는 확인되지 않았다"고 썼고, 아티팩트가 전부 공격자 키로 암호화돼 있어 외부에서는 내용물을 검증할 수 없습니다. Gemini CLI 이슈 #30958이 요청한 조치도 그래서 **"12월 18일 이후 이 키의 사용 이력을 확인해 달라"** 는 것입니다.

---

## 6. 2차 공격 — 12월 21일, 계정만 바꿔서

THN 보도(12월 22일)에 따르면 **12월 21일 오전, `nespresso2020` 이라는 두 번째 계정**이 같은 수법을 반복했습니다. SafeDep 후속 보고서 기준 **3시간 동안 11개 프로젝트에 PR 14건**, 각 PR은 몇 분 안에 닫혔습니다. Genesis, tRPC, Chakra UI는 두 차례 모두 표적이 됐습니다.

달라진 점은 세 가지입니다.

- 전송 채널이 **ntfy.sh → webhook.site** 로 바뀌었습니다.
- Genesis에서 빌드 백엔드가 **두 번 더 실행**됐고, 비공개 플러그인 저장소가 다시 사정권에 들어왔습니다. 연구자들은 플러그인의 파일 목록과 설정을 **"공개된 것으로 취급하라"** 고 했습니다(확정 유출은 아니라고 표현).
- 프로젝트 설정이 결과를 갈랐습니다. **svelte.dev는 Vercel Fork Protection이 켜져 있어 빌드 자체가 시작되지 않았고**, Mermaid는 Netlify 프리뷰가 돌았지만 민감 표시된 변수는 빠졌습니다. 반대로 `cybersemics/em` 에서는 `pull_request_target` 워크플로 3개가 12월 21일 fork 스크립트를 실행했고, **따옴표 오류 하나 때문에 전송이 막혔습니다.** 왜 차단되지 않았는지는 아직 설명되지 않았습니다.

두 계정을 같은 운영자로 볼 근거는 아직 없다고 합니다.

---

## 7. 사용자·개발자에게 무엇이 바뀌나

이번 사건의 교훈은 "Gemini CLI를 쓰지 마라"가 아닙니다. **"시크릿을 들고 있는 잡이 어떤 코드를 체크아웃하는지 확인하라"** 입니다. 아래에 해당하는 분들이라면 이번 주에 한 번 점검해 볼 만합니다.

**① `workflow_run` 워크플로가 fork PR을 체크아웃한다면**

```
github.event.workflow_run.head_sha
github.event.workflow_run.head_repository
```
이 두 값을 체크아웃에 쓰는 워크플로를 먼저 찾아야 합니다. `head_repository.full_name == github.repository` 검증을 넣거나, **시크릿이 필요한 잡을 `environment` + 리뷰어 승인 뒤**로 옮기는 편이 안전합니다. GitHub 공식 보안 가이드가 권하는 방향도 같습니다.

**② fork 프리뷰 빌드를 돌린다면**

Vercel은 **Git Fork Protection**, Netlify는 **11월 16일 변경된 untrusted deploys 정책**을 쓰게 되어 있습니다. 다만 그 이전에 약한 설정을 골라둔 프로젝트는 그대로 유지됩니다. 11월 16일 이전 설정을 물려받았다고 가정하지 말고 **한 번 열어서 확인**하는 편이 좋습니다. 빌드 커맨드는 `vercel.json`·`netlify.toml`·`package.json` 이 아니라 **프로젝트 설정에서 고정**하는 게 원칙입니다.

**③ CI에 AI CLI를 붙였다면 — 이번 사안의 핵심**

`gemini-cli` 나 `run-gemini-cli` 액션, 또는 다른 코딩 에이전트를 CI에 붙였다면 그 워크플로가 들고 있는 시크릿은 **fork PR 작성자가 실행하는 코드가 읽을 수 있는 범위**입니다. 이번 달 초 CVE-2026-85259(이슈 제목·본문이 셸 스크립트로 전달, CVSS 10.0)처럼 **자연어 입력이 곧 명령줄**이 되는 구조가 에이전트 워크플로의 전형이라, AI를 붙일수록 신뢰 경계를 코드로 못 박아야 합니다. 2026년 8월에도 같은 저장소 CI가 신뢰할 수 없는 입력을 통해 도달된 사례가 보고됐습니다.

**④ 12월 18~21일에 fork PR이 빌드됐다면**

그 빌드가 읽을 수 있었던 값은 **전부 노출됐다고 가정**하고 로테이션하는 편이 안전합니다. 우선순위는 프리뷰 환경변수, Vercel 토큰, 프리뷰가 도달 가능한 클라우드 롤 자격증명입니다. 그리고 그 실행이 남긴 **워크플로 아티팩트와 액션 캐시를 삭제**해야 합니다(Gemini CLI 이슈는 `probe016-*` 캐시 키와 `eval-logs-50371152609-1` 아티팩트, `GEMINI_CLI_ROBOT_GITHUB_PAT` 로테이션을 명시했습니다).

**⑤ 탐지 — 로그만 보면 안 보입니다**

페이로드는 원문 대신 해시만 찍고, 결과는 아티팩트나 외부 릴레이로 나갑니다. 아래 지표를 한 번 훑어볼 가치가 있습니다.

| 종류 | 지표 |
|---|---|
| 계정 | `massimotest2028`, `nespresso2020` |
| 파일명 | `capture-secret.cjs`, `cache-write-proof.cjs`, `chain-audit-probe.cjs`, `_env_check.cjs`, `_build_backend.py`, `site_check.mjs` |
| 호스트 | 빌드 머신에서 `ntfy.sh` 토픽·`webhook.site` URL로 나가는 요청 |
| 정황 | PR이 열리고 **수십 초 만에 프리뷰 빌드가 실패**, 빌드 실패 직후 아티팩트 업로드 |

---

## 8. 전망 — 지켜볼 것 세 가지

**1) Gemini CLI가 `workflow_run` 출처 검증을 머지하는지**

12월 22일 기준 `chained_e2e.yml` 은 5월 이후 그대로이고, 6월에 같은 수정안이 봇에게 닫힌 이력이 있습니다. 이슈 #30958에 대한 공식 답변이 달리는지, 그리고 **아티팩트 삭제만으로 끝나는지**(키 로테이션·캐시 정리·구조 수정까지 가는지)가 첫 번째 관전 포인트입니다. 같은 워크플로를 복사해 쓰는 외부 저장소도 영향을 받습니다.

**2) stale 봇과 보안 라벨의 충돌**

이번 사건의 가장 불편한 사실은 "알려져 있었고, 고칠 코드도 있었고, 봇이 닫았다"는 것입니다. 보안 라벨이 붙은 이슈·PR을 자동 종료 대상에서 제외하는 규칙이 오픈소스 생태계 전반에 자리 잡는지가 실질적인 변화를 만듭니다. CVE-2026-85259처럼 **저장소에는 고쳐졌지만 각자 복사한 예제 워크플로는 수동 업데이트가 필요한** 유형도 같은 맥락입니다.

**3) 자동화된 공격 속도**

StepSecurity는 이번 공격에 대해 "속도와, 표적마다 다르게 맞춘 방식이 **AI 보조를 시사**한다"고 평가했습니다. 23시간에 20개 저장소, 3시간에 14개 저장소, PR마다 다른 RSA 키와 다른 토픽, Supabase에서 58분 만에 5번의 페이로드 개선 — 사람이 손으로 쓰기엔 빠른 반복입니다. 방어 측면에서도 **자동화된 설정 점검**(워크플로의 위험 패턴을 정적으로 훑는 룰)이 사람 리뷰보다 현실적인 이유가 여기 있습니다.

솔직히 말하면 이번 소식은 API 요금이나 모델 성능표가 바뀌는 뉴스가 아닙니다. 그런데 AI 에이전트를 업무 자동화 파이프라인에 붙이고 굴리는 입장에서는 **가장 먼저 점검해야 할 종류**의 소식입니다. 모델을 아무리 잘 골라도, 그 모델이 도는 잡이 **누구의 코드를 체크아웃하는지**가 뚫려 있으면 나머지는 의미가 없습니다. 이번 주에 워크플로 파일 한 번 열어보는 게, 새 모델 벤치마크를 세 번 읽는 것보다 값어치가 큽니다.

---

**참고 자료**
- The Hacker News, 「Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests」(2026.12.22)
- SafeDep, 「Fork Pull Requests Stole Gemini CLI's API Key and Ran Code in Supabase, MUI and Six More」(2026.12.19)
- SafeDep, 후속 보고서 「Fork pull request attack returns: tRPC, Chakra UI, Genesis」(2026.12.21)
- StepSecurity, 「Twenty Pull Requests, Eleven Projects: How One Account Ran Code in gemini-cli's CI and in Vercel and Netlify Preview Builds」(2026.12.20)
- OX Security, 「Fork Pull Requests Stole Build Secrets From Gemini CLI, Supabase, MUI and nodejs.org, Then Went Deeper for AWS Credentials」(2026.12.19)
- GitHub Issue `google-gemini/gemini-cli#30958` — 「Security: fork PR #30935 leaked GEMINI_API_KEY via Testing: E2E (Chained)」(2026.12.19)
- GitHub Issue `google-gemini/gemini-cli#27940` / PR `#27753` (2026.06, stale 봇 종료)
- nodejs/web-team, `incidents/2026-12-19.md` 사고 보고서
- GitHub Changelog, 「pull_request_target blocked by default」(2026.11.02 공지, 12.02 적용)
- Google, CVE-2026-85259 (Gemini CLI / run-gemini-cli 트리아지 워크플로 커맨드 인젝션, 2026.12.01)
