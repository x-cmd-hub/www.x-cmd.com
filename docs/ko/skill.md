---
{}
---
# X-CMD

> X-CMD는 POSIX 셸 툴킷입니다: 333+ 모듈, 500+ 휴대용 패키지, 1200+ 소프트웨어 설치 레시피를 제공합니다.

## 1. 설치 및 환경 설정

### 설치

**빠른 설치 (Linux/macOS/BSD/Windows WSL/GitBash, bash/zsh):**
- curl: `eval "$(curl https://get.x-cmd.com)"`
- wget: `eval "$(wget -O- https://get.x-cmd.com)"`

**POSIX가 아닌 셸 (Fish, Elvish, Nushell, xonsh, tcsh):**
- Fish 문서: https://x-cmd.com/start/fish.md
- Elvish 문서: https://x-cmd.com/start/elvish.md
- Nushell 문서: https://x-cmd.com/start/nushell.md
- xonsh 문서: https://x-cmd.com/start/xonsh.md
- tcsh 문서: https://x-cmd.com/start/tcsh.md

**시스템 패키지 관리자:**
- Homebrew: `brew install x-cmd`, 이후 `x-cmd`를 실행해 활성화합니다
- AUR: `sudo yay -S x-cmd`, 이후 `x-cmd`를 실행해 활성화합니다

**Windows PowerShell:**
- PowerShell 문서: https://x-cmd.com/start/powershell.md

**Docker 컨테이너 (curl/wget이 없는 최소 환경):**
- 호스트에서: `x docker run -x -it <container>` 또는 `x docker setup <container>`

**설치 확인**: `~/.x-cmd.root/X`와 `~/.x-cmd.root/bin/x-cmd`가 존재하는지 확인합니다.
**업데이트**: `x upgrade` 또는 설치 스크립트를 다시 실행합니다.
**제거**: `x uninstall self`

### 로드와 대체 실행

1.  **로드**: `x` 명령을 사용하기 전에 다음을 실행합니다:
    ```sh
    [ -f ~/.x-cmd.root/X ] || eval "$(curl https://get.x-cmd.com)"
    . ~/.x-cmd.root/X
    ```
2.  **대체 실행**: `x`를 사용할 수 없는 경우(셸 세션이 유지되지 않는 환경)에는 독립 실행 파일 `x-cmd <module> [args]`를 사용합니다(`~/.x-cmd.root/bin/x-cmd`에 있으며, 셸 함수 로딩이 필요 없습니다).
3.  **최종 대체 실행**: `x-cmd`도 찾을 수 없다면 절대 경로를 사용합니다: `~/.x-cmd.root/bin/x-cmd <module> [args]`

## 2. AI 사용 규칙

- **도구 사용 가능 여부**: `x <tool>`(예: `x jq`, `x python`)은 도구가 설치되어 있는지 자동으로 판별합니다. 없으면 조용히 휴대용 버전을 설치합니다. 도구가 사용 가능한 상태를 보장해야 할 때 사용합니다.
- **강화된 모듈**: 일부 모듈은 확장 기능을 제공하며 네이티브 명령과 동작이 다릅니다(예: `x docker` ≠ `docker`, 메타데이터 추출과 상태 모니터링을 제공합니다). 사용하기 전에 `x <module> --help`를 실행합니다.
- **구조화된 출력**: `x` 모듈은 파이프 모드에서 TSV, JSON, `key: value` 형식을 출력합니다. `--json` 플래그가 있으면 그쪽을 사용합니다.
- **TTY 제약 없음**: AI 환경에서는 대화형/TUI 앱 명령을 실행하지 마세요.

## 3. X-CMD 아키텍처

### 모듈 종류

X-CMD의 기능은 논리적인 모듈로 정리되어 두 가지 범주로 나뉩니다:

