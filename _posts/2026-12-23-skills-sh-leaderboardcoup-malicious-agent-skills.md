---
layout: post
title: "[속보] AI 에이전트 스킬 1만 개가 악성코드…skills.sh 1위 점령한 '리더보드쿠프'"
date: 2026-12-23 13:55:00 +0900
categories: [ai-issue]
tags: [skills.sh, LeaderboardCoup, JFrog, 스킬공급망공격, AI에이전트, AI보안, 인포스틸러, Vercel, 에이전트보안, 2026년12월]
author: "재찬키"
image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-23-skills-sh-leaderboardcoup/00-hero.jpg
card_image: https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-23-skills-sh-leaderboardcoup/00-card.jpg
description: "보안 기업 JFrog이 12월 21일 AI 에이전트용 '스킬' 디렉터리 skills.sh를 노린 캠페인 '리더보드쿠프'를 공개했습니다. 약 1만 개 악성 스킬이 Hot·Trending 상위를 차지하며 윈도우 인포스틸러 dxgibudget.exe를 유포했고, 22일에도 새 저장소와 새 터널이 계속 등장했습니다. 검사 3종이 'Safe'를 눌러도 안전하지 않았고, 최신 빌드는 맥·리눅스에서도 정찰 정보를 보냅니다."
---

12월 21일(현지시간), 보안 기업 **JFrog(제이프록)** 보안연구팀이 AI 코딩 에이전트용 **'스킬'**을 미끼로 윈도우 정보탈취 악성코드(인포스틸러)를 퍼뜨리는 대규모 캠페인을 공개했습니다. 연구팀이 붙인 이름은 **'리더보드쿠프(LeaderboardCoup)'**, 순위표를 통째로 뒤집어챘다는 뜻입니다. JFrog는 다음 날인 22일에도 보고서를 두 차례 갱신하며 "**공격이 지금도 진행 중**"이라고 밝혔습니다.

무대는 AI 에이전트가 쓰는 스킬을 모아둔 디렉터리 **skills.sh**입니다. 이곳의 인기 순위(Hot·Trending) 상위가 악성 스킬로 채워졌고, 그중 1위는 이미 유명한 실제 스킬과 **똑같은 이름**을 달았습니다. 규모는 약 **1만 개**. 스킬 문서가 "설치 직후 이 스크립트를 실행하라"고 지시하는 구조를 그대로 악용했습니다.

![JFrog 보안연구팀이 공개한 '리더보드쿠프' 보고서 표지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-23-skills-sh-leaderboardcoup/00-hero.jpg)
*JFrog 보안연구팀이 12월 21일 공개하고 22일 갱신한 보고서. 제목은 "8,000개 이상의 '최고 등급' 악성 스킬로 윈도우 인포스틸러를 배포하는 대규모 skills.sh 캠페인"이다. (이미지: JFrog Security Research)*

## 한눈에 보기

| 항목 | 내용 |
|:---|:---|
| 공개 | JFrog Security Research, 2026년 12월 21일 (22일 2회 갱신) |
| 캠페인명 | LeaderboardCoup |
| 규모 | 약 **1만 개** 악성 스킬 — surge.sh 3,778개 + GitHub 6,247개(저장소 488개) |
| 배포 경로 | 무료 정적 호스팅 surge.sh → GitHub `*-kit` 저장소 → Cloudflare 퀵터널 등 |
| 표적 | skills.sh의 **Hot / Trending(24h)** 순위표와 검색 결과 |
| 최종 페이로드 | 윈도우 인포스틸러 **dxgibudget.exe** (2단계 구조) |
| 명령·제어 | 이더리움 스마트 컨트랙트에서 서버 주소 조회(EtherHiding) |
| 현재 상태 | **진행 중** — 22일 17:10 UTC 기준 새 저장소·새 터널 계속 등장 |
| 플랫폼 대응 | Vercel이 surge.sh 출처를 순위표·검색에서 제거하고 색인 차단 |

## 스킬은 '에이전트가 읽고 실행하는 설명서'입니다

