---
layout: post
title: "Google Gemini 최신 소식 — 임플리시트 캐시 SSD 12시간 보관, 95% 할인 조건 정리 (2026.12.7)"
date: 2026-12-07 16:00:00 +0900
categories: [career]
tags: [Google Gemini, 구글 제미나이, Gemini API, 임플리시트 캐시, implicit caching, durable caching, SSD 캐시, 컨텍스트 캐싱, 캐시 히트율, cached_tokens, Gemini 4 Carbon, Gemini 4 Neon, 프롬프트 엔지니어링, API 비용 절감, ZDR, 업무자동화, 2026년 12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-durable-implicit-cache-20261207/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-durable-implicit-cache-20261207/00-card.jpg
description: "2026년 12월 4일 Gemini API 릴리스 노트에 Gemini 4 모델의 임플리시트 캐시를 SSD에 최대 12시간 보관하는 변경이 올라왔습니다. 추가 저장 요금은 없고, SSD에서 걸린 캐시 히트도 입력 95% 할인을 그대로 받습니다. 다만 12시간은 보장된 보관 기간이 아니라 상한입니다. 캐시가 깨지는 6가지 패턴과 Gemini 4가 프롬프트를 직렬화하는 순서, 그리고 SSD 보관이 데이터 처리 방침에 갖는 의미까지 정리했습니다."
---

12월 4일 Gemini API 릴리스 노트에 한 줄짜리 변경이 올라왔습니다. **Gemini 4 모델의 임플리시트 캐시를 SSD에 최대 12시간 보관한다**는 내용입니다. 새 모델도 아니고, 요금표도 바뀌지 않았습니다. 그래서 대부분의 뉴스레터는 이 항목을 지나갔습니다.

그런데 에이전트를 붙여 자동화 파이프라인을 돌리는 쪽에서는 이 한 줄이 요금표 변경보다 클 수 있습니다. Gemini 4에서 캐시 히트가 걸린 입력 토큰은 **95% 할인**됩니다. 입력 100만 토큰이 4달러에서 0.2달러가 된다는 뜻입니다. 캐시가 한 번 깨질 때마다 이 할인이 통째로 사라지고, 그 차이는 요금 단가 인상 폭과 비교가 안 될 만큼 큽니다.

이번 변경은 그 캐시가 **메모리에서 밀려난 뒤에도 SSD에 남는다**는 이야기입니다. 왜 이게 비용 문제이고, 무엇을 확인해야 하는지 정리했습니다.

## 무슨 일이 있었나

릴리스 노트 원문은 이렇습니다.

> **Durable implicit caching (SSD) for Gemini 4 models**: Gemini 4 models can now store evicted implicit cache prefixes in encrypted durable storage (SSD) for up to 12 hours to increase cache hit rates, at no extra storage fee. Projects with an approved zero data retention (ZDR) exception remain on in-memory caching.
> — Gemini API 릴리스 노트, 2026년 12월 4일

정리하면 네 가지입니다.

- **Gemini 4 모델의 임플리시트 캐시 중 메모리에서 밀려난(evicted) 프리픽스를 암호화된 SSD에 최대 12시간 보관**합니다.
- 목적은 **캐시 히트율 상승**입니다.
- **추가 저장 요금은 없습니다.** SSD에서 걸린 히트도 메모리 히트와 같은 95% 할인을 받습니다.
- **ZDR(제로 데이터 보존) 예외를 승인받은 프로젝트는 제외**되고, 기존처럼 메모리 전용 캐시를 씁니다.

임플리시트 캐시는 별도 설정 없이 기본으로 켜져 있습니다. 같은 시스템 지시·툴 정의·참조 문서로 시작하는 요청이 반복되면, 그 앞부분을 알아서 재사용하고 할인해 주는 구조입니다. Gemini 4 기준 **최소 4,096토큰**을 넘겨야 캐시 후보가 되고, 저장 요금과 캐시 쓰기 할증은 원래부터 없었습니다.

즉 이번 변경은 "새 기능"이라기보다 **캐시가 사라지는 속도를 늦춘 인프라 변경**입니다. 그런데 그 인프라 변경이 곧 비용 변경입니다.

![Google 캠퍼스 전경 — Gemini API 변경은 요금표가 아니라 인프라 문서에서 먼저 드러납니다](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-durable-implicit-cache-20261207/00-hero.jpg)

*이미지 출처: Wikimedia Commons, "Google Campus, Mountain View, CA" by Austin McKinley (CC BY 3.0)*

## 캐시가 청구서에서 차지하는 몫

숫자로 보면 이해가 빠릅니다. Gemini 4 Carbon 기준 표준 요율은 입력 100만 토큰 **4.00달러**, 캐시 입력 100만 토큰 **0.20달러**, 출력 100만 토큰 **20.00달러**입니다. Gemini 4 Neon은 입력 3.00달러, 캐시 입력 0.15달러, 출력 15.00달러입니다.

문제는 에이전트형 호출의 입력 구조입니다. 툴 정의와 시스템 지시, 참조 문서가 앞부분을 차지하고, 실제 사용자 메시지는 끝에 몇백 토큰 붙는 경우가 많습니다. 프리픽스가 20만~30만 토큰이면, **호출 한 번의 입력 대부분이 매번 같은 내용**입니다.

월 2억(200M) 토큰 규모로 재사용되는 프리픽스를 가정해 보겠습니다.

| 구분 | 단가 (100만 토큰) | 월 비용 |
|---|---|---|
| 캐시 미적용 (전량 일반 입력) | $4.00 | $800 |
| 캐시 히트 (95% 할인) | $0.20 | $40 |

같은 토큰, 같은 모델, 같은 작업인데 **월 760달러 차이**입니다. 캐시 히트율이 90%에서 70%로 떨어지는 것만으로도 이 차액의 상당 부분이 되돌아옵니다.

![캐시 히트 유무에 따른 월 입력 비용 비교 — Gemini 4 Carbon Standard, 200M 토큰 기준](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/gemini-durable-implicit-cache-20261207/01-cost-cache.jpg)

*이미지: 본문 계산 기준으로 직접 제작 (입력 $4.00/1M, 캐시 입력 $0.20/1M, 2026년 12월 구글 가격표)*

배치·플렉스 티어는 입력 2.00달러·캐시 0.10달러, 프라이오리티는 7.20달러·캐시 0.36달러입니다. Gemini 4는 **모든 티어에서 95% 할인**이 적용되므로, 어느 티어를 쓰든 캐시 미스의 상대적 손실은 같습니다. 참고로 Gemini 3.8 Flash·3.6 Flash는 90%, Gemini 3.1 Pro Preview는 티어에 따라 80~90% 할인입니다. 모델을 섞어 쓰는 파이프라인이라면 모델별 할인율이 다르다는 점도 함께 봐야 합니다.

## 12시간은 보장이 아닙니다

여기서 가장 중요한 문장은 릴리스 노트가 아니라 캐싱 문서에 있습니다.

> Implicit caching is opportunistic and offers no guaranteed retention window or cost savings. […] Implicit cache entries remain isolated to your project, with a best-effort time to live (TTL) of up to 24 hours in memory (RAM). The server evicts entries based on capacity and request routing, so priming or periodic keep-alive requests do not guarantee that a prefix stays cached.
> — Gemini API 문서, Context caching

읽어야 할 지점은 세 가지입니다.

**첫째, 12시간은 상한이지 약속이 아닙니다.** "opportunistic", "best-effort", "no guaranteed retention window"라는 표현이 그대로 붙어 있습니다. SSD에 있다는 이유로 12시간 뒤에도 반드시 히트한다고 기대하면 안 됩니다.

**둘째, 메모리 TTL은 최대 24시간이지만 이것도 best-effort입니다.** 서버는 용량과 요청 라우팅에 따라 엔트리를 밀어냅니다. 그래서 이번 SSD 보관이 의미를 갖습니다. 메모리에서 밀려나도 SSD에 남아 있으면 히트가 될 수 있으니까요. 반대로 말하면, **자주 쓰지 않는 프리픽스는 여전히 잘 안 맞습니다.**

**셋째, keep-alive로 캐시를 붙잡아 두는 방법은 통하지 않습니다.** 주기적으로 같은 요청을 던져 캐시를 유지하는 트릭이 커뮤니티에 돌지만, 문서는 그 방식이 캐시 유지를 보장하지 않는다고 명시합니다. 그리고 그 핑 자체가 과금됩니다.

실무적으로는 **프리픽스가 같은 요청을 시간적으로 붙여서 보내는 것**이 유일하게 확실한 방법입니다. 문서도 "Send requests with shared prefixes close together in time"이라고 안내합니다.

## 문서가 새로 정리한 프롬프트 순서

이번 문서 개정에서 실무에 바로 쓸 수 있는 부분은 **Gemini 4가 요청을 직렬화하는 고정 순서**입니다. 캐시는 첫 토큰부터 매칭되고, **처음 달라지는 토큰 이후가 전부 무효화**됩니다. 그래서 어디에 무엇이 들어가는지가 곧 캐시 히트율입니다.

| 순서 | 내용 | 캐시에 미치는 영향 |
|---|---|---|
| 1 | 모델 설정과 내장 서버 툴 (`thinking_level`이 맨 앞) | `thinking_level`을 바꾸면 프리픽스 100% 무효 |
| 2 | 툴·함수 선언 (내장 툴 → 지연 로딩 툴 → 커스텀 함수 순) | 툴을 추가·삭제·재정렬하면 아래 전부 무효 |
| 3 | `system_instruction` | 바꾸면 대화 이력 전체 무효 |
| 4 | 대화 이력과 사용자 입력 (JSON 스키마·그라운딩 컨텍스트는 마지막 사용자 턴 직전에 주입) | 변동 값은 여기, 즉 맨 끝에 둬야 안전 |

이 순서에서 따라오는 결론은 명확합니다. **변동 값은 뒤로, 고정 값은 앞으로.** 타임스탬프나 세션 ID, 요청 ID를 시스템 지시에 넣는 습관은 캐시를 매 호출마다 리셋시키는 가장 흔한 원인입니다.

문서가 정리한 캐시 무효화 패턴 여섯 가지는 이렇습니다.

| 캐시를 깨는 패턴 | 무효화 범위 | 대응 |
|---|---|---|
| 세션 중 `thinking_level` 변경 | 프롬프트 전체 | 세션당 한 단계로 고정하거나, 단계별로 워크플로를 분리 |
| 지연 로딩이 아닌 `tools` 변경·재정렬 | 툴 + 시스템 지시 + 전체 턴 | 배열을 고정하거나 `defer_loading: true`로 툴 검색 사용 |
| `system_instruction`에 타임스탬프·UUID 삽입 | 시스템 지시 + 전체 턴 | 시스템 지시는 정적으로, 변동 값은 마지막 사용자 메시지로 |
| JSON 키 순서·파일 배열 순서 변경 | 처음 달라지는 지점 이후 전부 | 키 정렬 고정, 업로드 파일 순서 고정 |
| `previous_interaction_id` 후속 호출에서 `tools`·`system_instruction`·`generation_config` 누락 | 매 턴 프리픽스 변경 | 매 턴 동일하게 재전송 |
| 상태 비저장 모드에서 `thought`·툴 `signature` 제거 | 턴 재생 자체가 깨짐 | `interaction.steps`의 모델 단계를 그대로 이어붙임 |

특히 두 번째와 여섯 번째가 함정입니다. 툴을 하나 추가하는 배포가 캐시를 리셋시키고, 사고 토큰을 로그에서 걸러내는 후처리가 재생 자체를 망가뜨립니다. 둘 다 "성능 최적화"나 "로그 정리"라는 선의에서 시작하는 작업입니다.

## SSD에 남는다는 뜻 — 데이터 보관 관점

비용만 보면 좋은 뉴스입니다. 그런데 캐시가 디스크에 남는다는 건 **데이터 처리 방침의 변화**이기도 합니다. 문서는 Gemini 3 이전과 Gemini 4를 이렇게 구분합니다.

| 구분 | 캐시 저장 위치 | 보관 기간 | ZDR 영향 |
|---|---|---|---|
| Gemini 3 및 이전 | RAM 전용 (저장 안 함) | 최대 24시간 TTL | ZDR 위반 아님 |
| Gemini 4 | RAM + 필요 시 SSD (저장) | SSD 최대 12시간 | ZDR 예외 승인 프로젝트는 SSD 제외 |

SSD에 남는 데이터에는 조건이 붙어 있습니다. **구글 기본 암호화**를 쓰고, **프로젝트 단위로 격리**되며(다른 프로젝트에 제공되지 않음), **유료 서비스에서는 모델 학습에 쓰이지 않습니다.** 이 세 가지는 문서에 명시돼 있습니다.

주의할 지점은 옵트아웃 경로입니다. 문서상 **개별 요청에서 durable 저장만 끄는 파라미터는 안내되지 않습니다.** 옵트아웃은 ZDR 예외를 승인받은 프로젝트에 적용됩니다. 그리고 Interactions API의 `store=false`는 **서버 측 대화 상태 저장**을 끄는 옵션이지, 임플리시트 캐시(SSD 보관 포함)를 끄는 스위치가 아닙니다. 문서 캐싱 페이지의 콜아웃이 이 점을 명확히 적어둡니다.

> On the Interactions API, setting `store=False` opts out of server-side conversation storage while still using implicit caching, including durable storage on Gemini 4 models.

개인정보나 계약 정보가 섞인 문서를 프리픽스로 넣는 파이프라인이라면, **"store=false를 걸었으니 데이터가 남지 않는다"는 가정이 Gemini 4에서는 성립하지 않는다**는 뜻입니다. 규제 산업에서 Gemini API를 쓰면서 ZDR 예외가 없다면, 이 항목은 보안팀과 한 번 확인해 둘 만합니다.

## 영향 — 사용자·개발자·운영팀

**1) API 사용자 입장.** 코드를 바꾸지 않아도 캐시 히트율이 올라갈 수 있습니다. 특히 장시간 대화보다 **같은 프리픽스를 반복하는 배치·에이전트 워크로드**에서 체감이 큽니다. 반대로 프리픽스가 매번 달라지는 워크로드는 이번 변경의 수혜가 거의 없습니다.

