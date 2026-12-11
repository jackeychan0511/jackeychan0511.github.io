---
layout: post
title: "오픈클로(OpenClaw) × 구글 AI 울트라 — API 키 없이 Gemini 쓰는 구독 연동, 조건과 제약 정리"
date: 2026-12-11 09:52:00 +0900
categories: [career]
tags: [OpenClaw, 오픈클로, 구글AI울트라, GoogleAIUltra, Gemini, 제미나이, 구독연동, 모델프로바이더, 업무자동화, AI에이전트, 자동화파이프라인, 크론잡, 요금정책, 파일럿, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-google-ai-ultra-20261211/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-google-ai-ultra-20261211/00-card.jpg
description: "2026년 12월 10일 OpenClaw가 Google AI Ultra 구독을 그대로 에이전트 모델로 쓰는 파일럿을 열었습니다. 2026.12.6 이상에서 구글 계정 로그인만 하면 Gemini 4 Hydrogen·Neon·Carbon 등 5개 모델을 추가 API 청구 없이 월 토큰 한도 안에서 쓸 수 있습니다. 다만 개인 Ultra 구독자만 대상이고, 이미지·영상·음악 생성과 메모리 임베딩은 여전히 API 키가 필요합니다. 파일럿은 2027년 1월 9일 종료 예정입니다."
---

![OpenClaw 구글 AI 울트라 연동 발표](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-google-ai-ultra-20261211/00-hero.jpg)
*OpenClaw 공식 블로그의 Google AI Ultra 연동 발표 (출처: openclaw.ai/blog/oc-google-ai-ultra)*

> **📌 한줄 요약:** 12월 10일, **OpenClaw가 Google AI Ultra 구독을 에이전트 모델 실행 경로로 연결**했습니다. `2026.12.6` 이상에서 **구글 계정으로 로그인만 하면** Gemini 4 Hydrogen·Neon·Carbon과 Flash-Lite 계열 **5개 모델**을 **추가 API 청구 없이** 월 토큰 한도 안에서 씁니다. 조건은 **개인 Ultra 구독자**뿐이고, **이미지·영상·음악 생성·임베딩은 여전히 API 키**가 필요합니다. 파일럿은 **2027년 1월 9일 종료** 예정입니다.

---

## 릴리스 노트보다 무게가 다른 발표

OpenClaw는 석 달째 주 단위로 릴리스가 올라옵니다. 대부분은 "고쳤습니다" 목록이고, 그 사이에 가끔 **요금과 실행 경로를 바꾸는 발표**가 끼어 있습니다.

이번 건이 후자입니다. 새 기능이 하나 붙은 게 아니라, **에이전트에 모델을 공급하는 방식**이 하나 늘었습니다. 그동안 OpenClaw에 Gemini를 붙이는 방법은 사실상 **API 키** 하나였습니다. 토큰을 쓴 만큼 청구되는 구조라, 자동화 파이프라인을 오래 돌릴수록 비용이 계속 늘어나는 쪽입니다.

이제 **이미 내고 있는 구독료 안에서** 모델을 돌리는 경로가 생겼습니다. OpenClaw 공식 블로그는 이렇게 표현합니다.

> **Google AI Ultra subscribers can now connect their Claw directly to their existing subscription and put Gemini to work immediately as their personal AI agent.**

**"API 키도, 추가 API 청구서도 없다"** 는 문장이 발표의 핵심입니다.

문제는 이게 **아무 제한 없는 무제한 요금제가 아니라는 점**입니다. 대상 계정이 정해져 있고, 되는 기능과 안 되는 기능이 갈리고, **파일럿 종료일**까지 박혀 있습니다. 그래서 이번 글은 "좋다"로 끝내지 않고, **어디까지 되고 어디서 막히는지**를 순서대로 정리했습니다.

![OpenClaw Google AI Ultra 문서](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-google-ai-ultra-20261211/01-docs-provider.jpg)
*OpenClaw 공식 문서의 Google AI Ultra plan 페이지 (출처: docs.openclaw.ai/providers/google-ai-ultra-plan)*

---

## 1. 무엇이 열렸나 — 구글 계정 로그인 = Gemini 5개 모델

구조부터 보면 이렇습니다. **Google AI Ultra 플랜과 Gemini API 키는 같은 `google` 프로바이더의 두 가지 로그인 방식**입니다. 그래서 모델 참조 이름은 그대로 `google/<model>`을 씁니다. 설정 파일을 통째로 고칠 일은 없습니다.

연결 방법은 세 갈래입니다.

| 경로 | 방법 |
|---|---|
| Control UI | `Models → Add a provider → Google → Sign in with Google (AI Ultra)` |
| CLI | `openclaw models auth login --provider google` (`--set-default` 붙이면 `google/gemini-4-hydrogen`이 기본 모델로) |
| 채팅 | **비공개 채팅**에서 `/login google` |

구글 쪽 동의 화면에 **OpenClaw**가 표시되는지 확인하라고 문서가 못 박습니다. Antigravity 로그인이나 토큰을 재사용하면 안 된다는 경고도 함께 붙습니다. 같은 프로바이더라도 **다른 앱의 인증을 빌려 쓰는 구조가 아니라는 뜻**입니다.

플랜에서 쓸 수 있는 모델은 **딱 다섯 개**입니다.

| 모델 | 참조 이름 | 언제 고르나 |
|---|---|---|
| Gemini 4 Hydrogen | `google/gemini-4-hydrogen` | 빠른 일상 작업 |
| Gemini 4 Neon | `google/gemini-4-neon` | 코딩·도구 사용·균형 추론의 기본값 |
| Gemini 4 Carbon | `google/gemini-4-carbon` | 어려운 추론 |
| Gemini 3.5 Flash-Lite | `google/gemini-3.5-flash-lite` | 짧은 요약·제목·가벼운 작업 |
| Gemini Flash-Lite | `google/gemini-flash-lite-latest` | 짧은 요약·제목·가벼운 작업 |

문서가 주는 실무 팁이 하나 있습니다. **일상 작업은 Hydrogen이나 Flash-Lite로 돌려 한도를 아끼고, 큰 추론 모델은 필요할 때만** 쓰라는 것입니다. 같은 월 한도를 나눠 쓰는 구조라, 모델 선택이 곧 소진 속도가 됩니다. 작업이 바뀌면 세션도 새로 시작하라고 권합니다.

> **✅ 체크할 것:** 기존에 Telegram·Slack 봇을 `google/...` 모델로 돌리고 있었다면, 로그인을 추가해도 **기본 모델은 바뀌지 않습니다.** 문서도 "서명인은 기본 모델을 바꾸지 않는다"고 명시합니다. 기본값을 플랜 모델로 넘길지, API 키 경로를 남길지는 직접 정해야 합니다.

---

## 2. 아무나 되는 게 아닙니다 — 대상 계정이 갈립니다

여기가 이번 발표에서 제일 먼저 확인해야 할 부분입니다. **Ultra를 결제하고 있어도 계정 종류에 따라 막힙니다.**

| 계정·플랜 | 파일럿 참여 |
|---|---|
| 개인 `@gmail.com`, Ultra 개인 구독자 | **가능** |
| 유료 패밀리 플랜의 **결제 관리자** | **가능** |
| 패밀리 플랜을 공유받는 구성원 | 불가 |
| Google AI Pro / AI Plus / 미구독 | 불가 |
| Workspace / Education / Ultra for Business | 불가 (**API 키 사용**) |

추가 조건도 붙습니다. **만 18세 이상**, 그리고 **Google AI Ultra와 Gemini API를 모두 지원하는 지역**이어야 합니다. 지역 문제로 막히면 VPN이나 프록시가 지원하지 않는 지역을 경유하고 있지 않은지 확인하라고 안내합니다.

패밀리 플랜 쪽은 한 겹 더 까다롭습니다. **공유 패밀리 플랜을 받으면서 별도로 자기 Ultra 구독을 가진 경우에도 구글 동의가 거부될 수 있다**고 문서가 적어 둡니다. 이 경우에는 API 키를 쓰거나, 공유를 받지 않는 개인 계정을 쓰는 쪽이 현실적입니다.

![OpenClaw Google AI Ultra 자격 조건 문서](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/openclaw-google-ai-ultra-20261211/02-docs-detail.jpg)
*자격 조건과 로그인 절차, 모델 목록이 정리된 공식 문서 (출처: docs.openclaw.ai)*

> **✅ 체크할 것:** 회사 계정(Workspace)으로 Ultra를 쓰는 조직이라면 **이번 파일럿 대상이 아닙니다.** 업무용으로 Gemini를 붙이려면 기존처럼 **Gemini API 키** 경로를 유지해야 합니다. 개인 계정으로 업무 자동화를 돌리는 구성이라면, 그 계정이 패밀리 공유를 받고 있지 않은지부터 확인하는 게 순서입니다.

---

## 3. 요금 구조 — '한도'는 하나이고, 여러 앱이 같이 씁니다

"추가 청구 없다"는 말이 **무제한**을 뜻하지 않습니다. 문서의 설명은 이렇습니다.

> **Google AI Ultra plan has one monthly token allowance shared across all plan models, with a discount for cache hits. Other connected eligible apps draw from the same allowance.**

**월 토큰 한도가 하나**이고, 그 한도를 **모든 플랜 모델이 함께** 씁니다. 캐시 적중분은 할인이 붙습니다. 그리고 **연결된 다른 eligible 앱들도 같은 한도를 끌어다 씁니다.** 즉 OpenClaw에서 많이 쓰면 다른 쪽에서 쓸 몫이 줄어듭니다.

반대로, **Gemini 앱·AI Studio·Antigravity의 한도와는 별개**입니다. 이 구분이 중요합니다. "Gemini 앱에서 한도가 남아 있는데 왜 OpenClaw는 막히지?" 하는 상황이 생기지 않도록, 한도를 **앱별이 아니라 플랜 단위**로 봐야 합니다.

한도를 다 쓰면 OpenClaw가 **구글의 갱신 카운트다운을 그대로 보여줍니다.** "12일 4시간 뒤 갱신됩니다" 같은 식입니다. 카운트다운을 구글이 주지 않으면 그 문장은 생략됩니다. 짧은 구간 요청 한도(버스트)는 월 한도와 별개로 관리되고, 이때는 평소의 짧은 백오프로 재시도합니다.

주의할 문장이 하나 더 있습니다. **월 한도에 걸린 상태는 버스트 재시도 루프를 시작하지 않습니다.** 즉 한도 소진을 "잠깐의 속도 제한"으로 오해하고 계속 재시도하는 구조가 아니라는 뜻입니다.

### API 키와 같이 쓸 때의 순서

플랜 로그인과 API 키를 **동시에** 등록할 수 있습니다. 이때 규칙은 명확합니다.

- **모델 요청은 플랜이 먼저.** 둘 다 있으면 플랜을 씁니다.
- **이미지·영상·음악 생성은 API 키.** 플랜이 커버하지 않습니다.
- **메모리 임베딩, 오디오·영상 이해, TTS도 API 키.**
- **이미지 이해는 플랜으로 가능.** 플랜 모델을 골라야 합니다.

그리고 자동화 운영에서 가장 중요한 문장이 이겁니다.

> **No surprise billing for model requests. Without an explicit auth order that includes both routes, a plan model request never moves to your Gemini API key.**

**명시적으로 인증 순서(auth order)에 API 키 프로파일을 넣지 않으면, 플랜 모델 요청은 API 키로 넘어가지 않습니다.** 한도 초과든 로그인 만료든 마찬가지입니다. 이게 안전장치이자 함정입니다.

- **안전한 쪽:** 한도를 다 써도 청구서가 튀지 않습니다. 그냥 실패합니다.
- **함정:** "플랜이 막히면 키로 넘어가겠지"라고 기대하면 안 됩니다. 백업으로 쓰려면 `openclaw models auth order set --provider google <plan-profile> <key-profile>`처럼 **직접 순서에 넣어야** 합니다.

---

## 4. 크론잡 입장에서 진짜 중요한 부분 — 로그인 만료

자동화 파이프라인을 운영하는 쪽에서 이번 발표를 읽을 때, 모델 목록보다 먼저 봐야 할 문장이 있습니다.

> **A run that starts after the sign-in has ended, for example a cron job, fails with a sign-in error and then tries your configured model fallbacks. It never waits for a prompt.**

**로그인이 끝난 뒤에 시작한 실행(예: 크론잡)은 로그인 오류로 실패하고, 그다음 설정된 모델 폴백을 시도합니다.** 그리고 **프롬프트를 기다리지 않습니다.** 사람이 없으니 당연한 동작이지만, 결과는 이렇습니다.

| 상황 | 실제 동작 |
|---|---|
| 로그인 만료 후 크론잡 시작 | 로그인 오류 → **설정된 폴백 모델로 시도** |
| 폴백 없음 | 그 회차는 **실패로 종료** |
| 복구 방법 | 게이트웨이에서 **다시 로그인** (같은 계정이면 설정 유지) |

구글 쪽에서 로그인 종료일을 정하면 `Models → Providers`의 계정 행에 **"Sign in again by <날짜>"** 가 표시됩니다. 그 날짜가 지나면 행이 **"Sign-in expired"** 로 바뀌고 다시 로그인 버튼이 뜹니다.

자동화를 오래 굴리는 입장에서 이건 **새로운 유지보수 항목**입니다. API 키는 폐기하지 않는 한 계속 돌지만, **구독 로그인은 만료가 있고 갱신 주체가 사람**입니다.

> **✅ 체크할 것:** 플랜 로그인을 주 경로로 쓰기로 했다면, ① **폴백 모델을 반드시 지정**해 두고, ② 로그인 만료 알림을 어디서 받을지 정하고, ③ 만료일을 캘린더에 넣어 두는 편이 안전합니다. 조용히 실패하는 잡은 다음 날 로그를 보고 나서야 알게 됩니다.

로그인 자체의 제약도 몇 가지 있습니다.

- **로그인은 게이트웨이 호스트에 저장**되고, 게이트웨이가 구글과 직접 통신합니다.
- **기기 키에 묶입니다.** 다른 컴퓨터의 로그인을 복사해 오면 `This Google sign-in is not bound to this device`로 거부됩니다.
- **유효 시간은 10분.** 브라우저가 게이트웨이와 다른 컴퓨터에 있으면 `127.0.0.1:8787` 주소를 복사해 붙여넣는 방식으로 마무리합니다.
- 채팅으로 보낸 로그인 주소는 저장 기록에서 **`[Google sign-in address hidden · <id>]`로 치환**됩니다.
- 계정 여러 개를 붙일 수 있고, 각 계정은 **이메일로 라벨**이 붙습니다.

시계가 어긋난 호스트에서 `invalid_grant`나 `invalid_dpop_proof`가 나면, NTP로 시계를 맞추고 그 호스트에서 다시 로그인하라고 안내합니다. 컨테이너나 VM에서 돌리는 경우에 실제로 부딪히는 지점입니다.

---

## 5. 되는 것과 안 되는 것 — 기능별로 갈립니다

"Gemini를 구독으로 쓴다"는 말이 **모든 Gemini 기능**을 뜻하지는 않습니다. 문서 기준으로 정리하면 이렇습니다.

| 기능 | 플랜 로그인 |
|---|---|
| 텍스트 추론·코딩·도구 사용 | **가능** |
| 이미지 **이해**(입력) | **가능** (플랜 모델 선택 시) |
| Gemini 웹 검색 그라운딩 | **가능** (단, 파일럿 중 변동 가능) |
| 이미지·영상·음악 **생성** | 불가 (**API 키**) |
| 메모리 임베딩 | 불가 (**API 키**) |
| 오디오·영상 이해 | 불가 (**API 키**) |
| 텍스트 음성 변환(TTS) | 불가 (**API 키**) |
| 서버사이드 Deep Research, File Search | 불가 (**API 키**) |

검색 그라운딩은 설명이 좀 미묘합니다. OpenClaw는 플랜의 **Interactions 엔드포인트**로 구글 검색을 요청하는데, **구글 파일럿 가이드에는 이 항목이 아직 미지원으로 적혀 있다**고 문서가 밝힙니다. 즉 **동작할 수 있지만 보장되지 않고, 파일럿 중에 바뀔 수 있습니다.** 검색이 핵심인 파이프라인이라면 API 키를 남겨 두는 편이 안전합니다.

플랜에 없는 모델을 고르면 한도 안내가 아니라 **"이 모델은 플랜에 포함되지 않는다"는 안내**가 나옵니다. 오류 문구가 다르니, 한도 소진과 구분해서 읽어야 합니다.

---

## 6. 데이터 취급 — 여기가 실무 판단 지점입니다

요금만큼 중요한 게 데이터 조건입니다. 문서는 이렇게 적습니다.

> **Plan requests follow Google's Gemini API Unpaid Services Terms: Google may use prompts and responses to improve its products. For Paid Services data terms, use a Gemini API key.**

**플랜 요청은 '무료(Unpaid) 서비스' 약관을 따르고, 구글은 프롬프트와 응답을 제품 개선에 사용할 수 있습니다.** 유료 서비스 데이터 조건을 적용하려면 **Gemini API 키**를 써야 합니다.

정리하면 이 선택은 **비용과 데이터 조건의 맞교환**입니다.

- **플랜 로그인** = 구독료 안에서 해결, 대신 **데이터가 제품 개선에 쓰일 수 있음**
- **API 키** = 사용량 과금, 대신 **유료 서비스 데이터 조건**

사내 문서나 고객 응대 내용이 프롬프트에 섞이는 구성이라면, 이 문장 하나로 선택이 갈립니다. 개인 용도·공개 정보 요약이라면 플랜 쪽이 합리적이고, **외부에 나가면 안 되는 자료를 다루는 파이프라인이라면 API 키** 쪽이 맞습니다.

> **✅ 체크할 것:** 플랜 로그인을 붙이기 전에, 그 에이전트가 **어떤 자료를 프롬프트에 넣는지** 먼저 목록으로 만들어 두는 게 좋습니다. 메일·계약서·고객 문의가 들어간다면 무료 약관 쪽으로 돌리는 건 피하는 게 맞습니다.

---

## 7. 파일럿이라 종료일이 있습니다 — 2027년 1월 9일

이번 연동은 정식 기능이 아니라 **파일럿**입니다. 문서 첫머리에 이렇게 적혀 있습니다.

> **Google's pilot guide covers eligibility and limits. The pilot ends January 9, 2027.**

**2027년 1월 9일 종료 예정**입니다. 물론 연장되거나 정식화될 수 있지만, 그건 구글이 정할 일입니다. 지금 이 경로에 자동화를 얹는다면 **"1월 9일에 끝날 수 있다"는 전제**로 설계해야 합니다.

그래서 권하는 구성은 이렇습니다.

1. **플랜 로그인은 보조 경로**로 두고, API 키를 주 경로로 유지
2. 반대로 쓴다면 **API 키 프로파일을 인증 순서에 반드시 등록**해 두고, 언제든 되돌릴 수 있게 준비
3. 파일럿 종료 공지가 나오면 **로그인 경로만 끄면 되는 구조**인지 미리 확인

로그인을 끊는 방법도 두 가지로 나뉩니다. `Sign out on this device`는 **이 게이트웨이에서만** 로그인을 지우고, `Disconnect Google Account`는 **구글 쪽에도 OpenClaw 접근 제거를 요청**합니다. 구글 쪽 연결은 `Google Account Connections`에서 직접 지울 수도 있고, 그 경우 OpenClaw가 다음 갱신 때 알아채고 재로그인을 요청합니다.

---

## 정리 — 이번 발표에서 챙길 것

- **구조 변화:** Ultra 구독이 **에이전트 모델 공급 경로**가 됐습니다. API 키 없이 구글 로그인만으로 Gemini를 씁니다. `2026.12.6` 이상이 필요합니다.
- **대상:** **개인 Ultra 구독자(또는 유료 패밀리 결제 관리자)** 만. Pro·Plus, 공유 구성원, **Workspace·Education·Business는 제외**입니다.
- **한도:** 월 토큰 한도 **하나를 모든 플랜 모델과 연결 앱이 공유**합니다. Gemini 앱·AI Studio·Antigravity와는 별개입니다.
- **기능 경계:** 생성(이미지·영상·음악), 임베딩, 오디오·영상 이해, TTS는 **여전히 API 키**입니다.
- **자동화 영향:** 로그인이 끝난 뒤 시작한 **크론잡은 로그인 오류로 실패한 뒤 폴백을 시도**합니다. 프롬프트를 기다리지 않습니다.
- **요금 안전장치:** 인증 순서에 API 키를 넣지 않으면 **플랜 요청이 키로 넘어가지 않습니다.** 의도치 않은 청구는 없지만, 자동 백업도 없습니다.
- **데이터:** 플랜 요청은 **무료 서비스 약관**이라 프롬프트가 제품 개선에 쓰일 수 있습니다. 유료 조건이 필요하면 API 키입니다.
- **기간:** **2027년 1월 9일** 파일럿 종료 예정.

솔직히 말하면, 이번 발표의 값어치는 **"구독료로 모델을 돌린다"** 는 선택지가 생겼다는 데 있습니다. 대신 **자격 조건·데이터 약관·로그인 만료**라는 세 가지 제약이 같이 붙었습니다. 이 세 개를 감당할 수 있는 워크로드라면 충분히 쓸 만하고, 아니라면 기존 API 키 경로를 그대로 두는 게 낫습니다.

업무 자동화에 붙일 거라면 **폴백 모델과 인증 순서를 먼저 정하고, 그다음에 로그인**하는 순서를 권합니다. 순서를 반대로 하면, 잡이 조용히 실패하기 시작한 뒤에야 로그인 만료를 알게 됩니다.

**참고 링크**
- 발표 글: [openclaw.ai/blog/oc-google-ai-ultra](https://openclaw.ai/blog/oc-google-ai-ultra)
- 설정 문서: [docs.openclaw.ai/providers/google-ai-ultra-plan](https://docs.openclaw.ai/providers/google-ai-ultra-plan)
- GitHub 릴리스: [openclaw/openclaw releases](https://github.com/openclaw/openclaw/releases)
