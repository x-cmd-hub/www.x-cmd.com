---
url: /ko/mod/eget/classify.md
---
# x eget classify

stdin 에서 릴리스 JSON 을 읽어 모든 asset 에 fit 라벨을 붙인다 (stdin 전용 연산자)


::: tip `x eget parse` 와 동일한 stdin 소스: 릴리스 JSON 을 읽고 asset 마다 fit 라벨 하나를 출력한다.
라벨 형태는 `x eget assetfit` 와 같다:
  - `platform/<os>/<arch>` — 단일 플랫폼
  - `platform/<os>/universal` — 진짜 fat/universal 바이너리
  - `runtime/<type>` 또는 `runtime/<type>/<arch>` — 패키지/인터프리터 형식

`--json` / `--yml` 은 두 개의 선택 필드를 더한다: `sha256` (형제 asset `<name>.sha256` 에서), `sig` (`<name>.sig` / `.asc` / `.minisig` 에서).

`--tsv` 는 5열뿐이라(sha256/sig 없음) `awk` / `column` 으로 파이프하기 좋고, 서명이나 해시 확인이 필요하면 `--json` / `--yml` 을 쓴다.
:::

::: tip `x eget assetfit` 와 완전히 동일한 awk 분류기(`lib/awk/share.awk` + `lib/awk/assetfit.awk`)를 실행한다 — 달라지는 것은 입력 출처가 GitHub API 에서 stdin 의 raw JSON 으로 바뀐다는 점뿐이다.
따라서 `x eget classify --json < release.json` 은 `x eget assetfit --json --yml` 와 같은 구조(envelope 제거 후)를 만들며, TypeScript `lib/ts/AssetReport.ts` 포트의 정렬 목표가 된다.
:::


## 예시

모든 asset 에 fit 라벨을 붙인다 (5열 TSV: name / url / size / digest / fit)

```sh
< release.json x eget classify --tsv
```

체인: asset 가 JSON 을 제공하고 classify 가 fit + sha256/sig 를 덧붙인다

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

runtime 형식의 asset 을 모두 찾기 (rpm/deb/whl/wasm 등)

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## 사용법

```sh
x eget classify [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | asset 당 객체 하나: `{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | 5열 TSV: `name \t url \t size \t digest \t fit` (헤더 포함) |
| `--yml` | 평면 yml 배열, --json 과 같은 구조 |
| `--tty` | stdout 이 tty 일 때의 기본값: 5열 테이블 |
| `--auto` | stdout 에 따라 tty 또는 tsv 를 자동으로 선택 |
