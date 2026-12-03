<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/brand/qeploy/Qeploy-Logo-Dark.svg" />
    <img src="./profile/assets/brand/qeploy/Qeploy-Logo-Primary.svg" alt="Qeploy" width="320" />
  </picture>
</p>

<p align="center">
  <strong>대화형 AI 웹서비스 빌드·배포 플랫폼</strong><br />
  말로 만들고, 미리보기로 확인하고, 내 GitHub·AWS에 배포합니다.<br />
  실행 화면을 짚어 고치고, 고친 전후를 비교해 반영합니다.
</p>

<p align="center">
  <a href="https://qeploy.com">qeploy.com</a> ·
  <a href="https://youtu.be/ps9nNNANyLU">본선 시연 영상</a> ·
  <a href="./profile/docs/finals-presentation.pdf">발표 자료 (PDF)</a> ·
  <a href="https://www.npmjs.com/package/@qeploy/cli">@qeploy/cli</a>
</p>

> [!WARNING]
> **서비스 일시 중단 (2026.10.30~)** — 로그인, 프로젝트·배포·도메인, MCP·CLI 연동이 동작하지 않습니다. [qeploy.com](https://qeploy.com)에서는 소개와 템플릿만 볼 수 있습니다. Oracle Cloud 무료 서버 자리가 나는 대로(11.12부터 자동 재시도 중) 백엔드를 `api.qeploy.com`으로 옮겨 다시 열고, 중단 뒤 개발한 기능과 에이전트 도구 0.2.0도 그때 함께 공개합니다.

<p align="center">
  <a href="https://youtu.be/ps9nNNANyLU">
    <img src="./profile/assets/demo/finals-2026-12.jpg" alt="Qeploy 본선 시연 영상 — 고치기 전후를 밀어 보며 비교하는 장면" width="720" />
  </a><br />
  <sub>본선 시연 3분 52초 — 카페 메뉴 앱 하나로 만들기 → 짚기 → 비교 → 배포 → 휴대폰에서 고치기</sub>
</p>

<details>
<summary>영상 흐름 · 녹화 조건 · 이전 시연 영상</summary>

1. **시작** — GitHub 로그인, 저장소 권한, 내 AI 키
2. **만들기** — 기본 스킬을 켜고 말로 요청 → 계획 승인 → Claude Code가 만들고 미리보기로 확인
3. **짚기** — 미리보기에서 「담기」 단추를 짚고 "세 개 모두 더 크고 주황색으로" 한 줄로 요청 → 단추 세 개가 바뀜
4. **비교** — 고치기 전후를 겹쳐 보고, 나란히 보고, 밀어 보며 비교한 뒤 반영할지 고름
5. **서비스로** — GitHub 저장소 연결 → 주문을 저장하는 서버·DB 코드 → AWS 서버·DB 생성 승인 → `cafe-menu.qeploy.com` 도메인 연결 → 배포된 사이트에서 주문
6. **터미널과 휴대폰** — `qeploy share web`으로 앱을 공유 → 휴대폰에서 가격을 짚음 → 터미널에서 받음 → Claude Code가 Qeploy MCP로 읽고 고침 → 휴대폰에서 확인 → push

**녹화 조건**

- 직접 시연하면 한 흐름에 약 16분(요청 → 생성·미리보기 7분, 서버·DB·배포·도메인 9분)이 걸려 영상으로 보여 줍니다.
- 서비스가 중단된 상태라, 시작 장면만 2026-10-29 qeploy.com 운영 서버 녹화이고 나머지는 2026-11-30에 로컬로 띄운 Qeploy 서버로 녹화했습니다. 저장소·서버·DB·도메인은 실제 GitHub·AWS(EC2·RDS)·Cloudflare에 만들었습니다. AWS는 AWS Academy 학습용 계정이라, 임시 자격 증명을 받도록 로컬 설정만 바꿨습니다.
- 2배 이상 빨리 감은 구간에는 영상에 "빨리 감기 ×N"을 표시했습니다. 기다리는 구간(미리보기 준비 약 1분, 서버·DB 코드와 미리보기 약 3분, 서버 생성 뒤 도메인까지 약 2분)은 건너뛰었습니다.
- 학습용 계정의 서버는 지금 꺼져 있어, `cafe-menu.qeploy.com`에는 화면만 남아 있고 주문은 되지 않습니다.

**이전 시연 영상**

- 예선 전체 흐름 (2분 47초, 2026.11.24): https://www.youtube.com/watch?v=MGlOqCKXzqo
- 2학기 2차 (1분 24초): https://www.youtube.com/watch?v=2mHDFhnFWCs
- 2학기 1차 (1분 26초): https://www.youtube.com/watch?v=M1GR5Z2Jh-o
- 1학기: https://youtu.be/40x44EsGruY

</details>

## 핵심 기능

| | |
| --- | --- |
| **대화로 만들기** | 판단 에이전트가 요청을 나누고, 내 AI 키(BYOK)로 Claude Code·Codex가 만들고 고칩니다 |
| **미리보기** | 세션마다 격리한 Docker 컨테이너에서 실제로 설치·빌드·실행한 결과를 봅니다 |
| **승인 · 배포** | 변경을 승인하면 내 GitHub 저장소와 내 AWS 계정으로 배포합니다 |
| **도메인 · HTTPS** | `*.qeploy.com` 무료 주소나 내 도메인에 DNS 레코드와 인증서를 연결합니다 |
| **짚기 피드백** | 실행 화면을 짚으면 고칠 자리가 요소·컴포넌트·`파일:줄` 후보와 함께 에이전트에게 넘어갑니다. 고친 뒤에는 전후를 비교해 반영할지 고릅니다 |

쓰던 Claude Code·Codex에서도 [MCP](https://www.npmjs.com/package/@qeploy/mcp)·[CLI](https://www.npmjs.com/package/@qeploy/cli)로 Qeploy를 부릅니다. `qeploy share web·android·ios`로 내 컴퓨터의 앱을 링크로 공유하면, 받은 사람이 휴대폰에서 짚은 곳이 터미널의 에이전트에게 갑니다.

> **짚기 실측** — 같은 버튼의 소스 위치를 찾게 했을 때, 스크린샷 + 설명보다 정답 파일에 **61%** 빨리 닿고 토큰은 **43%**, 비용은 **49%** 적게 들었습니다(Claude Code, 24회, 작은 표본).

<details>
<summary><strong>짚기 피드백이 돌아가는 방식</strong></summary>

<p align="center">
  <img src="./profile/assets/presentations/finals-2026/19-pin-feedback-loop.png" alt="만들고 배포한 다음에, 짚어서 고치는 고리" width="100%" />
</p>

배포한 뒤 고칠 곳을 전할 때는 보통 스크린샷을 찍고, 어느 화면의 어느 요소인지 글로 설명하고, 에이전트가 코드에서 그 요소를 다시 찾습니다. 같은 글자가 여러 파일에 있으면 찾는 데 더 오래 걸립니다(Qeploy 웹 소스에서 「저장」을 검색하면 83개 파일, 256줄).

**내 기기 화면 공유에서 (웹 · Android · iOS)**

1. **공유** — `qeploy share web·android·ios`로 내 컴퓨터에서 돌아가는 앱을 링크로 공유합니다. 보는 사람은 설치나 계정 없이 브라우저로 엽니다.
2. **짚기** — 보는 사람이 고칠 곳을 누르고 한 줄을 남깁니다. 범위는 요소 → 폼·컴포넌트 → 화면 전체로 넓힐 수 있고, 끌어서 영역을 고르거나 여러 곳을 ①~⑤ 번호로 함께 보낼 수 있습니다.
3. **받기** — 앱 주인이 터미널(`y`)이나 웹 설정에서 받아야 에이전트에게 넘어갑니다. 받기 전의 글은 액세스 토큰(PAT)으로도 읽을 수 없습니다.
4. **고치기** — Claude Code·Codex가 MCP(`qeploy_share_feedback_*`)나 CLI(`qeploy feedback`)로 짚은 요소·컴포넌트 이름·소스 `파일:줄` 후보·잘라 낸 그림이 담긴 프롬프트를 읽고 고칩니다. 고침으로 표시하면 보는 사람의 화면에 알림이 가고, 보는 사람이 확인합니다.

**Qeploy 웹 미리보기에서 (2026.11 말 추가)**

- **짚어서 요청에 붙이기** — 미리보기의 「짚기」를 누르고 고칠 곳을 고르면 요청 입력창에 칩으로 붙습니다(5곳까지). 범위 넓히기, 끌어서 영역 고르기, ①~⑤ 여러 곳이 그대로 됩니다.
- **같은 것 모두 · 고칠 글** — 같은 모양의 요소(메뉴 카드의 「담기」 단추 세 개 같은)를 한 번에 고르거나, 요소 안의 글을 고칠 대상으로 고릅니다. 같은 것 모두는 기기 화면 공유의 Android·iOS에서도 됩니다.
- **소스 후보** — 코딩 에이전트가 고치기 직전에, 미리보기 컨테이너 안의 소스에서 짚은 요소의 id·클래스·글자를 찾아 `파일:줄` 후보를 지시에 붙입니다.
- **변경 전후 비교** — 고치기 직전과 끝난 뒤의 미리보기를 찍어 둡니다. 겹쳐 보기·밀어 보기·나란히 보기로 비교한 뒤, 그대로 두거나 고치기 전으로 되돌립니다.

</details>

<details>
<summary><strong>짚기 실측 방법과 결과</strong></summary>

<p align="center">
  <img src="./profile/assets/presentations/finals-2026/21-pin-benchmark.png" alt="짚기 실측 — 정답 파일에 닿기까지 −61%, 토큰 −43%, 비용 −49%" width="100%" />
</p>

Qeploy 웹 설정 화면에서 같은 글자가 여러 곳에 있는 버튼 4개를 골라, 같은 지시("이 요소를 그리는 소스 위치를 찾아 파일:줄로 답해")를 두 가지 입력으로 줬습니다. 버튼 4개 × 2조건 × 3회 = 24회, Claude Code(헤드리스, 읽기·검색 도구만)로 2026-11-24에 쟀습니다.

| 지표 (평균) | 스크린샷 + 설명 | 짚기 프롬프트 | 차이 |
| --- | ---: | ---: | ---: |
| 정답 파일에 처음 닿기까지 | 5.6초 | 2.2초 | **−61%** |
| 전체 시간 | 10.1초 | 6.8초 | −33% |
| 턴 | 4.7 | 2.4 | −49% |
| 도구 호출 | 3.7 | 1.4 | −62% |
| 쓴 토큰 | 72.5k | 41.4k | **−43%** |
| 비용 (API 단가 환산, 1건) | $0.165 | $0.084 | **−49%** |
| 맞는 위치를 찾은 횟수 | 12/12 | 12/12 | |

- 이번 실험에서는 스크린샷으로도 위치는 모두 맞혔습니다. 차이는 찾는 데 든 시간과 비용입니다.
- 짚기 프롬프트에는 컴포넌트 이름과 `파일:줄` 후보가 이미 들어 있습니다. 사람이 캡처하고 설명을 쓰는 시간, 짚기 프롬프트를 만드는 시간은 넣지 않았습니다.
- 작은 표본입니다(조건마다 12회, 저장소 하나, 모델 하나, 설정 화면 버튼만).

</details>

## 성과

| | |
| --- | --- |
| 졸업작품 | **졸업작품 경진대회 예선 통과 · 본선 발표** (2026.12.1) · 2026 컴퓨터공학부 졸업작품집 수록 |
| 학술 | **ACK 2026 학부생 논문 게재** · 포스터 발표 — 「공유 출구 프록시를 이용한 AI 생성 웹 애플리케이션 프리뷰의 세션별 네트워크 격리」 |
| 대외 활동 | 2026 한이음 드림업 공모전 개설심의 선정 · Wanted AI Championship 2026 출품 · 캡스톤 사업화 지원 신청 |
| 쓰임 | qeploy.com 페이지뷰 4.3만 (2026.4\~10.29) · npm 세 패키지 누적 다운로드 2,109 (10.19\~11.22) |

## 팀 Dvely

| 이름 | 역할 | 담당 |
| --- | --- | --- |
| 김인성 | 팀장 · PM · BE | 프로젝트 관리, 백엔드 — Project · Chat · DomainBinding · CloudConnection |
| 이운학 | BE · Infra | 백엔드, 인프라 — Auth · User · Deployment, Agentic Workflow 설계·개발 |
| 문채현 | FE · API | 프론트엔드, API 연동 — 미리보기·상태 화면 연동 |
| 김태우 | FE · Design | 프론트엔드, 디자인 — 화면 구조 설계, Figma 디자인, 퍼블리싱 |

## 저장소

| 저장소 | 설명 |
| --- | --- |
| [Dvely_FE](https://github.com/Dvely/Dvely_FE) | 프론트엔드 — React 19 · TypeScript · Vite |
| [Dvely_springboot](https://github.com/Dvely/Dvely_springboot) | 백엔드 — Java 25 · Spring Boot 4 · MySQL 8. 에이전트·미리보기·배포·도메인·기기 화면 공유, MCP 서버와 CLI(`agent-tools/`) |
| [qeploy-templates](https://github.com/Dvely/qeploy-templates) | 시작 템플릿 카탈로그 |
| [.github](https://github.com/Dvely/.github) | 이 README, 발표 자료, 브랜드 자산 |

## 더 보기

<details>
<summary><strong>왜 만들었나 · 방향 전환</strong></summary>

AI로 웹 초안을 만드는 일은 쉬워졌습니다. 하지만 그 초안이 실제로 공개되어 운영되기까지는 여전히 개발 지식이 필요합니다.

- **코드 생성은 AI에 맡겨도, 배포·운영은 아직 사람이 합니다.** Stack Overflow Developer Survey 2026에서 익숙한 영역의 코드 생성에 AI를 쓰는 비율은 69.3%였고, 배포·운영·문제 해결에 쓰는 비율은 19.9%였습니다.
- **AI 결과를 믿는 조건은 검증입니다.** 같은 조사에서 응답자의 48.0%가 "쉽게 검증할 수 있을 때" AI를 신뢰한다고 답했습니다.
- **웹 초안 다음에 오는 일이 많습니다.** 코드 확인, 실행과 변경 비교, Git·빌드·호스팅, DNS·HTTPS, 상태 확인과 재배포까지 이어집니다.

Qeploy는 이 과정을 하나의 대화로 묶습니다. 사용자는 결과를 **미리보기 → 변경 내역 → 승인**의 순서로 검증하고, 배포는 **사용자 본인의 GitHub와 AWS 계정**에 합니다.

```text
자연어 요청 → AI Agent 작업 → Docker 미리보기 → 변경 확인·승인 → GitHub 커밋·PR → 배포 → 도메인 연결 → 운영
```

| | 관리형 환경 활용 | 사용자 자원 연결 |
| --- | --- | --- |
| **서비스 생성·공개 흐름 중심** | Lovable, Replit | **Qeploy** (내 GitHub · AWS) |
| **코드·저장소 작업 중심** | | Cursor |

**방향 전환 (2026.11)** — 처음에는 개발 인력이 없는 소상공인·1인 창업자를 위한 서비스로 시작했습니다. 만드는 동안 AI 빌더가 빠르게 커졌고, Claude Code·Codex도 쓰기 쉬워졌습니다. 그래서 Qeploy는 이 도구들을 대신하지 않고, **이미 코딩 에이전트를 쓰는 사람의 일을 줄이는 쪽**으로 방향을 바꿨습니다.

| | 처음 | 바꾼 뒤 |
| --- | --- | --- |
| 대상 | 개발 인력이 없는 소상공인 · 1인 창업자 | Claude Code · Codex를 쓰는 개발자, 그 결과물을 함께 보는 기획자·고객 |
| 작업하는 곳 | Qeploy 대화창 안에서만 | 쓰던 에이전트에서 그대로 (MCP · CLI, 2026.10.19 npm 공개) |
| 고칠 곳 전하기 | 미리보기를 보고 말로 다시 요청 | 실행 화면을 짚으면 고칠 자리가 에이전트에게 (짚기 피드백, 2026.11) |
| 남에게 보여 주기 | 배포해야 보여 줄 수 있음 | 내 컴퓨터의 앱을 링크로 바로 공유 (웹 · Android · iOS) |
| 고친 결과 확인 | 변경 내역과 미리보기를 따로 열어 확인 | 고치기 전후 화면을 겹쳐 보고 반영할지 고르기 (변경 전후 비교, 2026.11) |

</details>

<details>
<summary><strong>전체 기능 목록</strong></summary>

✅ 구현됨 · 🟡 일부 구현 · ⬜ 계획 — 2026.10.30 서비스 중단 뒤에 개발한 기능은 서비스를 다시 열 때 함께 공개됩니다.

**대화로 만들고 고치기**

| 기능 | 상태 | 내용 |
| --- | :---: | --- |
| AI Workspace | ✅ | 자연어로 생성·수정·배포·도메인·인프라 작업 요청. 진행 상태와 로그를 실시간(SSE)으로 표시 |
| 작업 판단 Agent | ✅ | Decision Agent가 요청을 Code·Deploy·Domain·Infra Agent로 나눠 보냄. 정보가 부족하면 먼저 되묻고, 답을 받으면 작업을 이어감 |
| 개인 AI 키 (BYOK) | ✅ | 사용자 본인의 Anthropic·OpenAI 등 공식 API 키로 실행. Claude Code·Codex 실행 모드 지원. 서버 운영자 키로 대신 실행하지 않음 |
| 코딩 에이전트 진행 표시 | ✅ | Claude Code·Codex가 읽고 고치는 파일과 실행한 명령을 타임라인에 실시간으로 보여 줌 |
| 기본 스킬 | ✅ | 결과물 품질을 위해 공개 스킬(Anthropic `frontend-design`, Apache-2.0)과 Qeploy 웹 품질 스킬을 코딩 에이전트에 기본으로 붙임. 입력창과 설정에서 끔 |
| 템플릿으로 시작 | ✅ | [qeploy-templates](https://github.com/Dvely/qeploy-templates) 카탈로그(랜딩·포트폴리오·쇼핑)에서 골라 시작 |
| GitHub 저장소 연동 | ✅ | GitHub App으로 저장소를 만들거나 연결. 요청 단위로 커밋하고 PR·merge·버전을 관리 |
| ZIP 업로드 가져오기 | ⬜ | 현재 제품 흐름에서 제외. 재설계 후 다시 검토 |

**확인하고 승인하기**

| 기능 | 상태 | 내용 |
| --- | :---: | --- |
| Docker 미리보기 | ✅ | 실제로 설치·빌드·실행한 결과를 확인. 정적 사이트와 백엔드·풀스택·DB를 포함한 앱 모두 지원. 프레임워크 없이 Node로 쓴 서버도 감지해 서버로 띄움. 저장소가 없는 프로젝트도 다음 요청이 떠 있는 미리보기를 이어받음 |
| 변경 전후 비교 | ✅ | 고치기 직전과 끝난 뒤의 미리보기를 찍어 겹쳐 보기·밀어 보기·나란히 보기로 비교. 그대로 두거나 고치기 전으로 되돌림 |
| 미리보기 격리 | ✅ | 비 root 실행, CPU·메모리·프로세스 수 제한, 호스트 포트 비노출, 소유권 확인 게이트웨이. 전용 내부 네트워크와 허용목록 프록시는 개발 서버에서 검증 중(기본 OFF) |
| 미리보기 관리 | ✅ | 설정에서 떠 있는 미리보기를 보고 닫음. 진행 중이거나 승인을 기다리는 작업의 미리보기는 닫지 않음 |
| 변경 내역 | ✅ | 요약과 상세 diff를 나눠 조회. 빌드 실패 시 원인 분석과 복구 |
| 승인 정책 | ✅ | 코드 변경·결과·배포·도메인·인프라 승인을 프로젝트마다 켜고 끔. 승인·거절 이력 보관 |

**배포하고 운영하기**

| 기능 | 상태 | 내용 |
| --- | :---: | --- |
| GitHub Pages 배포 | ✅ | 커스텀 도메인으로 다시 배포할 때도 경로를 맞춰 재빌드하고 기존 CNAME을 보존 |
| 사용자 AWS 배포 | ✅ | 정적 사이트는 S3 + CloudFront + ACM, 백엔드는 EC2, DB는 RDS 또는 Docker DB. 사용자 계정에 직접 프로비저닝. 인프라 설정의 컴퓨트 등급을 서버 사양 기본값으로 씀 |
| 실패 복구 | ✅ | 배포가 실패하면 EC2·EIP 같은 자원을 먼저 회수하고 오류를 보고. 보고가 실패해도 상태 기록은 계속됨 |
| 프로젝트 삭제 보호 | ✅ | 사용자 AWS에 서버·DB가 남아 있으면 프로젝트 삭제를 막고 남은 자원을 보여 줌 |
| 도메인 연결 | ✅ | qeploy.com 무료 서브도메인과 커스텀 도메인, DNS 검증과 HTTPS |
| 환경변수·비밀값 | ✅ | 암호화해 저장하고 마스킹해 표시. 미리보기와 배포에 범위를 나눠 주입 |
| 서버 상태·비용 | 🟡 | 서버 상태 확인과 헬스 모니터링, 예상 비용·예산 상태 계산. 서버 사양 변경과 미사용 자원 정리 실행은 계획 |
| GCP 배포 | ⬜ | 계획 (현재는 AWS만 지원) |

**내 코딩 에이전트에서 Qeploy 쓰기**

| 기능 | 상태 | 내용 |
| --- | :---: | --- |
| MCP 서버 | ✅ | [`@qeploy/mcp`](https://www.npmjs.com/package/@qeploy/mcp) — Claude Code·Codex가 Qeploy를 도구로 호출 |
| CLI | ✅ | [`@qeploy/cli`](https://www.npmjs.com/package/@qeploy/cli) — `npx @qeploy/cli login` 후 터미널·CI에서 사용 |
| 개인 액세스 토큰 (PAT) | ✅ | 해시로 저장. 권한 범위와 만료를 지정하고, 쓰기 권한은 에이전트에 필요한 다섯 가지로 제한 |

**실행 화면을 짚어 고치기 (2026.11 추가)** — 지금 npm에 있는 버전(`@qeploy/cli` 0.1.4)에는 아직 `share`·`feedback` 명령이 없습니다. 서비스를 다시 열 때 0.2.0으로 배포합니다.

| 기능 | 상태 | 내용 |
| --- | :---: | --- |
| 내 기기 화면 공유 | ✅ | `qeploy share web·android·ios` — 내 컴퓨터의 웹 앱, Android 에뮬레이터, iOS 시뮬레이터 화면을 링크로 공유. 주인이 허락하면 보는 사람이 조작도 함. 웹 설정에서 링크의 연결·접속 수·남은 시간을 보고 끝냄 |
| 짚기 | ✅ | 짚은 요소, React·Vue·Svelte 컴포넌트(웹) · Activity와 리소스 id(Android) · accessibilityIdentifier(iOS), 소스 `파일:줄` 후보, 잘라 낸 그림을 모음. 범위 사다리(요소 → 폼 → 화면), 끌기 영역, 여러 곳 ①~⑤ |
| 받기와 고침 확인 | ✅ | 주인이 받은 글만 에이전트에게. MCP `qeploy_share_feedback_list·get·fixed`, CLI `qeploy feedback list·show·fixed`, 웹 설정의 짚기 피드백 목록·프롬프트 복사. 고침 표시 → 보는 사람 화면에 알림 → 확인 |
| 같은 것 모두 · 고칠 글 | ✅ | 같은 모양의 요소를 한 번에 짚기(웹 · Android · iOS), 요소 안의 글을 고칠 대상으로 고르기(웹) |
| 웹 미리보기에서 짚기 | ✅ | Qeploy 대화로 만든 앱의 미리보기에서 짚어 요청에 붙임(5곳까지). 고치기 직전에 미리보기 컨테이너의 소스에서 `파일:줄` 후보를 찾아 지시에 더함 |
| 초대한 사람만 보기 · 여러 서버로 넓히기 | ⬜ | 계획 |

</details>

<details>
<summary><strong>시스템 구성</strong></summary>

<p align="center">
  <img src="./profile/assets/presentations/finals-2026/12-system-architecture.png" alt="시스템 구성" width="100%" />
</p>

<p align="center">
  <img src="./profile/assets/presentations/finals-2026/13-agent-roles.png" alt="요청을 판단해 네 에이전트에게 나눕니다" width="100%" />
</p>

| Agent | 역할 | 사용자 확인 |
| --- | --- | --- |
| Decision Agent | 요청과 프로젝트 상태를 보고 작업을 판단. 정보가 부족하면 추가 질문 | 답변 후 작업 재개 |
| Code | 생성·수정 | 실행 확인 · 결과 승인 |
| Deploy | GitHub Pages · AWS | 배포 승인 · 공개 |
| Domain | DNS · HTTPS | 레코드 · 인증서 |
| Infra | 서버 · DB | 생성 · 자원 정리 |

| 영역 | 스택 |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, TanStack Query, Zustand, Tailwind CSS |
| Backend | Java 25, Spring Boot 4, Spring Data JPA, MySQL 8, Flyway |
| 실행·미리보기 | Docker (docker-java), Nginx, PM2 |
| 기기 화면 공유 · 짚기 | WebSocket 중계, H.264 · WebCodecs, Chrome DevTools Protocol (웹), adb · uiautomator (Android), AXe (iOS 시뮬레이터) |
| 외부 연동 | GitHub App · GitHub Pages, AWS (EC2 · S3 · CloudFront · ACM · RDS · SSM), Cloudflare DNS |
| AI | 사용자 본인 키(BYOK) — Anthropic · OpenAI 등, Claude Code · Codex 실행 모드(진행 스트림 · 기본 스킬) |
| 에이전트 연동 | MCP (stdio), Node.js CLI, 개인 액세스 토큰 |
| 운영 | GitHub Actions (develop → 개발 서버, main → 운영 서버). 2026.10.30부터 프론트엔드는 GitHub Pages, 백엔드는 Oracle Cloud 무료 서버로 이전 준비 중 |
| 협업 | GitHub, Figma, Notion |

</details>

<details>
<summary><strong>성능·안정성 개선 (실측)</strong></summary>

모두 같은 조건에서 개선 전과 후를 실측한 값입니다.

| 항목 | 개선 전 | 개선 후 | 방법 |
| --- | ---: | ---: | --- |
| 유휴 상태 DB 쿼리 | 1,904회/분 | 74회/분 (**−96.1%**) | 큐가 비면 조회 간격을 1초에서 최대 30초까지 늘림. 새 작업이 저장되면 워커를 깨워 1초 안에 처리 ([PR #350](https://github.com/Dvely/Dvely_springboot/pull/350)) |
| 변경 목록 조회 | 97.5 MB · 488 ms | 20.8 KB · 71 ms | 필요한 필드만 조회, 커서 페이지네이션 |
| 동시 SSE 스트림 | 2 / 5 | 5 / 5 | 이벤트 알림, 가상 스레드. 스트림당 SELECT 177 → 10회/분 |
| 초기 JavaScript (gzip) | 344.31 KB | 296.82 KB (**−13.8%**) | Markdown 지연 로딩, 목록 캐시 복원 |
| 실패 경로 검증 | | 테스트 1,808개 · 실패 0 | 실제 소켓 RST로 연결 종료를 재현하고, 복구 순서가 바뀌면 테스트가 실패하도록 함 |
| 매시 보존 정리가 읽는 행 (합성 10만 행) | 99,909행 | 11행 | 비울 행만 고르는 인덱스와 잠그지 않는 고르기로 나눔. 실행 중 작업을 막지 않음 ([PR #647](https://github.com/Dvely/Dvely_springboot/pull/647)) |
| Claude Code 한 번 고치기 (같은 요청, 적은 표본) | 41초 · $0.132 · 거절된 명령 2회 | 23초 · $0.073~0.080 · 0회 | 지시문에 쓸 수 있는 도구를 적고 설치 문장을 뺌. 문법 검사(`node --check`)를 허용 ([PR #718](https://github.com/Dvely/Dvely_springboot/pull/718)) |

</details>

<details>
<summary><strong>성과 자세히</strong></summary>

| 구분 | 내용 |
| --- | --- |
| 학술 | **ACK 2026 (한국정보처리학회 추계학술발표대회) 학부생 논문 게재** — 「공유 출구 프록시를 이용한 AI 생성 웹 애플리케이션 프리뷰의 세션별 네트워크 격리」. 2026.11.6 세종대학교 포스터 발표 |
| 공모전 | **2026 한이음 드림업 공모전** — 개설심의 선정, 중간평가 완료 (장려상 미선정) |
| 졸업작품 | **2026 컴퓨터공학부 졸업작품집** 수록, **졸업작품 경진대회 예선 통과 · 본선 발표** (예선 2026.11.24 · 본선 2026.12.1) |
| 사업화 | **캡스톤 사업화 지원** 신청 (2026.11.23) |
| 대외 공개 | **Wanted AI Championship 2026** 출품 — 「Qeploy: 대화로 완성하는 웹페이지 제작부터 배포까지 이어지는 서비스」 |
| 방문 · 다운로드 | qeploy.com 페이지뷰 4.3만 (2026.4\~10.29, Cloudflare 집계 · 봇 제외 · 팀 사용 포함) · npm 세 패키지 누적 다운로드 2,109 (10.19\~11.22, CI·미러 설치 포함) |
| 검색 노출 | qeploy.com SEO·GEO 최적화, Google Search Console·네이버 서치어드바이저 등록 |
| 배포 | MCP 서버·CLI npm 공개 배포 (`@qeploy/client` · `@qeploy/mcp` · `@qeploy/cli`) |

</details>

<details>
<summary><strong>현황과 다음 단계</strong> — 12.1 본선 발표를 마쳤고, 서비스 재개를 준비하고 있습니다</summary>

| 시기 | 상태 | 내용 |
| --- | --- | --- |
| 2026.09 | 완료 | 미리보기 · GitHub Pages 배포, AWS 배포 · 도메인 연결 |
| 2026.10 | 완료 | 실패 복구, 오류 경로 검증, MCP·CLI npm 공개(10.19) |
| 2026.10 | 구현·등록 | SEO·GEO 기반, Google·네이버 등록 |
| 2026.10.30 | 중단 | 운영 서버 사정으로 서비스 일시 중단, 프론트엔드는 GitHub Pages로 이전 |
| 2026.11 | 완료 | ACK 2026 포스터 발표(11.6), 졸업작품 경진대회 예선 포스터 제출 |
| 2026.11.12~14 | 개발 완료 | 내 기기 화면 공유 — 웹 · Android · iOS, 웹 설정의 링크 관리 |
| 2026.11.16~23 | 개발 완료 | 짚기 피드백 — 짚기 · 범위 · 여러 곳 ①②, 받기, MCP·CLI로 고치고 확인, 웹 설정의 피드백 목록 |
| 2026.11 | 개발 완료 | 성능·비용 진단 후속(인덱스·쿼리 정리, 서버 전체 동시 실행 상한, 보존 정리 개선), 회원 탈퇴, 미리보기 관리, 프로젝트 삭제 보호 |
| 2026.11.24 | 완료 | 졸업작품 경진대회 예선 발표, 스크린샷 대 짚기 실측 |
| 2026.11.26 | 완료 | 졸업작품 경진대회 예선 통과 |
| 2026.11.25~29 | 개발 완료 | 웹 미리보기에서 짚기 · 같은 것 모두 · 고칠 글 · 소스 후보, 코딩 에이전트 진행 표시(Claude Code · Codex), 변경 전후 비교 · 되돌리기, 기본 스킬 |
| 2026.11.30 | 완료 | 실제 배포 리허설 — 한 앱을 GitHub · AWS(EC2 · RDS) · 도메인까지 올리며 찾은 문제 5건 수정. 예선 뒤 병합한 PR 26건(서버 17 · 화면 9) |
| 2026.12.1 | 완료 | **졸업작품 경진대회 본선 발표**, 본선 시연 영상 |
| 2026.11.12~ | 진행 중 | Oracle Cloud 무료 서버(도쿄 · ARM 2코어 · 12GB) 자리 자동 재시도 |
| 다음 | 계획 | 남은 문제 정리 — 서버 생성 완료를 대화에 알리기, 도메인 연결 상태 갱신, 배포를 마친 프로젝트의 상태 표시(리허설에서 발견) |
| 다음 | 계획 | 서비스 재개 — 백엔드를 `api.qeploy.com`으로 옮기고 에이전트 도구 0.2.0 npm 배포. 운영비는 도메인 정도만 남기는 구조(Oracle 무료 서버 · GitHub Pages · Cloudflare · npm · 사용자 키) |
| 다음 | 계획 | 환경 그대로 다시 세우기 — 서버 사양 · DB · 도메인 같은 배포 환경을 IaC로 남겨, 클라우드 계정이 바뀌어도 같은 환경으로 다시 배포 |
| 그다음 | 계획 | 오픈소스로 열기(라이선스 · 기여 안내 · 설치 문서), 짚기 넓히기(초대한 사람만 보기 · 여러 서버로 확장) |

다음 사용자 검증에서는 **첫 URL 받기 → 메뉴 수정 → 재배포**를 끝까지 해 보게 합니다. 이때 소요 시간, 도움 요청 횟수, 중단한 단계, 재배포 성공 여부를 측정합니다.

</details>

## 발표 자료

| 발표 | 자료 |
| --- | --- |
| **졸업작품 경진대회 본선** (2026.12.1, 39장) | [PDF](./profile/docs/finals-presentation.pdf) · 아래 슬라이드 이미지 · [시연 영상](https://youtu.be/ps9nNNANyLU) |
| 졸업작품 경진대회 예선 (2026.11.24) | [표지](./profile/assets/presentations/contest-2026/01-cover.png) · [시스템 구성](./profile/assets/presentations/contest-2026/13-system-architecture.png) · [짚기 고리](./profile/assets/presentations/contest-2026/20-pin-feedback-loop.png) · [짚기 실측](./profile/assets/presentations/contest-2026/22-pin-benchmark.png) · [시연 영상](https://www.youtube.com/watch?v=MGlOqCKXzqo) |
| 2학기 발표 (31장) | [PDF](./profile/docs/semester2-presentation.pdf) · 아래 슬라이드 이미지 |
| 1학기 최종발표 (15장) | 아래 슬라이드 이미지 |
| 1학기 중간발표 · 프로젝트 제안서 (10장) | 아래 슬라이드 이미지 |

<details>
<summary><strong>본선 발표 슬라이드 보기 (39장)</strong></summary>

| | |
| --- | --- |
| <strong>01. 표지</strong><br><img src="./profile/assets/presentations/finals-2026/01-cover.png" width="420"> | <strong>02. 목차</strong><br><img src="./profile/assets/presentations/finals-2026/02-contents.png" width="420"> |
| <strong>03. 문제인식</strong><br><img src="./profile/assets/presentations/finals-2026/03-section-problem.png" width="420"> | <strong>04. 코드는 AI, 배포·운영은 아직</strong><br><img src="./profile/assets/presentations/finals-2026/04-ai-usage.png" width="420"> |
| <strong>05. 검증할 수 있을 때 믿는다</strong><br><img src="./profile/assets/presentations/finals-2026/05-trust-verification.png" width="420"> | <strong>06. 웹 초안 다음이 길다</strong><br><img src="./profile/assets/presentations/finals-2026/06-after-web-draft.png" width="420"> |
| <strong>07. 방향 전환</strong><br><img src="./profile/assets/presentations/finals-2026/07-pivot.png" width="420"> | <strong>08. 포지셔닝</strong><br><img src="./profile/assets/presentations/finals-2026/08-positioning.png" width="420"> |
| <strong>09. 서비스와 검증</strong><br><img src="./profile/assets/presentations/finals-2026/09-section-service.png" width="420"> | <strong>10. 다섯 가지 핵심 기능</strong><br><img src="./profile/assets/presentations/finals-2026/10-core-features.png" width="420"> |
| <strong>11. 시연 영상</strong><br><a href="https://youtu.be/ps9nNNANyLU"><img src="./profile/assets/presentations/finals-2026/11-demo-video.jpg" width="420"></a> | <strong>12. 시스템 구성</strong><br><img src="./profile/assets/presentations/finals-2026/12-system-architecture.png" width="420"> |
| <strong>13. 네 에이전트로 나누기</strong><br><img src="./profile/assets/presentations/finals-2026/13-agent-roles.png" width="420"> | <strong>14. 대화 저장 방식</strong><br><img src="./profile/assets/presentations/finals-2026/14-chat-storage.png" width="420"> |
| <strong>15. 에이전트마다 필요한 만큼 기억</strong><br><img src="./profile/assets/presentations/finals-2026/15-agent-memory.png" width="420"> | <strong>16. 미리보기 격리 · 인증정보 범위</strong><br><img src="./profile/assets/presentations/finals-2026/16-preview-isolation.png" width="420"> |
| <strong>17. 고칠 곳을 전하는 일</strong><br><img src="./profile/assets/presentations/finals-2026/17-finding-the-spot.png" width="420"> | <strong>18. 비어 있던 자리</strong><br><img src="./profile/assets/presentations/finals-2026/18-pin-gap.png" width="420"> |
| <strong>19. 짚어서 고치는 고리</strong><br><img src="./profile/assets/presentations/finals-2026/19-pin-feedback-loop.png" width="420"> | <strong>20. 에이전트가 받는 것</strong><br><img src="./profile/assets/presentations/finals-2026/20-pin-prompt.png" width="420"> |
| <strong>21. 짚기 실측</strong><br><img src="./profile/assets/presentations/finals-2026/21-pin-benchmark.png" width="420"> | <strong>22. 병목 개선</strong><br><img src="./profile/assets/presentations/finals-2026/22-bottlenecks.png" width="420"> |
| <strong>23. 테스트</strong><br><img src="./profile/assets/presentations/finals-2026/23-tests.png" width="420"> | <strong>24. 실행전략과 향후계획</strong><br><img src="./profile/assets/presentations/finals-2026/24-section-strategy.png" width="420"> |
| <strong>25. 시장과 수익 모델</strong><br><img src="./profile/assets/presentations/finals-2026/25-market.png" width="420"> | <strong>26. 출시 준비</strong><br><img src="./profile/assets/presentations/finals-2026/26-launch-readiness.png" width="420"> |
| <strong>27. 검색 등록</strong><br><img src="./profile/assets/presentations/finals-2026/27-seo-geo.png" width="420"> | <strong>28. npm 공개</strong><br><img src="./profile/assets/presentations/finals-2026/28-npm.png" width="420"> |
| <strong>29. 방문과 클릭</strong><br><img src="./profile/assets/presentations/finals-2026/29-traffic.png" width="420"> | <strong>30. 팀 Dvely</strong><br><img src="./profile/assets/presentations/finals-2026/30-team.png" width="420"> |
| <strong>31. 일정 관리</strong><br><img src="./profile/assets/presentations/finals-2026/31-schedule.png" width="420"> | <strong>32. 저장소와 규칙</strong><br><img src="./profile/assets/presentations/finals-2026/32-repositories.png" width="420"> |
| <strong>33. Figma 설계</strong><br><img src="./profile/assets/presentations/finals-2026/33-figma-design.png" width="420"> | <strong>34. 외부 평가</strong><br><img src="./profile/assets/presentations/finals-2026/34-external-evaluation.png" width="420"> |
| <strong>35. 8월부터 11월까지</strong><br><img src="./profile/assets/presentations/finals-2026/35-timeline.png" width="420"> | <strong>36. 예선 뒤 한 일</strong><br><img src="./profile/assets/presentations/finals-2026/36-since-preliminary.png" width="420"> |
| <strong>37. 대회 이후 로드맵</strong><br><img src="./profile/assets/presentations/finals-2026/37-roadmap.png" width="420"> | <strong>38. 기대효과</strong><br><img src="./profile/assets/presentations/finals-2026/38-expected-impact.png" width="420"> |
| <strong>39. 마무리</strong><br><img src="./profile/assets/presentations/finals-2026/39-closing.png" width="420"> | |

</details>

<details>
<summary><strong>2학기 발표 슬라이드 보기 (31장)</strong></summary>

| | |
| --- | --- |
| <strong>01. 표지</strong><br><img src="./profile/assets/presentations/semester2/01-cover.png" width="420"> | <strong>02. 목차</strong><br><img src="./profile/assets/presentations/semester2/02-contents.png" width="420"> |
| <strong>03. 현상과 문제</strong><br><img src="./profile/assets/presentations/semester2/03-section-problem.png" width="420"> | <strong>04. AI 활용 현황</strong><br><img src="./profile/assets/presentations/semester2/04-ai-usage.png" width="420"> |
| <strong>05. 신뢰의 조건: 검증</strong><br><img src="./profile/assets/presentations/semester2/05-trust-verification.png" width="420"> | <strong>06. 웹 초안 이후의 작업</strong><br><img src="./profile/assets/presentations/semester2/06-after-web-draft.png" width="420"> |
| <strong>07. 서비스 포지셔닝</strong><br><img src="./profile/assets/presentations/semester2/07-positioning.png" width="420"> | <strong>08. 서비스와 기술 구현</strong><br><img src="./profile/assets/presentations/semester2/08-section-service.png" width="420"> |
| <strong>09. 서비스 시연</strong><br><a href="https://www.youtube.com/watch?v=2mHDFhnFWCs"><img src="./profile/assets/presentations/semester2/09-demo-video.png" width="420"></a> | <strong>10. 시스템 구성</strong><br><img src="./profile/assets/presentations/semester2/10-system-architecture.png" width="420"> |
| <strong>11. Agent 작업 분담</strong><br><img src="./profile/assets/presentations/semester2/11-agent-roles.png" width="420"> | <strong>12. 미리보기 격리</strong><br><img src="./profile/assets/presentations/semester2/12-preview-isolation.png" width="420"> |
| <strong>13. 인증정보의 실행 범위</strong><br><img src="./profile/assets/presentations/semester2/13-credential-scope.png" width="420"> | <strong>14. 실패 복구 순서</strong><br><img src="./profile/assets/presentations/semester2/14-failure-recovery.png" width="420"> |
| <strong>15. 사용 흐름에서 발견한 문제</strong><br><img src="./profile/assets/presentations/semester2/15-usage-flow-issues.png" width="420"> | <strong>16. 유휴 DB 조회 감소</strong><br><img src="./profile/assets/presentations/semester2/16-idle-db-query.png" width="420"> |
| <strong>17. 변경 목록 조회 경량화</strong><br><img src="./profile/assets/presentations/semester2/17-change-list-query.png" width="420"> | <strong>18. 동시 스트림 개선</strong><br><img src="./profile/assets/presentations/semester2/18-concurrent-streams.png" width="420"> |
| <strong>19. 초기 화면 경량화</strong><br><img src="./profile/assets/presentations/semester2/19-initial-bundle.png" width="420"> | <strong>20. 실패 경로 검증</strong><br><img src="./profile/assets/presentations/semester2/20-failure-path-tests.png" width="420"> |
| <strong>21. 특허 검토 아이디어</strong><br><img src="./profile/assets/presentations/semester2/21-patent-idea.png" width="420"> | <strong>22. 검증과 실행 계획</strong><br><img src="./profile/assets/presentations/semester2/22-section-validation.png" width="420"> |
| <strong>23. 첫 배포 완주 검증 계획</strong><br><img src="./profile/assets/presentations/semester2/23-first-deploy-plan.png" width="420"> | <strong>24. 검색 등록과 문서 준비</strong><br><img src="./profile/assets/presentations/semester2/24-seo-geo.png" width="420"> |
| <strong>25. 팀 Dvely</strong><br><img src="./profile/assets/presentations/semester2/25-team.png" width="420"> | <strong>26. 협업 기록</strong><br><img src="./profile/assets/presentations/semester2/26-collaboration.png" width="420"> |
| <strong>27. 논문 정리·투고</strong><br><img src="./profile/assets/presentations/semester2/27-paper-ack2026.png" width="420"> | <strong>28. 한이음 제출 기록</strong><br><img src="./profile/assets/presentations/semester2/28-hanium-dreamup.png" width="420"> |
| <strong>29. 서비스 대외 공개</strong><br><img src="./profile/assets/presentations/semester2/29-wanted-ai-championship.png" width="420"> | <strong>30. 중간발표 이후와 다음 단계</strong><br><img src="./profile/assets/presentations/semester2/30-next-steps.png" width="420"> |
| <strong>31. 마무리</strong><br><img src="./profile/assets/presentations/semester2/31-closing.png" width="420"> | |

</details>

<details>
<summary>1학기 발표 슬라이드 보기 (중간발표 10장 · 최종발표 15장)</summary>

| 중간발표 (프로젝트 제안서) | 최종발표 |
| --- | --- |
| <strong>01. 표지</strong><br><img src="./profile/assets/presentations/midterm/01-cover.png" width="420"> | <strong>01. 표지</strong><br><img src="./profile/assets/presentations/final/01-cover.png" width="420"> |
| <strong>02. 개요</strong><br><img src="./profile/assets/presentations/midterm/02-overview.png" width="420"> | <strong>02. 문제정의</strong><br><img src="./profile/assets/presentations/final/02-problem-definition.png" width="420"> |
| <strong>03. 시스템 구성 및 동작</strong><br><img src="./profile/assets/presentations/midterm/03-system-operation.png" width="420"> | <strong>03. 시장조사 · 경쟁사분석</strong><br><img src="./profile/assets/presentations/final/03-market-competitor-analysis.png" width="420"> |
| <strong>04. 시스템 구성도</strong><br><img src="./profile/assets/presentations/midterm/04-system-diagram.png" width="420"> | <strong>04. 기획의도 · 기대효과 · 최종목표</strong><br><img src="./profile/assets/presentations/final/04-purpose-impact-goal.png" width="420"> |
| <strong>05. 개발환경</strong><br><img src="./profile/assets/presentations/midterm/05-development-environment.png" width="420"> | <strong>05. 서비스소개 · 진행도</strong><br><img src="./profile/assets/presentations/final/05-service-progress.png" width="420"> |
| <strong>06. 유사시스템 조사</strong><br><img src="./profile/assets/presentations/midterm/06-competitor-research.png" width="420"> | <strong>06. System Architecture</strong><br><img src="./profile/assets/presentations/final/06-system-architecture.png" width="420"> |
| <strong>07. 기술탐구</strong><br><img src="./profile/assets/presentations/midterm/07-technical-study.png" width="420"> | <strong>07. Agentic Workflow</strong><br><img src="./profile/assets/presentations/final/07-agentic-workflow.png" width="420"> |
| <strong>08. 화면 UI · 기능 목록</strong><br><img src="./profile/assets/presentations/midterm/08-ui-feature-list.png" width="420"> | <strong>08. 시연영상</strong><br><img src="./profile/assets/presentations/final/08-demo-video.png" width="420"> |
| <strong>09. 일정계획</strong><br><img src="./profile/assets/presentations/midterm/09-schedule-plan.png" width="420"> | <strong>09. 트러블슈팅 · diff API 낭비</strong><br><img src="./profile/assets/presentations/final/09-troubleshooting-diff-api.png" width="420"> |
| <strong>10. 기타</strong><br><img src="./profile/assets/presentations/midterm/10-etc.png" width="420"> | <strong>10. 트러블슈팅 · chat 생성 방식</strong><br><img src="./profile/assets/presentations/final/10-troubleshooting-chat-session.png" width="420"> |
| — | <strong>11. 트러블슈팅 · Agent 로그 스트리밍</strong><br><img src="./profile/assets/presentations/final/11-troubleshooting-agent-log-streaming.png" width="420"> |
| — | <strong>12. 트러블슈팅 · base path / custom domain</strong><br><img src="./profile/assets/presentations/final/12-troubleshooting-base-path-custom-domain.png" width="420"> |
| — | <strong>13. 트러블슈팅 · Human Error</strong><br><img src="./profile/assets/presentations/final/13-troubleshooting-human-error.png" width="420"> |
| — | <strong>14. 팀 역할 및 소개</strong><br><img src="./profile/assets/presentations/final/14-team-introduction.png" width="420"> |
| — | <strong>15. 일정 및 계획</strong><br><img src="./profile/assets/presentations/final/15-roadmap-plan.png" width="420"> |

</details>
