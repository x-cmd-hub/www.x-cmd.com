---
url: /ko/mod/ossinsight/collection.md
---
# x ossinsight collection

컬렉션 데이터 가져오기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | 모든 컬렉션 보기 |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | 인기 컬렉션 보기 |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | 컬렉션 저장소 순위 가져오기 |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | 컬렉션의 저장소 목록 보기 |


### x ossinsight collection ls

모든 컬렉션 보기


- **예시**:

모든 컬렉션 보기 (기본 대화형 테이블)

```sh
x ossinsight collection ls
```

컬렉션을 CSV 형식으로 표시

```sh
x ossinsight collection ls --csv
```

컬렉션을 TSV 형식으로 표시

```sh
x ossinsight collection ls --tsv
```

컬렉션을 JSON 형식으로 표시

```sh
x ossinsight collection ls --json
```

컬렉션을 YAML 형식으로 표시

```sh
x ossinsight collection ls --yml
```

- **사용법**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

인기 컬렉션 보기


- **예시**:

인기 컬렉션 보기 (기본 대화형 테이블)

```sh
x ossinsight collection hot
```

인기 컬렉션을 CSV 형식으로 표시

```sh
x ossinsight collection hot --csv
```

인기 컬렉션을 JSON 형식으로 표시

```sh
x ossinsight collection hot --json
```

- **사용법**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

컬렉션 저장소 순위 가져오기


- **예시**:

스타 수로 컬렉션 순위 가져오기

```sh
x ossinsight collection ranking <collection-id> --type stars
```

이슈 수로 컬렉션 순위 가져오기

```sh
x ossinsight collection ranking <collection-id> --type issues
```

PR 수로 컬렉션 순위 가져오기

```sh
x ossinsight collection ranking <collection-id> --type prs
```

90일 기간 순위 가져오기

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **사용법**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

컬렉션의 저장소 목록 보기


- **예시**:

컬렉션의 저장소 가져오기

```sh
x ossinsight collection repos <collection-id>
```

저장소 두 번째 페이지 가져오기

```sh
x ossinsight collection repos <collection-id> --page 2
```

페이지당 50개 항목

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **사용법**:

```sh
x ossinsight collection repos
```