---
layout: post
title: "Anthropic Claude 최신 소식 — 클로드가 기업 데이터센터로 들어간다, AWS AI 팩토리 온프레미스 첫 개방 (2026.12.3)"
date: 2026-12-03 16:55:00 +0900
categories: [career]
tags: [Anthropic, Claude, 앤트로픽, 클로드, AWS, AI팩토리, 온프레미스, 데이터주권, Bedrock, Nitro, ClaudeOpus, ClaudeSonnet, 엔터프라이즈AI, 규제산업, 업무자동화, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/anthropic-claude-aws-ai-factories-on-prem-20261203/00-hero.jpg
description: "2026년 12월 2일 AWS re:Invent에서 Anthropic Claude를 고객 데이터센터에서 직접 돌리는 'Claude via AWS AI Factories'가 공개됐습니다. 추론이 전부 사내 인프라에서 실행되고, Nitro v7 격리로 AWS와 Anthropic 모두 프롬프트·출력에 접근할 수 없는 구조입니다. 같은 날 Claude Managed Agents for Amazon Bedrock도 퍼블릭 프리뷰로 열렸습니다. 바뀐 배포 구조, 쓸 수 있는 모델, 승인·지역 제약, 실무 영향까지 정리했습니다."
---

![Anthropic 공식 아티클 'Run Claude on premises via AWS AI Factories' 대표 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/anthropic-claude-aws-ai-factories-on-prem-20261203/00-hero.jpg)
*자료: Anthropic 공식 아티클(claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) 대표 이미지*

금융·의료·공공 쪽에서 Claude를 쓰고 싶어도 보안 심의에서 막히는 경우가 많습니다. 데이터가 외부 리전으로 나가는 순간 검토가 끝나버리기 때문이죠. 2026년 12월 2일, 그 벽에 처음으로 구멍이 났습니다. **AWS가 re:Invent에서 Claude를 고객 데이터센터 안에서 직접 돌리는 구성을 공개했습니다.** 모델 호출만 클라우드로 보내는 게 아니라, **추론 자체가 사내 인프라에서 실행**되는 첫 사례입니다.

## 한눈에 보는 이슈

- **무엇이**: `Claude via AWS AI Factories` — 고객 데이터센터에 AWS가 구축·운영하는 전용 AI 인프라에서 Claude 모델을 서빙
- **언제**: 2026년 12월 2일(현지) AWS re:Invent 발표, Anthropic·AWS 양쪽 공식 블로그 동시 게시
- **누가 쓸 수 있나**: 규제·데이터 주권 요건이 있는 기업·기관. **승인된 지역(approved geographies)** 한정, 셀프서비스 아님 — Anthropic 계정 담당자를 통해 협의
- **같은 날 함께 나온 것**: `Claude Managed Agents for Amazon Bedrock` 퍼블릭 프리뷰
- **모델 범위**: Claude Opus · Sonnet · Haiku. Claude Fable 계열은 **지역별로 제공 여부가 다름**. 신모델은 AWS 리전에 출시될 때 같은 Bedrock API로 AI Factory에도 들어옴

![AWS 공식 발표 'AWS and Anthropic bring Claude on-premises via AI Factories' 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/anthropic-claude-aws-ai-factories-on-prem-20261203/01-aws-factory.jpg)
*자료: Amazon 공식 뉴스룸(aboutamazon.com) 발표 이미지 — AWS 로고와 Anthropic 로고*

## 구조가 어떻게 바뀌었나

기존 Bedrock은 모델이 AWS 리전 안에서 돌아갑니다. 데이터는 고객 VPC를 떠나지 않는다고 해도, 물리적으로는 AWS가 운영하는 데이터센터의 GPU에서 추론이 일어납니다. 금융권 감사에서는 이 지점이 계속 걸립니다.

새 구성은 역할 분담이 다릅니다.

| 항목 | 기존 Amazon Bedrock | Claude via AWS AI Factories |
|---|---|---|
| 데이터센터 | AWS 리전 | **고객 데이터센터** |
| 전력·냉각·공간 | AWS 책임 | **고객 제공** |
| 구축·운영 | AWS | **AWS가 구축·운영**(리전과 동일한 보안·운영 기준 적용) |
| 추론 실행 위치 | AWS 리전 내 GPU | **고객 사내 AI 인프라** |
| 프롬프트·출력 | 리전 내 처리 | **사내에 그대로 잔류** |
| API | Bedrock API | **동일한 Bedrock API·기능** |

핵심은 마지막 줄입니다. 온프레미스라고 해서 SDK를 새로 배우거나 코드를 갈아엎는 방식이 아니라, Bedrock 호출 경로를 그대로 두고 엔드포인트가 사내 AI Factory를 바라보게 되는 형태입니다. 기존에 Bedrock으로 에이전트를 붙여둔 팀이라면 마이그레이션 난이도가 생각보다 낮을 수 있습니다.

## "아무도 못 본다"를 성립시킨 건 Nitro v7

온프레미스라고 다 같은 온프레미스가 아닙니다. 장비를 사내에 놓아도 벤더가 운영·유지보수 명목으로 접근할 수 있으면, 규제 관점에서는 여전히 '제3자 접근 가능'입니다.

이번 발표에서 기술적으로 가장 중요한 부분은 **Nitro v7**입니다. AWS Trainium과 NVIDIA GPU에 대해 **운영자 접근 제로(zero operator access)** 를 강제합니다. AWS 운영자든 모델 제공사인 Anthropic이든, 프롬프트·출력·업로드 파일에 접근할 수 없게 설계됐다는 설명입니다. TechCrunch는 AWS가 **Nitro v7을 근거로 Anthropic이 온프레미스 배포를 처음 허용했다**고 보도했습니다. 모델 제공사 입장에서 고객 데이터가 자기 쪽으로 흘러가지 않는다는 걸 기술적으로 보증해 준 셈입니다.

여기에 **Enterprise Frontier Safeguards(퍼블릭 베타)** 도 함께 제공됩니다. 기업용 프런티어 모델 안전장치를 사내 배포에서도 적용하는 옵션입니다.

## 왜 지금, 왜 Anthropic인가

표면적으로는 규제 대응 상품입니다. 하지만 배경에는 다른 계산이 있습니다. **오픈웨이트 모델이 빠르게 치고 올라오면서, 폐쇄형 모델은 "내 하드웨어에서 돌릴 수 없다"는 이유만으로 후보에서 탈락하는 일이 늘었습니다.** 가중치를 공개하지 않는 모델은 아무리 성능이 좋아도 데이터센터 밖으로 나갈 수 없으니, 규제 산업에서는 애초에 선택지가 되지 못합니다.

AI Factories는 그 구멍을 메우는 통로입니다. 폐쇄형 모델을, 그것도 가장 까다로운 대형 규제 조직의 데이터센터 안까지 밀어 넣는 것이죠. Anthropic 입장에서는 매출이 큰 고객층을 열고, AWS 입장에서는 자사 칩(Trainium)과 관리형 서비스를 사내까지 확장하는 그림입니다. 참고로 AWS는 발표문 하단에 **Amazon이 Anthropic의 투자자**라는 사실을 명시했습니다.

경쟁 구도도 같이 봐야 합니다. AWS는 같은 AI Factories에서 **OpenAI 모델도 함께 제공**한다고 밝혔습니다. 즉 이건 "Claude 전용 온프레미스"라기보다, **AWS가 사내 데이터센터를 AI 모델 유통 채널로 만드는 프로젝트**이고 Claude는 그 첫 번째 라인업 중 하나입니다. Microsoft와 Google이 각각 자사 클라우드로 같은 수요를 노리는 상황이라, 2027년에는 '사내 추론'이 하이퍼스케일러의 기본 옵션이 될 가능성이 큽니다.

## 사용자·개발자 입장에서 달라지는 것

**1) 규제 산업의 파일럿이 본사업으로 넘어갈 수 있게 됩니다.**
은행·보험·로펌·국가기관에서 "데이터가 외부로 나간다"는 이유로 막혀 있던 자동화 과제 — 계약서 검토, 내부 규정 질의, 고객 응대 초안, 사이버 방어 로그 분석 — 가 검토 테이블에 다시 올라갈 수 있습니다. 실제로 발표문에는 튀르키예 Akbank(현지 규제상 시스템·데이터 위치 제약)와 브라질 법률 AI 기업 Forlex(고객 기밀 유지 의무)가 기대 고객으로 인용됐습니다.