**2) 개발자 입장.** 확인 지점은 `usage.total_cached_tokens`입니다. 응답 메타데이터에서 캐시된 토큰 수를 읽어 히트율을 로그로 남기면, 이번 변경 전후를 비교할 근거가 생깁니다. 최소 4,096토큰을 넘지 않는 프리픽스는 애초에 캐시 후보가 아니라는 점도 함께 봐야 합니다.

**3) 운영팀 입장.** 비용 알림이 단가 기준이라면 이 변화는 감지되지 않습니다. **월 캐시 히트율**을 지표로 추가하고, 히트율이 급락할 때 알림이 오도록 걸어두는 편이 실효적입니다. 프리픽스를 바꾸는 배포가 히트율을 떨어뜨리는 패턴이 가장 흔합니다.

**4) 보안·컴플라이언스 입장.** 12시간 SSD 보관은 암호화·프로젝트 격리·학습 미사용 조건이 붙어 있지만, **저장 자체가 새로 생긴 동작**입니다. 사내 데이터 분류 기준에 "캐시 저장" 항목이 없다면 문서를 갱신할 시점입니다.

## 지금 확인할 것

1. **히트율 로그부터.** `usage.total_cached_tokens / usage.total_input_tokens`를 호출별로 남깁니다. 이번 변경의 효과를 판단할 유일한 근거입니다.
2. **프리픽스 4,096토큰 하한 확인.** 시스템 지시와 툴 정의를 합쳐도 4,096토큰이 안 되면 캐시는 시작되지 않습니다.
3. **`thinking_level` 고정.** 세션 중에 바꾸는 로직이 있으면 프리픽스 전체가 무효가 됩니다.
4. **툴 배열 동결.** 배포마다 툴 선언 순서가 달라지지 않게 하고, 툴이 많다면 지연 로딩으로 분리합니다.
5. **변동 값 위치 점검.** 타임스탬프·세션 ID·요청 ID를 시스템 지시에서 걷어내 마지막 사용자 메시지로 옮깁니다.
6. **파일 순서·JSON 키 정렬.** 첨부 파일 배열과 JSON 키 순서를 고정합니다.
7. **ZDR 필요 여부 확인.** 규제 데이터를 다룬다면 SSD 보관 제외 조건을 문서로 확인해 둡니다.

