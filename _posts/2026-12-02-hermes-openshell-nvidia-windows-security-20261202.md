---
layout: post
title: "Hermes Agent, NVIDIA OpenShell 보안 런타임 품는다 — 윈도우 상시 에이전트 격리 방식과 변경점 정리 (2026.12.1)"
date: 2026-12-02 07:52:00 +0900
categories: [career]
tags: [헤르메스에이전트, HermesAgent, NVIDIAOpenShell, OpenShell, 에이전트보안, 윈도우에이전트, 샌드박스, MXC, CNCF, NousResearch, 업무자동화, AI에이전트, 2026년12월]
author: "40대 블로거"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-openshell-nvidia-windows-security-20261202/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-openshell-nvidia-windows-security-20261202/00-card.jpg
description: "2026년 12월 1일 NVIDIA GTC 워싱턴 D.C.에서 Nous Research가 OpenShell 보안 런타임을 Hermes 에이전트 하네스에 통합한다고 공식 발표했습니다. 윈도우 사용자를 겨냥한 격리 계층으로, OpenShell은 에이전트 바깥에서 정책을 강제하는 CNCF 샌드박스 프로젝트입니다. 무엇이 바뀌는지, 아직 확정되지 않은 부분은 무엇인지, 상시 자동화를 돌리는 입장에서 지금 점검할 항목까지 정리했습니다."
---

에이전트를 상시로 돌리다 보면 언젠가 반드시 부딪히는 질문이 있습니다. **"이 에이전트가 접근해도 되는 경계가 어디까지인가."** 파일을 읽고, 패키지를 설치하고, API를 호출하고, 자격증명을 쓰는 작업을 자동화 파이프라인에 맡기는 순간, 편리함만큼 통제 부담도 같이 넘어옵니다.

특히 크론잡처럼 사람이 지켜보지 않는 시간대에 에이전트가 도는 구성이라면, 문제는 "에이전트가 똑똑한가"가 아니라 **"에이전트가 규칙을 스스로 어길 수 있는가"** 로 바뀝니다. 프롬프트로 "이 폴더만 건드려"라고 부탁하는 방식은 규칙이 아니라 부탁이기 때문입니다.

2026년 12월 1일, NVIDIA GTC 워싱턴 D.C. 기조 발표에서 이 지점을 정면으로 다루는 소식이 나왔습니다. Nous Research가 **OpenShell 보안 런타임을 Hermes 에이전트 하네스에 통합한다**는 내용입니다. 하드웨어·인프라 발표에 섞여 있어서 한 줄처럼 지나가지만, 에이전트를 오래 굴리는 쪽에는 꽤 무게가 있는 문장입니다.

![NVIDIA GTC 워싱턴 D.C. 'Building Trust in the Age of Agents' 세션 현장](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-openshell-nvidia-windows-security-20261202/00-hero.jpg)
*NVIDIA GTC 워싱턴 D.C.(2026.12.1) 'Building Trust in the Age of Agents' 세션 현장 (출처: NVIDIA)*

> **📌 한줄 요약:** Hermes가 **윈도우에서 상시 실행되는 에이전트**를 위해 OpenShell(에이전트 바깥에서 정책을 강제하는 샌드박스 런타임)을 통합합니다. 방향은 "에이전트에게 권한을 덜 주고, 대신 통제 가능한 실행 환경을 준다"입니다. 다만 **출시 시점과 구체 스펙은 아직 공개되지 않았습니다.**

---

## 1. 무슨 일이 있었나 — GTC D.C. 발표문 속 한 문단

NVIDIA는 12월 1일 보도자료에서 에이전트 안전성 파트너 목록을 길게 늘어놓습니다. Cisco, Databricks, EY, IBM, **Nous Research**, Palantir, Perplexity, Rockwell Automation, ServiceNow, Skild AI가 OpenShell과 OpenShell 레퍼런스 아키텍처를 자사 에이전트 배포 보안에 쓴다는 내용입니다.

