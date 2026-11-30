---
url: /ko/mod/shodan/trend.md
---
# x shodan trend

Shodan Trends는 Shodan 기록 결과를 월별로 집계해 제공합니다

## 예시

검색에 사용할 수 있는 모든 필터 나열

```sh
x shodan trend filter
```

프로퍼티의 상위 값 내역을 얻을 수 있는 패싯 목록을 반환합니다.

```sh
x shodan trend facets
```

검색 조건이 포트 22일 때 매달 검색 횟수를 가져옵니다

```sh
x shodan trend search port:22
```

Shodan Trends 검색으로 특정 국가의 Nginx 제품 사용 현황을 찾습니다

```sh
x shodan trend search -- product:nginx country
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | Shodan Trends는 Shodan의 과거 검색 결과를 월별로 집계해 보여줍니다 |


### x shodan trend search

Shodan Trends는 Shodan의 과거 검색 결과를 월별로 집계해 보여줍니다


- **사용법**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--` |  |  |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | 검색에 사용할 수 있는 모든 필터 나열 |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | 프로퍼티의 상위 값 내역을 얻을 수 있는 패싯 목록을 반환합니다. |


### x shodan trend search filter

검색에 사용할 수 있는 모든 필터 나열


- **사용법**:

```sh
x shodan trend search filter [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터를 출력합니다 |


### x shodan trend search facets

프로퍼티의 상위 값 내역을 얻을 수 있는 패싯 목록을 반환합니다.


- **사용법**:

```sh
x shodan trend search facets [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터를 출력합니다 |