## 전망

이번 변경의 방향은 분명합니다. **캐시를 "있으면 좋은 것"에서 "설계 대상"으로 끌어올리는 작업**입니다. 모델 단가 경쟁이 어느 정도 평준화된 상황에서 실제 청구서를 가르는 것은 토큰 단가가 아니라 **같은 토큰을 몇 번 다시 계산하게 만드는가**입니다.

그래서 앞으로 Gemini API를 쓰는 파이프라인의 성숙도는 두 가지로 갈릴 가능성이 큽니다. 프리픽스를 고정하고 히트율을 지표로 관리하는 쪽, 그리고 매 호출마다 프리픽스가 조금씩 달라지는데도 단가만 보고 "Gemini는 원래 비싸다"고 결론 내리는 쪽입니다. 같은 모델, 같은 요금표에서 월 비용이 몇 배 차이 나는 구조입니다.

12시간 SSD 보관은 그 싸움에서 **후발 쪽에 유리한 카드**입니다. 프리픽스가 메모리에서 밀려나도 살아남을 확률이 생겼으니까요. 다만 그 카드는 프리픽스가 안정적일 때만 쓸 수 있습니다.

## 정리 — 이런 경우라면 먼저 확인해볼 만합니다

- Gemini 4로 에이전트·배치 작업을 돌리고 있고, 입력 토큰이 출력보다 훨씬 많다면
- 툴 정의와 시스템 지시가 커서 프리픽스가 10만 토큰을 넘는 경우
- `store=false`를 걸어두고 "데이터가 남지 않는다"고 문서화해 둔 팀이라면 (Gemini 4에서는 재확인 필요)
- 반대로 매 요청마다 프리픽스가 크게 달라지는 단발성 호출 위주라면, 이번 변경에서 기대할 것은 거의 없습니다.

요약하면, 이번 뉴스는 **모델도 가격도 아닌 캐시 인프라**의 변화입니다. 대신 효과는 청구서에 직접 나타납니다. 히트율 로그를 하나 붙이고, 프리픽스에서 변동 값을 걷어내는 것 — 두 가지만 해도 95% 할인을 받는 구간이 눈에 보이기 시작합니다.

## 출처

- Gemini API 릴리스 노트 (2026.12.04, Durable implicit caching for Gemini 4 models) — ai.google.dev/gemini-api/docs/changelog
- Gemini API 컨텍스트 캐싱 문서 (임플리시트 캐싱·프롬프트 순서·캐시 무효화) — ai.google.dev/gemini-api/docs/caching
- Gemini API 제로 데이터 보존(ZDR) 문서 — ai.google.dev/gemini-api/docs/zdr
- Gemini API 가격표 (Gemini 4 Carbon·Neon, 캐시 입력 요율) — ai.google.dev/gemini-api/docs/pricing
- 이미지: Wikimedia Commons, "Google Campus, Mountain View, CA" by Austin McKinley (CC BY 3.0)
