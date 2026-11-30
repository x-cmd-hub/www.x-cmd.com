---
url: /ko/mod/shodan/cpe.md
---
# x shodan cpe

지정된 제품을 기준으로 CPE 2.3 사전을 조회합니다

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | 지정한 제품에 대한 CPE 2.3 사전을 가져오기 |
| [x shodan cpe count](#x-shodan-cpe-count) | 적격한 항목 수 보기 |


### x shodan cpe search

지정한 제품에 대한 CPE 2.3 사전을 가져오기


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | CVE 정보를 조회할 제품 이름 |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | 결과 집합에서 건너뛸 CVE 수 (기본값은 0) |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | 단일 쿼리에서 반환되는 최대 CVE 수 (기본값은 1000) |


### x shodan cpe search --product

CVE 정보를 조회할 제품 이름


- **사용법**:

```sh
x shodan cpe search --product <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 제품 이름 |


### x shodan cpe search --skip

결과 집합에서 건너뛸 CVE 수 (기본값은 0)


- **사용법**:

```sh
x shodan cpe search --skip <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 숫자 |


### x shodan cpe search --limit

단일 쿼리에서 반환되는 최대 CVE 수 (기본값은 1000)


- **사용법**:

```sh
x shodan cpe search --limit <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 숫자 |


### x shodan cpe count

적격한 항목 수 보기


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | CVE 정보를 조회할 제품 이름 |


### x shodan cpe count --product

CVE 정보를 조회할 제품 이름


- **사용법**:

```sh
x shodan cpe count --product <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 제품 이름 |
