---
url: /ko/mod/ossinsight/issue.md
---
# x ossinsight issue

저장소 이슈 작성자 데이터 가져오기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | 이슈 작성자 보기 |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | 이슈 작성자 국가 분포 가져오기 |
| [x ossinsight issue history](#x-ossinsight-issue-history) | 이슈 생성 이력 트렌드 가져오기 |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | 이슈 작성자 조직 분포 가져오기 |


### x ossinsight issue ls

이슈 작성자 보기


- **예시**:

이슈 작성자 목록 가져오기

```sh
x ossinsight issue ls <owner/repo>
```

30일간의 작성자 가져오기

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

CSV 형식으로 가져오기

```sh
x ossinsight issue ls <owner/repo> --csv
```

JSON 형식으로 가져오기

```sh
x ossinsight issue ls <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

이슈 작성자 국가 분포 가져오기


- **예시**:

이슈 작성자 국가 분포 가져오기

```sh
x ossinsight issue countries <owner/repo>
```

JSON 형식으로 가져오기

```sh
x ossinsight issue countries <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

이슈 생성 이력 트렌드 가져오기


- **예시**:

이슈 생성 이력 가져오기

```sh
x ossinsight issue history <owner/repo>
```

JSON 형식으로 가져오기

```sh
x ossinsight issue history <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

이슈 작성자 조직 분포 가져오기


- **예시**:

이슈 작성자 조직 분포 가져오기

```sh
x ossinsight issue orgs <owner/repo>
```

JSON 형식으로 가져오기

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **사용법**:

```sh
x ossinsight issue orgs
```