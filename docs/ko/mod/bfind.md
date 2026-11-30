---
url: /ko/mod/bfind.md
---
# x bfind

x find와 동일한 가지치기 규칙을 공유하는 너비 우선 탐색, 얕은 결과부터 반환하여 점진적 탐색에 이상적


::: tip
x find와 동일한 3차원 가지치기 모델을 공유한다: (1) 숨겨진 디렉터리, (2) 프로젝트 노이즈, (3) HOME 플랫폼 디렉터리. 자세한 내용은 x find --help 참조.
:::

::: tip
기본 깊이는 3이다. 더 깊이 찾으려면 --depth를 사용한다. git 프로젝트에서는 git ls-files와 git grep을 사용하는 편이 좋다.
:::


## 예시

현재 디렉터리 BFS 검색 (기본 3계층)

```sh
x bfind .
```

5계층 검색

```sh
x bfind --depth 5 .
```

모든 결과 표시

```sh
x bfind --all .
```

vendor와 target 제외 후 .go 파일 찾기

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

HOME 검색, HOME 가지치기 비활성화

```sh
x bfind --no-homeprune ~
```

세 차원 모두 끔, raw find와 동일 (BFS 모드)

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

find의 DFS 출력을 BFS 순서로 변환

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

x find 결과를 깊이순으로 재배열

```sh
x find . -type f | x bfind --dfs2bfs
```

grep 일치 파일을 얕은 순서대로 나열

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bfind --dfs2bfs](/ko/mod/bfind/--dfs2bfs.md) | stdin의 DFS 경로를 BFS 순서로 재배열 |
