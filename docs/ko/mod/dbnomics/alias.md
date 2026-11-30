---
url: /ko/mod/dbnomics/alias.md
---
# x dbnomics alias

미리 정의된 지표 별칭 표 보기

## 예시

예: 미리 정의된 모든 별칭 목록

```sh
x dbnomics alias
```

예: CPI 관련 별칭 검색

```sh
x dbnomics alias cpi
```

예: CSV 형식으로 출력 (스프레드시트나 스크립트에 적합)

```sh
x dbnomics alias --csv
```

## 사용법

```sh
x dbnomics alias [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 검색어(선택 사항) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--csv` | CSV 형식으로 출력 |
| `--tsv` | TSV 형식으로 출력 |
| `--json` | JSON 형식으로 출력 |
