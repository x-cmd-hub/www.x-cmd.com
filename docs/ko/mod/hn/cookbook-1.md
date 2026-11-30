---
url: /ko/mod/hn/cookbook-1.md
---

# x hn - 명령줄 Hacker News 브라우저

`x hn` 모듈은 Hacker News(HN) 웹사이트의 뉴스와 정보를 둘러보기 위한 강력한 명령줄 인터페이스를 제공합니다. 인터랙티브 테이블 형식으로 HN 게시물을 보고, 링크를 편리하게 열거나 데이터를 확인하는 기능을 지원합니다.

## 빠른 시작

기본으로 `x hn`은 HN의 인기 게시물을 보여 줍니다:

```bash
x hn
```

다음 명령으로 다른 종류의 게시물을 볼 수 있습니다:

::::ul
:::li New 게시물
`x hn new`
:::

:::li Best 게시물
`x hn best`
:::

:::li Ask 게시물
`x hn ask`
:::

:::li Show 게시물
`x hn show`
:::

:::li Job 게시물
`x hn job`
:::
::::

## 게시물 상세 보기

`item` 하위 명령으로 지정한 게시물의 내용을 볼 수 있습니다:

```bash
x hn item <item_id>
```

`<item_id>`는 게시물 ID 번호입니다. 다음 옵션으로 출력 형식을 바꿀 수 있습니다:

::::ul
:::li `--browse`
HN 기사 댓글 페이지 열기
:::

:::li `--link`
HN 기사 링크 페이지 열기(있는 경우)
:::

:::li `--reader`
jina reader로 HN 기사 링크 페이지에서 정보 가져오기
:::

:::li `--preview`
미리보기 스타일로 표시
:::

:::li `--csv`
CSV 스타일로 표시
:::

:::li `--json`
JSON 스타일로 표시
:::
::::

예를 들어 ID가 12345인 게시물의 댓글 페이지를 보려면:

```bash
x hn item 12345 --browse
```

## 사용자 정보 보기

`user` 하위 명령으로 HN 사용자 정보를 볼 수 있습니다:

```bash
x hn user <user_id>
```

`<user_id>`는 사용자 ID 번호입니다. 마찬가지로 `--app`(기본값, 사람이 읽기 좋은 형식), `--csv`, `--json` 옵션으로 출력 형식을 바꿀 수 있습니다.

## 사용자의 h-index 계산하기

`hi` 또는 `hidx` 하위 명령으로 사용자의 h-index를 계산합니다:

```bash
x hn hi <user_id>
```

`<user_id>`는 사용자 ID 번호입니다.

## 설정 관리

`x hn`은 유연한 설정 관리 기능을 제공합니다:

::::ul
:::li `init`
인터랙티브 모드로 설정 초기화
:::

:::li `cfg`
데이터 보관 기간, 데이터 위치, 프록시 정보 같은 설정 항목을 관리합니다. `cfg set`으로 설정하고, `cfg cat`으로 현재 설정을 볼 수 있습니다. `cfg clear`는 현재 세션 설정을 지우고 기본값으로 되돌립니다
:::
::::

## DuckDuckGo로 검색하기

`x hn`은 DuckDuckGo 검색 기능을 통합해, Hacker News 웹사이트에서 정보를 편리하게 찾을 수 있게 합니다:

::::ul
:::li `x hn : <keyword>`
DuckDuckGo로 Hacker News 웹사이트의 관련 정보를 검색합니다
:::

:::li `x hn :: <keyword>`
DuckDuckGo와 AI로 Hacker News의 관련 정보를 검색합니다
:::
::::

## 그 밖의 기능

* **페이지네이션:** `x hn`은 게시물 수가 많을 때 페이지를 나눠 보여 줘 편하게 둘러볼 수 있습니다.
* **번역:** `@zh`(간체 중국어 번역) 같은 다른 도구와 조합하면 HN 게시물 내용을 편리하게 번역할 수 있습니다.
* **데이터 범위:** 보고 싶은 게시물 범위를 지정할 수 있습니다. 예를 들어 `x hn top 11,20`은 인기 게시물 11번째부터 20번째까지를 보여 줍니다.

## 예시

::::ul
:::li HN Best 게시물을 미리보기 스타일로 보기
`x hn best --preview`
:::

:::li HN 인기 게시물 11~20번을 JSON 형식으로 출력
`x hn top --json 11,20`
:::

:::li Hacker News에서 "nodejs" 관련 정보 검색
`x hn : nodejs`
:::

:::li Hacker News에서 "llama3" 관련 정보를 AI의 도움으로 검색
`x hn :: llama3`
:::

:::li HN Best 게시물 미리보기 내용을 번역(해당 번역 도구 설치 필요)
`x hn best --preview | @zh`
:::
::::

이 문서가 `x hn` 모듈을 더 잘 활용하는 데 도움이 되길 바랍니다. 자세한 내용은 [https://x-cmd.com](https://x-cmd.com)을 방문해 보세요
