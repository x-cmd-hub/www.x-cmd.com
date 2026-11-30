---
url: /ko/mod/shodan/query.md
---
# x shodan query

쿼리 검색

## 예시

사용 가능한 검색 쿼리 조건 목록

```sh
x shodan query ls
```

가장 인기 있는 태그 목록

```sh
x shodan query tag
```

80 관련 쿼리 검색

```sh
x shodan query search 80
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | 사용 가능한 검색 쿼리 조건 목록 |
| [x shodan query search](#x-shodan-query-search) | 저장된 검색 쿼리 디렉터리 검색 |
| [x shodan query tag](#x-shodan-query-tag) | 가장 인기 있는 태그 목록 |


### x shodan query ls

사용 가능한 검색 쿼리 조건 목록


- **사용법**:

```sh
x shodan query ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터 출력 |
| `--csv` | 원시 CSV 데이터 출력 |
| `--app` | 대화형 UI로 데이터 표시 |


### x shodan query search

저장된 검색 쿼리 디렉터리 검색


- **사용법**:

```sh
x shodan query search [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터 출력 |
| `--csv` | 원시 CSV 데이터 출력 |
| `--app` | 대화형 UI로 데이터 표시 |


### x shodan query tag

가장 인기 있는 태그 목록


- **사용법**:

```sh
x shodan query tag [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터 출력 |
| `--csv` | 원시 CSV 데이터 출력 |
| `--app` | 대화형 UI로 데이터 표시 |
