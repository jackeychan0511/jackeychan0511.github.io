---
layout: post
title: "Google Gemini 최신 소식 — Gemini 4 Argon 12월 15일 종료, Carbon으로 자동 전환 (2026.12.6)"
date: 2026-12-06 15:52:00 +0900
categories: [career]
tags: [Google Gemini, 구글 제미나이, Gemini 4 Argon, Gemini 4 Argon 종료, gemini-4-argon, Gemini 4 Carbon, Gemini 4 Neon, Gemini 4 Hydrogen, Gemini API, 모델 지원 종료, 자동 라우팅, thinking_level, max_output_tokens, API 마이그레이션, 업무자동화, 2026년 12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-4-argon-deprecation-20261206/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-4-argon-deprecation-20261206/00-card.jpg
description: "2026년 12월 1일 구글이 Gemini 4 Argon(gemini-4-argon) 지원 종료를 공지했습니다. 12월 15일부터 AI Studio에서 선택할 수 없고, 모든 API 요청이 Gemini 4 Carbon으로 자동 라우팅되며 요율은 Carbon 기준 입력 100만 토큰 4달러·출력 20달러로 같습니다. 문제는 요율이 아니라 토큰량입니다. Carbon이 복잡한 작업에서 사고 토큰을 더 쓰면 출력 과금과 지연이 함께 늘어납니다. 12월 15일 전에 확인할 항목과 청구서 계산 예시까지 정리했습니다."
---

12월 15일은 올해 Gemini API를 쓰는 팀에게 조용하지만 번거로운 날입니다. **Gemini 4 Argon(`gemini-4-argon`)이 종료**되고, 그 이름으로 들어오는 모든 요청이 **Gemini 4 Carbon으로 자동 라우팅**됩니다.

코드를 고치지 않아도 서비스는 계속 돕니다. 스키마도 같고 요율도 같습니다. 그런데도 이 공지를 그냥 넘기면 위험한 이유가 따로 있습니다. **요금표는 그대로인데 청구서 금액과 응답 지연은 달라질 수 있기** 때문입니다.

## 무슨 일이 있었나

2026년 12월 1일, Gemini API 릴리스 노트에 Argon 지원 종료가 올라왔습니다. 원문은 이렇습니다.

> **Gemini 4 Argon deprecation**: `gemini-4-argon` is deprecated. Effective December 15, 2026, Gemini 4 Argon will no longer be available to select in Google AI Studio. All API requests to `gemini-4-argon` will automatically route to `gemini-4-carbon` at Gemini 4 Carbon rates. Both models share the same API schema and rate limits, so existing integrations keep working.
> — Gemini API 릴리스 노트, 2026년 12월 1일

정리하면 세 가지입니다.

- **12월 15일부터 AI Studio 모델 선택 목록에서 Argon이 빠집니다.**
- **API 요청은 자동으로 `gemini-4-carbon`으로 넘어가고, Carbon 요율로 과금됩니다.**
- **두 모델은 API 스키마와 레이트 리밋이 같아서 기존 연동은 그대로 동작합니다.**

참고로 Argon과 Carbon의 표준 요율은 동일합니다. 입력 100만 토큰 **$4.00**, 출력 100만 토큰 **$20.00**입니다. 배치·플렉스·프라이오리티 요율도 두 모델이 같습니다. "가격이 바뀐다"는 뉴스가 아니라, **모델 이름 하나가 정리되는 뉴스**에 가깝습니다.

![Gemini 4 Argon 공식 키 아트 — 2026년 12월 15일 종료](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-4-argon-deprecation-20261206/00-hero.jpg)

*이미지 출처: Google 공식 블로그(blog.google) — Gemini 4 Argon 발표 키 아트*

## Argon의 수명은 63일이었습니다

날짜를 나란히 놓으면 이번 결정의 성격이 드러납니다.

| 모델 | 출시 | 종료 | 상태 |
|---|---|---|---|
| Gemini 4 Argon | 2026-10-13 | **2026-12-15** | 종료 |
| Gemini 4 Carbon | 2026-11-10 | 미정 | 유지 |
| Gemini 4 Hydrogen | 2026-11-12 | 미정 | 유지 |
| Gemini 4 Neon | 2026-11-18 | 미정 | 유지 |
| Gemini 4 Live | 2026-12-02 | 미정 | 유지 |

Argon은 10월 13일 API에 올라온 지 **63일 만에** 목록에서 내려갑니다. 그 사이 Carbon(11월 10일)이 들어왔고, 11월 30일에는 두 모델의 도입가가 끝나면서 표준 요율 $4/$20이 적용되기 시작했습니다.

즉 Argon은 "가장 강한 추론 모델"이라는 자리를 Carbon에 넘기고, 이름만 먼저 사라지는 순서입니다. 같은 스키마, 같은 요율, 같은 레이트 리밋이라는 조건이 붙은 것도 그래서입니다. **마이그레이션 비용을 최소화하려고 일부러 자동 라우팅을 택한** 것으로 읽힙니다.

## 진짜 변수는 요율이 아니라 사고 토큰입니다

공지에서 실무적으로 가장 중요한 문장은 이 대목입니다.

> `gemini-4-carbon` can spend more thinking tokens on complex tasks, which can raise your output token spend and latency per request. Review your `thinking_level`, `max_output_tokens`, and client timeouts before December 15, 2026.

Gemini 계열에서 사고(thinking) 토큰은 **출력 토큰으로 과금**됩니다. 그리고 Carbon은 어려운 작업에서 Argon보다 사고를 더 오래 합니다. 요율이 같아도 **사고 토큰이 늘면 청구서는 늘어납니다.**

간단한 산수로 감을 잡아보겠습니다. 월 출력 토큰이 2,000만 개인 워크로드를 가정하면, 출력 단가 $20/100만 토큰 기준 월 **$400**입니다. 여기에 사고 토큰이 30% 더 붙어 2,600만 개가 되면 **$520**이 됩니다. 요금표는 손대지 않았는데 월 **$120**이 늘어나는 셈입니다. (실제 증가폭은 작업 난이도와 `thinking_level` 설정에 따라 크게 달라집니다. 이 숫자는 구조를 설명하기 위한 가정입니다.)

반대 방향의 선택지도 있습니다. 같은 공지가 **더 빠른 응답이 필요하면 `gemini-4-neon`(입력 $3.00·출력 $15.00)을 쓰라**고 안내합니다. Argon을 그대로 두면 Carbon으로 가고, 응답 속도와 단가를 함께 낮추려면 Neon으로 옮기는 그림입니다.

![Gemini 4 Carbon 공식 발표 이미지 — Argon 요청이 라우팅되는 대상](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-4-argon-deprecation-20261206/01-carbon.jpg)

*이미지 출처: Google 공식 블로그(blog.google) — Gemini 4 Carbon 발표 이미지*

## 같은 날 함께 정리된 것들

12월 1일은 Argon만의 날이 아니었습니다. **Gemini 2.5 Pro와 2.5 Flash도 같은 날 자동 라우팅으로 전환**됐습니다. 2.5 Pro 요청은 `gemini-3.8-flash`로, 2.5 Flash 요청은 `gemini-3.5-flash-lite`로 넘어가고, 2.5 Pro는 Gemini 3.8 Flash 요율로 과금됩니다.

두 사건을 겹쳐 보면 방향이 분명합니다. **구세대 이름은 Flash 계열로 흡수하고, 최상위 추론은 Gemini 4 안에서 Carbon 하나로 모으는** 정리입니다. 모델 목록이 짧아지는 대신, 각 이름의 수명은 짧아지고 있습니다.

## 영향 — 사용자·개발자·운영팀

**1) 구독자 입장.** Gemini 앱이나 AI Studio에서 Argon을 골라 쓰던 사용자는 12월 15일 이후 그 항목을 볼 수 없습니다. 대신 Carbon이 같은 자리에 있습니다. 체감 차이는 "더 오래 생각하는" 응답이 늘어나는 정도이고, 요금제 자체는 바뀌지 않습니다.

