---
layout: post
title: "Hermes Mobile 정식 출시 — 폰에서 에이전트 승인·음성 지시·SSH까지 (2026.12.16)"
date: 2026-12-17 07:56:00 +0900
categories: [career]
tags: [헤르메스에이전트, HermesAgent, HermesMobile, 모바일앱출시, 원격승인, 라이브모드, SSH, NousResearch, AI에이전트, 업무자동화, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-mobile-launch-ios-android-20261216/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-mobile-launch-ios-android-20261216/00-card.jpg
description: "2026년 12월 16일(현지) Nous Research가 Hermes Mobile을 아이폰·아이패드·안드로이드에 정식 출시했습니다. 10월 31일 TestFlight·Firebase 클로즈드 베타 이후 약 7주 만의 정식 공개로, 앱은 자체 실행기가 아니라 Hermes 게이트웨이(자가 호스팅 또는 Hermes Cloud)에 붙는 인증 클라이언트입니다. 도구 호출 승인 카드, Live Mode 음성, SSH·Mosh 터미널, 루틴 관리, 여러 머신 전환이 들어갔고 iOS·iPadOS 26.0 이상, 안드로이드 9 이상을 요구합니다. 9120 포트 노출 금지·Tailscale Serve 권장 같은 연결 보안 규칙과 앱스토어 인앱 가격이 웹 대비 약 50% 높다는 점, 같은 날 배포된 v1.0.5까지 정리했습니다."
---

AI 에이전트를 실사용하다 보면 병목이 모델 성능이 아니라 **승인 대기**에서 생기는 경우가 많습니다. 크론잡을 돌리고 있으면 새벽에 걸어둔 작업이 "이 명령 실행해도 됩니까" 카드 하나 때문에 몇 시간째 멈춰 있는 일도 드물지 않습니다. 자동화 파이프라인을 운영하는 입장에서는 **화면 앞을 비울 수 없다는 것**이 사실상 가장 큰 제약입니다.

그 제약을 정면으로 건드리는 제품이 나왔습니다. 2026년 12월 16일(현지시간), Nous Research가 **Hermes Mobile**을 iOS·iPadOS·안드로이드에 정식 출시했습니다. 10월 30일 뉴욕 NousCon에서 공개되고 다음 날 TestFlight·Firebase App Distribution으로 열린 클로즈드 베타가 약 7주 만에 끝나고, 앱스토어와 구글 플레이에 올라간 것입니다. Nous 측은 별도 블로그 포스트 없이 X 게시물과 제품 페이지로만 발표했습니다.

![Hermes Mobile 공식 대표 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-mobile-launch-ios-android-20261216/00-hero.jpg)
*Hermes Mobile 공식 대표 이미지 (출처: hermes-agent.nousresearch.com/mobile, Nous Research)*

요구 사양은 **iOS·iPadOS 26.0 이상 또는 안드로이드 9 이상**입니다. 중국 본토 iOS 앱스토어에는 올라가지 않았습니다. 참고로 앱스토어 앱 ID는 `id6807440627`, 안드로이드 패키지 이름은 `ai.nousresearch.hermes.mobile`입니다.

## 1. 앱은 '실행기'가 아니라 게이트웨이 클라이언트다

가장 먼저 짚어야 할 구조입니다. **에이전트 런타임은 폰에 올라가지 않습니다.** Hermes Mobile은 Hermes **게이트웨이**에 붙는 인증된 원격 클라이언트입니다. 게이트웨이는 자가 호스팅 PC·서버에 있거나, Nous Portal의 **Hermes Cloud** 인스턴스에 있습니다.

이유는 명확합니다. 모바일 OS는 백그라운드 실행을 강하게 제한합니다. 모델 호출을 걸고, 도구 결과를 기다리고, 사람 승인을 요청하면서 24시간 살아 있어야 하는 프로세스를 폰에 두는 건 구조적으로 불리합니다. 그래서 Hermes는 실행을 게이트웨이에 남겨두고, 폰은 **활동을 보여주고 결정을 받아내는 표면**만 담당합니다. API 키, 셸 세션, 도구 권한, 메모리도 전부 게이트웨이 쪽에 붙어 있습니다.

같은 게이트웨이가 데스크톱 앱, 새 Webapp, CLI, 메신저 채널을 모두 서빙합니다. 즉 **이미 Hermes Agent를 돌리고 있는 환경이라면 앱만 설치해 페어링하면 같은 메모리·스킬·세션을 그대로 이어서 씁니다.** 반대로 처음 시작하는 경우에는 앱보다 게이트웨이가 먼저입니다.

| 클라이언트 | 상태 | 주 역할 |
|---|---|---|
| Hermes Mobile | 정식 출시(GA) | 원격 대화, 승인, 음성, 터미널 접근 |
| Hermes Desktop | 재디자인 | 에이전트·도구·봇·루틴 제어 |
| Hermes Web | 신규 | 브라우저에서 기존 배포 접속 |
| CLI | 유지 | 서버 로컬 작업 |

## 2. 폰에서 무엇을 할 수 있나

정식 출시와 함께 공개된 기능은 다음과 같습니다.

- **대화** — 에이전트와 채팅하고 작업 진행 상황을 따라갑니다.
- **승인** — 도구 호출 요청을 검토·승인·거부합니다. 이번 GA의 핵심입니다.
- **음성** — **Live Mode**로 말로 지시하고 응답을 듣습니다.
- **터미널** — **SSH 또는 Mosh**로 원격 명령줄에 붙습니다.
- **멀티모달 입력** — 텍스트, 음성, 이미지, 문서를 보냅니다.
- **에이전트 관리** — 봇과 루틴을 폰에서 확인하고 켜고 끕니다.
- **동기화** — 행동, 메모리, 대화 기록이 클라이언트 사이에서 공유됩니다.

![Hermes Mobile 채팅 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-mobile-launch-ios-android-20261216/02-chat.jpg)
*Hermes Mobile 대화 화면 (출처: hermes-agent.nousresearch.com/mobile, Nous Research)*

베타 테스터 평점은 4/5로 알려졌고, 대시보드와 초기 설정이 호평을 받았다고 합니다. 참고로 Hermes Agent 본체는 MIT 라이선스 오픈소스이고 GitHub 스타는 약 26만 5천 개 수준입니다.

## 3. 승인 흐름 — 기본이 'smart'라는 점을 알아야 한다

승인 모드는 세 가지이고 **기본값은 smart**입니다. smart 모드에서는 두 번째 모델이 명령 위험도를 판단해 **저위험으로 판단한 명령을 자동 승인**합니다.

외부 매체가 실제로 돌려본 결과가 눈에 띕니다. `/tmp/mobile-demo` 폴더를 만들고 지운 뒤 `rm -rf`로 삭제하라고 지시했을 때, **smart 모드에서는 프롬프트 없이 그대로 실행**됐습니다. 같은 프롬프트를 manual 모드로 바꾸자 **Reject / Always allow / Run** 버튼이 있는 승인 카드에서 멈췄고, Run을 누르면 약 14초 뒤 작업이 끝났습니다.

```bash
hermes config set approvals.mode manual
```

즉 **실제 파일이 있는 환경이라면 manual로 바꿔두는 편이 안전**합니다. smart 모드는 편하지만, "폰에서 승인하겠다"는 목적 자체가 위험한 명령을 사람이 보고 막는 데 있으니 기본값을 그대로 두는 건 목적과 어긋납니다.

## 4. 루틴은 문장 한 줄로 만들어진다

앱의 Routines 화면은 "언제 무엇을 할지"를 문장으로 요청하면 스케줄러 항목으로 바꿔줍니다. 외부 매체 실측에서는 "평일 오전 7시(오클랜드 시간)에 날짜와 오늘 먼저 볼 것 한 문장을 담은 브리프를 보내라, 루틴으로 설정해라"는 한 문장으로 **약 30초 만에 루틴이 생성**됐고, `hermes cron list`에서 평일 오전 7시, 다음 실행 12월 18일로 활성 상태가 확인됐습니다.

기억해 둘 점은 **기본 전달 대상이 Hermes inbox**라는 것입니다. 폰 푸시가 아닙니다. 푸시로 받으려면 페어링과 푸시 릴레이 설정이 필요합니다.

![Hermes Mobile 루틴 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-mobile-launch-ios-android-20261216/03-routines.jpg)
*Hermes Mobile 루틴 설정 화면 (출처: hermes-agent.nousresearch.com/mobile, Nous Research)*

## 5. 연결과 보안 — 9120 포트를 인터넷에 열지 말 것

여기가 이번 출시에서 가장 실무적인 부분입니다. 게이트웨이 Webapp은 **9120 포트**를 듣습니다. 문서는 이 포트를 **127.0.0.1에 바인드한 상태로 두고, 앞에 사설 링크를 두라**고 안내합니다.

| 항목 | 권장 | 금지 |
|---|---|---|
| 노출 방식 | Tailscale Serve (권장), 이름 있는 Cloudflare Tunnel | Tailscale Funnel, 9120 직접 포트포워딩 |
| 바인드 주소 | 127.0.0.1 유지 | 0.0.0.0 개방 |
| 로그인 | Nous Portal 계정 | 기본 아이디·비밀번호 (문서에서 비권장) |

실측 기사에 따르면 호스트를 0.0.0.0으로 열면 Hermes가 로그인 제공자 없이는 서빙을 거부했고, 인증 없이 두면 상태 엔드포인트만 응답하고 세션·루틴·커넥터 엔드포인트는 401을 돌려줬습니다.

**페어링과 푸시**는 공식 플러그인 `hermes-mobile-app-connector`가 담당합니다. Hermes 0.23.6부터 프로필에 기본 설치되어 있고, 실측 시점 버전은 2.0.3이었습니다. 푸시 미리보기는 **AES-256-GCM으로 종단간 암호화**된 뒤 릴레이를 거쳐 Apple·Google 푸시 서비스로 전달되고, 암호화에 실패하면 내용 없이 알림만 보냅니다.

**기기 접근**은 아직 조심해야 합니다. 플러그인 카탈로그에는 캘린더·리마인더·헬스·연락처·위치·알람·타이머용 모바일 도구셋이 올라와 있지만, 문서 FAQ는 이 기기 접근 통합이 **아직 활성화되지 않았고 모든 에이전트는 기기 접근 없이 시작**한다고 밝힙니다.

그리고 원칙 하나. **승인 권한이 있는 폰은 곧 승인 권한 그 자체**입니다. 폰을 잃어버리면 그 안에 들어 있는 게이트웨이 접근 권한도 잃어버린 것입니다. 기기 잠금, 게이트웨이 인증, 필요 시 즉시 페어링 해제까지 같이 설계해 두는 편이 좋습니다.

## 6. Machines — 여러 기기를 한 앱에서

앱의 Machines 화면은 **Hermes Cloud 인스턴스, 집 서버, PC, 노트북**을 한 목록에 놓고 전환합니다. 여기에 맞춰 같은 날 배포된 **v1.0.5**에는 **이름 붙인 SSH 머신을 에이전트 기기로 등록**하는 기능과 `hermes machines` 명령이 들어갔습니다. "폰에서 게이트웨이 하나만 본다"에서 "폰에서 여러 머신을 오간다"로 넘어가는 변경입니다.

![Hermes Mobile Machines 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-mobile-launch-ios-android-20261216/01-machines.jpg)
*Hermes Mobile Machines 화면 — 홈 서버, PC, 노트북, Hermes Cloud (출처: hermes-agent.nousresearch.com/mobile, Nous Research)*

## 7. 비용 — 앱은 무료, 앱스토어 인앱은 50% 비싸다

- 앱 다운로드 자체는 **무료**입니다.
- **자가 호스팅 게이트웨이는 구독이 필요 없습니다** (문서 기준).
- **Hermes Cloud**를 쓰려면 플랜이나 크레딧이 필요합니다. 유료 Nous Portal 플랜에는 Cloud 에이전트 1개가 포함됩니다.

| 플랜 | 웹 가격 | 앱스토어 인앱 |
|---|---|---|
| Plus (4GB RAM·25GB 디스크) | $20/월 | $29.99 |
| Super (4GB RAM·100GB 디스크) | $100/월 | $149.99 |
| Ultra (8GB RAM·100GB 디스크) | $200/월 | $299.99 |

유료 플랜은 크레딧 10% 보너스가 붙고, Cloud 에이전트 배포에는 $2 크레딧 또는 활성 플랜이 필요합니다. 앱스토어 크레딧 팩도 $14.99에 $10 크레딧처럼 웹보다 비쌉니다. **앱 인앱 결제는 웹 가격 대비 약 50% 높습니다.** 웹 구독이 이미 있으면 앱은 상점 화면을 숨깁니다. 클라우드를 쓸 생각이라면 **웹에서 결제하는 쪽이 명확히 저렴**합니다.

참고로 일부 매체는 로컬 사용에도 월 $9.99·주 $4.99 요금이 붙는다고 보도했지만, 스토어 리스팅과 Nous 문서에서는 확인되지 않았습니다. 문서는 자가 호스팅 연결을 무료로 설명합니다. 결제 전에 공식 문서와 스토어 페이지를 직접 확인하는 편이 안전합니다.

![Hermes Mobile 제공자 선택 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-mobile-launch-ios-android-20261216/04-providers.jpg)
*Hermes Mobile 제공자 선택 화면 — Nous Portal, ChatGPT, Anthropic, xAI, OpenRouter (출처: hermes-agent.nousresearch.com/mobile, Nous Research)*

## 8. 같은 날 v1.0.5 안정판도 나왔다

모바일 GA와 같은 날 **Hermes Agent v1.0.5 안정판**이 배포됐습니다. v1.0.4 이후 창에 **1,413개 비머지 커밋, 1,694개 변경 파일, 358개 머지 PR, 44개 종료 이슈**가 들어 있습니다. 기능 목록은 앞서 말한 SSH 머신 등록과 `hermes machines` 명령, 데스크톱 긴 대화 스크롤 유지, 플러그인별 자동 백그라운드 리뷰 제외, 사이드바 호버 동작 옵션, 완료음 볼륨 조절 등입니다.

직전 **v1.0.4**는 12월 13일 태그 기준으로 v1.0.3 이후 146개 머지 PR을 묶은 패치였습니다. v1.1.0에서 v1.0.0 이후 전체 큐레이트 노트가 나온다고 예고돼 있으니, 지금 목록은 부분 목록으로 보면 됩니다.

업데이트 경로는 환경별로 이렇습니다.

| 환경 | 방법 |
|---|---|
| 데스크톱(.dmg/.msix/.AppImage) | 인앱 업데이터 또는 릴리스 테이블 수동 다운로드 |
| Microsoft Store | 스토어 업데이트 |
| CLI | `hermes update` 또는 설치 원라이너 재실행 |
| Docker / Hermes Cloud | `nousresearch/hermes-agent:stable` (또는 `:latest`) |

## ⚠️ 사칭 앱 주의

Nous Research는 Hermes 브랜드를 붙인 무관한 앱들이 돌아다닌다고 경고했습니다. 실제로 베타 시절에는 앱스토어 검색 결과에 비공식 클라이언트가 섞여 있었습니다. **설치는 반드시 공식 페이지(`hermes-agent.nousresearch.com/mobile`)의 링크를 통해** 하세요. 안드로이드 패키지 이름은 `ai.nousresearch.hermes.mobile`이고, iOS는 `id6807440627`입니다.

## 정리 — 누구에게 의미가 있나

- **승인 때문에 화면을 못 뜨는 경우**: 승인 카드가 폰으로 오고, 거부·항상 허용·실행을 그 자리에서 고를 수 있습니다.
- **이미 Hermes Agent를 돌리고 있는 경우**: 앱만 설치해 페어링하면 메모리·스킬·세션을 그대로 이어 씁니다. 추가 구독은 필요 없습니다.
- **여러 머신을 오가는 경우**: Machines 목록과 `hermes machines`, SSH 머신 등록이 이번 창에서 정리됐습니다.
- **처음 시작하는 경우**: 앱보다 게이트웨이가 먼저입니다. 게이트웨이 없이 앱만 깔면 빈 화면입니다.
- **클라우드를 결제할 생각인 경우**: 앱 인앱보다 웹 구독이 약 50% 저렴합니다.

가성비 좋은 구성부터 찾는 분들이라면, **자가 호스팅 게이트웨이 + Tailscale Serve + manual 승인 모드** 조합이 추가 요금 없이 이번 출시의 이점을 거의 다 가져가는 방법입니다. 유료 클라우드가 꼭 필요한 경우가 아니라면 이 조합으로 먼저 써보고, 밖에서 폰으로 승인을 받아야 하는 상황이 잦다면 그때 Hermes Cloud를 얹는 순서가 합리적입니다. 가성비 좋은 제품 찾는 분께 추천합니다.
