---
url: /ko/mod/ossinsight.md
---
# x ossinsight

ossinsight CLI


::: tip OSSInsight는 GitHub의 오픈 소스 프로젝트에 대한 인사이트를 제공합니다.
API 기준: https://api.ossinsight.io/v1
- 인기 저장소를 가져오려면 `x ossinsight trend ls` 사용
- 컬렉션 목록을 가져오려면 `x ossinsight collection ls` 사용
- 스타 통계를 가져오려면 `x ossinsight stargazer ls <repo>` 사용
:::


## 예시

모든 컬렉션 보기 (기본 대화형 테이블)

```sh
x ossinsight collection ls
```

인기 컬렉션 보기

```sh
x ossinsight collection hot
```

컬렉션 저장소 순위 가져오기

```sh
x ossinsight collection ranking <id> --type stars
```

컬렉션의 저장소 목록 보기

```sh
x ossinsight collection repos <id>
```

트렌딩 저장소 목록 보기 (기본 대화형 테이블)

```sh
x ossinsight trend ls
```

7일간의 트렌딩 저장소 가져오기

```sh
x ossinsight trend ls --period 7d
```

Python 언어로 필터링

```sh
x ossinsight trend ls --language python
```

저장소 스타 목록 가져오기

```sh
x ossinsight stargazer ls <owner/repo>
```

스타 국가 분포 가져오기

```sh
x ossinsight stargazer countries <owner/repo>
```

스타 이력 트렌드 가져오기

```sh
x ossinsight stargazer history <owner/repo>
```

스타 조직 분포 가져오기

```sh
x ossinsight stargazer orgs <owner/repo>
```

이슈 작성자 보기

```sh
x ossinsight issue ls <owner/repo>
```

이슈 작성자 국가 분포 가져오기

```sh
x ossinsight issue countries <owner/repo>
```

이슈 생성 이력 가져오기

```sh
x ossinsight issue history <owner/repo>
```

이슈 작성자 조직 분포 가져오기

```sh
x ossinsight issue orgs <owner/repo>
```

PR 작성자 보기

```sh
x ossinsight pr ls <owner/repo>
```

PR 작성자 국가 분포 가져오기

```sh
x ossinsight pr countries <owner/repo>
```

PR 생성 이력 가져오기

```sh
x ossinsight pr history <owner/repo>
```

PR 작성자 조직 분포 가져오기

```sh
x ossinsight pr orgs <owner/repo>
```

현재 설정 보기

```sh
x ossinsight cfg ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ossinsight cfg](/ko/mod/ossinsight/cfg.md) | ossinsight 모듈 설정 관리 |
| [x ossinsight collection](/ko/mod/ossinsight/collection.md) | 컬렉션 데이터 가져오기 |
| [x ossinsight trend](/ko/mod/ossinsight/trend.md) | 트렌딩 저장소 가져오기 |
| [x ossinsight stargazer](/ko/mod/ossinsight/stargazer.md) | 저장소 스타 데이터 가져오기 |
| [x ossinsight issue](/ko/mod/ossinsight/issue.md) | 저장소 이슈 작성자 데이터 가져오기 |
| [x ossinsight pr](/ko/mod/ossinsight/pr.md) | 저장소 PR 작성자 데이터 가져오기 |
