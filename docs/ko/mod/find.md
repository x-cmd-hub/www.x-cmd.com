---
url: /ko/mod/find.md
---
# x find

네이티브 find 표현식과 100 % 호환되며, 노이즈 디렉터리를 자동으로 가지치기하여 검색을 가속합니다. 기본적으로 숨김 디렉터리, node_modules, __pycache__를 제외합니다. 검색 루트가 $HOME이면 권한 대화 상자를 피하기 위해 플랫폼 디렉터리를 자동으로 제외합니다.


::: tip
주의! 가지치기 세 가지 차원: (1) 숨김 디렉터리 — 주요 노이즈 근원. .* 를 일괄 제외하고 --unhide 로 특정 디렉터리를 예외 처리합니다. (2) 프로젝트 노이즈 — 기본적으로 node_modules 와 __pycache__ 만 제외하며 --prune 로 추가할 수 있습니다. (3) HOME — 권한 대화 상자를 피하기 위해 플랫폼 디렉터리(macOS: Applications/Library 등)를 자동으로 제외하며, 검색 루트가 $HOME 일 때만 동작하고 --no-homeprune 로 끌 수 있습니다.
:::

::: tip
--prune 와 --unhide 는 : 구분자로 여러 값을 지원합니다. --prune vendor:venv 는 --prune vendor --prune venv 와 같습니다.
:::

::: tip
git 프로젝트에서는 인덱스 검색이 더 빠른 git ls-files 와 git grep 를 사용하는 것이 좋습니다. 시스템 전체 검색에는 mdfind (macOS) 또는 locate (Linux) 를 사용하세요.
:::

::: tip
BFS(너비 우선) 검색에는 x bfind 를 사용하세요. 동일한 가지치기 규칙을 공유하며 결과는 깊이순으로 정렬됩니다(얕은 것이 먼저). 기본 깊이는 3 이며 -d 로 조정할 수 있습니다.
:::

::: tip
원리: find ROOT ! \( [숨김 디렉터리 제어] -prune -o &lt;항목1&gt; -prune -o &lt;항목2&gt; -prune ... \) [사용자 표현식]. 세 가지 차원은 사고 모델입니다. --prune 는 숨김 디렉터리를 포함한 모든 디렉터리 이름을 받아들이고 별도의 가지치기 조건을 만듭니다. --unhide 와 --prune 가 같은 숨김 디렉터리를 가리켜도 해당 디렉터리는 여전히 제외됩니다.
:::


## 예시

.ts 파일 검색(숨김 디렉터리와 노이즈 자동 제외)

```sh
x find . -name "*.ts"
```

.vscode 와 .claude 를 유지하고 json 찾기

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

build 와 release 를 제외 목록에 추가

```sh
x find --prune build:release -- . -name "*.go"
```

HOME 에서 json 를 찾고 HOME 가지치기를 끕니다

```sh
x find --no-homeprune ~ -name "*.json"
```

가지치기 목록을 초기화하고 build 와 release 를 제외

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

세 가지 차원이 모두 꺼짐, 순수 find 와 동일

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## 사용법

```sh
x find
```