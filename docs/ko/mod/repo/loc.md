---
url: /ko/mod/repo/loc.md
---
# x repo loc

로컬 클론의 코드 줄 수를 센다 (tokei)


::: tip
`x repo card` 와의 역할 분담: card 는 API 로만 동작하여 디스크를 건드리지 않고, loc 은 clone/갱신 후 작업 트리를 읽는 유일한 경로입니다. 언어 통계의 기준도 다릅니다. card 의 `language:` 는 기본 브랜치의 GitHub linguist **바이트 수**이고, loc 은 로컬 트리의 **물리적 줄 수**입니다. linguist 는 vendored/generated 경로를 건너뛰지만 tokei 는 세므로 두 값이 어긋나는 것은 정상입니다.
:::

::: tip
`total.code` 는 tokei 자체의 Total 이며 각 언어 행의 합과 **같지 않습니다**. 다른 파일에 삽입된 코드(마크다운의 펜스 블록 등)는 Total 에는 포함되지만 해당 언어에는 포함되지 않습니다. Total 은 "이 저장소가 몇 줄인가" 라는 정직한 답이므로, 더 깔끔해 보이는 합계로 대체하지 않고 그대로 출력합니다.
:::

::: tip
커밋되지 않은 변경이 있는 작업 트리는 갱신을 실패하게 만듭니다 (merge 가 차단됩니다). 치명적이지는 않아서 디스크에 있는 그대로 집계하고 YAML 에 `stale: true` 줄이 추가되며 표 머리글에 `(not refreshed)` 라고 표시됩니다. `<id>@<wtname>` 형식은 갱신을 아예 발생시키지 않고 해당 worktree 를 현재 상태 그대로 셉니다.
:::


## 예시

기본: 기본값 --auto 는 TTY 에서 컬러 테이블을, 파이프/리디렉션에서는 YAML 을 보여줍니다

```sh
x repo loc jqlang/jq
```

합계를 추출: yq 로 code / comments / blanks / files 를 가져옵니다

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

특정 worktree 를 센다: @&lt;wtname&gt; 은(는) 해당 트리를 직접 가리키고 갱신을 건너뜁니다

```sh
x repo loc x-bash/repo@feat~auth
```

## 사용법

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tty` | 컬러 테이블 출력을 강제 |
| `--yml` | 원시 YAML 출력을 강제 |
| `--auto` | 출력 형식을 자동으로 선택 (기본값; TTY 는 --tty, 파이프/리디렉션은 --yml) |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | 저장소 id. 다른 x repo 하위 명령과 동일하게 해석됩니다 (owner/repo, gh/owner/repo, 앞의 / 를 붙인 fuzzy 쿼리, worktree 를 가리키는 &lt;id&gt;@&lt;wtname&gt;) |


### x repo loc id

저장소 id. 다른 x repo 하위 명령과 동일하게 해석됩니다 (owner/repo, gh/owner/repo, 앞의 / 를 붙인 fuzzy 쿼리, worktree 를 가리키는 &lt;id&gt;@&lt;wtname&gt;)


- **사용법**:

```sh
x repo loc id
```