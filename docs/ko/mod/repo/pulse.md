---
url: /ko/mod/repo/pulse.md
---
# x repo pulse

53개의 과거 버킷 날짜(연간 10개 + 월간 12개 + 일간 31개)에 대한 9열 지표 스냅샷 TSV (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) 를 TTY 로 출력하고 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv 에 덧붙입니다


::: tip
`x repo card` 와의 차이: card 는 창 단위 증가량(예: 최근 30일 동안 추가된 PR 수)을 출력하고, pulse 는 과거 시점의 스냅샷을 출력합니다. card = 증분, pulse = 시계열.
:::

::: tip
모든 저장소에서 동작합니다 (소유자일 필요 없음). GraphQL 은 6 번의 왕복(검색 그룹 4개 + 메타데이터)으로 나뉘며, 재구성은 약 6 번의 HTTP 호출이 필요합니다. 덧붙이기 모드에서는 오늘의 행만 출력합니다.
:::

::: tip
현재 `commit` 열은 0 자리표시자입니다 (/stats/commit_activity 조회는 이번 개편에서 미뤄졌습니다). 별도의 작업으로 연결될 예정입니다.
:::

::: tip
파일이 없으면 = 재구성 모드, 파일이 있으면 = 덧붙이기 모드. 같은 날짜를 다시 덧붙여도 기존 행이 유지됩니다(중복 제거).
:::


## 예시

첫 실행: 재구성 모드로 버킷 날짜 53건의 스냅샷을 기록합니다

```sh
x repo pulse x-bash/repo
```

이후 실행: 덧붙이기 모드에서 오늘 스냅샷 행을 하나 추가합니다

```sh
x repo pulse x-bash/repo
```

타인의 저장소에서도 동작하며, 스냅샷은 search API 의 증분으로부터 계산됩니다

```sh
x repo pulse BurntSushi/ripgrep
```

## 사용법

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-h` | pulse 도움말 보기 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | 저장소 id (예: x-cmd/install); owner/repo, gh/owner/repo, github.com/owner/repo 를 받으며, 끝의 @wtname 은(는) 제거됩니다 |


### x repo pulse id

저장소 id (예: x-cmd/install); owner/repo, gh/owner/repo, github.com/owner/repo 를 받으며, 끝의 @wtname 은(는) 제거됩니다


- **사용법**:

```sh
x repo pulse id
```