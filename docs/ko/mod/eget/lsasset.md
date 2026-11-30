---
url: /ko/mod/eget/lsasset.md
---
# x eget lsasset

릴리스의 에셋을 단일 JSON으로 출력한다(에셋 선택 파이프라인 없음)


::: tip `x eget download`와 데이터 가져오기 경로를 공유하지만(API 실패 시 HTML로 폴백), 매니페스트 매칭과 에셋 점수 산정은 건너뛰고 릴리스의 원본 JSON을 그대로 내보인다.
`jq`나 x-cmd 도구에 파이프하거나, eget이 실제로 무엇을 보는지 디버깅하거나, 상위 스크립트에 사용자 정의 필터링을 맡길 때 사용한다.

`x eget html`과 차이: `html`은 API를 건너뛰고 HTML만 스크레이프한다(진단용), `lsasset`는 먼저 API를 시도한 뒤 폴백한다 — 일상 사용에는 이쪽이 권장된다.

출력 형식은 소스(API 대 HTML)와 관계없이 `{tag_name, assets:[{name, browser_download_url, size, digest}]}`로 고정이다.
:::


## 예시

최신 릴리스의 모든 에셋을 나열한다

```sh
x eget lsasset BurntSushi/ripgrep
```

특정 태그의 에셋을 나열한다

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

jq 로 파이프하여 파일 이름을 추출한다

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## 사용법

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 릴리스 버전 태그를 지정한다 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--pre-release` | 프리릴리스 버전 허용 (--tag 를 지정하지 않은 경우에만) |
