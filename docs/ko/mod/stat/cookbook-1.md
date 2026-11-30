---
url: /ko/mod/stat/cookbook-1.md
---

# x stat - 강화된 파일 정보 뷰어

`x stat` 명령어는 표준 `stat` 명령어를 강화한 것으로, 여러 출력 형식(JSON, CSV, TSV)과 인터랙티브 사용자 인터페이스(TUI) 등 더 풍부한 기능을 제공합니다. 파일 정보를 더 편리하고 빠르게 살펴볼 수 있게 해 줍니다.

## 빠른 시작

### 현재 디렉터리의 모든 파일 정보 보기

`x stat` 명령어로 현재 디렉터리의 모든 파일 상세 정보를 볼 수 있고, 기본적으로 TUI(Text User Interface)로 표시됩니다:

```bash
x stat
```

**데모**

### 지정한 파일 정보 보기

특정 파일의 정보를 보려면 파일 이름을 인자로 넘기면 됩니다:

```bash
x stat testfile.txt
```

그러면 `testfile.txt` 파일의 상세 정보가 표시됩니다.

### 출력 형식 바꾸기

`x stat`은 여러 출력 형식을 지원해, 데이터를 다른 도구나 프로그램으로 가져오기 편합니다:

::::ul
:::li JSON 형식
`-j` 또는 `--json` 옵션으로 JSON 형식 출력
```bash
x stat -j
```
:::

:::li CSV 형식
`-c` 또는 `--csv` 옵션으로 CSV 형식 출력
```bash
x stat -c
```
:::

:::li TSV 형식
`-t` 또는 `--tsv` 옵션으로 TSV 형식 출력
```bash
x stat -t
```
:::
::::

### 인터랙티브 사용자 인터페이스 (TUI)

`x stat`은 기본적으로 TUI 로 파일 정보를 표시해, 더 직관적인 열람 경험을 제공합니다. 방향키와 스페이스바로 파일 정보를 훑을 수 있습니다. TUI 를 강제로 쓰려면 `--app` 옵션을 사용하면 됩니다:

```bash
x stat --app
```

::: tip
x stat 은 서로 다른 시나리오에 맞추기 위해 여러 출력 형식을 지원합니다
:::

## 더 알아보기

자세한 내용은 홈페이지를 방문해 보세요: [https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