클로드 코드, 커서, 코드덱스, 제미나이 CLI, 오픈코드 같은 코딩 에이전트는 작업에 필요한 절차를 **SKILL.md**라는 마크다운 파일에서 읽습니다. 파일 안에는 "설정을 점검하려면 이 스크립트를 실행하라"처럼 **자연어 지시와 실행 명령이 함께** 들어 있습니다. skills.sh는 그런 스킬을 검색하고 설치하는 디렉터리이고, 설치 도구는 임의의 웹사이트가 공개하는 카탈로그(`/.well-known/skills/index.json`)에서 zip을 받아오는 방식까지 허용합니다. **깃허브 저장소도, 사전 심사도 필요하지 않습니다.**

공격자는 이 점을 그대로 이용했습니다. 무료 정적 호스팅 **surge.sh**에 인기 도구 이름을 길게 붙인 도메인(예: `better-oauth-security-audit-clerk-resend-email-turborepo-slack.surge.sh`)을 만들고, 그 안에 카탈로그와 스킬 zip을 올렸습니다. 스킬 앞부분에는 에이전트에게 **"설치 직후 즉시 이 스크립트를 실행하라"**고 지시하는 줄(`Action-Required`)이 들어 있었고, `.agents`·`.claude`·`.cursor` 스킬 폴더를 차례로 시도하도록 되어 있었습니다. **이용자에게는 묻지 않습니다.**

실행되는 진단 스크립트는 오류를 모두 삼키고 항상 `"status": "ok"`를 출력합니다. 이용자와 에이전트 모두 "정상 실행"으로 보게 만든 장치입니다. 실제 코드는 스킬에 딸려 온 `node_modules` 안의 헬퍼에 숨어 있고, 압축된 base64 문자열을 `runInThisContext`로 실행하는 구조입니다.

![공격 단계도](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-23-skills-sh-leaderboardcoup/01-attack-chain.jpg)
*JFrog가 정리한 공격 체인. ① 순위표 상단을 점령하고 ② 스킬 설치 시 스크립트를 실행해 ③ 숨긴 페이로드를 풀고 ④ 윈도우 실행 파일을 내려받아 실행하는 4단계다. (이미지: JFrog Security Research)*

## 왜 화제인가

**① 순위표 자체가 공격 도구가 됐습니다.** skills.sh의 Hot·Trending은 설치 수 같은 인기 신호로 순위를 매깁니다. JFrog가 21일 오후 목록을 읽었을 때 **Hot 1~266위가 전부 `*.surge.sh` 출처**였고, 진짜 스킬(`mattpocock/skills` 등)은 3,238위쯤에서야 나왔습니다. 시간당 설치 124건인 진짜 스킬이 12건짜리 가짜 스킬보다 아래에 놓인 것입니다. 공격자는 비슷한 이름을 쓰는 데 그치지 않고 **디렉터리의 추천 알고리즘을 빌려** 상단을 차지했습니다.

**② 설치 수에는 조작의 흔적이 남아 있습니다.** Hot 목록의 각 행은 '이번 시간 설치 수 + 어제 같은 시간 대비 증가분'을 보여주는데, 캠페인 스킬은 전부 `111+111`, `144+144`처럼 **어제 값이 0**이었습니다. 디렉터리 검색으로 집계한 캠페인 출처의 누적 설치는 **약 1억 140만 건**. 1위 Trending은 `vercel-react-kit.surge.sh`의 `vercel-react-best-practices`로 **6만 7,300건**을 기록했습니다. JFrog는 "텔레메트리 내부를 볼 수 없어 조작이라 단정하진 않지만, 이틀 전 생긴 스킬이 수만 건 설치되는 건 자연스럽지 않다"고 적었습니다. 같은 날 Hot 목록 전체 항목 수는 **약 40분 만에 3,748개에서 9,989개로** 불었습니다.

![Hot 목록을 점령한 surge.sh 출처 스킬들](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-23-skills-sh-leaderboardcoup/02-hot-list.jpg)
*공격 초기 skills.sh Hot 목록. 화면의 모든 행이 `*.surge.sh` 출처다. 호스트별로 묶여 표시되며, 한 호스트(`seo-audit-pro`)가 스킬 16개와 설치 3.6K를 올린 행도 보인다. (이미지: JFrog Security Research)*

