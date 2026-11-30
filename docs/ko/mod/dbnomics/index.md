---
url: /ko/mod/dbnomics/index.md
---
# x dbnomics index

로컬 데이터셋 색인 생성 및 조회

## 예시

예: 원격에서 전체 데이터셋 색인 다운로드

```sh
x dbnomics index generate
```

예: 색인된 모든 데이터셋 목록

```sh
x dbnomics index ls
```

예: GDP가 포함된 데이터셋 검색

```sh
x dbnomics index ls GDP
```

예: grep로 Eurostat 데이터셋 필터링

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## 사용법

```sh
x dbnomics index
```