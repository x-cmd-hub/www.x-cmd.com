---
url: /ko/mod/repo.md
---
# x repo

AI 에이전트를 위해 코드 저장소 클론 경로를 통일합니다 (기본 ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;, 에이전트 간 공유)


::: tip
사용자가 별도로 지정하거나 기존 관례가 적용되는 경우를 제외하면, 새 클론은 기본 레이아웃에 배치하세요. 그러면 에이전트 간 재사용, `x repo` 검색성, 향후 동기화/공유 캐시를 통한 가속이 가능해집니다.
:::

::: tip
형식 플래그가 없으면 대화형 터미널은 csv 앱을 열고, 파이프나 리디렉션에서는 TSV를 출력합니다.
:::

::: tip
bare 는 원격 상태 (refs/remotes/origin/*), worktree 는 로컬 상태 (refs/heads/*) 를 가집니다. update 는 먼저 전자에 fetch 한 뒤 모든 worktree 를 fast-forward 하고 각 브랜치를 원격에 push 합니다. 로컬 변경이 있는 worktree 가 있으면 push 전에 확인하고, 단말이 없으면 push 를 건너뛰고 보고합니다.
:::

::: tip
tmux에서 열기: `x repo t <id>` 또는 `x tmux repo <id>`. 세션 이름은 `<provider>/<owner>/<name>` 입니다 (github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb).
:::


## 예시

기본: 해석한 뒤 로컬 저장소로 이동하며, 없으면 clone 합니다

```sh
x repo x-bash/repo
```

예: 클론된 모든 저장소 나열

```sh
x repo ls
```

원시 경로: provider/org/repo 형식, 스크립트 처리에 적합

```sh
x repo ls --raw
```

TSV 형식: 헤더 포함, 파이프와 awk에 적합

```sh
x repo ls --tsv
```

CSV 형식: 스프레드시트 및 데이터베이스 가져오기에 적합

```sh
x repo ls --csv
```

owner/name 을 로컬 경로로 해석 (owner 에 sh, name 에 re 포함)

```sh
x repo which sh/re
```

fuzzy 모드의 which: 앞의 / 는 fuzzywhich 로 처리됩니다

```sh
x repo which /sh/re
```

wt 모드의 which: @&lt;wtname&gt; 이(가) worktree 경로로 직접 해석됩니다 (wtname 은(는) 브랜치 / 태그 / SHA / 에이전트 이름 / issue id 가능)

```sh
x repo which x-bash/repo@feat~auth
```

명시적 cd: 기본값 x repo &lt;name&gt; 과 동일합니다

```sh
x repo cd x-bash/repo
```

fresh 단축형: 해석한 뒤 fresh 편집기로 엽니다

```sh
x repo fe x-bash/repo
```

code 단축형: 해석한 뒤 vscode 로 엽니다. 없으면 clone 합니다

```sh
x repo c x-bash/repo
```

tmux 단축형: 세션 :gh/x-bash/repo 을(를) 열거나 새로 만듭니다

```sh
x repo t x-bash/repo
```

일괄 처리: 각 id 를 해석한 뒤 순서대로 clone 또는 갱신합니다

```sh
x repo update x-bash/repo x-bash/brew
```

다중 저장소 작업 공간 준비: 각 id 를 clone 또는 갱신하고 ../&lt;sibling&gt; 참조를 위해 해석된 경로를 출력합니다

```sh
x repo prepare x-bash/repo x-bash/wsl
```

저장소 스코어카드: GraphQL 1회(16개의 별칭 검색 카운트 포함) + REST /stats/commit_activity 1회, about/timeline/popularity/language/recent 섹션을 출력하며 API 전용이라 로컬 클론을 건드리지 않습니다

```sh
x repo card x-cmd/install
```

스코어카드와 줄 수: 카드 뒤에 loc 의 CODE 표를 덧붙입니다 (저장소를 clone/갱신)

```sh
x repo card --verbose jqlang/jq
```

줄 수: clone 또는 갱신 후 tokei 로 집계하여 언어별 code/comments/blanks/files 을 code 순으로 표시합니다

```sh
x repo loc jqlang/jq
```

기본 형태: 브랜치 feat/auth 에 worktree 를 만들거나 붙입니다 (브랜치가 없으면 HEAD 에서 새로 만들고, 있으면 붙입니다)

```sh
x repo wt x-bash/repo feat/auth
```

저장소의 모든 worktree 나열 (bare + 기본 wt + 추가분)

```sh
x repo wt ls x-bash/repo
```

안전한 삭제 (git worktree remove 사용; bare 의 worktrees/ 레지스트리는 동기화 유지)

```sh
x repo wt rm x-bash/repo feat/auth
```

wt 경로 재사용: x repo which &lt;id&gt;@&lt;wtname&gt; 이(가) worktree 로 직접 해석됩니다

```sh
x repo which x-bash/repo@feat~auth
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x repo ls](/ko/mod/repo/ls.md) | 클론된 모든 코드 저장소 나열 |
| [x repo which](/ko/mod/repo/which.md) | owner/name 또는 provider/owner/name 을(를) 로컬 클론 경로로 해석합니다 (앞의 / 는 fuzzy 매칭에 fuzzywhich 사용) |
| [x repo cd](/ko/mod/repo/cd.md) | 해석한 뒤 로컬 저장소 경로로 이동합니다 (없으면 clone) |
| [x repo fresh](/ko/mod/repo/fresh.md) | 해석한 뒤 fresh 편집기로 로컬 저장소를 엽니다 |
| [x repo code](/ko/mod/repo/code.md) | 해석한 뒤 로컬 저장소를 vscode 로 엽니다 (없으면 clone) |
| [x repo tmux](/ko/mod/repo/tmux.md) | 해석한 뒤 tmux 세션을 엽니다 (이름 규칙은 x tmux repo 와 동일, tip 참고) |
| [x repo update](/ko/mod/repo/update.md) | 각 id 를 해석하고 로컬 클론이 있으면 모든 worktree 를 갱신해 각 브랜치를 원격에 push, 없으면 clone 합니다. 여러 id 를 받을 수 있습니다 |
| [x repo prepare](/ko/mod/repo/prepare.md) | 다중 저장소용 로컬 작업 공간을 준비하고 각 id 를 clone 또는 갱신한 뒤 해석된 경로를 출력합니다 |
| [x repo card](/ko/mod/repo/card.md) | 저장소 스코어카드 생성: GraphQL 1회(별칭 검색 카운트 24개와 전체 기간 합계 포함) + REST /stats/commit_activity 1회, 기본은 --auto (TTY 는 표, 파이프는 YAML), API 전용이라 로컬 클론을 건드리지 않습니다 |
| [x repo starhistory](/ko/mod/repo/starhistory.md) | 스타 히스토리 TSV (date	count) 를 TTY 로 출력하고 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv 에 덧붙입니다 |
| [x repo pulse](/ko/mod/repo/pulse.md) | 53개의 과거 버킷 날짜(연간 10개 + 월간 12개 + 일간 31개)에 대한 9열 지표 스냅샷 TSV (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) 를 TTY 로 출력하고 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv 에 덧붙입니다 |
| [x repo init](/ko/mod/repo/init.md) | bare 저장소를 uninitialized 에서 initialized 상태로 전환합니다. bare 가 없으면 먼저 만듭니다(원격 저장소를 가져올 수 있으면 clone, 아니면 로컬에 생성). 최소 README 를 생성하고 커밋해 main 으로 push 한 뒤 기본 worktree 를 붙입니다 |
| [x repo rm](/ko/mod/repo/rm.md) | 저장소를 삭제합니다: 먼저 git worktree remove 로 모든 worktree 를 삭제한 뒤 bare 를 삭제합니다(위험 — bare 가 커밋의 유일한 사본을 보관합니다) |
| [x repo loc](/ko/mod/repo/loc.md) | 로컬 클론의 코드 줄 수를 센다 (tokei) |
| [x repo wt](/ko/mod/repo/wt.md) | worktree 관리: 만들기 또는 붙이기(기본값), 명시적으로 create, 나열(ls), 제거(rm). worktree 만 다루는 얇은 래퍼로 fetch 도 merge 도 하지 않습니다 |
