---
url: /ko/mod/get-started.md
---

# x-cmd 에서 mod(모듈)이란 무엇인가

**X-CMD** 에서는 기능을 **모듈(mod)** 단위로 정리합니다. 각 모듈은 입력과 출력이 비교적 명확한 독립적인 기능 단위입니다. 사용자가 내부 구현 로직을 파고들 필요는 없습니다. 아주 직관적인 호출 방식만 쓰면 됩니다. 예를 들면:

```bash
x path   # X-CMD 가 제공하는 PATH 관리 TUI 도구 열기
x ip     # 로컬 및 공인 IP 주소 구하기
x ascii  # ASCII 인코딩 테이블 보기
```

이 설계 덕분에 사용자는 모듈을 '블록 쌓기'처럼 유연하게 조합해서 자신에게 맞는 워크플로를 빠르게 만들 수 있습니다.

---

**사람과 AI 에이전트 모두 하나의 `x <mod>` 인터페이스로 이 모듈들을 호출할 수 있습니다. 이 설계는 AI 시대에 특히 중요합니다:**

::::ul
:::li 사람과 AI 가 함께 쓰는 공통 언어
CLI 도구마다 문법과 인자 규칙이 제각각 달라 사람은 외우기 어렵고 AI 는 실수하기 쉽습니다.<br>
`x <mod>` 는 사람과 AI 에이전트 모두가 이해하고 쓸 수 있는 통일된 문법을 제공합니다. 같은 명령어를 손으로 직접 입력해도, AI 가 만들어 실행해도 번역이 필요 없습니다.
:::

:::li 필요할 때 자동 설치, 수동 설정 불필요
AI 에이전트는 작업을 마칠 때 jq, python, ffmpeg 같은 도구를 자주 필요로 합니다. 이들이 설치되어 있지 않으면 작업이 멈춥니다.<br>
X-CMD 모듈은 처음 호출할 때 필요한 도구를 자동으로 내려받습니다. root 권한도 필요 없습니다. AI 가 "설치 방법"을 따로 고민할 필요 없이 바로 동작합니다.
:::

:::li 크로스 플랫폼 일관성
같은 `x <mod>` 명령어가 macOS, Linux, 컨테이너에서 똑같이 동작합니다.<br>
AI 입장에서는 명령어 하나만 만들어 어디서든 실행하면 됩니다. 플랫폼별 분기 로직이 필요 없습니다.
:::

:::li 필요한 도구가 기본 제공
설치 스크립트 하나로 100개가 넘는 모듈이 열립니다. 클라우드 API 호출, 패키지 관리, Git 작업, 데이터 처리까지 폭넓게 지원합니다.<br>
AI 에이전트에게 새 컴퓨터를 주고 X-CMD 를 설치하면, 도구를 하나씩 설치하고 설정할 필요 없이 완전한 도구 체인을 갖게 됩니다.
:::
::::

## 모듈 분류와 기능

X-CMD 가 제공하는 모듈은 대략 아래와 같은 범주로 나눌 수 있습니다.

::::ul
:::li AI 에이전트와 대규모 모델
주요 대규모 모델, 로컬 추론 엔진, 코딩 작업을 수행하는 AI 에이전트를 명령줄에서 바로 호출합니다.

- **AI 에이전트**: [openclaw](/ko/mod/openclaw), [claude](/ko/mod/claude), [codex](/ko/mod/codex)
- **클라우드 대규모 모델**: [openai](/ko/mod/openai), [gemini](/ko/mod/gemini), [moonshot](/ko/mod/moonshot)
- **로컬 대규모 모델**: [llmf](/ko/mod/llmf), [ollama](/ko/mod/ollama), [whisper](/ko/mod/whisper)
:::

:::li 기본 기능과 래핑
이 모듈들은 스크립트 작성과 일상적인 개발을 편하게 해 주는 익숙한 **shell/awk 기본 함수**를 제공합니다.

- **문자열 처리**: [str](/ko/mod/str) 모듈
- **테스트 단언**: [assert](/ko/mod/assert) 모듈
:::

:::li 시스템 명령어 확장
기존 시스템 도구를 확장하고 다듬어 더 직관적이고 쓰기 편하게 만듭니다.

- **패키지 관리 확장**: [apt](/ko/mod/apt), [apk](/ko/mod/apk), [dnf](/ko/mod/dnf), [pacman](/ko/mod/pacman), [brew](/ko/mod/brew)
- **시스템 도구 확장**: [ps](/ko/mod/ps), [id](/ko/mod/id) 등
- **압축과 해제**: [z/uz](/ko/mod/zuz)
:::

:::li 명령줄 도구 다운로드와 확장
X-CMD 는 기존 도구를 확보하고 확장하는 통일된 방법을 제공합니다.

- **pkg 기반 확장**: [jq](/ko/mod/jq), [python](/ko/mod/python), [ffmpeg](/ko/mod/ffmpeg) 등
- **공식 스크립트 기반 확장**: [asdf](/ko/mod/asdf), [brew](/ko/mod/brew) 등
:::

:::li 가벼운 클라우드 서비스 클라이언트
클라우드 서비스나 API 를 빠르게 호출하기 위해 shell/awk/curl 로 만든 가벼운 클라이언트입니다.

- **코드 호스팅**: [GitHub](/ko/mod/gh), [Gitee](/ko/mod/gt), [GitLab](/ko/mod/gl)
- **클라우드 서비스**: GoDaddy 는 [gddy](/ko/mod/gddy), Bandwagon 은 [bwh](/ko/mod/bwh)
- **SaaS/데이터 서비스**: [shodan](/ko/mod/shodan), [hn](/ko/mod/hn), [cht](/ko/mod/cht), [tldr](/ko/mod/tldr)
:::

:::li 개발·테스트·운영을 위한 모듈
전문 사용자를 위한 모듈로, 환경 관리부터 터미널 꾸미기까지 다양한 영역을 다룹니다.

- **개발 도구**: [git](/ko/mod/git), [gitconfig](/ko/mod/gitconfig), [githook](/ko/mod/githook)
- **환경 관리**: 권한 없이 설치할 수 있는 패키지 관리 도구 [pkg](/ko/pkg/), [env](/ko/mod/env)
- **운영과 꾸미기**: 여러 서버를 다룰 때 쓰는 터미널 테마 모듈 [theme](/ko/mod/theme)
- **보조 도구**: [ascii](/ko/mod/ascii)
:::
::::
