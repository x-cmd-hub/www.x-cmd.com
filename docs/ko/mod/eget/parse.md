---
url: /ko/mod/eget/parse.md
---
# x eget parse

stdin 에서 원본 릴리스 JSON 을 읽어 asset 별 행을 출력한다 (stdin 전용 연산자)


::: tip 순수 파이프 연산자: stdin 에서 릴리스 JSON(GitHub / GitLab / Codeberg)을 읽고 API 호출은 전혀 하지 않는다.
입력은 `x eget asset --json`, `x eget lsasset --json` 또는 `curl .../releases/<tag>` 에서 올 수 있다.

세 가지 형태:
  - `--tsv`  →  `name\turl\tsize\tdigest` 행 (헤더 + asset 당 한 줄)
  - `--json` →  release 객체 그대로 통과 (release-report envelope 제거), `x eget classify` 또는 jq 로 전달
  - `--yml`  →  `{release-report: {collectedAt, release: ...}}` envelope, stat 도구 집계용

기본값 `auto`: stdout 이 tty 이면 `--tty`(헤더 포함 테이블), 아니면 `--tsv`.
:::

::: tip
`x eget classify` 와 두 개의 기본 연산자로 한 쌍을 이룬다 — `parse` 는 구조를 추출하고, `classify` 는 각 asset 에 라벨을 붙인다. 둘Together 릴리스 JSON 이 필요한 모든 하위 흐름을 다룬다.
:::


## 예시

asset JSON 을 4열 TSV 로 추출하기

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl 로 원본 릴리지를 받아 jq 가 이름을 추출한다 (중간에 parse 가 envelope 를 제거)

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

yml envelope 출력 (collectedAt 포함), stat 도구 집계용

```sh
< release.json x eget parse --yml
```

## 사용법

```sh
x eget parse [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 릴리스 객체(envelope 제거)를 한 줄 JSON 으로 출력한다 |
| `--tsv` | 4열 TSV 출력: `name \t url \t size \t digest` (헤더 포함) |
| `--yml` | envelope `{release-report: {collectedAt, release}}` 를 yml 로 출력한다 |
| `--tty` | stdout 이 tty 일 때의 기본값: 헤더 포함 4열 테이블 |
| `--auto` | stdout 에 따라 tty 또는 tsv 를 자동으로 선택 |
