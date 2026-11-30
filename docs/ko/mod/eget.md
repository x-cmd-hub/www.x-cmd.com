---
url: /ko/mod/eget.md
---
# x eget

GitHub/GitLab/Codeberg 릴리스에서 미리 빌드된 바이너리를 다운로드해 설치합니다(zyedidia/eget에서 영감). `x eget use <name>` 은 한 번에 ~/.local/bin 에 설치하며, 잘 알려진 프로젝트는 짧은 이름(예: `x eget use jq`)을 x install 데이터베이스가 자동으로 소스 저장소까지 확장합니다. GitHub 다운로드 가속을 위해 GHPROXY를 지원하고, 다운로드가 느리면 자동으로 x-cmd의 eget 호스팅으로 우회합니다(중국 지역에서도 계속 동작).


::: tip
순수 셸 재구현으로 zyedidia/eget CLI와 100% 호환됩니다(현재 비활성). MIT License.
:::

::: tip
권장: `x eget use [owner/]<repo>` — 공식 릴리스에서 다운로드해 ~/.local/bin 에 설치합니다(x-cmd가 ~/.local/bin 을 PATH 에 자동으로 추가합니다).
:::

::: tip 짧은 이름 자동 완성(예: `x eget use jq` → jqlang/jq)은 x install 데이터베이스가 담당합니다.
이 데이터베이스는 자주 쓰는 프로젝트 이름을 소스 저장소에 대응시키기 위해 있을 뿐이며, 프로젝트 자체에 대한 **추천이나 보안 검토가 아닙니다**. 설치 전에 신뢰성을 직접 판단하세요.

https://x-cmd.com/install 을 참고하거나 `x i` 로 대화형으로 둘러보세요.

프로젝트 作者로서 데이터베이스 등록을 원한다면 https://x-cmd.com/install/submit 을 참고하세요.
:::

::: tip 다중 포지 지원: GitHub, GitLab, Codeberg. gh:/gl:/cb: 약칭으로 지정하세요.
예를 들어 x eget gl:owner/repo 는 GitLab 에서 내려받습니다. Gitee 는 지원하지 않습니다(로그인 필요).
:::

::: tip
x eget 은 作者 저장소에서 직접 받아옵니다. 원하는 버전을 언제든 받을 수 있습니다. x pkg 는 x-cmd 가 관리하는 안정 채널로 검증된 릴리스만 제공합니다.
:::

::: tip
개발자는 이름 규칙에 따라 패키징해 릴리스에 게시하고, 사용자는 x eget 로 즉시 내려받고 x eget snap 으로 즉시 실행합니다.
:::

::: tip 다운로드가 속도 문제에 부딪히면(특히 중국 지역), x-cmd 가 자동으로
자체 eget 호스팅으로 우회해 다운로드를 끝냅니다 — 설정이 아니라 내장 기능이라 따로 설정할 것이 없으며, 어떤 네트워크에서든 `x eget` 이

그대로 동작합니다. 전환 이유는 로그에 표시됩니다(예: `stalled (connection too slow)`).

--no-mirror 로 끌 수 있습니다.
:::

::: tip 자체 ghproxy를 쓰든 위에서 설명한 x-cmd의 eget 호스팅을 쓰든, asset 다운로드만 우회됩니다.
api.github.com은 항상 직결 상태로 유지됩니다. GitHub 다운로드는 기본적으로 SHA-256 검증되며 digest는

어떤 호스팅도 거치지 않고 api.github.com에서 직접 가져오므로 체크섬은 신뢰할 수 있고

호스팅된 asset을 검증하여 다운로드의 무결성과 보안을 보장합니다. GitLab / Codeberg release API에는

digest 필드가 없어 해당 경로는 조용히 검증을 건너뜁니다. 끄려면 --no-verify 를 사용하세요.
:::

::: tip api.github.com 의 속도 제한(미인증 시 60 req/hr)을 피하는 방법입니다. 토큰 체인: `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN`
→ `GH_TOKEN` → `gh auth token` — `gh` CLI 가 설정된 사용자는 환경 변수를 내보내지 않아도 자동으로 5000/hr 인증 할당량을 받습니다.

토큰이 없거나(인증 후에도 제한되면) GitHub 릴리스 페이지 HTML

(`expanded_assets/<tag>`) 을 스크랩해 asset 링크를 얻습니다 — 이 경로는 거의 제한되지 않습니다. 실제로 제한에 부딪히는 일은 드뭅니다.

CI / 컴플라이언스 환경에서는 `EGET_NO_GH_AUTH_TOKEN=1` 을 설정해 `gh auth token` 자동 조회를 끄세요 — 명시적으로 지정한 환경 변수만 사용됩니다.
:::

::: info 환경 변수 `___X_CMD_GHPROXY_ENDPOINT`: 느린 GitHub 다운로드를 프록시로 우회시킵니다. github.com 자산 다운로드에만 적용되며 api.github.com 과 다른 포지(gitlab / codeberg)에는 영향을 주지 않습니다.
두 가지 endpoint 형태를 자동으로 인식합니다:
  - prefix:  `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - replace: `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

끝의 슬래시는 정규화됩니다. 설정하면 `x eget` 과 `x eget snap` 모두에 적용되며 다운로드 로그에 `Using GHPROXY: ...` 가 표시됩니다.
:::


