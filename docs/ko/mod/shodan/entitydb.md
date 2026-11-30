---
url: /ko/mod/shodan/entitydb.md
---
# x shodan entitydb

미국 상장 기업의 정보 조회

## 예시

상장된 미국 기업을 나열합니다

```sh
x shodan entitydb ls
```

네트워크 데이터베이스에서 GOOGL Inc. 정보를 검색합니다

```sh
x shodan entitydb search GOOGL
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | 상장된 미국 기업을 나열합니다 |
| [x shodan entitydb search](#x-shodan-entitydb-search) | 미국 기업 검색 |


### x shodan entitydb ls

상장된 미국 기업을 나열합니다


- **사용법**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

미국 기업 검색


- **사용법**:

```sh
x shodan entitydb search <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 기업 이름 또는 ID를 제공합니다 |