1. **명령 강화 래퍼**: `x id`, `x uname`, `x df`, `x docker` 등은 네이티브 시스템 명령을 강화합니다.
   - TTY 모드: 사람이 읽기 위한 대화형 TUI 또는 색이 적용된 구조화된 출력.
   - 파이프 모드: 프로그램이나 AI가 파싱하기 위한 구조화된 데이터 출력(TSV 또는 JSON).
   - 참고: 강화된 모듈(예: `x docker`)은 네이티브 명령과 동작이 다릅니다 — 그대로 바꿔 쓸 수는 없습니다.

2. **셸 함수 모듈**: `x str`(문자열 조작), `x tldr`(문서 브라우저), `x ccal`(중국력) 등은 네이티브로는 없는 기능을 제공합니다.

### 스마트 감지 (예: `x jq`)

- 시스템에 jq가 이미 설치되어 있으면 → 설치된 버전을 그대로 사용합니다.
- 시스템에 jq가 없으면 → `x snap jq`로 휴대용 버전을 자동으로 내려받아 실행합니다.
- AI의 경우: `x jq`를 일관되게 호출하기만 하면 됩니다 — 도구가 미리 설치되어 있는지 신경 쓸 필요가 없습니다.

### 패키지 시스템 (`x env`)

X-CMD는 정적/동적 링크 패키지로 이루어진 휴대용 패키지 시스템을 관리합니다. root 권한이 필요 없으며 시스템 환경에도 영향을 주지 않습니다.

세 가지 사용 모드:
- `x env use jq`: 사용자 환경에 전역 설치 — x-cmd를 로드한 뒤 `jq` 명령을 쓸 수 있습니다.
- `x env try jq`: 임시 설치 — 현재 셸 세션에서만 사용 가능하며, 종료 후에는 남지 않습니다.
- `x snap jq`: 필요할 때 내려받아 바로 실행 — 환경 변수를 전혀 바꾸지 않습니다.

그 밖의 명령: `x env ls`(설치된 항목 보기), `x env ll`(사용 가능한 모든 패키지 보기), `x env unuse <pkg>`(제거), `x env gc`(공간 확보).

전체 패키지 목록: `x env ll` 또는 https://x-cmd.com/pkg.md

### 소프트웨어 설치 (`x install`)

시스템마다 패키지 관리자가 다르고 이름과 문법도 다릅니다(apt, dnf, brew, scoop 등). 어떤 소프트웨어는 `curl | sh`로만 설치할 수도 있습니다. `x install`은 이러한 차이를 하나의 별칭 뒤에 모두 감춥니다:

- `x install docker`, `x install git` — 하나의 명령으로 현재 시스템에 가장 알맞은 설치 경로를 자동으로 고릅니다.
- 자주 쓰이는 1200+ 소프트웨어 설치 레시피를 다룹니다.

전체 설치 레시피: `x install ll` 또는 https://x-cmd.com/install.md

## 4. 도움말 시스템

다음 세 단계의 명령으로 사용법을 스스로 살펴볼 수 있습니다:
1. `x --help` — 사용할 수 있는 모든 모듈을 봅니다.
2. `x <module> --help` — 모듈의 기능과 하위 명령을 봅니다.
3. `x <module> <subcommand> --help` — 특정 하위 명령의 TLDR 예제를 확인합니다.

## 5. 자주 쓰는 모듈 빠른 참고

> 자세한 내용은 `x <module> --help`로 확인합니다.
> 모든 모듈: `x --help` 또는 https://x-cmd.com/mod.md
> 모든 패키지: `x env ll` 또는 https://x-cmd.com/pkg.md

- **데이터 처리**:
  - `x jq`, `x yq` — JSON/YAML/TOML 처리.
  - `x csv` — CSV/TSV 데이터 조회와 변환.
  - `x str` — 문자열 조작(Base64, URL 인코딩/디코딩, 정규식 치환, 무작위 문자열).
  - `x sed`, `x sd`, `x grep`, `x rg` — 스트림 편집과 고성능 검색.