## 예시

~/.local/bin 에 설치 (권장)

```sh
x eget use fzf
```

use 로 설치한 바이너리 제거

```sh
x eget unuse fzf
```

즉시 내려받아 실행, PATH 설치 없음 (npx 처럼)

```sh
x eget snap fzf -- --version
```

x install 색인의 모든 eget 설치 가능 패키지를 둘러보기(약 800개 이상)

```sh
x eget ls
```

저장소의 모든 릴리스 나열

```sh
x eget ls fzf
```

원본 eget: 기본 바이너리를 현재 디렉터리에 다운로드

```sh
x eget BurntSushi/ripgrep
```

원본 eget: 지정한 디렉터리에 다운로드

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

원본 eget: 특정 버전 다운로드

```sh
x eget --tag v2.42.1 cli/cli
```

원본 eget: 크로스 플랫폼 다운로드

```sh
x eget --system linux/amd64 cli/cli
```

원본 eget: URL 로 다운로드

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

원본 eget: 약칭으로 GitLab 에서 다운로드

```sh
x eget gl:owner/repo
```

파이프에서 릴리스 JSON 을 읽고 각 자산에 fit 라벨을 지정

```sh
< release.json x eget classify --tsv
```

asset JSON 을 그대로 classify 로 넘겨 sha256/sig 가 붙은 fit 목록을 얻기

```sh
x eget asset owner/repo --json | x eget classify --json
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x eget download](/ko/mod/eget/download.md) | 바이너리를 다운로드해 설치 — 기본 동작이며 서브커맨드를 생략할 수 있습니다(`x eget <repo>`) |
| [x eget snap](/ko/mod/eget/snap.md) | PATH에 설치하지 않고 즉시 다운로드하여 실행한다; npx와 같다 |
| [x eget use](/ko/mod/eget/use.md) | 바이너리를 ~/.local/bin에 설치한다 |
| [x eget unuse](/ko/mod/eget/unuse.md) | use로 설치한 바이너리를 제거한다 |
| [x eget usels](/ko/mod/eget/usels.md) | use 로 설치된 모든 기록(owner/repo 및 바이너리 이름) 나열, 헤더 포함 TSV |
| [x eget upgrade](/ko/mod/eget/upgrade.md) | use 로 설치된 바이너리를 최신 릴리스로 갱신 (스냅 캐시가 있어 'use' 를 반복해도 자동 업그레이드되지 않음) |
| [x eget which](/ko/mod/eget/which.md) | 스냅 캐시된 바이너리의 전체 경로 찾기(압축 해제나 다운로드 없이 캐시된 경로만 반환) |
| [x eget ls](/ko/mod/eget/ls.md) | 인자가 없으면 x install 데이터베이스에서 eget 으로 설치 가능한 모든 패키지를 나열하고, 저장소를 주면 해당 릴리스나 특정 릴리스의 산출물을 나열한다 |
| [x eget fit](/ko/mod/eget/fit.md) | 슬롯별 최적 에셋 라우팅 (platform/* + runtime/*) |
| [x eget assetfit](/ko/mod/eget/assetfit.md) | 에셋별 보기 — 각 에셋에 fit 라벨을 부여한다 |
| [x eget lsasset](/ko/mod/eget/lsasset.md) | 릴리스의 에셋을 단일 JSON으로 출력한다(에셋 선택 파이프라인 없음) |
| [x eget resolve](/ko/mod/eget/resolve.md) | 다운로드하지 않고 가장 잘 맞는 에셋을 찾아준다 |
| [x eget lsassetmap](/ko/mod/eget/lsassetmap.md) | 각 플랫폼의 최적 후보를 TSV 로 출력한다(독립 진단이며 다운로드 선택에는 영향을 주지 않는다) |
| [x eget extract](/ko/mod/eget/extract.md) | 로컬 아카이브에서 바이너리를 추출한다 |
| [x eget cache](/ko/mod/eget/cache.md) | eget 캐시를 통합 관리한다(원본 아카이브 + 추출된 snap 바이너리) |
| [x eget rate](/ko/mod/eget/rate.md) | GitHub API 속도 제한 표시 |
| [x eget html](/ko/mod/eget/html.md) | GitHub 릴리스 페이지 HTML을 스크레이핑하여 릴리스 정보 획득 (API 속도 제한 시 대안) |
| [x eget detect-test](/ko/mod/eget/detect-test.md) | 상세 출력으로 점수 매기기 알고리즘 실행, 다운로드 없음 |
| [x eget detect-scoring2](/ko/mod/eget/detect-scoring2.md) | BISCORING(양방향 교차 플랫폼 점수 매기기) 실행 — 대상 플랫폼용으로 설계된 에셋만 세고, 하드 충돌 폴백은 거부합니다 |
| [x eget detect-orig](/ko/mod/eget/detect-orig.md) | original tier matching 알고리즘(zyedidia/eget 방식) 실행, 다운로드 없음 |
| [x eget parse](/ko/mod/eget/parse.md) | stdin 에서 원본 릴리스 JSON 을 읽어 asset 별 행을 출력한다 (stdin 전용 연산자) |
| [x eget classify](/ko/mod/eget/classify.md) | stdin 에서 릴리스 JSON 을 읽어 모든 asset 에 fit 라벨을 붙인다 (stdin 전용 연산자) |
