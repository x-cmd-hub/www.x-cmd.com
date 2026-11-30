---
url: /ko/mod/repo/card.md
---
# x repo card

저장소 스코어카드 생성: GraphQL 1회(별칭 검색 카운트 24개와 전체 기간 합계 포함) + REST /stats/commit_activity 1회, 기본은 --auto (TTY 는 표, 파이프는 YAML), API 전용이라 로컬 클론을 건드리지 않습니다


::: tip
`--verbose` 는 `x repo loc` 로 위임합니다. TTY 에서는 스코어카드 뒤에 같은 표를 덧붙이고, YAML 에서는 `loc:` / `locTotal:` / `locPath:` 를 덧붙입니다 (card 자신의 `total:` 와 충돌하지 않도록 이름을 바꾸었습니다). 이 지정이 없으면 card 는 API 전용으로만 동작하며 디스크를 전혀 건드리지 않습니다.
:::

::: tip
로컬 클론에 대한 의존성이 없습니다. head / lastCommit / 커밋 수는 모두 GitHub API 에서 오므로 아직 clone 하지 않은 저장소에서도 카드가 동작하며, 미리 `x repo <id>` 를 실행할 필요가 없습니다.
:::

::: tip
파이프나 리디렉션 출력은 원시 YAML 입니다. 이 스칼라 필드에서 YAML 1.2 는 JSON 의 상위 집합이므로 `yq` 로 후처리가 가능합니다. 예: `x repo card x-cmd/install | yq '.popularity'`
:::

::: tip
YAML 섹션: `about:` (설명 / 라이선스 / 홈페이지 / head / 최신 버전 / 수집 시각), `timeline:` (생성일 / 마지막 커밋 / 마지막 릴리스 날짜), `popularity:` (star / watcher / fork / release / contributor / pullRequest / issue), `language:` + `totalLine` (linguist 바이트 수), `recent:` (최근 30일 / 60일 / 90일 / 180일 / 360일 / 720일 창의 release / 병합된 PR / 열린 PR / 닫힌 이슈 / 열린 이슈 / 커밋 수), `total:` (저장소 전체 이력에 대한 동일한 6개 지표).
:::

::: tip
**창별 지표 읽는 법**: `mergedPR` / `openPR` / `closedIssue` / `openIssue` 는 모두 **생성 시각** (`created:>since`) 을 기준으로 걸러냅니다. 반면 열린 / 병합됨 / 닫힘 은 **질의 시점** 의 상태이며 창 끝 시점의 스냅샷이 아닙니다. 따라서 `last180d openPR: 47` 은 "최근 180일 동안 열린 PR 47건이 지금도 열려 있다" 는 뜻이지, "180일 전에 열린 PR 이 47건이었다" 는 뜻이 아닙니다. 결과적으로 `openPR` / `openIssue` 는 흐름이 아닌 누적 잔여량을 나타내며, 창이 길어질수록 단조 증가해 현재 열려 있는 총수 ( `total:` 행) 로 수렴합니다. 또한 `mergedPR + openPR + 닫혔으나 병합 안 됨 = 해당 창에서 생성된 PR 수` 로, 셋은 서로 배타적이지만 서로를 빠짐없이 덮지는 않습니다.
:::

::: tip
**GitHub 인증**: card 는 안정적으로 동작하려면 토큰이 필요합니다 (익명 GraphQL 은 시간당 60회로 제한됩니다). 토큰 확인 순서는 `gh auth token`, `$GH_TOKEN`, `$GITHUB_TOKEN` 입니다.
:::


## 예시

기본: 기본값 --auto 는 TTY 에서 컬러 테이블을, 파이프/리디렉션에서는 YAML 을 보여줍니다 (고정 창 6개 + 합계 행)

```sh
x repo card jqlang/jq
```

줄 수 포함: x repo loc 결과를 덧붙입니다 (디스크를 건드리는 유일한 경로)

```sh
x repo card --verbose jqlang/jq
```

yq 로 popularity 섹션을 추출합니다

```sh
x repo card x-cmd/install | yq '.popularity'
```

YAML 로 저장: --yml 로 원시 출력을 고정하고 리디렉션으로 파일에 저장해 후속 도구에 넘깁니다

```sh
x repo card --yml x-cmd/install > card.yml
```

## 사용법

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--days` |  | N일 통계 창을 하나 추가합니다 (기본 90; 30/60/180/360/720 창은 항상 유지되며 중복 값은 하나로 합쳐집니다) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tty` | 컬러 테이블 출력을 강제 |
| `--yml` | 원시 YAML 출력을 강제 |
| `--auto` | 출력 형식을 자동으로 선택 (기본값; TTY 는 --tty, 파이프/리디렉션은 --yml) |
| `--verbose`, `-v` | x repo loc 의 줄 수를 덧붙입니다 (저장소를 clone/갱신하며, card 에서 디스크를 건드리는 유일한 경로) |
| `-h` | card 도움말 보기 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | 저장소 id (예: x-cmd/install); owner/repo, gh/owner/repo, github.com/owner/repo 를 받으며, 끝의 @wtname 은(는) 제거됩니다 |


### x repo card id

저장소 id (예: x-cmd/install); owner/repo, gh/owner/repo, github.com/owner/repo 를 받으며, 끝의 @wtname 은(는) 제거됩니다


- **사용법**:

```sh
x repo card id
```