**2) 개발자 입장.** 모델 문자열을 `gemini-4-argon`으로 하드코딩했다면, 12월 15일 이후에도 요청은 성공합니다. 문제는 **로그와 대시보드에서 모델명이 실제 실행 모델과 어긋난다**는 점입니다. 비용 분석과 품질 회귀를 모델명 기준으로 집계하고 있었다면, 지금 문자열을 `gemini-4-carbon`으로 바꿔두는 편이 나중이 편합니다.

**3) 운영팀 입장.** 사고 토큰이 늘면 **첫 토큰까지 걸리는 시간과 전체 응답 시간이 같이 늘어납니다.** 클라이언트 타임아웃을 응답 길이가 아니라 고정값으로 잡아둔 시스템이라면, 12월 중순에 간헐적 타임아웃이 늘어날 수 있습니다. 스트리밍을 쓰지 않는 동기 호출 구간이 특히 취약합니다.

**4) 비용 관리 입장.** 캐시·배치·플렉스·프라이오리티 요율이 그대로라서 "단가 인상" 알림은 울리지 않습니다. 그런데 토큰 사용량은 늘 수 있습니다. **단가 기준 예산 알림만 걸어둔 팀은 이 변화를 놓칩니다.** 월 토큰 사용량 기준 알림을 함께 걸어두는 게 안전합니다.