그 안에서 Hermes 관련 문장은 이겁니다.

> "Nous Research is integrating OpenShell into the Hermes agent harness to make agents safer for Microsoft Windows users."

해석하면 **"Nous Research가 마이크로소프트 윈도우 사용자의 에이전트를 더 안전하게 만들기 위해 OpenShell을 Hermes 에이전트 하네스에 통합하고 있다"** 입니다. 하네스(harness)라는 표현이 중요합니다. 플러그인 하나를 끼우는 게 아니라, 에이전트를 감싸서 실행하는 **바깥 껍데기 계층**에 들어간다는 뜻이기 때문입니다.

![NVIDIA GTC D.C. 보도자료 'NVIDIA and US Technology Leaders Make Agents Faster and Safer' 대표 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-openshell-nvidia-windows-security-20261202/01-nvidia-press.jpg)
*2026년 12월 1일 NVIDIA 보도자료 대표 이미지 (출처: NVIDIA Newsroom)*

이 발표는 갑자기 튀어나온 게 아닙니다. 타임라인을 정리하면 이렇습니다.

| 시점 | 내용 |
|---|---|
| 2026.06.02 (Build 2026) | 마이크로소프트가 "Hermes Agent will be integrating OpenShell and MXC in their new Windows application"이라고 공개. Nous CEO Dillon Rolnick이 "상시 실행 에이전트는 의도적인 격리가 필요하다"고 코멘트 |
| 2026.11.10 (KubeCon NA) | NVIDIA가 OpenShell을 **CNCF 샌드박스 프로젝트**로 기증 |
| 2026.12.01 (GTC D.C.) | NVIDIA가 OpenShell 확장 표면(익스텐션) 공개와 함께, Nous Research의 Hermes 하네스 통합을 재확인 |

즉 **6월에 예고한 윈도우 격리 계획이 12월에 "진행 중"으로 다시 확인된** 흐름입니다. 새 기능 발표라기보다, 예고된 아키텍처 변경이 공식 파트너 목록에 이름을 올린 사건에 가깝습니다.

![NVIDIA OpenShell 아키텍처 개념도](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-openshell-nvidia-windows-security-20261202/02-openshell-architecture.jpg)
*OpenShell 샌드박스 실행 구조 개념도 (출처: NVIDIA / build.nvidia.com)*

---

## 2. OpenShell이 실제로 하는 일 — "규칙을 에이전트 밖에 둔다"

OpenShell을 한 줄로 줄이면 **"에이전트에게 일할 권한은 주되, 데이터·시크릿·네트워크에는 무제한 접근을 주지 않는 실행 런타임"** 입니다.

공식 문서가 설명하는 동작 방식은 이렇습니다.

- 에이전트는 **샌드박스 환경**에서 실행됩니다. 파일 읽기, 패키지 설치, API 호출 같은 작업은 그 안에서 일어납니다.
- 무엇을 만질 수 있는지는 **선언적 정책(policy)** 으로 정합니다. 코드가 아니라 설정으로 권한을 정의합니다.
- 정책은 **에이전트의 운영 환경 바깥에서** 강제됩니다. NVIDIA 보도자료 표현을 그대로 옮기면 "에이전트의 운영 환경 외부에서 그 행동을 관리"하는 구조입니다.
- 목적은 세 가지로 명시돼 있습니다. **허용되지 않은 파일 접근 차단, 데이터 유출 방지, 통제되지 않은 네트워크 활동 억제.**

여기서 실무적으로 중요한 건 **"정책이 에이전트 밖에 있다"** 는 점입니다. 프롬프트 인젝션으로 에이전트의 판단이 흔들려도, 정책 엔진은 에이전트가 조작할 수 있는 위치에 있지 않습니다. 지금까지 자동화를 돌리면서 많이 쓰는 방식(에이전트에게 "이 디렉터리만 봐"라고 시스템 프롬프트로 지시)과는 신뢰 수준이 다릅니다.