**2) 코드 변경은 작지만, 용량 계획은 새로 해야 합니다.**
API는 Bedrock 그대로라 호출 코드는 유지됩니다. 대신 전용 배포라 **용량이 사내 장비에 묶입니다.** 동시 요청이 몰릴 때 리전처럼 유연하게 확장되지 않으니, 에이전트를 대량으로 돌리는 파이프라인이라면 피크 시간대 큐 설계를 다시 봐야 합니다.

**3) 가격이 아직 공개되지 않았습니다.**
Anthropic 아티클도 AWS 공지도 구체적 요금을 밝히지 않았습니다. **승인된 지역에서 계정 담당자와 협의**하는 구조라, 일반 Bedrock처럼 토큰당 단가가 바로 보이는 모델이 아닙니다. 장비·전력·냉각을 고객이 부담하는 만큼, 클라우드 대비 총소유비용(TCO)은 워크로드 규모에 따라 갈릴 겁니다.

**4) 지역 제약이 실질적인 변수입니다.**
Claude Fable 계열은 지역별 제공 여부가 다르고, AI Factory 자체도 승인 지역에서만 열립니다. 국내에서 검토한다면 "언제, 어느 모델까지"가 확정되지 않은 상태로 봐야 합니다.

## 헷갈리기 쉬운 지점: 11월의 자체 호스팅과 무엇이 다른가