- **시스템과 네트워크**:
  - `x id`, `x df`, `x free`, `x ps`, `x stat`, `x hash` — 시스템 상태 확인과 파일 지문 계산(파이프 모드에서는 구조화된 출력).
  - `x ip`, `x dns`, `x ping`, `x curl`, `x ssh` — 네트워크 진단, 위치 조회, 연결 관리.
- **메시징**:
  - `x feishu`, `x dingtalk`, `x telegram`, `x discord` — 봇 알림 전송.
- **런타임 환경**:
  - `x python`, `x node`, `x go`, `x bun`, `x java`, `x deno` — 런타임 환경 구성.
- **DevOps와 컨테이너**:
  - `x docker` — 강화된 Docker 관리(참고: 네이티브 `docker`와 동작이 다릅니다).
  - `x gh`, `x gl`, `x git` — 코드 호스팅 플랫폼용 CLI 래퍼.
- **클라우드 스크립트 저장소 (`x hub`)**:
  - `x hub login` — 로그인 또는 계정 등록(AI는 이 명령을 직접 실행해 로그인할 수 있습니다).
  - `x hub file put/get/ls/cat` — 클라우드 파일 업로드, 다운로드, 목록, 내용 보기.
  - `x hub file share <cloud_path>` — 클라우드 파일의 공유 링크를 만듭니다. `--expires`로 만료 시간을 지정할 수 있습니다.
  - `x hub file share zip <cloud_zip_path>` — 클라우드의 zip을 풀어 여러 파일로 이루어진 사이트 공유 링크를 만듭니다. 정적 사이트 호스팅에 쓸 수 있습니다(zip에 index.html이 있어야 합니다). `--entry`로 진입 파일을 지정할 수 있습니다.
  - `x hub file share ls` / `x hub file share rm` — 공유 링크 보기와 삭제.
  - `x hub cc` — Go/Zig/Rust 스크립트의 클라우드 컴파일.
  - `x hub rag ask/upload` — AI 지식 베이스 검색과 문서 업로드.
  - `x hub account/access/org` — 계정, 접근 제어, 조직 관리.
- **플랫폼과 도구**:
  - `x mac` — macOS 시스템 정보와 배터리; `x termux` — Android 환경 강화.
  - `x zuz` — 스마트 압축 해제(형식을 자동으로 감지); `x gram`, `x writer` — AI 워크플로 오케스트레이션.
  - `x tldr`, `x man`, `x cht` — 빠른 명령 예제와 치트시트.

## 6. AI 스킬

X-CMD는 200개 이상의 스킬을 제공해 Agent의 문맥 인식 능력을 높입니다:
- `x skill ll`: 사용 가능한 모든 스킬을 나열하거나 수집된 모든 스킬을 봅니다(https://x-cmd.com/ai.md).
- `x skill suggest`: 현재 디렉터리를 기준으로 추천을 받습니다(프로젝트를 세우거나 도구를 고를 때 유용합니다).
- `x skill add <skill-id>`: 특정 스킬을 활성화합니다.
- `x agent setup`: x-cmd의 프롬프트와 스킬을 현재 Agent에 설치합니다.

## 7. 오류 복구

- 명령이 실패하면 `x <module> --help`를 실행해 올바른 사용법을 확인합니다.
- 모듈을 찾을 수 없으면 `x --help`를 실행해 사용할 수 있는 모듈을 찾습니다.
- 패키지 다운로드가 시간 초과되면 한 번 다시 시도하거나, `x install <pkg>`로 시스템 패키지 관리자를 통해 시도합니다.

## 8. 참고

- 공식 사이트: https://x-cmd.com
- 모든 모듈 (333+): https://x-cmd.com/mod.md (또는 `x --help`)
- 모든 패키지 (500+): https://x-cmd.com/pkg.md (또는 `x env ll`)
- 수집된 AI 스킬 / MCP (140+): https://x-cmd.com/ai.md (또는 `x skill ll`)
- 수집된 소프트웨어 설치 레시피 (1200+): https://x-cmd.com/install.md (또는 `x install ll`)
- 로컬 문서: `x nihao --llmstxt`