프로젝트 상태도 확인해 둘 만합니다.

| 항목 | 내용 |
|---|---|
| 거버넌스 | CNCF 샌드박스 프로젝트 (2026.11.10 기증) |
| 라이선스 | Apache-2.0 |
| 저장소 | `ai-openshell/openshell` (별 2.2만 개대, 2026.12.1 기준) |
| 문서 | docs.nvidia.com/openshell (v0.1.11) |
| 위치 | NVIDIA Open Agent Safety Platform / OpenShell 레퍼런스 아키텍처의 구성 요소 |

버전이 **0.1.x**라는 점은 기억해 둘 필요가 있습니다. 기능과 API가 빠르게 바뀌는 단계이고, 실제로 0.1.x에서 "안정적인 릴리스 주기, 새로운 격리 프리미티브, 확장된 익스텐션 표면"이 추가됐다고 문서에 적혀 있습니다. 프로덕션에 바로 물릴 물건이라기보다, **표준이 굳어가는 중인 기반 기술**로 보는 편이 정확합니다.

---

## 3. Hermes에 붙으면 달라지는 것 — 윈도우 상시 실행의 격리

그럼 Hermes 사용자 입장에서 체감 변화는 무엇일까요. 발표문과 Build 2026 자료를 근거로 정리하면 세 가지입니다.

**① 상시 실행 에이전트의 격리 계층**

Nous CEO의 표현이 이 맥락을 정확히 찌릅니다. *"계속 돌아가는 로컬 에이전트는 의도적인 격리가 필요하다."* 텔레그램·디스코드 게이트웨이로 24시간 붙어 있는 구성, 크론잡으로 정해진 시간마다 도는 구성은 사람이 매 순간 지켜보지 않습니다. 이때 OS 계정 권한을 그대로 물려받은 에이전트는 사고 반경이 곧 PC 전체가 됩니다. OpenShell은 여기에 **정책 기반의 실행 경계**를 넣는 시도입니다.

**② 윈도우 네이티브 샌드박스(MXC)와의 결합**

Build 2026에서 마이크로소프트는 "NVIDIA가 MXC 위에 OpenShell을 윈도우로 가져온다"고 밝혔습니다. MXC는 마이크로소프트의 실행 컨테이너 기술이고, OpenShell은 그 위에서 정책을 다루는 층입니다. Hermes의 윈도우 앱(MSIX/스토어 배포)이 이 조합을 쓰게 되면, **"앱 샌드박스 + 에이전트 정책"** 이중 구조가 됩니다. 참고로 윈도우 쪽은 이미 OpenClaw가 MXC 기반으로 노드·게이트웨이를 격리 실행하는 사례가 먼저 나와 있습니다.

**③ 확장 표면 — 추론·도구·시스템 권한을 따로 조정**

이번 GTC에서 NVIDIA가 강조한 건 OpenShell의 **익스텐션**입니다. 조직이 자기 인프라에 맞춰 에이전트 권한을 커스터마이즈할 수 있게 열어준다는 내용이고, 범위가 구체적입니다.

- **추론(inference)** 권한 — 어떤 모델·엔드포인트를 쓸 수 있는지
- **도구 사용(tool use)** 권한 — 어떤 도구를 호출할 수 있는지
- **시스템 접근(system access)** 권한 — 파일·프로세스·네트워크 접근 범위
- 이와 별개로 **로그인·정책 집행·기밀 정보**는 조직이 계속 통제

자동화 파이프라인을 운영하는 입장에서 이 구분은 쓸모가 있습니다. 지금은 "에이전트 전체 허용/차단"밖에 선택지가 없는 경우가 많은데, **추론은 허용하되 특정 도구만 막는** 식의 세밀한 조합이 가능해지는 방향이기 때문입니다.

