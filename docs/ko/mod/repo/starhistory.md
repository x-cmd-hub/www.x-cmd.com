---
url: /ko/mod/repo/starhistory.md
---
# x repo starhistory

스타 히스토리 TSV (date	count) 를 TTY 로 출력하고 ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv 에 덧붙입니다


::: tip
본인 소유 저장소에서는 stargazers 를 전량 순회하고 starredAt 날짜별로 묶어 각 날짜의 최대 인덱스를 취해 전체 이력을 복원합니다. 타인의 저장소에서는 자동으로 대체 동작을 사용하여 현재 stargazer_count 와 오늘 날짜만 기록하며, 이후 실행이 시계열을 누적합니다.
:::

::: tip
파일이 없으면 = 재구성 모드, 파일이 있으면 = 덧붙이기 모드 (현재 stargazer_count 를 조회해 오늘 행을 추가). 같은 날짜에 여러 번 덧붙여도 최댓값이 유지됩니다.
:::


## 예시

첫 실행: 재구성 모드로 stargazers 를 전량 순회하고 전체 이력을 TTY 와 파일에 기록합니다

```sh
x repo starhistory x-bash/repo
```

이후 실행: 덧붙이기 모드에서 오늘의 stargazer_count 행을 하나 추가합니다

```sh
x repo starhistory x-bash/repo
```

재구성을 강제 (기존 파일 덮어쓰기)

```sh
x repo starhistory --rebuild x-bash/repo
```

## 사용법

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--rebuild` | stargazers 전체 순회를 강제해 파일을 다시 만듭니다 (~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv 를 덮어씀). 지정하지 않으면 덧붙이기 모드를 사용합니다 |
| `-h` | starhistory 도움말 보기 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | 저장소 id (예: x-cmd/install); owner/repo, gh/owner/repo, github.com/owner/repo 를 받으며, 끝의 @wtname 은(는) 제거됩니다 |


### x repo starhistory id

저장소 id (예: x-cmd/install); owner/repo, gh/owner/repo, github.com/owner/repo 를 받으며, 끝의 @wtname 은(는) 제거됩니다


- **사용법**:

```sh
x repo starhistory id
```