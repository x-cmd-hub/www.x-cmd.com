---
url: /ko/mod/dbnomics/series.md
---
# x dbnomics series

시계열 조회

## 예시

예: ECB/CIS 데이터셋의 모든 시리즈 나열

```sh
x dbnomics series ECB CIS
```

예: 관측값 포함

```sh
x dbnomics series --observations ECB CIS
```

예: 특정 시리즈의 관측값 가져오기

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## 사용법

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 제공자 코드 |
| `#2` | 데이터셋 코드 |
| `#3` | 시계열 코드(선택 사항) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--observations` | 관측값 반환 |
| `--facets` | 차원 패싯 반환 |
| `--no-metadata` | 메타데이터를 반환하지 않음 |
| `--format` | 출력 형식 (json, csv) |
| `--align-periods` | 모든 시계열의 기간 정렬 |
| `--dimensions` | 차원 필터 JSON 객체 |
| `--q` | 전문 검색 쿼리 |
| `--limit` | 반환할 항목 수 (최대 1000) |
| `--offset` | 건너뛸 항목 수 |