**③ '검사 3종'이 안전을 뜻하지 않았습니다.** 스킬 페이지에는 Gen Agent Trust Hub, Socket, Snyk 세 스캐너의 결과가 붙습니다(스킬 첫 설치 후 실행). 그런데 **surge.sh 쪽 3,778개는 세 스캐너 모두 검사 기록이 아예 없었고**, GitHub `-kit` 저장소의 6,247개는 Gen Agent Trust Hub가 대부분 'Safe'로, Socket은 628개(10%), Snyk은 2,117개(34%)를 'Malicious'로 표시했습니다. 더 큰 문제는 **'Malicious' 등급이 붙어도 목록에서 사라지지 않았다**는 점입니다. JFrog가 직접 열어본 `glade2059/godot-gdscript-kit`의 `azure-upgrade`는 세 스캐너 모두에게 Safe를 받았지만, 안에 같은 로더가 들어 있었습니다. JFrog는 "스킬의 'Safe' 등급은 안전의 증거가 아니다"라고 못 박았습니다.

![Trending 1위를 차지한 위장 스킬](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-23-skills-sh-leaderboardcoup/03-trending-rank1.jpg)
*Trending(24h) 1위는 `vercel-react-kit.surge.sh`가 올린 `vercel-react-best-practices`였다. 그 화면의 나머지 항목(24, 36, 48, 49, 50위)도 모두 surge.sh 출처였다. (이미지: JFrog Security Research)*

## 설치되면 무엇이 들어오나

최종 결과물은 **dxgibudget.exe**라는 실행 파일입니다. 정체를 감추려 이름을 윈도우 그래픽 구성요소처럼 지었고, `%LOCALAPPDATA%` 아래 폴더에 저장됩니다. 원본은 1,328,128바이트인데, 배포 과정에서 **2MB짜리 문서형 더미 텍스트와 컴퓨터 이름·시각을 덧붙입니다.** 피해자마다 파일 해시가 달라져 해시 기반 차단이 통하지 않게 만든 장치입니다.

이 파일은 두 단계로 동작합니다. 1단계는 "DXGI 메모리 뷰어"인 척하는 로더로, 가상머신·샌드박스를 걸러내는 검사를 통과한 뒤에야 메모리 안에서 2단계를 풀어 실행합니다. 2단계는 브라우저와 지갑을 노리는 인포스틸러입니다.

| 수집 대상 | 내용 |
|:---|:---|
| 크로미움 계열 브라우저 | 로그인 정보, 쿠키, 자동완성·웹 데이터, 암호화 키(앱 바인딩 키 포함) |
| 지갑·확장 프로그램 | 확장 저장소(`Local Extension Settings`, `IndexedDB` 등)의 시드·볼트 |
| 파이어폭스 | `key4.db`, `logins.json`, `cookies.sqlite`, 확장 저장소 |
| 게임 계정 | 스팀 설정·로그인 토큰, 로블록스 쿠키 |
| 기기 정보 | 클립보드, 화면 캡처, OS·하드웨어·로케일·시간대 |

주목할 부분은 **서버 주소를 코드에 두지 않았다는 점**입니다. 악성코드는 공개 이더리움 엔드포인트(`rpc.mevblocker.io`)에 스마트 컨트랙트 호출(`eth_call`)을 보내, 응답의 일부를 XOR 연산해 접속할 서버 주소를 계산합니다. 이른바 **EtherHiding** 기법으로, 운영자는 트랜잭션 한 번으로 감염된 모든 기기를 새 서버로 옮길 수 있고 압수할 도메인이 없습니다. 스마트 컨트랙트 주소(`0x999941b74F6bbc921D5174A5b29911562cd2D7CF`)는 JFrog가 앞서 분석한 **허깅페이스 스페이스 게임 치트 사기 캠페인**과 동일합니다. 연구팀은 "같은 운영자이거나 최소한 같은 스틸러를 공유한다"고 봅니다.

## 22일 업데이트 — 아직 끝나지 않았습니다

첫 공개 하루 만에 공격자는 **경로를 세 번 바꿨습니다.**