---

## 4. 곁다리로 같이 나온 것 — Nous 마켓플레이스의 CUDA-X 검증 스킬

같은 보도자료에 Hermes 생태계와 직접 연결되는 항목이 하나 더 있습니다. NVIDIA가 **CUDA-X 라이브러리용 '검증된 스킬(verified skills)'** 을 여러 에이전트 마켓플레이스에 올렸다는 내용입니다. 명단에 Anthropic Claude, Cursor, Databricks, **Nous Research**, OpenAI ChatGPT, OpenClaw, Vercel이 나란히 있습니다.

NVIDIA가 제시한 수치는 **정확도 60% 향상**입니다. 에이전트가 CUDA-X 계열 도구를 "감으로" 호출하는 대신, 검증된 사용법을 스킬로 받아 쓰면 작업 정확도가 올라간다는 논리입니다. 여기에 더해 에이전트 워크로드용 서버(Vera RTX PRO Server)가 CUDA-X 가속 앱에서 x86 CPU 전용 서버 대비 최대 200배 빠르다는 발표도 붙습니다. 다만 이 서버는 **2027년 상반기** 출시 예정이라, 지금 당장 선택지에 들어오는 물건은 아닙니다.

정리하면 이번 발표는 **"에이전트를 더 세게 묶는 층(OpenShell)"과 "에이전트를 더 정확하게 만드는 층(CUDA-X 검증 스킬)"을 동시에 밀고 있는** 그림입니다. Hermes에는 두 축이 모두 걸립니다.

![Hermes Agent 공식 이미지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/hermes-openshell-nvidia-windows-security-20261202/03-hermes-official.jpg)
*Hermes Agent 공식 사이트 대표 이미지 (출처: Nous Research)*

---

## 5. 솔직히, 아직 모르는 것들

좋은 소식만 모아 놓으면 판단을 그르칩니다. 발표문에 **없는** 것들을 짚어두겠습니다.

- **출시 시점이 없습니다.** "integrating"이라고만 적혀 있습니다. v0.24.0에 들어가는지, 내년인지, 어떤 형태(내장 기능인지 플러그인인지)인지는 공개되지 않았습니다. Hermes 릴리스 노트를 봐도 아직 OpenShell 언급은 확인되지 않습니다.
- **윈도우 한정으로 읽힙니다.** 문장이 "Microsoft Windows users"를 명시합니다. 맥·리눅스에서 도는 구성에는 당장 영향이 없다고 보는 게 안전합니다. 다만 OpenShell 자체는 리눅스·쿠버네티스 진영에서 먼저 자리 잡은 프로젝트라, 장기적으로는 플랫폼이 넓어질 여지가 있습니다.
- **성능 오버헤드가 공개되지 않았습니다.** 샌드박스와 정책 검사는 공짜가 아닙니다. 파일 I/O가 잦은 작업이나 빌드 파이프라인에서 체감 차이가 얼마나 될지는 직접 재봐야 알 수 있습니다.
- **기존 앱 샌드박스와의 관계가 불명확합니다.** 윈도우 MSIX 앱은 이미 나름의 컨테이너 제약을 갖습니다. MXC·OpenShell이 그 위에 겹칠 때 권한 모델이 어떻게 정리되는지는 문서가 나와야 확인됩니다.
- **0.1.x 프로젝트입니다.** 정책 DSL이 바뀌면 그 위에 얹은 설정도 바뀝니다. 업무 자동화에 깊게 넣을수록 업그레이드 비용을 각오해야 합니다.

---

## 6. 지금 당장 할 수 있는 것 — 발표를 기다리지 않는 권한 정리

OpenShell 통합을 기다릴 필요는 없습니다. 지금 파이프라인에서 바로 점검할 수 있는 항목은 이렇습니다.

