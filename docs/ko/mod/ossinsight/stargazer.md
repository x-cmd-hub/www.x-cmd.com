---
url: /ko/mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

저장소 스타 데이터 가져오기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | 저장소 스타 목록 보기 |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | 스타 국가 분포 가져오기 |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | 스타 이력 트렌드 가져오기 |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | 스타 조직 분포 가져오기 |


### x ossinsight stargazer ls

저장소 스타 목록 보기


- **예시**:

저장소 스타 목록 가져오기

```sh
x ossinsight stargazer ls <owner/repo>
```

30일간의 스타 가져오기

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

스타를 CSV 형식으로 가져오기

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

스타를 JSON 형식으로 가져오기

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

스타 국가 분포 가져오기


- **예시**:

스타 국가 분포 가져오기

```sh
x ossinsight stargazer countries <owner/repo>
```

7일간의 분포 가져오기

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

JSON 형식으로 가져오기

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

스타 이력 트렌드 가져오기


- **예시**:

스타 이력 가져오기

```sh
x ossinsight stargazer history <owner/repo>
```

30일간의 이력 가져오기

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

JSON 형식으로 가져오기

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

스타 조직 분포 가져오기


- **예시**:

스타 조직 분포 가져오기

```sh
x ossinsight stargazer orgs <owner/repo>
```

두 번째 페이지 가져오기

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

JSON 형식으로 가져오기

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight stargazer orgs
```