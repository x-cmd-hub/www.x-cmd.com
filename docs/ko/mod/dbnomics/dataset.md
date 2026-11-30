---
url: /ko/mod/dbnomics/dataset.md
---
# x dbnomics dataset

데이터셋 조회

## 예시

예: ECB의 모든 데이터셋 나열

```sh
x dbnomics dataset ECB
```

예: 데이터셋 20개로 제한

```sh
x dbnomics dataset --limit 20 ECB
```

예: ECB/CIS 데이터셋 상세 정보 가져오기

```sh
x dbnomics dataset ECB CIS
```

## 사용법

```sh
x dbnomics dataset [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 제공자 코드 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--limit` | 반환할 항목 수 |
| `--offset` | 건너뛸 항목 수 |