1. **에이전트 전용 OS 계정을 분리했는가.** 관리자 계정으로 에이전트를 돌리는 구성은 어떤 샌드박스가 들어와도 무의미해집니다.
2. **시크릿이 에이전트 환경변수에 그대로 들어 있는가.** `.env`를 읽을 수 있는 에이전트는 이미 유출 경로입니다. 정책 계층이 들어오면 이걸 밖으로 빼는 게 자연스러워집니다.
3. **네트워크 허용 목록이 있는가.** "아웃바운드 전부 허용"은 데이터 유출 방지 관점에서 가장 큰 구멍입니다.
4. **크론잡 실행 로그에 어떤 도구를 호출했는지 남는가.** 정책을 세밀하게 나누려면 먼저 현재 사용 패턴이 데이터로 있어야 합니다.
5. **파일 접근 범위를 작업 폴더로 좁혔는가.** 프롬프트 지시가 아니라 OS 권한으로 좁히는 게 핵심입니다.

이 다섯 개를 정리해 두면, 나중에 OpenShell이 실제로 붙었을 때 **정책 파일로 옮겨 적는 작업**만 남습니다. 순서를 거꾸로 하면 마이그레이션이 두 배로 늘어납니다.

---

## 7. 정리 — "더 똑똑한 에이전트"보다 "믿을 수 있는 실행 환경"

이번 발표를 한 문장으로 줄이면 이렇습니다. **에이전트 경쟁의 무게중심이 모델 성능에서 실행 통제로 옮겨가고 있고, Hermes는 그 통제 계층을 윈도우에 먼저 붙이겠다고 공식 확인했다.**

개인적으로 눈여겨보는 지점은 세 가지입니다.

- Hermes 릴리스 노트에 OpenShell 관련 항목이 실제로 등장하는 시점 (통합이 문서로 증명되는 순간)
- 정책 설정이 CLI·데스크톱 어디에서 다뤄지는지 (실무에서는 GUI에서 보여야 쓰입니다)
- 샌드박스가 켜졌을 때 기존 스킬·플러그인이 얼마나 그대로 동작하는지 (격리는 늘 호환성과 맞바꿈입니다)

솔직히 지금 단계에서 "당장 설치해서 써보세요"라고 말할 수 있는 물건은 아닙니다. 발표와 문서 사이의 간격이 남아 있으니까요. 다만 **상시 실행 에이전트를 업무에 붙여 쓰는 쪽이라면, 다음 분기에 나올 Hermes 릴리스 노트에서 OpenShell 키워드를 한 번쯤 검색해 볼 가치가 있는 뉴스**입니다. 보안 기능은 늘 사고가 난 뒤에 찾게 되는데, 이번엔 미리 준비할 시간이 주어진 셈입니다.

가성비 좋은 구성은 결국 **권한은 좁게, 로그는 넓게**입니다. 그 원칙에 도구가 하나 더 붙는 소식이었습니다.

> **💡 참고**
> - NVIDIA 보도자료: [NVIDIA and US Technology Leaders Make Agents Faster and Safer](https://nvidianews.nvidia.com/news/nvidia-and-us-technology-leaders-make-agents-faster-and-safer) (2026.12.1)
> - NVIDIA 블로그: [NVIDIA Expands Open Source Commitment With OpenShell](https://blogs.nvidia.com/blog/open-source-openshell-infrastructure/) (2026.11.10)
> - CNCF: [Building secure AI agent infrastructure with OpenShell](https://www.cncf.io/blog/2026/12/01/building-secure-ai-agent-infrastructure-with-openshell/) (2026.12.1)
> - OpenShell 문서: [docs.nvidia.com/openshell](https://docs.nvidia.com/openshell/home)
> - Build 2026 배경: [Furthering Windows as the trusted platform for development](https://blogs.windows.com/windowsdeveloper/2026/06/02/build-2026-furthering-windows-as-the-trusted-platform-for-development/)
> - Hermes 문서: [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs)
