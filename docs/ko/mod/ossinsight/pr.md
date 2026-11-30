---
url: /ko/mod/ossinsight/pr.md
---
# x ossinsight pr

저장소 PR 작성자 데이터 가져오기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | PR 작성자 보기 |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | PR 작성자 국가 분포 가져오기 |
| [x ossinsight pr history](#x-ossinsight-pr-history) | PR 생성 이력 트렌드 가져오기 |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | PR 작성자 조직 분포 가져오기 |


### x ossinsight pr ls

PR 작성자 보기


- **예시**:

PR 작성자 목록 가져오기

```sh
x ossinsight pr ls <owner/repo>
```

30일간의 작성자 가져오기

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

CSV 형식으로 가져오기

```sh
x ossinsight pr ls <owner/repo> --csv
```

JSON 형식으로 가져오기

```sh
x ossinsight pr ls <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

PR 작성자 국가 분포 가져오기


- **예시**:

PR 작성자 국가 분포 가져오기

```sh
x ossinsight pr countries <owner/repo>
```

JSON 형식으로 가져오기

```sh
x ossinsight pr countries <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

PR 생성 이력 트렌드 가져오기


- **예시**:

PR 생성 이력 가져오기

```sh
x ossinsight pr history <owner/repo>
```

JSON 형식으로 가져오기

```sh
x ossinsight pr history <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

PR 작성자 조직 분포 가져오기


- **예시**:

PR 작성자 조직 분포 가져오기

```sh
x ossinsight pr orgs <owner/repo>
```

JSON 형식으로 가져오기

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight pr orgs
```