---
url: /ko/mod/install.md
---
# x install

크로스 플랫폼 설치 도구 — 소프트웨어와 스킬을 검색하고 설치합니다. 대화형 선택, CI/CD 자동 최적 매칭, AI 에이전트를 위한 구조화된 출력을 지원합니다


::: tip x i는 x install의 축약형으로 모든 점에서 동일합니다.
x i bun은 x install bun과 같습니다.
:::

::: tip 권장 탐색 경로:
1. x install --ls — 등록된 모든 소프트웨어 목록 표시 (--tsv 출력 지원)
2. x install — 인자 없이 대화형 fzf UI를 열어 모든 소프트웨어와 스킬을 검색·탐색
3. x install &lt;software&gt; — 해당 소프트웨어의 모든 설치 방법 목록을 표시하고 대화형으로 선택
4. x install &lt;prefix&gt;/&lt;name&gt; — 접두사로 선택을 건너뛰기 (예: brew/jq, best/bun)
:::

::: tip 접두사 형식: 패키지_관리자/소프트웨어
brew/jq, apt/git, npm/express, pip/httpie, cargo/ripgrep

sys/bun — 시스템 패키지 관리자

best/jq — 최선의 방법을 자동 선택

skill/anthropics/pptx — 범용 스킬

clawhub/skill-vetter — clawhub.ai 플랫폼 스킬
:::

::: tip 비대화형 설치(CI, 스크립트)는 --best, --sys, --withtool 사용:
x install --best bun — 우선순위에 따라 최선의 방법 자동 선택

x install --sys bun — 시스템 패키지 관리자 사용

x install --withtool brew bun — 지정한 패키지 관리자 사용

x install --best --priority brew,apt bun — 사용자 지정 우선순위

세 가지 모두 일괄 설치와 --printcmd(실행 없이 출력만) 지원:

x install --best --printcmd bun vim
:::

::: tip skill/ 또는 clawhub/ 접두사로 스킬 설치:
x install skill/anthropics/pptx

x install clawhub/skill-vetter

기본적으로 전역 환경에 설치됩니다. 버전 관리나 프로젝트 격리가 필요하면 x skill을 사용하세요: https://x-cmd.com/mod/skill
:::

::: tip AI 에이전트(Claude Code, OpenClaw 등) 워크플로:
1. x install --search &lt;키워드&gt; — apt, brew, npm, skills.sh, clawhub.ai 통합 검색
2. x install --printinfo &lt;software&gt; — 상세 정보와 모든 설치 방법 확인
3. x install --best --printcmd &lt;software&gt; — 설치 명령을 미리 본 뒤 실행

출력은 --json, --tsv, --csv 지원.
:::

::: tip AI 에이전트(Claude Code, OpenClaw 등) 환경 조사:
x install --env — 플랫폼, 아키텍처, 배포판 정보 가져오기

x install --available-tool — 지원되는 모든 패키지 관리자 목록 표시

x install --available-tool --installed — 설치된 패키지 관리자만 표시

둘 다 --json, --tsv, --csv 출력을 지원합니다.
:::


## 예시

대화형 UI를 열어 소프트웨어와 스킬을 검색·탐색·설치

```sh
x install
```

대화형으로 bun과 vim을 선택해 설치

```sh
x install bun vim
```