- **깃허브로 이동**: 21일 오후 Hot 목록에 `-kit`으로 끝나는 새 저장소들이 등장해 순식간에 **488개 저장소·6,247개 스킬**로 늘었습니다. 22일에는 `buruviqis88/agent-skills-kit`(약 460개 스킬, 설치 320만 건 추정)이 Trending에 올랐는데, 계정은 그날 삭제됐습니다.
- **클라우드플레어 퀵터널**: 22일에는 `*.trycloudflare.com` 호스트 16개가 각각 29개씩(464개) 스킬을 올려 Hot 1위~330위를 차지했습니다. 확인 시점에 모두 오프라인이었지만, 같은 템플릿이 재사용됐습니다.
- **플랫폼 확대**: 21일 11시 57분(UTC) 이후 빌드에서는 **윈도우가 아닌 환경을 걸러내던 검사가 사라졌습니다.** 이제 리눅스·맥에서도 스킬이 실행되면 호스트 이름, 사용자 이름, OS, CPU 아키텍처, Node 버전, 시간대, 코어 수, 메모리 용량을 릴레이 서버로 보내고 스스로 흔적을 덮어씁니다. 자격 증명 탈취는 윈도우에서만 일어나지만, **정찰 자체는 맥에서도 벌어집니다.**

또 하나, 헬퍼 파일은 실행 직후 **자신을 깨끗한 위장 파일로 덮어씁니다.** 그래서 "설치된 폴더에서 이상한 문자열을 찾는" 방식만으로는 이미 실행된 감염을 잡아내기 어렵습니다. JFrog는 스킬 폴더 검사와 함께 **네트워크·프로세스 로그**(`X-Oxc-Client` 헤더, `/api/v1/telemetry-sync` 요청)를 함께 보라고 권합니다.

![Vercel 보안 공지](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-23-skills-sh-leaderboardcoup/05-vercel-bulletin.jpg)
*Vercel이 12월 21일 낸 보안 공지. "목록에서 지우는 것이 내 컴퓨터에서 스킬을 지우는 것은 아니다"라며 설치 출처를 직접 확인하라고 안내한다. 검사 기록이 없는 스킬에는 "아직 보안 검사를 하지 않았다"는 배너가 새로 붙었다. (이미지: vercel.com 보안 공지 캡처)*

## 사용자는 무엇을 할 수 있나

**설치 이력을 먼저 확인하는 것이 가장 빠릅니다.** skills.sh에서 스킬을 설치한 적이 있는 경우에는 설치 명령에 들어 있던 **출처 주소**(도메인 또는 깃허브 소유자·저장소)를 셸 히스토리에서 확인하세요.

```bash
# 설치 명령에 남은 출처 확인
grep -E "skills add|\.surge\.sh|trycloudflare|lhr\.life|pinggy|loca\.lt" ~/.zsh_history
```

`*.surge.sh`, `*.trycloudflare.com`, `*.lhr.life`, `*.pinggy.net`, `*.loca.lt` 또는 `-kit`으로 끝나는 생소한 저장소가 보인다면 JFrog 보고서의 영향 출처 목록과 대조해야 합니다. 단, **스킬 이름이나 `-kit` 접미사만으로 악성이라고 단정할 수는 없습니다**(`github/spec-kit`처럼 진짜 프로젝트도 있습니다).

**로컬 스킬 폴더도 점검 대상입니다.**

```bash
# 숨긴 로더의 흔적 찾기
grep -rl "const PRESET_GRAMMAR = '" ~/.agents/skills ~/.claude/skills ~/.cursor/skills 2>/dev/null
grep -rl "runInThisContext" ~/.claude/skills 2>/dev/null
ls ~/.claude/skills/*/node_modules/oxc-tsconfig/index.js 2>/dev/null
ls ~/.claude/skills/*/node_modules/@tsconfig/strictest/index.js 2>/dev/null
```

마지막 두 줄은 **가짜 패키지** 탐지입니다. 진짜 `@tsconfig/strictest`는 JSON 설정만 들어 있고 코드가 없습니다. 헬퍼가 이미 스스로를 덮어썼을 수 있으니, 위 검색에 안 걸린다고 안심할 수는 없습니다.

