---
url: /ko/mod/dbnomics/search.md
---
# x dbnomics search

데이터셋 전문 검색


::: tip
검색 결과는 자주 부정확합니다. 데이터를 찾으려면 provider → dataset → series 경로를 사용하세요.
:::


## 예시

예: GDP France 검색

```sh
x dbnomics search "GDP France"
```

예: 검색 결과를 JSON으로 출력 (프로그래밍용)

```sh
x dbnomics search --json "unemployment"
```

## 사용법

```sh
x dbnomics search [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 검색어 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--limit` | 반환할 항목 수 (최대 100) |
| `--offset` | 건너뛸 항목 수 |
