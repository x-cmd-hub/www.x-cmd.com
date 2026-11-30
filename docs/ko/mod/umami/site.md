---
url: /ko/mod/umami/site.md
---
# x umami site

웹사이트 관리 및 추적

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | 추적 중인 모든 웹사이트 나열 |
| [x umami site create](#x-umami-site-create) | 웹사이트 생성 |
| [x umami site active](#x-umami-site-active) | 웹사이트의 활성 사용자 수 가져오기 |
| [x umami site event](#x-umami-site-event) | 지정된 시간 범위의 이벤트 가져오기 |
| [x umami site pv](#x-umami-site-pv) | 지정된 시간 범위의 페이지뷰 가져오기 |
| [x umami site stats](#x-umami-site-stats) | 웹사이트 요약 통계를 가져오기 |
| [x umami site metric](#x-umami-site-metric) | 지정된 시간 범위의 지표 가져오기 |
| [x umami site reset](#x-umami-site-reset) | 관련된 모든 데이터를 삭제하여 웹사이트를 초기화합니다 |


### x umami site ls

추적 중인 모든 웹사이트 나열


- **예시**:

웹사이트 나열 (기본 대화형)

```sh
x umami site ls
```

CSV 형식으로 나열

```sh
x umami site ls --csv
```

TSV 형식으로 나열

```sh
x umami site ls --tsv
```

JSON 형식으로 나열

```sh
x umami site ls --json
```

- **사용법**:

```sh
x umami site ls
```

### x umami site create

웹사이트 생성


- **예시**:

웹사이트 생성

```sh
x umami site create mysite example.com
```

팀 하위에 웹사이트 생성

```sh
x umami site create mysite example.com --teamId <team-id>
```

공유 ID로 웹사이트 생성

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **사용법**:

```sh
x umami site create <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Umami 내 웹사이트 이름 |
| `#2` | 추적 중인 웹사이트의 전체 도메인 |


### x umami site active

웹사이트의 활성 사용자 수 가져오기


- **예시**:

웹사이트의 활성 사용자 가져오기 (기본 대화형 테이블)

```sh
x umami site active x-cmd
```

활성 사용자 가져오기 (원본 데이터)

```sh
x umami site active x-cmd --raw
```

활성 사용자를 JSON 형식으로 가져오기

```sh
x umami site active x-cmd --json
```

웹사이트 ID로 활성 사용자 가져오기

```sh
x umami site active .id=abc123
```

- **사용법**:

```sh
x umami site active <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;websiteId&gt; |


### x umami site event

지정된 시간 범위의 이벤트 가져오기


- **예시**:

웹사이트 이벤트 가져오기 (기본 대화형 테이블)

```sh
x umami site event x-cmd
```

웹사이트 이벤트 가져오기 (원본 데이터)

```sh
x umami site event x-cmd --raw
```

웹사이트 이벤트를 JSON 형식으로 가져오기

```sh
x umami site event x-cmd --json
```

일별 이벤트 가져오기

```sh
x umami site event x-cmd --unit day
```

시간 범위의 이벤트 가져오기

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

시간대를 지정하여 이벤트 가져오기

```sh
x umami site event x-cmd --timezone America/New_York
```

- **사용법**:

```sh
x umami site event <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;websiteId&gt; |


### x umami site pv

지정된 시간 범위의 페이지뷰 가져오기


- **예시**:

페이지뷰 가져오기 (기본 대화형 테이블)

```sh
x umami site pv x-cmd
```

페이지뷰 가져오기 (원본 데이터)

```sh
x umami site pv x-cmd --raw
```

페이지뷰를 JSON 형식으로 가져오기

```sh
x umami site pv x-cmd --json
```

일별 페이지뷰 가져오기

```sh
x umami site pv x-cmd --unit day
```

월별 페이지뷰 가져오기

```sh
x umami site pv x-cmd --unit month
```

시간 범위의 페이지뷰 가져오기

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

시간대를 지정하여 페이지뷰 가져오기

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **사용법**:

```sh
x umami site pv <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;workflow_id&gt; |


### x umami site stats

웹사이트 요약 통계를 가져오기


- **예시**:

웹사이트 통계 가져오기 (기본 대화형 테이블)

```sh
x umami site stat x-cmd
```

원본 형식 출력 가져오기

```sh
x umami site stat x-cmd --raw
```

통계를 JSON 형식으로 가져오기

```sh
x umami site stat x-cmd --json
```

국가별로 통계 필터링

```sh
x umami site stat x-cmd --country CN
```

운영체제별로 통계 필터링

```sh
x umami site stat x-cmd --os linux
```

- **사용법**:

```sh
x umami site stats <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;websiteId&gt; |


### x umami site metric

지정된 시간 범위의 지표 가져오기


- **예시**:

URL 통계 가져오기 (기본 대화형 테이블)

```sh
x umami site metric x-cmd --type url
```

URL 통계 가져오기 (원본 데이터)

```sh
x umami site metric x-cmd --type url --raw
```

국가 분포 가져오기

```sh
x umami site metric x-cmd --type country
```

브라우저 통계 가져오기

```sh
x umami site metric x-cmd --type browser
```

운영체제 통계 가져오기

```sh
x umami site metric x-cmd --type os
```

기기 통계 가져오기

```sh
x umami site metric x-cmd --type device
```

리퍼러 통계 가져오기

```sh
x umami site metric x-cmd --type referrer
```

이벤트 통계 가져오기

```sh
x umami site metric x-cmd --type event
```

상위 10개 URL 가져오기

```sh
x umami site metric x-cmd --type url --limit 10
```

시간 범위의 국가 분포 가져오기

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **사용법**:

```sh
x umami site metric <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;workflow_id&gt; |


### x umami site reset

관련된 모든 데이터를 삭제하여 웹사이트를 초기화합니다


- **예시**:

웹사이트 초기화 (모든 데이터 삭제)

```sh
x umami site reset x-cmd
```

ID로 웹사이트 초기화

```sh
x umami site reset .id=abc123
```

- **사용법**:

```sh
x umami site reset <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹사이트 &lt;name&gt; 또는 .id=&lt;workflow_id&gt; |