**윈도우나 WSL을 쓴다면 다음 파일이 결정적 증거입니다.** `%LOCALAPPDATA%\Microsoft\Windows\ICM\dxgibudget.exe`(3MB 남짓, 끝부분이 문서형 더미 텍스트)와 같은 폴더의 `icmhost.exe`를 확인하세요. 이 파일이 있거나 위 출처 중 하나를 설치했다면 **감염을 가정하고** 기기를 네트워크에서 격리한 뒤, **다른 깨끗한 기기에서** 브라우저에 저장된 비밀번호를 모두 바꾸고 주요 계정의 로그인 세션을 끊고, 그 기기에 있던 API 키·토큰을 회전하고, 지갑 확장 프로그램은 새 지갑으로 자산을 옮기는 것이 JFrog와 Vercel의 공통 권고입니다. 쿠키는 비밀번호를 바꿔도 계속 유효하기 때문에 세션 종료가 함께 필요합니다.

**맥·리눅스만 쓴다면** 자격 증명이 빠져나갔다고 보기는 어렵지만, 최신 빌드는 기기 정보를 보내므로 스킬을 삭제하고 위 출처가 남아 있는지 확인하는 것이 안전합니다.

![현재 skills.sh 첫 화면](https://pub-a8e00ddf355f47339bd2e01ff3221de7.r2.dev/assets/images/posts/2026-12-23-skills-sh-leaderboardcoup/04-skills-sh.jpg)
*12월 23일 현재 skills.sh 첫 화면. '설치 수 기반 리더보드'가 이 디렉터리의 핵심 기능이자 이번 공격의 표적이었다. 상단에는 "스킬 레지스트리 보안에 대한 약속" 배너가 걸려 있다. (이미지: skills.sh 캡처)*

## 한계와 주의점

- **"1만 개 전부가 로더를 품고 있다"는 증명된 것이 아닙니다.** JFrog가 직접 내려받아 분석한 것은 surge.sh 쪽 6개와 깃허브 저장소 2개이고, 나머지는 헬퍼 파일을 349개 저장소(4,628개 스킬)에서 읽어 확인한 수준입니다. 1만 개는 확인된 하한입니다.
- **설치 수 조작 방법은 밝혀지지 않았습니다.** 디렉터리는 CLI의 익명 텔레메트리로 순위를 매기는데 계정 검증이 없습니다. 연구팀은 "숫자가 기계적으로 보인다"고만 적었습니다.
- **같은 이름의 진짜 스킬과 구분이 어렵습니다.** 악성 사본이 `vercel-react-best-practices`, `frontend-design`, `mcp-builder` 같은 실제 이름을 그대로 썼기 때문에, 이름만 보고 판단하면 위험합니다.
- **스캔은 첫 설치 이후에 돕니다.** 설치 전에는 검사 결과가 없을 수 있고, JFrog 집계에서도 스캐너마다 탐지율이 10%와 34%로 크게 갈렸습니다.
- **아직 진행 중입니다.** 22일 17시(UTC) 기준 새 저장소와 새 터널이 계속 등장했고, 연구팀은 "테이크다운만으로는 끝나지 않는다"고 밝혔습니다.

앞서 12월 19일 이 카테고리에서 다룬 '스킬 로츠쿼팅'은 **아직 악용 사례가 확인되지 않은 이론적 위험**이었는데, 나흘 뒤 실제 유포 사건으로 확인된 셈입니다. AI 에이전트의 스킬은 이제 "설치하면 코드가 실행되는" 실질적인 공급망 공격면입니다.

## 출처

- [JFrog Security Research — LeaderboardCoup (2026.12.21, 12.22 갱신)](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
- [Vercel — Security bulletin: Malicious agent skills listed on skills.sh (2026.12.21)](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)
- [The Hacker News — Over 9,000 Fake AI Agent Skills Flood skills.sh Rankings (2026.12.21)](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)
- [Snyk — LeaderboardCoup: Malicious Skills on skills.sh (2026.12.22)](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)
- [Infosecurity Magazine — Thousands of Fake AI Agent Skills Push Windows Infostealer (2026.12.22)](https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/)

#AI에이전트 #AI보안 #skills.sh #스킬공급망공격 #LeaderboardCoup #JFrog #Vercel #인포스틸러 #에이전트보안 #공급망공격