11월에 공개된 [Self-hosted Claude Managed Agents](/2026/11/15/anthropic-claude-self-hosted-managed-agents-20261115/)와 혼동하기 쉽습니다. 둘은 층이 다릅니다.

- **11월 자체 호스팅**: 에이전트를 돌리는 **하네스·샌드박스·세션 이력**을 사내에 두고, **모델 호출은 Anthropic API·Bedrock 등 외부로** 나감
- **12월 AI Factories**: **모델 추론 자체가 사내에서** 실행됨. 프롬프트와 출력이 물리적으로 사내를 벗어나지 않음

데이터 주권 요건이 "에이전트 실행 기록"까지인지, "모델 추론까지"인지에 따라 선택지가 달라집니다. 규제가 엄격한 곳일수록 후자가 필요합니다. 같은 날 프리뷰로 열린 **Claude Managed Agents for Amazon Bedrock**은 AWS 거버넌스 체계 안에서 에이전트를 운영하는 쪽이라, 이 둘을 조합하면 "사내 추론 + 사내 에이전트 운영"까지 맞출 수 있습니다.

## 솔직히 아쉬운 점

- **셀프서비스가 아닙니다.** 승인·협의 절차가 필요해, 개인 개발자나 소규모 팀이 당장 써보는 용도는 아닙니다.
- **요금·SLA 세부가 아직 없습니다.** 의사결정에 필요한 숫자가 공개되지 않아, 실제 도입 검토는 견적 단계에서 다시 시작해야 합니다.
- **하드웨어 선택의 자유가 제한적입니다.** Trainium 또는 NVIDIA GPU로 구성이 정해지고, AWS가 구축·운영을 맡는 구조입니다.
- **오퍼레이터 국적·보안 인가는 협의 사항입니다.** AWS와 고객이 함께 정한다고만 밝혀, 나라별로 조건이 달라질 수 있습니다.

## 전망

이번 발표의 진짜 의미는 "Claude가 온프레미스에 왔다"가 아니라, **폐쇄형 프런티어 모델도 데이터 주권 요건을 통과할 수 있다는 선례가 생겼다**는 쪽입니다. 한 번 길이 열리면 경쟁사도 같은 길을 따라옵니다. AWS가 OpenAI 모델까지 같은 서비스에 올린 것이 그 신호입니다.

업무 자동화를 검토하는 조직이라면 체크리스트는 이렇게 정리됩니다.

1. 규제 요건이 "데이터 위치"인지 "추론 위치"인지 먼저 확정
2. 그 요건에 맞춰 AI Factories(추론 사내) / 자체 호스팅 에이전트(하네스 사내) / 일반 Bedrock 중 선택
3. 승인 지역·모델 가용성 확인 후 견적으로 TCO 비교
4. 전용 용량 특성에 맞춰 피크 부하·큐 설계 재점검

규제 산업에서 AI 도입을 미뤄둔 팀이라면, 이번 발표는 "검토를 다시 시작할 근거"로는 충분합니다. 다만 가격과 지역 확정 전까지는 PoC 범위로 접근하는 게 안전합니다.

---

**참고 자료**
- Anthropic 공식: [Run Claude on premises via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories)
- AWS 공식: [AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/)
- Amazon 뉴스룸: [AWS and Anthropic bring Claude on-premises via AI Factories](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents)
- TechCrunch(2026.12.2): [AWS is making Anthropic Claude available on-premises for the first time](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/)
