---
layout: post
title: "Hermes Agent v1.1.0 'Marquee' 대규모 업데이트 후기 — 영상 연출·플러그인 SDK 베타·컴퓨터 유즈 (2026.12.23)"
date: 2026-12-24 07:50:00 +0900
categories: [career]
tags: [헤르메스에이전트, HermesAgent, v1.1.0, MarqueeRelease, NousResearch, 플러그인SDK, 컴퓨터유즈, 컴퓨터사용, 영상생성, VoiceChat, 압축요약, 스킬공급망, skills.sh, 업무자동화, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v110-marquee-release-20261224/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v110-marquee-release-20261224/00-card.jpg
description: "2026년 12월 23일 Nous Research가 Hermes Agent v1.1.0 'The Marquee Release'를 공개했습니다. v1.0.0 이후 약 9,880개 커밋·2,250개 머지 PR·810개 이슈가 묶인 메이저 릴리스로, 사진으로 영상 장면을 연출하는 기능, Python 플러그인 SDK 베타(hermes_sdk), 클릭을 미리 계획하는 컴퓨터 유즈, 1~2초대 응답의 Voice Chat, 0.1초대 백그라운드 압축 요약, 6시간 네트워크 대기, 도구별 allow/ask/deny 권한이 들어갔습니다. 반면 skills.sh·ClawHub가 스킬 소스에서 제거되고 폐기(revoked) 스킬은 --force로도 로드되지 않는 등 업그레이드 전에 따져볼 변경도 많습니다."
---

업무 자동화 파이프라인을 굴리다 보면 결국 병목은 모델이 아니라 **중간에 끊기는 지점**에서 생깁니다. 클릭 하나 하려고 모델에게 다시 묻고, 긴 대화가 차면 요약하느라 30초를 세고, 와이파이가 흔들리면 그때까지 쌓은 작업이 날아가는 식입니다. 기능이 아무리 늘어도 이 끊김을 줄여주지 않으면 체감은 제자리입니다.

2026년 **12월 23일**, Nous Research가 **Hermes Agent v1.1.0**, 이름 그대로 **"The Marquee Release"** 를 안정 채널에 올렸습니다. 한국시간으로는 12월 24일 새벽입니다. v1.0.0 이후 **약 9,880개 커밋, 2,250개 머지 PR, 12,850개 파일 변경, 약 810개 이슈 종료, 850명 이상의 기여자**가 들어간 메이저 릴리스이고, v1.0.1~v1.0.8 패치 태그를 모두 합쳐 문서화한 버전이기도 합니다.

![Hermes Agent 공식 사이트 대표 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v110-marquee-release-20261224/00-hero.jpg)
*Hermes Agent 공식 사이트 대표 이미지 (출처: hermes-agent.nousresearch.com)*

> **📌 한줄 요약:** 영상 생성(레퍼런스 사진으로 장면 연출), 플러그인 Python SDK 베타, 클릭을 여러 개 묶어 계획하는 컴퓨터 유즈, 1.2~2.2초 응답의 Voice Chat, 백그라운드 압축 요약이 핵심입니다. 대신 **skills.sh·ClawHub 스킬 소스 제거**와 **기본값 변경(과금·성능 영향)** 이 있으니 업그레이드 전에 확인이 필요합니다.

---

## 1. 무슨 일이 있었나

| 항목 | 내용 |
|:---|:---|
| 릴리스 | Hermes Agent **v1.1.0** "The Marquee Release" |
| 공개 | 2026년 12월 23일 (UTC 저녁) / 한국시간 12월 24일 새벽 |
| 규모 | v1.0.0 이후 약 9,880 커밋 · 2,250 머지 PR · 850+ 기여자 · 약 810 이슈 종료 |
| 포함 | v1.0.1~v1.0.8 패치 태그 전체 문서화 |
| 배포 | CLI(`hermes update`), Docker/Hermes Cloud(`:stable`), Desktop(DMG/MSIX/AppImage), Microsoft Store |
| 플러그인 카탈로그 | 2,972 → **3,333개**, Verified 벤더 20 → **23개**(NVIDIA BioNeMo·Skills·TAO Toolkit) |

---

## 2. 사진 한 장으로 장면을 '연출'한다

이번 릴리스의 대표 기능은 **영상**입니다. 사람·제품·장소 사진을 주면 그 대상이 등장하는 영상을 만듭니다. 여기에 레퍼런스 클립과 오디오를 더하고, 시작 프레임·마지막 프레임을 지정하고, 카메라 무브를 고르고, **최대 6샷 스토리보드**로 장면을 나눌 수 있습니다. 얼굴 사진과 녹음 파일을 넣으면 **립싱크 아바타**가 됩니다(Infinitalk, 2~28초).

이미 가진 영상을 편집하는 쪽도 들어갔습니다. 인물이나 사물을 바꿔치기하고, 스타일을 다시 입히고, 클립을 이어 붙여 연장하는 식입니다. 모델 선택지는 **FAL 기준 21개 → 49개**로 늘었고 Seedance 2.6, Muse Video 2, Kling 4.5 Preview, HappyWan 등이 추가됐습니다.

솔직히 여기서 갈리는 지점은 **비용**입니다. 영상 생성은 기본적으로 꺼져 있고, `hermes tools` → Video Generation에서 켜야 하며 **유료 Nous 구독이나 직접 발급한 `FAL_KEY`** 가 필요합니다. 게다가 Seedance·Muse Video 2·HappyWan은 **출력만이 아니라 원본 영상(소스 풋티지)까지 과금**됩니다. 짧은 홍보 클립을 여러 버전 뽑아 비교하는 식으로 쓰면 요금이 금방 튑니다. 사내 테스트는 하루 상한을 먼저 걸어두고 시작하는 편이 안전합니다.

---

## 3. 플러그인 Python SDK 베타 — `hermes_sdk`

플러그인을 직접 쓰는 쪽에는 이번이 사실상 구조 변화입니다. **`hermes_sdk`** 라는 정식 Python 툴킷이 베타(API 버전 `0.1.0-beta`)로 Hermes 안에 포함됐습니다.

- 타입이 붙은 평범한 함수에 **데코레이터 하나**를 달면 툴이 됩니다. 툴 설명은 Hermes가 만들고, 잘못된 인자는 내 코드가 실행되기 전에 거부됩니다.
- 같은 패키지가 **reply/tool 훅, 슬래시·터미널 명령, 채팅 플랫폼, 모델·음성·이미지·영상 프로바이더**를 모두 덮습니다.
- 플러그인은 내부를 뜯지 않고 Hermes 서비스를 씁니다. 채팅 기록 읽기, 진행 상황 게시, 자기 작업 스케줄링, 모델·툴 호출, 데이터 저장, 시크릿, OAuth 로그인까지 — 그리고 **실행 중인 프로필 안에만** 머뭅니다.
- **`TestHost`와 `FakeServices`** 로 실제 Hermes 홈이나 네트워크 없이 메모리에서 플러그인을 돌려볼 수 있습니다. `hermes plugins validate --require-sdk` 로 공개 SDK만 썼는지 검증합니다.

기존 플러그인은 `register(ctx)` 방식 그대로 계속 로드됩니다. 다만 새 Python 플러그인에는 그 방식이 **deprecated**로 표시됐습니다(제거 시점은 미정). 기존 자산이 깨지지 않는 대신, 새로 만드는 쪽은 SDK로 가라는 방향입니다.

---

## 4. 컴퓨터 유즈 — 클릭을 하나씩 묻지 않는다

가장 실무 체감이 큰 변경입니다. 이전에는 클릭 한 번마다 모델에게 돌아가 물었습니다. 이제는 **최대 16개의 클릭·키 입력을 한 번에 계획**해서 실행하고, 결과를 보고 판단합니다.

릴리스 노트가 밝힌 수치는 이렇습니다.

| 테스트 | 이전 | 이후 |
|:---|:---|:---|
| 오피스 작업 3종 | 191.3초 / 약 $1.218 | 159.4초 / 약 $0.989 |
| 자유 드로잉 1종 | 337.3초 / 약 $1.383 | 132.1초 / 약 $0.785 |

두 버전 모두 모든 과제를 완료했다고 합니다. 단, 각 버전 1회씩, 이 변경의 이전 빌드에서 GPT-6.3 Astra 저추론으로 잰 값이라 **표본이 작습니다**. 다른 자동화 도구 벤치마크처럼 절대 수치로 외우기보다 방향만 참고하는 게 맞습니다.

동작 자체도 안전해졌습니다. 지목한 버튼이 나타날 때까지 **기다렸다 누르고**, 라벨이 없거나 두 번 나오면 멈춰서 이미 한 일을 보고합니다. 창이 바뀌면 클릭 전에 **그 컨트롤이 아직 같은 것인지 다시 확인**합니다. 별도 실행 모드 없이 **일반 대화에서 그대로 동작**하고, 맥에서는 `CuaDriver.app`을 따로 설치할 필요가 없어졌습니다. 유휴 30분이 지나면 드라이버가 스스로 내려가 비용도 줄입니다.

---

## 5. 체감 속도: 음성 1~2초, 압축 0.1초

말로 쓰는 사람에게는 **Voice Chat** 응답 지연이 가장 큽니다. 말을 멈춘 뒤 첫 단어까지 **8.8~12.5초에서 1.2~2.2초**로 줄었습니다. GPT-Live, Grok Voice, Gemini Live, ElevenLabs Realtime을 지원하고, 말하는 도중에 조사 지시·방향 전환·취소가 됩니다.

긴 대화의 **압축(compaction)** 은 더 이상 기다리지 않습니다. 채팅이 차기 전에 요약을 **백그라운드에서 미리 만들어 두고**, 준비된 요약이 있으면 10~40초 걸리던 압축이 **약 0.1초**에 끝납니다. 기본값으로 켜져 있고 `compression.prepare_ahead: false` 로 끕니다. Codex 공식 로그인은 OpenAI 쪽 압축을 쓰는데, 60개 메시지 대화에서 `/compress`가 **52.6초 → 7.3초**였다는 라이브 테스트가 노트에 적혀 있습니다.

네트워크가 끊겨도 작업을 버리지 않습니다. 턴 도중 오프라인이 되면 "Waiting for network" 상태로 **최대 6시간** 기다렸다가 같은 요청을 이어갑니다(`agent.offline_wait_minutes: 0` 로 해제). `/goal`은 **20턴에서 250턴**으로 늘었고, 사람 답을 기다리던 목표는 답이 들어오면 스스로 재개합니다.

---

## 6. 여러 대의 컴퓨터를 '이름'으로 부린다

`hermes machines add devbox user@host` 로 SSH 머신을 이름으로 등록하면, **한 대화 안에서** 그 머신의 명령을 실행하고 파일을 고칠 수 있습니다. 원격·클라우드 에이전트가 앞에 있는 컴퓨터를 처음 쓰려고 하면 **허용 카드가 뜨고**, 허용 전에는 아무것도 실행되지 않습니다. About & Updates 화면에 머신별 버전과 개별 업데이트 버튼이 붙습니다.

Hermes Cloud로 옮길 때도 이제 **덮어쓰지 않고 나란히 추가**됩니다. `hermes cloud transfer`가 에이전트를 기존 것 옆에 얹고, 이름이 겹치면 바꿔줍니다. 프로바이더 로그인은 따라가지 않고, 봇은 꺼진 상태로, 스케줄은 일시정지 상태로 도착합니다. 예전 동작이 필요하면 `--replace`입니다.

![Hermes 데스크톱 앱 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v110-marquee-release-20261224/01-desktop.jpg)
*Hermes 데스크톱 앱 화면 (출처: hermes-agent.nousresearch.com)*

데스크톱 앱도 손봤습니다. 다음에 보낼 법한 문장이 **고스트 텍스트**로 뜨고(Tab으로 수락), 지난 프롬프트가 자동완성되며, 특정 메시지에 답장할 수 있습니다. 에이전트 70개가 사이드바에 있는 상태에서 채팅 클릭 반응이 **365ms → 약 70ms**, 45,000행 대화의 최신 메시지 표시가 **17.6초 → 0.75초**였다는 측정치가 있습니다. 다만 고스트 텍스트 제안은 **제안 1건당 모델 요청이 1회 더** 나갑니다. 원치 않으면 `display.prompt_suggestions: false` 로 끄는 게 맞습니다.

![Hermes 공식 사이트의 자동화 기능 소개 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-v110-marquee-release-20261224/02-automation.jpg)
*Hermes 공식 사이트의 자동화 기능 소개 화면 (출처: hermes-agent.nousresearch.com)*

---

## 7. 권한: 도구·수신자·동작 단위로 allow / ask / deny

보안 쪽 신규 기능 중 업무 자동화에 직접 쓸 만한 것은 **`approvals.tools`** 입니다. 메시지 발송, 파일 쓰기, 브라우저 동작, MCP 툴까지 **allow·ask·deny**를 정할 수 있고, **특정 수신자나 특정 동작 하나**로 좁힐 수 있습니다. 규칙이 여러 개 겹치면 **가장 엄격한 것이 이깁니다**. `hermes approvals test`로 미리 결과를 확인할 수 있고, 기본값은 규칙 없음입니다.

"업무용 메일은 A 에이전트에만 허용하고 B 에이전트는 막는다" 같은 구분이 설정 파일 한 줄로 가능해진 셈입니다. `/approvals preapproved` 는 승인 프롬프트가 뜰 상황이면 **아무것도 실행하지 않고 건너뛴 목록만 보고**합니다(클래식 CLI·메신저 한정, TUI·Desktop 미지원).

---

## 8. ⚠️ 업그레이드 전에 반드시 볼 것

이번 릴리스는 **기본값이 바뀐 항목이 많습니다.** 기능보다 이쪽을 먼저 읽어야 합니다.

**스킬 소스에서 skills.sh·ClawHub가 사라졌습니다.** 검색·설치·미리보기·스냅샷 가져오기·업데이트가 두 소스를 모두 거부합니다. 이미 설치한 스킬은 남지만 **업데이트를 받지 못합니다.** `skills-sh/...`, `clawhub/...` 경로를 쓰는 스크립트는 GitHub 경로로 바꿔야 합니다. 바로 전에 다룬 **'리더보드쿠프' 캠페인**(12월 21일 JFrog 공개, skills.sh 순위표를 악성 스킬 약 1만 개가 점령) 이후 나온 조치로 읽힙니다. 공급망을 끊는 판단 자체는 이해되지만, 그 소스에 의존하던 파이프라인은 **그대로 깨집니다.**

**폐기(revoked) 스킬은 `--force`로도 로드되지 않습니다.** 파일은 남으니 `hermes skills uninstall NAME` 으로 직접 지워야 합니다. 안내문에 "컴퓨터가 침해됐을 수 있다"고 적혀 있으면 스킬 삭제만으로는 부족합니다. **깨끗한 기기에서 비밀번호와 API 키를 교체**하라고 노트는 못 박습니다.

**터미널 명령이 Hermes·플러그인·MCP 헤더 시크릿을 더 이상 보지 못합니다.** 플러그인이 특정 환경변수를 써야 하면 `terminal.env_passthrough`로 열어줘야 합니다. 편해 보이는 이전 동작에 기대고 있었다면 여기서 끊깁니다.

그 밖의 변경입니다.

| 변경 | 내용 |
|:---|:---|
| **LSP 기본 꺼짐** | 언어 서버가 스스로 시작·다운로드하지 않습니다. 한 사례에서 **92GiB**를 쓴 것이 원인. `hermes config set lsp.enabled true`로 복구 |
| **예약 작업 제안 기본 켜짐** | Hermes가 크론잡을 제안합니다. `cron.proactive: false`로 끔 |
| **에이전트 명령 CPU 우선순위 하향** | Linux·macOS에서 빌드·테스트가 Hermes에 CPU를 양보합니다 |
| **플러그인 자동 업데이트** | 매일 안전 업데이트 적용. `hermes plugins auto-update off` |
| **목표 250턴** | `goals.max_turns`로 비용 상한을 걸어두는 편이 안전 |
| **음성 메모 유료 API** | 키가 있다는 이유만으로 유료 전사기를 쓰지 않습니다. `stt.provider`로 고정 |
| **`hermes proxy`** | 시작 시 출력한 토큰을 클라이언트가 보내야 합니다 |
| **Docker** | 홈 폴더를 workspace로 마운트하지 않습니다 |
| **대시보드** | 1회용 링크로 열립니다. 프록시 뒤라면 `dashboard.public_url` |
| **원격 릴레이** | `wss://`만 허용 |
| **NeMo Relay 1.x** | 구버전 플러그인·Guardrails·캐시 설정 마이그레이션 필요(`hermes doctor`가 보고) |
| **Photon** | Node 24 이상 필요 |
| **xAI 모델 정리** | 폐기 모델은 `hermes migrate xai --apply` |
| **Google Workspace** | 신규 설치에서는 선택 스킬로 이동 |

보안 패치도 함께 들어갔습니다. 대시보드가 페이지에 세션 토큰을 심지 않게 됐고, git review 라우트의 옵션 인젝션(GHSA-jhq9-2fj9-wjvq)이 막혔습니다. 저장소 설정으로 Hermes의 자동 git이 프로그램을 실행할 수 없게 됐고, 가져온 프로필은 보낸 사람의 승인을 물려받지 않습니다. Slack·Telegram 대화를 Desktop에서 열었을 때 **사용자 컴퓨터에서 명령이 실행되던 경로**도 닫혔습니다.

---

## 9. 솔직히 아쉬운 점

- **비용이 기능을 따라옵니다.** 영상 생성은 FAL 과금이고 원본 풋티지까지 청구되는 모델이 있습니다. 고스트 텍스트 제안은 요청 1회를 더 씁니다. 예약 작업 제안, 목표 250턴도 과금과 직결됩니다. 업그레이드 직후에는 **상한값 세 개(`goals.max_turns`, `display.prompt_suggestions`, `cron.proactive`)를 먼저 점검**하는 게 순서입니다.
- **스킬 생태계가 한 번 잘렸습니다.** skills.sh·ClawHub 제거는 옳은 방향이지만, 그 대가를 사용자가 치릅니다.
- **성능 수치는 대부분 소규모 실측입니다.** "1회씩 측정", "로컬 테스트", "이전 빌드 기준"이라는 단서가 붙은 값이 많습니다. 큰 흐름은 믿을 만하지만 절대치로 인용하기는 이릅니다.
- **릴리스 노트가 방대합니다.** 10만 자가 넘습니다. 하이라이트를 먼저 읽고, 업그레이드 노트를 두 번째로, 나머지는 검색으로 훑는 편이 현실적입니다.

---

## 10. 업데이트 방법

| 환경 | 방법 |
|:---|:---|
| CLI | `hermes update` 또는 설치 스크립트 재실행 |
| Docker / Hermes Cloud | `nousresearch/hermes-agent:stable` (또는 `:latest`) 풀 후 컨테이너 재생성 |
| Desktop | 인앱 업데이터 또는 릴리스 테이블에서 수동 다운로드 |
| Microsoft Store | Store를 통한 업데이트 |

업무용 인스턴스라면 카나리 채널에서 하루 돌려보고 안정 채널로 넘기는 편이 안전합니다. 특히 **터미널 환경변수 노출과 스킬 소스**는 되돌리기 어려운 변경이라, 스테이징 프로필에서 먼저 확인하는 걸 권합니다.

---

## 마무리

이번 v1.1.0은 "기능이 늘었다"보다 **"끊기는 지점을 줄였다"** 로 읽히는 릴리스입니다. 클릭을 묶어 계획하고, 요약을 미리 만들고, 네트워크가 끊겨도 6시간을 기다리고, 말로 방향을 바꿉니다. 크론잡을 돌리며 승인 대기와 타임아웃에 지쳐 있던 분들이라면 체감이 클 부분입니다.

대신 **skills.sh·ClawHub 제거와 기본값 변경**은 업그레이드 전에 반드시 확인하시고, 영상 생성은 상한을 먼저 걸어두고 켜시길 권합니다. 자동화 파이프라인을 운영하는 분들이라면 하이라이트보다 업그레이드 노트를 먼저 읽는 습관이 이번 버전에서 특히 값을 합니다.

### 출처

- [NousResearch/hermes-agent — Release v1.1.0 "The Marquee Release" (2026.12.23)](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)
- [Hermes Agent 공식 사이트 (hermes-agent.nousresearch.com)](https://hermes-agent.nousresearch.com/)
- [Hermes Plugin SDK 가이드 (공식 문서)](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins/sdk-guide)
- [JFrog Security Research — LeaderboardCoup (2026.12.21)](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)

#HermesAgent #v1.1.0 #MarqueeRelease #NousResearch #컴퓨터유즈 #플러그인SDK #VoiceChat #압축요약 #skills.sh #업무자동화 #AI에이전트 #2026년12월