skill/* 또는 clawhub/* 형식으로 스킬 설치

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

bun 설치에 최선의 방법을 자동 선택

```sh
x install --best bun
```

brew를 우선으로 bun을 설치하고, 대체로 xpkg 사용

```sh
x install --best --priority brew,xpkg bun
```

brew로 vim과 bun 설치

```sh
x install --withtool brew vim bun
```

bun의 최적 설치 명령 미리 보기(실행하지 않음)

```sh
x install --best --printcmd bun
```

brew로 bun을 설치하는 명령 미리 보기(실행하지 않음)

```sh
x install --withtool brew --printcmd bun
```

bun의 상세 정보와 모든 설치 방법 출력

```sh
x install --printinfo bun
```

bun 정보를 AI 에이전트용 JSON 형식으로 출력

```sh
x install --printinfo --json bun
```

jq의 최신 프로젝트 카드(인기도, 최근 활동, scorecard) 표시

```sh
x install --report jq
```

jq의 설치 방법과 프로젝트 카드 함께 보기

```sh
x install --info jq
```

여러 소스를 가로질러 소프트웨어와 스킬 검색

```sh
x install --search ppt
```

현재 시스템 환경 정보 출력

```sh
x install --env
```

install 모듈에 등록된 모든 소프트웨어 목록 표시

```sh
x install --ls
```

현재 환경에서 지원되는 모든 패키지 관리자 목록 표시

```sh
x install --available-tool
```

x install의 리소스 파일 업데이트

```sh
x install --update
```
## 소개



install는 사용자가 다양한 소프트웨어를 빠르게 설치하도록 돕는 모듈입니다. 현재 시스템에 맞는 소프트웨어 설치 명령어를 빠르게 찾아내고, 설치 명령어를 실행해 소프트웨어를 설치할 수 있게 합니다.

이 모듈은 소프트웨어 설치 명령어를 찾는 과정을 단순화해, 복잡한 웹 페이지에서 설치 명령어를 뒤질 필요도 없고, 브라우저와 개발 환경 사이를 오갈 필요도 줄여, 개발에 더 집중할 수 있게 합니다.



## 주요 기능


1. **단순하고 명확함**: 다른 불필요한 정보는 덧붙이지 않고 소프트웨어의 설치 명령어와 출처를 바로 알려 줍니다.
2. **빠름**: 설치 명령어는 네트워크를 통해 가져오는 것이 아니라 예약된 설치 리소스 패키지에서 조회됩니다. 따라서 네트워크 속도에 제한받지 않습니다.
3. **포괄적**: 지정한 소프트웨어에 대해 가능한 한 많은 설치 방법을 제시해 최대한 다양한 활용 시나리오를 충족합니다. 동시에 install 리소스 패키지도 정기적으로 관리하고 갱신합니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x install --ls](/ko/mod/install/--ls.md) | install 모듈이 지원하는 모든 소프트웨어 목록 표시 |
| [x install --report](/ko/mod/install/--report.md) | 소프트웨어의 최신 프로젝트 카드(인기도, 최근 활동, scorecard) 표시 |
| [x install --info](/ko/mod/install/--info.md) | 소프트웨어의 설치 방법과 프로젝트 카드를 함께 출력 |
| [x install --fzf](/ko/mod/install/--fzf.md) | install 모듈의 대화형 fzf UI를 활성화 |
| [x install --printinfo](/ko/mod/install/--printinfo.md) | 소프트웨어의 상세 정보와 모든 설치 방법을 출력합니다(실행하지 않음) |
| [x install --printcmd](/ko/mod/install/--printcmd.md) | 소프트웨어의 설치 명령만 출력합니다(실행하지 않음) |
| [x install --available-tool](/ko/mod/install/--available-tool.md) | 현재 환경에서 사용할 수 있는 패키지 관리자 조회 |
| [x install --run](/ko/mod/install/--run.md) | 설치 명령을 실행하여 소프트웨어를 설치합니다(기본적으로 대화형 선택) |
| [x install --best](/ko/mod/install/--best.md) | 우선순위에 따라 최선의 설치 방법을 자동 선택 |
| [x install --sys](/ko/mod/install/--sys.md) | 시스템 패키지 관리자(brew, apt, dnf, apk 등)로 설치 |
| [x install --withtool](/ko/mod/install/--withtool.md) | 지정한 패키지 관리자로 설치 |
| [x install --search](/ko/mod/install/--search.md) | [실험 기능] 여러 패키지 소스와 스킬 플랫폼에서 소프트웨어와 스킬 검색 |
| [x install --env](/ko/mod/install/--env.md) | 현재 시스템 환경 정보 출력 |
| [x install --update](/ko/mod/install/--update.md) | 인덱스 정보 업데이트 |