## 12월 15일 전에 확인할 것

1. **모델 문자열 점검.** 코드·환경변수·IaC에 `gemini-4-argon`이 남아 있는지 확인하고, 유지할 곳은 `gemini-4-carbon`으로 명시합니다.
2. **`thinking_level` 재검토.** 어려운 작업이 아니라면 기본값을 그대로 둘 이유가 없습니다. 분류·요약처럼 정답이 뻔한 작업은 낮은 단계로 내리는 것만으로 토큰이 줄어듭니다.
3. **`max_output_tokens` 상한 확인.** 사고 토큰이 늘어나는 모델에서 상한이 없으면 비용 상한도 없습니다.
4. **타임아웃·재시도 정책.** 응답이 길어질 때를 가정해 클라이언트 타임아웃과 재시도 횟수를 다시 잡습니다.
5. **회귀 평가 한 번.** 같은 프롬프트 셋을 Argon과 Carbon에 각각 돌려 출력 길이·정확도·지연을 비교합니다. 공지에 수치가 없으니 자체 측정이 유일한 근거입니다.

## 전망

이번 발표에서 읽어야 할 신호는 "모델이 하나 없어진다"가 아닙니다. **모델 이름의 유효기간이 두 달 남짓으로 짧아졌다**는 사실입니다. Argon은 63일, 2.5 계열은 약 3개월 주기로 정리됐습니다. 새 모델이 나올 때마다 코드를 고치는 방식은 더 이상 유지되지 않습니다.

그래서 실무의 답은 두 가지로 좁혀집니다. **모델 선택을 설정값으로 분리해서 배포 없이 바꿀 수 있게 만들 것**, 그리고 **모델명이 아니라 작업 난이도 기준으로 라우팅을 설계할 것**. 최상위 추론은 Carbon, 일상 작업은 Hydrogen이나 Flash, 속도와 단가를 함께 낮출 곳은 Neon으로 보내는 2단·3단 구조가 기본값이 될 가능성이 큽니다.

## 정리 — 이런 경우라면 먼저 확인해볼 만합니다

- Gemini API로 서비스를 운영 중이고, 모델 문자열에 `gemini-4-argon`이 남아 있다면
- 월 출력 토큰이 커서 청구서에서 사고 토큰 비중이 높다면
- 응답 지연에 민감한 동기 호출 구간이 있다면
- 반대로 Argon을 거의 쓰지 않고 Hydrogen·Flash 중심이라면, 이번 변경에서 손댈 것은 거의 없습니다.

요약하면, 이번 건은 **가격 인상이 아니라 이름 정리**입니다. 다만 자동 라우팅은 "아무것도 안 해도 된다"는 뜻이 아니라, **요율표에 드러나지 않는 토큰량 변화를 직접 확인해야 한다**는 뜻에 가깝습니다. 12월 15일까지 아흐레 남았으니, 모델 문자열과 사고 토큰 설정 두 가지만 먼저 손봐도 절반은 정리됩니다.

## 출처

- Gemini API 릴리스 노트 (2026.12.01, Gemini 4 Argon deprecation) — ai.google.dev/gemini-api/docs/changelog
- Gemini API 지원 종료 일람 (Gemini 4 models) — ai.google.dev/gemini-api/docs/deprecations
- Gemini 4 Argon 모델 문서 — ai.google.dev/gemini-api/docs/models/gemini-4-argon
- Google 공식 블로그 Gemini 4 Argon·Carbon 발표 — blog.google
